# Changelog

All notable changes to this project are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/). Entries for new releases are generated with `cz bump`.

## [Unreleased]

### Security

- A control character inside a tool name, an argument name or an argument value could hide a rule keyword.
  Python treats several of them as whitespace (vertical tab, form feed, U+001C to U+001F, NEL), so inside a
  word they split the word in two: `del<VT>ete` did not match a `delete` keyword and the call was allowed.
  A name or value that contains one control character (category Cc, except tab, newline and carriage return)
  is now also rendered with it removed and with it as a space, and rules are matched against every
  rendering. This also applies to identifier values such as `skip<NUL>_audit`.
- **Behaviour change:** a tool name, argument name or value with more than one such control character is
  denied, because each one could be a separator or sit inside a word, and no fixed set of renderings covers
  every combination. For a nested argument, the characters in all its names are counted together. This also
  denies text with raw terminal colour codes and text with several form feeds. Pass your own
  `tool_call_formatter` if your tools legitimately receive such values.
- Checking whether an argument value is a single identifier no longer takes exponential time on crafted
  values.

Not covered:

- Tab, newline and carriage return, and whitespace characters that are not control characters, such as
  no-break space, U+2028 or ideographic space. They are always read as word separators, like an ordinary
  space, so `del<CR>ete` and `del<NBSP>ete` do not match a `delete` keyword.
- Any other invisible character. Only control characters are handled here. Zero-width space and similar
  characters are not removed by acgs-lite 3.x, and characters such as the Hangul filler (U+3164) are not
  removed by any supported acgs-lite version.
- Values and argument names that are not strings, mappings or sequences (for example `bytes`, sets or
  dataclass instances). They are rendered with `str()`, which may escape control characters.

## 0.2.0 (2026-11-20)

### Added

- Offline `examples/deny_and_audit.py`: one allowed and one denied ADK tool call, with an application decision trail.
- Compatibility regression coverage for nested JSON-native arguments and bytes/bytearray formatting against
  acgs-lite 4.0.0 and the supported 3.0.1 floor.

### Changed

- Document the compatibility matrix: the default environment resolves acgs-lite 4.0.0, while the CI `test-min`
  job tests the 3.0.1 floor. Runtime support remains `acgs-lite>=3.0.1,<5`.
- Clarify that the adapter evaluates formatted text and does not issue signed receipts.

## 0.1.1 (2026-10-22)

### Changed

- Docs: `agent_id` is described as what it is, the identifier passed to `GovernanceEngine.validate`. The previous
  text said ACGS records it, but acgs-lite's default engine does not store it.
- Docs: a new README section, "Data handling", states what the plugin and acgs-lite keep, return and log about a
  tool call. A test pins the claims about the default engine and the logs.
- Tested against google-adk 2.12.0 (Python 3.11 to 3.14) and 2.11.0 (Python 3.10, which ADK 2.12 no longer
  supports), plus the google-adk 2.0.0 and acgs-lite 3.0.1 minimums. No code changes.

## 0.1.0 (2026-10-21)

### Added

- `ACGSPlugin`, a Google ADK plugin whose `before_tool_callback` checks each tool call against an ACGS
  constitution. Denied calls return `{"error": "Tool call '<name>' was not executed. <reason>"}` as the tool
  result, so the tool does not run and the model sees the reason.
- `on_review` (`"confirm"`, `"deny"` or a sync or async callable) for calls that only match review rules.
  `"confirm"` (the default) uses ADK tool confirmation (`ToolContext.request_confirmation`) and runs the call only
  once it is confirmed; a blocking rule still denies a confirmed call.
- `ACGSPlugin.as_before_tool_callback()`, the same check as an agent-level `before_tool_callback`.
- Fail-closed handling: any error while evaluating or reviewing a call denies it instead of ending the run.
- `format_tool_call`, the documented text representation of a tool call that ACGS rules are evaluated against.
