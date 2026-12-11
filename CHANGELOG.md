# Changelog

All notable changes to Marreira Router are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project follows
[Semantic Versioning](https://semver.org/). Português: [CHANGELOG.pt-BR.md](CHANGELOG.pt-BR.md).

Add a line under **Unreleased** in the same commit as the change, in both languages (see
[CONTRIBUTING.md](CONTRIBUTING.md#before-opening-a-pull-request)). Refactors, tests and fixes that change nothing a user
or operator can see do not need a line.

## [Unreleased]

### Added
- **`MR_REDE_EDGE`**: the name of the Traefik Docker network used by `docker-compose.edge.yml` (it was fixed as `edge`), so a server
  whose Traefik network is called `proxy`, for example, gets the zero-downtime deploy too. Empty keeps `edge`.
- **The installer passes the server extras along**: `scripts/instalar.sh` now writes `MR_COMPOSE_EXTRA`, `MR_REDE_EDGE` and
  `MR_SUBREDE` into the `.env.prod` it creates (rejecting values with anything but file, network and subnet characters), so a
  server with Traefik or without a free Docker address block installs with one command.
- **Search, Image and Video tabs in the Simulator**: send a query, an image prompt or a video prompt through the real router, with
  the key you pick, and see the sources, the picture or the video (it follows the job by itself and plays the file when it is
  done), plus the account that served and the time. They spend from the key's budget and show up in Requests.
- **Video generation** (OpenRouter: Veo, Sora, Seedance): `POST /v1/videos/generations` creates the job, `GET /v1/videos/{id}`
  follows it and `GET /v1/videos/{id}/content` downloads the file. The id and addresses are the router's, only the key that
  created the video can see it, and the account key is never sent to the client. Videos are kept for 30 days. New table
  `VideoJob` (additive migration).
- **Web search**: `POST /v1/search` (body with `query`), through the provider that searches: Z.ai GLM (its own search API), Gemini,
  Antigravity, Perplexity and xAI (a chat with search built in). It goes through the same key scope, rotation, failover and
  request log as everything else; `glm/search` or `@account` pick the provider, and a key with a model list can still search.
- **Usage over time on each key's page**: the same readings (requests, success, p95, tokens, cost), a chart of each, and
  tables by model and by route, for the period you pick.
- **Traffic by route** on the Endpoint screen: requests, success rate, failures, tokens, cost and p95 latency of each API
  route (`/v1/chat/completions`, `/v1/messages`, `/v1/audio/speech`…), with the same period buttons.
- **Statistics card on each provider page** (for example `/provedores/gcli`): requests, failure rate (failed attempts ÷
  attempts, counted on the account that failed, not only on the one that ended up serving), tokens, variable cost and p95
  latency, with a chart of each over time and the change against the previous period, plus tables by account and by
  model. It has the same period buttons as the Overview, so it shows what the provider processed in the last hour up to
  its whole history.
- Overview periods of **30 days**, **90 days** and **All**, next to 1 h, 24 h and 7 days. They read a new daily summary
  (success, failures, tokens, cost and latency per day, key, account, model and route) that the request-log retention
  never deletes, so "All" really is all. Over long periods p95 is approximate (latency is grouped into bands) and the
  first-token figure is an average; days whose detailed log was already deleted only have requests, tokens and cost, and
  the screen says from which day success and latency are measured.
- Per-account cap on concurrent requests (**Edit account → Concurrent requests**, `0` = no limit). An account at its cap
  leaves the route and the request goes to another account; with none left the client gets `429 conta_ocupada` with
  `Retry-After`. The slot is held until the response ends, streams included. Useful on subscription accounts, where a
  low cap avoids the pattern of continuous parallel use that providers restrict.

### Changed
- The risk notice on subscription providers now points to the cap and to API keys as the lower-risk option.

### Fixed
- Connecting an account with an API key (OpenRouter, Z.AI GLM, Qwen, DeepSeek…) failed with "concurrent requests: required":
  the connect dialog did not send the concurrent-requests cap that became mandatory with the per-account cap. It now starts
  at `0` (no limit), and a test checks the dialog's payload against the server's schema.
- **Test account** on a provider with no model turned on (OpenRouter starts that way) no longer stops at "No model to test":
  it picks one from the account's live model list, a free (`:free`) one first, and if the key is refused it says so.

## [0.1.0] - 2026-12-01

First version: the router, its panel and the production setup.

### Added

**Routing**
- Route planner with selectors, scope, rules and strategies, and a trace that says why each account was chosen or skipped.
- Combos (stages with a model and its accounts), pools of accounts and virtual models.
- Session affinity: a conversation stays on the same account; the `X-MR-Session` header sets the session.
- `X-MR-Schema` reports whether a JSON schema output was guaranteed; an account that cannot guarantee it is left out of
  the route.
- Per-model cooldown: a quota or `403` on one model parks that model only, the account keeps serving the others.
- Health: background token renewal, active probing of long `429` waits and open circuits, quota reading, and **Test
  account** in the account menu.
- An account with no balance at the provider (Anthropic `400`, `402` from others) leaves the route for 5 minutes with the
  reason shown, and the client gets `402 upstream_quota` when no other account can answer.
- An attachment the chosen account cannot take (PDF, image) takes the account out of the route instead of vanishing from
  the request; `/v1/models` lists which attachments each model accepts, and the panel shows it per provider.

**API** (`/v1`)
- OpenAI-, Anthropic- and Gemini-compatible chat, plus embeddings, images and audio.
- ElevenLabs native passthrough at `/v1/elevenlabs`, with speech and transcription through the router.
- Request body size cap and per-key limits (requests per minute, tokens, concurrency, daily and monthly caps).

**Providers**
- The [9router](https://github.com/decolua/9router) engine, copied verbatim into `vendor/9router/` with our fixes as
  numbered patches, and a typed facade in `src/upstream/`.
- Subscription login (OAuth) from the panel, API-key accounts, and import of an existing 9router from the panel or the
  command line.
- Model search and tester per provider, a trash with undo for served models, provider logos.
- ElevenLabs by API key: credits and plan, voices (view, listen, delete, clone from a file, design from a description).
- Codex limit reset with confirmation, and the Claude reset shown on the account.

**Token savings**
- Compressor with an inherited policy and three profiles, command-output filters from RTK, concise answers by policy,
  and the savings measured per request, per key, per combo, per provider and on the overview.
- Cache-write tokens counted in the log and in the cost.

**Panel**
- Overview with the traffic map, requests with filters, trace and CSV, account health over the last 24 hours, route
  simulator (a real chat through the router), integrations with an isolated profile per tool (including Gemini CLI),
  keys, providers, combos, pools, models, rules editor, settings, audit log and team invites by single-use link.
- Portuguese (Brazil) and English, decided on the server; refusals, errors and the trace come out in the reader's language.
- Instant navigation with skeletons on every screen, and an error in one screen does not take the panel down.

**Login and security**
- First access by a token (with a ready-made link), lockout after wrong passwords, two-factor authentication, passkeys
  and roles.
- Credentials encrypted at rest (AES-256-GCM, bound to the account), API keys stored as hashes, secrets masked in logs.
- Security headers on every response; access by IP list per key, with the reason when an IP is refused.

**Production**
- Docker image, production compose, first install in one command, zero-downtime deploy behind a reverse proxy,
  validated backups with restore, graceful shutdown, and password reset through Docker.
- CI runs the typecheck, lint, tests and build on every push and pull request.
- A public page that teaches AI agents how to use the router.

### Changed
- A `403` from the provider puts the account in cooldown instead of disabling it.
- Provider retries stay on the same account.
- Gemini requests go in the Antigravity envelope; without streaming the client receives the real usage and the reasoning.
- Seven engine security options that did nothing were removed from the schema.

### Fixed
- Anthropic API keys with credit were answered with "credit balance is too low": the engine presented them as Claude
  Code, and Anthropic refuses that for an API key. They are sent as plain API calls now.
- PDFs no longer disappear or turn into text when the request changes format; Codex receives them as `input_file`.
- Hardening found by a security pass: a provider address can no longer point inside the server, a malformed IP range no
  longer allows every address, the wrong-password counter is atomic, the invite token travels in the URL fragment, the
  simulator's copyable `curl` no longer runs what the URL carries, and logs mask cookies and `x-api-key`.
- Many panel faults: a stuck "Saving" button, a combo screen that broke when the strategy changed, a pool left empty
  after removing its only account, and `500` answers for odd query strings or `Origin` headers.

[Unreleased]: https://github.com/marreiradigital/marreira-router/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/marreiradigital/marreira-router/releases/tag/v0.1.0
