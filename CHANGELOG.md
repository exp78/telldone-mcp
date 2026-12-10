# Changelog

All notable changes to the TellDone MCP Server integration surface.

## 1.3.0 — 2026-06-30

### Added

- **One-click OAuth 2.1 connect.** TellDone now supports browser-based OAuth alongside bearer tokens — add the connector URL `https://api.telldone.app/mcp/user`, sign in, and approve. Nothing to copy or store.
  - Standards: OAuth 2.1 with PKCE (S256), protected-resource + authorization-server discovery (RFC 9728 / RFC 8414), audience-bound access tokens (RFC 8707), rotating refresh tokens, and Client ID Metadata Documents (Claude Desktop / claude.ai self-register — no manual registration step).
  - Scoped access: `notes:read` `notes:write` `tasks:read` `tasks:write` `events:read` `events:write` `reports:read` `tags:read` `tags:write` `profile:read` `offline_access`. Read-only vs read & write follows the user's plan; tokens are revocable in **Settings → AI Agents**.
  - `README.md` — Quick Start restructured into **Option A (OAuth)** + **Option B (bearer)**; Claude Desktop / claude.ai connect instructions added; Authentication section documents both paths.
  - `mcp.json` / `package.json` — `authentication` advertises `oauth2` (authorize / token / registration URLs + scopes); connector URL set to the OAuth resource `https://api.telldone.app/mcp/user`.

### Backward compatibility

Fully backward-compatible. The bearer-token path (`https://api.telldone.app/mcp/user/mcp` + `Authorization: Bearer …`) is unchanged — all existing clients keep working. OAuth is an additional, recommended option.

### Updated 2026-12-10, before publishing 1.3.0

- `README.md`: all 27 tools (10 read, 17 write) documented from the server's own tool descriptions, including the change history, undo, restore and tag tools added since 1.2.0. `search` is now the app's search (tags, an event's place, exact titles first, archived items left out). `delete_note` keeps the note's tasks and events; `restore_entity` brings deleted items back. Plans table: Free and Basic read only (Free 100 tool calls a day), Pro and Ultra read & write. Errors are documented as `isError` (JSON or plain text), datetimes in both forms the tools give, `metadata` as a JSON string, tag tools keyed by name. Rate limits, the App Store link and the promo code's terms corrected; no em dashes.
- `server.json`: version 1.3.0 for the server and the npm package; the description counts 27 tools.
- `mcp.json`: `tools` 27.

> Registry sync: `server.json` and the npm package move to 1.3.0 with this publish.

---

## 1.2.0 — 2026-04-23

### Added

- **MCP tool annotations on all 20 tools.** Every `@mcp.tool()` now exposes `title`, `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint` per the MCP 2025-06-18 spec. This lets clients (Claude Desktop, Cursor, Windsurf, etc.) surface the correct confirmation UI:
  - Read tools (`get_*`, `search`): `readOnlyHint: true`.
  - Update tools (`update_note`, `update_task`, `update_event`, `complete_task`): `idempotentHint: true`.
  - Delete tools (`delete_note`, `delete_task`, `delete_event`): `destructiveHint: true` + `idempotentHint: true`.
  - All tools: `openWorldHint: false` — Telldone server only touches its own database, never reaches external APIs.
- Required for Anthropic Connectors Directory submission.

### Fixed

- **Tool count corrected from 21 → 20.** Earlier documentation counted `get_usage` as a separate tool, but usage stats are actually returned inline by `get_profile`. `README.md`, `package.json`, `server.json`, `mcp.json` updated.

### Changed

- `README.md` — "Tools (21)" section header updated to "Tools (20)" with an intro note about annotations and what `openWorldHint: false` means for users.

### Backward compatibility

Fully backward-compatible. Annotations are additive metadata — existing clients that ignore them continue to work unchanged. Tool signatures and return shapes unchanged.

---

## 1.1.0 — 2026-04-23

### Added

- **`transcript` parameter on `create_note` and `update_note`.** Lets LLM clients (Claude Desktop, Cursor, Windsurf, Codex, OpenClaw, etc.) store long-form note bodies directly via MCP. Previously the only text field was `summary`, hard-capped at 1000 chars for report-prompt safety, which forced callers to truncate content.
  - Limit is plan-based (`subscription_plans.max_text_length`): **Free 2 000 / Basic 8 000 / Pro 20 000 / Ultra 50 000** chars.
  - Mirrors the audio pipeline's design: short `summary` for reports + long `transcript` for the body.
  - `transcript` is never included in report LLM prompts — only `summary` is, so large transcripts do not affect report cost or latency.
  - `update_note` accepts a single-space `" "` to clear the field (same convention as `summary`).
  - See the new **Note Fields** section in `README.md` for the full contract and examples.

### Improved

- **Summary overflow error now hints at transcript.** When `summary` exceeds 1000 chars, the returned error is:
  ```
  summary too long (max 1000 chars, got N). For long-form content use the 'transcript' parameter (plan-based limit).
  ```
  This helps LLM clients self-correct without human intervention.

- **Better docstrings on `create_note` / `update_note`.** The FIELD ROLES block now explicitly explains which field goes into report prompts (`summary`) vs which is safe to be long (`transcript`).

### Backward compatibility

Fully backward-compatible. No migration required.

- `transcript` is an optional parameter (default `""`). Old clients calling `create_note(title, summary, tags, type)` continue to work unchanged — `notes.transcript` is stored as `NULL`.
- Response shapes unchanged. `get_note` already returned `transcript` (usually `null` for MCP-created notes before this change; can now be populated).
- `get_notes` (list) never included `transcript` in its `SELECT` — response payloads for list endpoints are unchanged.
- Error JSON envelope unchanged (`{"error": "..."}`). Only the text within for the summary-overflow case is extended; substring-match parsers on `"summary too long"` continue to work.

### Docs

- `README.md` — new **Note Fields: title, summary, transcript** section.
- Upstream server docs for technical writers: `docs/notes-field-model.md` on the TellDone server repo.

---

## 1.0.0 — 2026-04-17

Initial public release of the TellDone MCP Server integration.

- 21 tools: 10 read + 11 write.
- MCP Streamable HTTP transport at `https://api.telldone.app/mcp/user/mcp`.
- Bearer-token authentication.
- Full parity with iOS/Watch recording pipeline via `process_note`.
- Available on Pro and Ultra plans.
