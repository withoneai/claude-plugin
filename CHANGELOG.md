# Changelog

All notable changes to the One plugin are documented here. This project follows
[Semantic Versioning](https://semver.org).

## [1.2.1] - 2026-12-15

### Changed

- App count updated to 1,150+ in the manifest and marketplace catalog.
- Both README banners are under 256 KiB, the size above which Claude's plugin directory holds a
  version for a reviewer. The card in each is now stored as lossless WebP, and the banners look
  the same.

## [1.2.0] - 2026-12-10

### Changed

- Both skills are rewritten against the server as it is today.
  - Knowledge-only mode offers `find_one_actions` alone. The skills no longer send Claude to
    `list_one_integrations` there, and take the platform from what the user names.
  - `list_one_integrations` is paged and reports `displayLabel` (the account a connection acts
    as, and whether it is yours or shared) and `viewerAccessLevel`. Claude picks between two
    accounts of one app by `displayLabel` and names the account it used.
  - Access is judged by what an action does (`read`, `write`, `delete`), not by its HTTP method,
    so a search sent as a POST runs under read only.
  - `find_one_actions` takes a general `task` and `ai_model` with every find. The skills cover
    its newer answers: a platform name One does not have, with the names it may have meant, and
    an action that fits only outside the client's access.
  - `execute_one_action` takes `ai_model` and can send an HTML, XML or plain text body. An error
    from the app is a normal result with its `status`, and only a refusal from One is a tool
    error. The skills tell the two apart and say what to do about each refusal.
  - Access can be lowered or restored in the One dashboard under Agents and access, with no
    reconnect.
- Skill descriptions now say only when to use the skill, and the skills pre-approve the two
  read-only tools under the claude.ai connector's names as well as the plugin's.
- README rewritten in One's current brand, with a banner, the access levels, the dashboard views
  and removal steps. The note about the community marketplace is gone, since that marketplace is
  deprecated.
- App count updated to 1,100+ in the manifest and marketplace catalog. The README shows live
  counts.

### Added

- `icon`, `documentationUrl`, `supportUrl`, `privacyPolicyUrl` and `termsOfServiceUrl` in the
  manifest, and the plugin icon at `.claude-plugin/icon.png`, for Claude's plugin directory.

## [1.1.0] - 2026-09-30

### Changed

- The server now finds actions with one tool: `find_one_actions` replaces
  `search_one_platform_actions` and `get_one_action_knowledge`. It finds the action for every
  operation a task needs, across platforms, with its documentation, in one call; `load` fetches
  more of a document or an alternative's.
- `integrations` skill: the loop is now list, find, execute, with how to phrase `intent` (the
  operation alone) and `task` (the job in general terms), how to read a find answer (the pick,
  actions also chosen, a substitute to use instead, alternatives), and `load` for more.
- `integration-code` skill: looks every API a feature touches up in one find call, and loads the
  whole document before generating types from a digest.

## [1.0.1] - 2026-08-20

### Changed

- Updated the app count from 500+ to 700+ across the manifest, marketplace catalog, README,
  and both skills.

## [1.0.0] - 2026-08-17

### Added

- Initial release.
- Connects Claude Code and Claude Cowork to One's remote MCP server (`https://mcp.withone.ai/mcp`) over
  Streamable HTTP with OAuth 2.1 sign-in (dynamic client registration + PKCE). Nothing to
  install locally and no API keys to manage.
- Four tools: `list_one_integrations`, `search_one_platform_actions`,
  `get_one_action_knowledge`, and `execute_one_action`.
- `integrations` skill: the discover, search, read, execute funnel, access-policy handling,
  confirm-before-write discipline, and error handling.
- `integration-code` skill: writing integration code from real API schemas (through One's
  Passthrough API or direct to the vendor) without executing live calls.
- Self-hosted marketplace catalog for `/plugin marketplace add withoneai/claude-plugin`.
