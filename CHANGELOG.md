# Changelog

## Unreleased

- Add `add_board_cards` (`boards:write`): adds frames of notes, tasks, Docs, files, pictures and links to an existing board, laid out below what is already there and shown live to anyone with the board open. Cards for tasks, Docs or files the user cannot open are left out, and a full board (20 MB) is refused. Needs venusaur's `apiAddBoardCards` live first. 38 tools.
- Add boards (whiteboards) behind two new permissions: `list_boards`, `get_board` and `list_board_templates` (`boards:read`), and `create_board` (`boards:write`), which makes a board empty, from a saved board template, or laid out with frames of cards. Existing boards are changed only from the board itself. Needs venusaur's board API live first. 37 tools, 14 permissions; existing connections reconnect to approve the new permissions.
- Make the repository a Cursor plugin for the Cursor (Grok Build) Marketplace: `.cursor-plugin/plugin.json` points to the hosted server, with the Edworking logo in `assets/`. Add an **Add to Cursor** install link and the Glama server badge to the README.
- `list_files` now asks for `projectId` or `taskId` and explains that when both are missing, instead of returning a misleading `UNAUTHORIZED` from the API, which requires one.
- Repeat each tool's title in `annotations.title` (MCP tool list and server card). The Claude Connectors Directory reads the display name from there and flagged all 24 tools without it.

## 0.3.1 — 2026-11-16

- Add the Edworking logo, website and a description to the server metadata (MCP `serverInfo`, the server card and `server.json`) so registries and clients can display them. Align package, plugin, registry and server metadata at 0.3.1.
- Rewrite the README opening for users, with capabilities, example requests and setup for each assistant. Move the Figma integration and deployment notes to `docs/figma.md`, and add the prepared Claude Connectors Directory listing copy.
- Update the landing page for native Edworking sign-in: the Connect steps now use Continue in Edworking, the connection's token is created for you, and a dedicated API token is the fallback. Add Claude's published-identity setup, list the two Figma frame tools so the page names all 24 tools, and state which clients have real-account connection tests.
- Request all 11 supported read/write scopes in MCP discovery, authentication challenges and authorization requests that omit scopes. New connections show the full permissions before approval, including native Edworking sign-in. Explicit read-only requests and existing grants stay restricted; reconnect to approve writes. The 24-tool catalog and upstream scope checks are unchanged.
- Fix Claude connections using its published OAuth identity: accept additional advertised grant capabilities while retaining only authorization-code and refresh-token grants. Preserve public-client PKCE, redirect validation, and strict dynamic registration.

## 0.3.0 — 2026-11-04

- Refresh vulnerable runtime dependencies, raise the Zod minimum to 4.6.7, and align package, plugin, registry and server metadata at 0.3.0.

- Extend existing task/Doc creation with optional Figma designs: native embeds, task Resources and explicit optional fields. The plugin sends the same input, so embeds are built only here.
- Validate Figma designs against the viewer file-key format; reject unclosed Markdown code fences (`UNCLOSED_CODE_FENCE`) and oversized combined content (`CONTENT_TOO_LONG`) before creation.
- Resume partial task Resource linking from an encrypted creation checkpoint without repeating creation; preserve scope checks and the original 24-hour retry window. A revocation while linking reports the created task. Figma backlinks and Doc page registration remain plugin actions.
- Add Figma / Figma Make to the existing client setup accordion.
- Add external SDK OAuth, HTTPS consent and HTTP/GraphQL failure regression coverage.
- Reuse native Edworking consent and revocation for the Figma plugin and MCP clients.
- Route the fixed Figma client through dedicated Edworking workspace selection, authorization and return, without a duplicate MCP consent screen. Keep browser binding, nonce, PKCE and one-use handoff checks.
- Add isolated PKCE plugin return/polling and a restricted tool transport; keep general OAuth/MCP origin checks unchanged.
- Add task/frame linking and lookup tools; reciprocal Figma Dev Resources require no Figma OAuth.
- Support compact task and document creation (with an optional list or folder), existing-content design insertion and bounded attachment upload through plugin-only helpers; keep the public tool catalog at 24.
- Reuse scoped content/storage services and ApiToken credentials without schema migrations or Figma REST OAuth.
- Add an explicit local runner and document testing against local Venusaur/Charizard before deployment.

## 0.2.0 — richer workspace tools

- Expand the catalog from 15 to 22 tools: project members, Docs list/read/create/rename, and targeted task/Doc content edits.
- Edit task status, priority, assignees, start date and deadline; filter tasks by these fields and title.
- Search indexed tasks, Docs, files and project messages with per-source permissions, live ACL checks and explicit coverage. Typed result IDs support fetch; bare task IDs remain accepted.
- Add separate Docs read/write OAuth scopes. Existing connections need new token permissions and consent for Docs.
- Deploy the corresponding Venusaur scoped API changes first. Registry/npm publication and the OpenAI review update are separate release steps.

## Unreleased

- Declare OpenAI package OAuth scopes and use the prepared Launch project in reviewer scenarios. Portal scope negotiation, live ChatGPT tests and the review video remain pending.
- Add the verified healthy Glama connector badge and update publication status after DNS ownership verification and authenticated discovery of all 15 tools.
- Browser consent now completes with an automatic return page and a fallback link. This avoids carrying the consent form's Content Security Policy into an assistant's callback redirect chain.
- Consent forms keep `form-action 'self'`. Registered callback validation, CSRF, PKCE, state/issuer responses and single-use authorization codes remain enforced.
- The used-request error now distinguishes an expired or already consumed request; restart the connection from the assistant to recover.

## 0.1.4 — 2026-10-10

- Fix pinned HTTPS client-metadata retrieval with Node's automatic address-family selection.
- Accept CIMD clients that explicitly support public PKCE authentication, including ChatGPT's multiple-method metadata. Continue rejecting unsupported methods and mismatched client identities.
- Add regression coverage for both Node lookup modes and CIMD method negotiation. Exact redirects, PKCE, public-address validation and dynamic-registration restrictions remain enforced.

## 0.1.3 — 2026-10-09

- Use `https://gateway.edworking.com/` as the default and production Edworking API endpoint.
- Revalidate local stdio token access before every tool call, including cached writes and connection metadata.
- Expand regression coverage to all 15 tools, scope denial, input validation, write deduplication, bounded search and transport request protections.
- Live public-endpoint checks passed; authenticated workspace testing and directory submissions remain pending.

## 0.1.2 — 2026-10-09

- Match Edworking’s website branding and add setup guidance for eleven client options.
- Support native OAuth clients using ephemeral IP loopback callback ports, while retaining exact paths, queries and token-exchange redirect binding.
- Publish a competitor capability review and prioritized delivery roadmap.
- The custom domain is active; the new Charmeleon integration guide is available in six languages.

## 0.1.1 — 2026-10-09

- Public branding, landing page, repository and plugin identity changed to Edworking MCP. Railway retains the Bellsprout infrastructure name.
- Prepared canonical domain `mcp.edworking.com`; activation requires DNS/TLS verification and a matching OAuth issuer configuration. Existing grants require reconnection after origin migration.
- Consent CSP permits redirects only to the registered client origin.
- Same-origin referrer policy preserves the Origin header on consent form submissions without sending referrers to other origins.
- Refresh checks now verify current token identity, user, workspace and scopes.
- Native handoff routes are disabled until the native connection page is configured.
- SQLite permissions are set before WAL creation.


## 0.1.0 — 2026-10-09

- Initial Bellsprout server with 15 scoped Edworking tools.
- Streamable HTTP, OAuth authorization codes, PKCE S256, resource binding, dynamic registration and HTTPS client metadata.
- Encrypted upstream credentials, refresh rotation, consent protection and revocation checks.
- Pagination, source links, bounded title search and persistent write deduplication.
- Local stdio, Docker/Railway deployment and portable plugin/community metadata.

Initial onboarding uses a dedicated scoped token in browser consent. Native connection UI and directory approval are separate milestones.
