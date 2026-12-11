# Marreira Router

**English** · [Português (Brasil)](README.pt-BR.md)

A self-hosted AI router: **one endpoint, compatible with OpenAI, Anthropic and Gemini**, that spreads requests across
many accounts of many providers (OAuth subscriptions, API keys, local models). It comes with account pools, staged
combos, keys scoped per account and the trace of every decision.

![Overview: what needs attention, traffic map, quotas and savings](docs/img/en/overview.png)

## What it does

| | |
|---|---|
| **One address for every tool** | Claude Code, Codex, OpenCode, Cursor, Cline, Gemini CLI and any SDK. The request comes in one format and goes out in the provider's, streaming included |
| **Many accounts per provider** | Pools, tags, priority, weight, session affinity and eight selection strategies (quota-aware, priority, round-robin, weighted, least used, lowest latency, lowest cost, random) |
| **Combos** | A name the client calls as a model, with a line of stages behind it: each gate says why the request moves to the next one (quota, 5xx, timeout, context…) |
| **Choosing accounts in the request** | `cc/claude-opus-5-5@main`, `gpt-5.5@tag:team`, `dev-heavy@!personal`, if the key allows it |
| **Scoped keys** | Which accounts, models and combos, requests per minute, tokens per minute, concurrency, daily and monthly budget, allowed IPs, expiration, rotation with a grace period |
| **Trace of every decision** | Who asked, which route it took, why each account stayed out, what failed and what it cost. Conversation content is never stored |
| **Numbers by period** | Overview, each provider, each API route and each key show requests, success, failures, tokens, cost and p95 for 1 h, 24 h, 7 days, 30 days, 90 days or all time. The last three read a daily summary that the log retention never deletes (p95 is approximate there; days whose detailed log was already deleted only have requests, tokens and cost) |
| **Token savings** | A compressor for tool outputs that respects the provider's prompt cache and measures what it saved. See [Token savings](#token-savings) |
| **Health** | Circuit breaker, per-model cooldowns, an account out of credit at the provider (Anthropic reports it as a 400) leaves the route until the credit is back, a per-account cap on concurrent requests (the overflow goes to another account), quota reading, proactive token refresh, probing of accounts that failed |
| **Limit resets** | For Codex and Claude accounts, the panel shows how many limit resets there are and when they expire. On Codex, a button with confirmation uses one (never by itself), takes the account out of cooldown and reads the quota again; for Claude, a link opens the website where the reset is used |
| **Rules** | Reroute by client, model, size, time, image or budget, without touching the client |
| **Secure panel** | Two-factor, passkeys, roles, audit log, credentials encrypted at rest |
| **Two languages** | Panel, API errors and the agent skill in English and Brazilian Portuguese |

<table>
<tr>
<td><img src="docs/img/en/combo.png" alt="Combo builder: stages and gates"></td>
<td><img src="docs/img/en/request.png" alt="A request: route, attempts, trace and compression"></td>
</tr>
<tr>
<td><img src="docs/img/en/key.png" alt="Key: scope, limits and security"></td>
<td><img src="docs/img/en/providers.png" alt="Providers and accounts"></td>
</tr>
</table>

## Install (Docker)

You need Docker with Compose v2. On a server or on your own machine (on Windows, use Git Bash or WSL):

```bash
git clone https://github.com/marreiradigital/marreira-router.git
cd marreira-router
bash scripts/instalar.sh
```

The script asks for the public address (use `http://localhost:20140` to try it locally), generates the database password
and the vault master key in `.env.prod`, builds the images, applies the migrations, starts the app and prints the
**first access** link. Without a terminal: `MR_URL_PUBLICA=https://router.example.com bash scripts/instalar.sh`. On a server with
Traefik (see [Production](#production)), the same variables of the `.env.prod` can come along: `MR_COMPOSE_EXTRA`, `MR_REDE_EDGE`
and `MR_SUBREDE`.

There is no default password. The first access link carries a single-use token; that is where the owner account is
created, along with the recovery codes and the authenticator app.

> Keep a copy of `MR_MASTER_KEY` **off the server**. Without it, not even a backup opens the accounts' credentials.

Next steps in the panel: **Providers & accounts** (connect an account, or import from a 9router in Settings → Import),
**API keys** (create a key) and **Integrations** (the ready-to-paste profile for your tool).

## Connect your tools

The **Integrations** screen generates an isolated profile for each tool (its own folder in `~/.marreira/<tool>`): your
global configuration is never touched. By hand, it comes down to:

| Tool | Address | Key |
|---|---|---|
| Claude Code | `ANTHROPIC_BASE_URL=https://router.example.com` | `ANTHROPIC_AUTH_TOKEN=mr_live_…` |
| Codex CLI | a `model_provider` with `base_url = "https://router.example.com/v1"` and `wire_api = "responses"` | the variable in `env_key` |
| Cursor, Cline, Roo, Continue, Kilo, OpenAI SDKs | `https://router.example.com/v1` | `mr_live_…` |
| Gemini CLI | `GOOGLE_GEMINI_BASE_URL=https://router.example.com`, with `security.auth.selectedType` = `gemini-api-key` in its `settings.json` (without it `gemini -p` refuses) | `GEMINI_API_KEY=mr_live_…` |
| Google SDK | `https://router.example.com` (no `/v1`) | `x-goog-api-key: mr_live_…` |
| ElevenLabs SDK | `https://router.example.com/v1/elevenlabs` | `xi-api-key: mr_live_…` |

```bash
curl https://router.example.com/v1/chat/completions \
  -H "Authorization: Bearer $MR_KEY" -H "content-type: application/json" \
  -d '{"model": "dev-heavy", "messages": [{"role": "user", "content": "Hello"}]}'
```

An AI agent can learn to use the router by itself: `GET /skill.md` is a public skill, in the SKILL.md format.

## Endpoints

| Route | What it is |
|---|---|
| `POST /v1/chat/completions` | OpenAI format (Cursor, Cline, OpenAI SDKs) |
| `POST /v1/messages` | Anthropic format (Claude Code) |
| `POST /v1/messages/count_tokens` | local token estimate |
| `POST /v1/responses`, `/v1/responses/compact` | Responses API (Codex) |
| `GET /v1/models` | only what the key may call and has an account serving it now; Anthropic format with `anthropic-version`. Each item has `attachments`: for `image`, `pdf` and `audio`, the API formats it arrives through (`chat_completions`, `responses`, `messages`, `gemini`; empty = it does not) |
| `POST /v1/embeddings`, `/v1/images/generations` | vectors and images, through the provider that does it (prefixed model: `openai/text-embedding-3-small`) |
| `POST /v1/audio/speech`, `/v1/audio/transcriptions` | speech (TTS) and transcription (STT, `multipart/form-data`). ElevenLabs: `el/eleven_v4` with the voice id in `voice`, `el/scribe_v1` |
| `POST /v1/search` | web search: body with `query` (and `max_results`, `search_type`, `country`, `language`, `time_range`). Without `model`, the first account on the route that searches serves; `glm/search`, `pplx/search` pick the provider. Z.ai GLM, Gemini, Antigravity, Perplexity and xAI |
| `POST /v1/videos/generations`, `GET /v1/videos/{id}`, `GET /v1/videos/{id}/content` | video, an async job: create with `prompt` and a provider-prefixed `model` (`openrouter/google/veo-3.1`), poll until `completed`, then download. The `id` and the addresses are the router's (never the provider's), only the key that created it can see it, and the account key never leaves the router. OpenRouter |
| Any method on `/v1/elevenlabs/{api path}` | the native ElevenLabs API, as is. The key needs the "Generate only" or "Everything" level. No WebSocket |
| `POST /v1beta/models/{model}:generateContent` | Gemini format; also `:streamGenerateContent` and `:countTokens` |
| `GET /api/health` | public, no cache: `{"status":"ok","db":"up","uptime":…,"timestamp":…}`, 200 or 503 |
| `GET /skill`, `GET /skill.md` | public: the skill for agents. Language: `?lang=en` or `?lang=pt-BR`, else `Accept-Language`, else the instance's |

Every `/v1/*` and `/v1beta/*` route needs a router key (`Authorization: Bearer mr_live_…`, `x-api-key`, `x-goog-api-key`
or `xi-api-key`). A request without `stream` gets JSON back.

| Header | Direction | What it does |
|---|---|---|
| `X-MR-Accounts` / `X-MR-Exclude` | request | accounts to use / leave out (same as `model@account` and `@!account`; the key must allow it) |
| `X-MR-Strategy` | request | changes the selection strategy (the key must allow it) |
| `X-MR-Session` | request | which conversation this is (`repo-api#feat-42`): keeps it on the same account. Without it, the session the client already sends |
| `X-MR-Compress: off` | request | turns off compression and concise replies for this request (it only turns them off) |
| `X-MR-Dry-Run: 1` | request | returns the plan (stages, candidates, excluded accounts and why) without calling a provider. Needs diagnostics on in the key |
| `X-MR-Explain: 1` | request | returns the decision trace in `X-MR-Trace` and the time of each phase in `Server-Timing`. Needs diagnostics on in the key |
| `X-MR-Request-Id` | response | id of the request record |
| `X-MR-Served` | response | account and model that served it (`cc@main claude-opus-5-5`): a model change is never silent |
| `X-MR-Route` / `X-MR-Attempts` | response | combo and stage (`dev-heavy#2`) / how many attempts |
| `X-MR-Schema` | response | `nativo` on requests with a JSON schema: it went in the provider's structured output field. An account that does not guarantee the schema stays out of the route; if none does, the answer is 400 |

**Attachments.** An image, a PDF/file or audio only goes to an account that actually receives it through the API format
you use: the engine drops what its model table does not declare, and some format conversions lose the file. Such accounts
stay out of the route, with the reason in the trace; if none receives it, the answer is 400 `anexo_sem_suporte`. An
attachment earlier in the conversation counts too. Native pass-through (Claude Code on a Claude account, Codex CLI on a
Codex account) sends the body as it came. There is no upload by `file_id` (`/v1/files`): send the content in the request.

## Token savings

The compressor replaces **tool outputs** (terminal, search, JSON) with a smaller text before sending the request, and
measures how much it saved. It ships off. The same bytes come out on every turn of the conversation, so the provider's
prompt cache keeps working. File reads are never touched: the agent edits from them.

| Choice | Values |
|---|---|
| Compression | `off`, `observe` (computes and records, the request goes out as it came), `apply` |
| Profile | `safe` (no information is lost), `balanced` (+ summary of git diff, git log, grep, find and ls), `aggressive` (+ cuts the middle of outputs with 250 lines or more) |
| Concise reply | `off`, `light`, `medium`, `strong`: one more instruction in the system prompt, shortens the output |

The base lives in **Endpoint → Token savings**; provider, combo and key can have their own, and the most specific one wins
(key > combo > provider > instance). Start with `observe` on one key and check the Overview for how much it would save.
What happened on each request shows in its drawer and in the CSV.

## Languages

The panel speaks **English** and **Portuguese (Brazil)**. What decides, in order:

| Order | Where it comes from | Where to change it |
|---|---|---|
| 1 | the person's choice in this browser (`mr-idioma` cookie) | account menu, palette (Ctrl+K) or the footer of the sign-in screens |
| 2 | the browser language (`Accept-Language`) | browser preferences |
| 3 | the instance language | Settings → General (starts with the language of whoever did the first access) |

What nobody is looking at (decision trace, stored audit and `/v1` error messages) comes in the instance language; `error.code`
is the same in both. Adding a language: see [CONTRIBUTING.md](CONTRIBUTING.md#languages).

## Architecture

```mermaid
flowchart LR
  C[Client<br/>Claude Code, Codex, SDK] -->|OpenAI, Anthropic, Gemini| A[src/app/api/v1]
  A --> X[src/server/proxy<br/>executor]
  X -->|plan| E[src/engine<br/>pure routing engine]
  X -->|credential| V[(vault<br/>Postgres)]
  X -->|translate and call| U[src/upstream<br/>facade] --> N[vendor/9router]
  N --> P[Providers]
  X -->|record, trace, cost| D[(Postgres)]
  PN[src/app panel] --> S[src/server/painel] --> D
```

| Folder | What it is | May import |
|---|---|---|
| `src/engine/` | pure routing engine (decision + trace) | no I/O: no `node:*`, Prisma, Next or `fetch` |
| `vendor/9router/` | **verbatim** copy of the 9router engine (`open-sse` + `src/lib/oauth`) | never edited by hand |
| `src/upstream/` | typed facade and the adapters the copied code imports | `vendor/9router`, `src/server` |
| `src/server/` | database, vault, proxy executor, background tasks, panel operations | everything |
| `src/app/` | panel and API routes (`/v1/*` is rewritten to `src/app/api/v1/`) | `src/server`, `src/engine` |
| `src/i18n/` | texts, one file per area and language | — |

Identifiers and code comments are in Portuguese.

| Layer | Choice |
|---|---|
| App | Next.js 16 (App Router, built with **webpack**), React 19, strict TypeScript |
| Database | Postgres 17 + Prisma 7 (`pg` adapter) |
| Providers and translation | the `open-sse` engine of 9router v0.5.123, copied into [`vendor/9router/`](vendor/9router/NOTICE.md) |
| Tests | Vitest |
| Package manager | pnpm 11 (Node ≥ 24.14) |

### Relation with 9router

Format translation (OpenAI, Anthropic, Responses, Gemini) and the calls to each provider come from
[9router](https://github.com/decolua/9router) (MIT), copied **without edits** into `vendor/9router/`. Routing, keys, panel,
vault and records are ours. Fixes to its code live in [`vendor/patches/`](vendor/patches) and are reapplied by the sync script:

```bash
node scripts/sync-9router.mjs --ref v0.5.124   # brings another version and reapplies the patches
pnpm test && pnpm build                        # the contract suite tells whether the new engine still works
```

| Patch | Fixes |
|---|---|
| 001 | in the OpenAI stream, the real usage (which arrives after `finish_reason`) lost to the +2000 tokens estimate |
| 002 | estimated usage comes marked as an estimate |
| 003 | configurable path of the DeepSeek Web worker (`DEEPSEEK_POW_WORKER_PATH`) |
| 004 | structured output (JSON schema) no longer disappears in translation |
| 005 | the request to the provider is cancelled when the client leaves or the deadline expires |
| 006 | without streaming, the returned usage is the real one (no +2000 margin) and Gemini reasoning counts as output |
| 007 | PDF no longer disappears or turns into text in translation between formats |
| 008 | Codex models that read images receive PDF |
| 009 | on Codex, the quota read and the reset target the same account as the conversation |
| 010 | an Anthropic API key is no longer sent as Claude Code (beta flag and system phrase): Anthropic answered "credit balance is too low" to a funded key |

Coming from 9router? Settings → Import reads its database file (preview, choice of accounts, combos and a new key). No
provider is called, and credentials are stored encrypted.

## Environment variables

| Variable | What for |
|---|---|
| `DATABASE_URL` | Postgres connection |
| `MR_MASTER_KEY` | vault master key (32 bytes, `openssl rand -base64 32`); without it the app does not open the vault |
| `MR_URL_PUBLICA` | public address of the panel and the API (default `http://localhost:20140`); base of links, cookies and passkeys |
| `MR_PROXIES_CONFIAVEIS` | trusted reverse proxies in front of the app (default 0). With 0, the client IP is unknown and a key's IP list refuses everything |
| `MR_DESTINOS_INTERNOS` | internal addresses a provider may use (local server: `ollama:11434,192.168.0.10`). Outside the list, loopback, private network or container name is refused (SSRF) |
| `MR_DATA_DIR` | engine data folder (default `./data`); never the one of an installed 9router |
| `LOG_LEVEL` | log level (`info` by default) |

[`.env.example`](.env.example) (development) and [`.env.prod.example`](.env.prod.example) (server) are the full lists. No
secret is versioned.

## Production

| File | What it is |
|---|---|
| [`Dockerfile`](Dockerfile) | standalone Next.js image on Node 24, non-root user; a `migrador` stage with the Prisma CLI |
| [`docker-compose.prod.yml`](docker-compose.prod.yml) | app (only on `127.0.0.1:MR_PORTA`) + Postgres 17 with volumes |
| [`scripts/instalar.sh`](scripts/instalar.sh) | first install: creates `.env.prod` and calls the deploy |
| [`scripts/deploy.sh`](scripts/deploy.sh) | git → images → validated backup → migrations → new app → health check |
| [`scripts/backup.sh`](scripts/backup.sh) | `pg_dump` validated by restoring it into a throwaway database; rotation by count and by GB |

**Reverse proxy** (TLS and domain): the app listens only on `127.0.0.1`. In Caddy, `reverse_proxy 127.0.0.1:20140` already
forwards streams without buffering; in nginx, `proxy_buffering off` and `proxy_read_timeout 600s` (long reasoning). With one
proxy in front, `MR_PROXIES_CONFIAVEIS=1`.

With **Traefik on an external Docker network called `edge`** (another name goes in `MR_REDE_EDGE`), set
`MR_COMPOSE_EXTRA=docker-compose.edge.yml` in `.env.prod`: the app joins the network as `mrouter-app`, Traefik points to `http://mrouter-app:20140`, and the deploy has no downtime (the
new version comes up first as a bridge with the same name and leaves after the swap). If Docker has no free address block
(`all predefined address pools have been fully subnetted`), add `docker-compose.subrede.yml` and choose the subnet in `MR_SUBREDE`.

**Update** (one command, from your computer):

```bash
ssh -p <port> <user>@<host> "bash /srv/marreira-router/scripts/deploy.sh"
```

It does `git fetch` + `git reset --hard origin/main` (local changes to the code on the server are discarded; `.env.prod`,
backups and volumes stay), and stops before swapping the version if the backup does not validate or a migration fails:
`prisma migrate deploy` only applies pending migrations and never resets the database. The previous version keeps serving
while the new one is built. At the end it prunes dangling images and build cache older than 7 days.

**Migration that failed** (error `P3018`; the next deploys stop with `P3009` until it is solved): fix or remove the migration
in the repository, mark the attempt as rolled back and deploy again. The validated backup of that run is in `backups/`.

```bash
cd /srv/marreira-router
export ENV_FILE=.env.prod; source scripts/compose.sh
dc --profile ferramentas run --rm migrar \
  ./node_modules/.bin/prisma migrate resolve --rolled-back <migration_name>
```

**Backup:** the deploy makes one before migrating. For a daily one, a cron on the server:

```bash
0 7 * * * cd /srv/marreira-router && bash scripts/backup.sh >> backups/backup.log 2>&1
```

Each backup is restored into a throwaway database and checked table by table before it enters `backups/`, with a `.json`
manifest beside it; rotation keeps up to 14 files and 5 GB (`MANTER`, `TETO_GB`). The dump carries the accounts' credentials
encrypted: **without the same `MR_MASTER_KEY` they do not open**. Copying it off the machine is up to you.

**Restore a backup** (replaces the whole database with the one in the file):

```bash
cd /srv/marreira-router
export ENV_FILE=.env.prod; source scripts/compose.sh  # the `dc` of the scripts, with the extras of MR_COMPOSE_EXTRA
bash scripts/backup.sh                       # safety net: the current state, validated
dc stop app
dc exec -T postgres dropdb -U mrouter mrouter
dc exec -T postgres createdb -U mrouter mrouter
dc exec -T postgres pg_restore -U mrouter -d mrouter --no-owner --exit-on-error < backups/mrouter-backup-<date>.dump
dc up -d app
```

**Forgot the password?** There is no mail server: use a passkey, a recovery code or, with access to the server,
`bash scripts/redefinir-senha.sh <email>` (asks for the new password, unlocks the account and ends its sessions).

## Development

```bash
pnpm install
cp .env.example .env  # fill MR_MASTER_KEY: openssl rand -base64 32
pnpm db:up            # Postgres on 127.0.0.1:55440 (docker compose)
pnpm db:migrate       # applies the migrations and generates the client
pnpm dev              # http://localhost:20140
```

| Command | What it does |
|---|---|
| `pnpm verificar` | typecheck + lint + tests (the gate of every commit). [CI](.github/workflows/verificar.yml) runs the same, plus `pnpm build` |
| `pnpm test` | only the tests (`*.server.test.ts` use the `mrouter_teste` database, created on its own: needs `pnpm db:up`) |
| `pnpm demo:semear` | fills the **test** database with a demo (providers, accounts, combos, keys and ~40 requests through the real proxy against a local fake provider) |
| `pnpm carga` | how much the router adds to a request, phase by phase (50 KB, 1 MB and 5 MB bodies, against the fake provider) |
| `SEED_EMAIL=… SEED_NOME=… SEED_PASSWORD=… pnpm db:seed` | development only, local database: creates an owner account without the first access |
| `ARQUIVO_9ROUTER=<data.sqlite> pnpm importar:9router` | preview of importing a 9router into the `.env` database; with `APLICAR=1`, imports it |

See [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. What changed in each version:
[CHANGELOG.md](CHANGELOG.md).

## Security

Credentials are encrypted with per-account data keys wrapped by the master key; API keys are stored only as a hash; panel
accounts have two-factor, passkeys, lockout and roles; every change is audited. To report a vulnerability, see
[SECURITY.md](SECURITY.md).

**Provider terms:** some providers restrict using a subscription outside their own apps. Checking the terms of each account
you connect, and the consequences of using it here, is up to you.

## License

[MIT](LICENSE) © Paulo Marreira. The code in `vendor/9router/` belongs to 9router (© decolua, MIT); see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
