# ANDA relay verification

## Windows private live acceptance · 2026-11-18 KST

The fixed private test page and channel were used with non-personal synthetic inputs. During one foreground run, all three routes were enabled together:

| Input | Independently read back |
| --- | --- |
| One allowlisted plain Discord message without the command prefix | One Notion request archive and one actual signed-in Codex response in Discord and Notion |
| One direct Notion paragraph from the registered author | One Discord mirror without a model job |
| One new official Codex root session with project-local approved UserPromptSubmit and Stop hooks | Two visible events, each read back from Discord and Notion |

Eight distinct external receipts were confirmed. The reopened ledger produced zero duplicate deliveries, and the relay reserved one model start for Discord ingress. The worker stopped and the temporary native hooks were disabled. A separate Notion-only acceptance run also verified the read-only MCP change cursor. Prior one-event Claude/Gemini readback is separate from native hook verification.

No private test identifiers, original transcripts or credentials are included. The one-shot Windows orchestration used for acceptance remains host-local. The repository provides portable worker and hook entry points, tested independently. It does not include an OS boot service or webhooks receiver. Unattended, cross-platform and long-duration operation remain unverified.

## Reproduce offline

Run `python -B -m unittest discover -s tests -q` and `python -B scripts/check_release.py`.

## macOS installed-package acceptance · 2026-12-05 KST

Tested on macOS 27.2.1 with Python 3.12.14 and Codex CLI 0.174.0. The baseline was `a18be99` from `mynarne/ANDA`. Its 109 tests and local smoke passed before changes. The two new regression tests reproduced errors in plain-text Discord readback and Keychain-backed credential lookup before the fix. All 111 tests passed after the fix.

| Check | Observed result |
| --- | --- |
| Manifest and copy install | All 56 manifest hashes passed. The dry run created no target. A separate install into a new path containing spaces passed. |
| Installed CLI, SQLite and MCP | Installed-package smoke passed, including Markdown export. Two synthetic Korean/emoji hook payloads produced two SQLite events. Replaying the same payload created no duplicate. Payloads from the wrong session or working directory were rejected. |
| Relay MCP | Independent processes read both events through the change cursor. The other project returned zero events and a write request was rejected. The local outbox and model job queue remained empty. |
| Receipt verifier regression | Real SQLite and MCP with synthetic HTTP responses. Confirmed prefix and plain-text matching, rejected edited or out-of-scope messages, and checked the environment override and stored credential fallback during GET-only receipt readback. |
| Codex client configuration | Codex CLI loaded the generated MCP command and argument list via `codex mcp get`. App Server initialization returned `Operation not permitted` in the managed environment, including with separate SQLite and log paths. |

No approved private test destinations or connector credentials were available. Live Notion/Discord readback, a real Keychain credential read, and a native Codex hook turn remain unverified on this host.
