# Code map

Where things are in this repository, so you can find the file to open without searching.
The README says what the product does and how to run it; this file says where the code is.

Keep it current: when a folder is added, split or removed, change its line here in the same
pull request. It names folders and files, not line counts, so it only goes stale when
something moves.

## The parts

| Part | Folder | Language | What it is |
|---|---|---|---|
| Server and command-line programs | `src/` | Rust | The mail engine: one library and five programs built from it |
| Tests of the Rust code | `tests/` | Rust | Unit and integration tests |
| Dashboard | `frontend/rustymail-app-main/` | TypeScript, React | The web page the server serves |
| Mac app | `macos/` | Swift | The Mac app: a window around the server and dashboard |
| Database schema | `migrations/` | SQL | Numbered files, applied in order at startup |
| Example settings | `.env.example`, `config/` | | Every setting with an explanation; example account and triage files |

## The five programs

All are built by `cargo build`. Each is a thin entry point; the work is in the library
(`src/lib.rs` and the folders under `src/`).

| Program | Entry point | What it does |
|---|---|---|
| `rustymail-server` | `src/main.rs` | Serves the dashboard, the dashboard API (`/api/dashboard`) and MCP (`/mcp`); starts the background workers |
| `rustymail-sync` | `src/bin/sync/` | Copies mail from the mail servers into the local cache, then exits. The server starts it on a timer |
| `rustymail-triage` | `src/bin/triage.rs` | Proposes a folder for each INBOX message, reports, and applies. The logic is in `src/triage/` |
| `rustymail-mcp-stdio` | `src/bin/mcp_stdio.rs` | Passes MCP requests from a client's stdin to the running server (low-level tools) |
| `rustymail-mcp-stdio-high-level` | `src/bin/mcp_stdio_high_level.rs` | The same, for the high-level tools |

## I want to change… → open this

| To change | Open |
|---|---|
| A **low-level MCP tool** | Its description: `src/dashboard/api/handlers/tool_schemas/<area>.rs`. Its code: `src/dashboard/api/handlers/tools/<area>.rs`. The name-to-function table: `execute_mcp_tool_inner` in `handlers/tools/mod.rs` |
| A **high-level MCP tool** (agent, drafting, model settings, jobs) | `src/dashboard/api/high_level_tools/`: `mod.rs` has the list and the dispatcher, `descriptions_*.rs` the descriptions |
| Whether RustyMail's own AI **may run a tool unasked** | `src/dashboard/services/ai/tool_policy.rs`. A new tool must be classified here; a test fails until it is |
| Which dispatcher runs a tool | `src/dashboard/api/tool_dispatch.rs` |
| The **MCP protocol over HTTP** (`/mcp`: sessions, JSON-RPC, the event stream) | `src/api/mcp_http/` |
| A **dashboard API route** | The route table: `src/dashboard/api/routes.rs`. The handler: `src/dashboard/api/handlers/<area>.rs`, or `accounts/`, `attachments.rs`, `oauth.rs`, `config.rs`, `session.rs` beside it |
| **Signing in**: the API key and browser sessions | The key check: `src/api/api_key.rs`. Where the key comes from (environment or Keychain): `src/api/api_key_source.rs`. The guard on every dashboard route: `src/dashboard/api/auth_middleware.rs`. Sessions: `src/dashboard/api/session.rs`, `src/dashboard/services/dashboard_sessions.rs` |
| Rate limits, CORS, startup order | `src/api/rate_limit.rs`; CORS and the order things start in are in `src/main.rs` |
| A **setting** (environment variable) | `src/config.rs` for the server's own; triage settings in `src/triage/config.rs`; document it in `.env.example`. The Mac app sets the server's variables in `macos/Sources/RustyMailShell/ServerEnvironment.swift` |
| The **database schema** | Add the next numbered file in `migrations/`. They run at startup from `src/dashboard/services/cache/mod.rs` (and from `src/bin/triage.rs`) |
| How mail is **read from the cache** (lists, search, threads) | `src/dashboard/services/cache/` |
| How mail is **synced** | The separate program: `src/bin/sync/`. A sync started from the dashboard or a tool: `src/dashboard/services/sync/`. Starting the program on a timer: `start_sync_process_spawner` in `src/main.rs`, and `src/dashboard/services/sync_binary.rs` finds it |
| **Talking to a mail server** (IMAP) | `src/imap/`. Connecting and logging in: `session/connect.rs`. The commands: `session/ops.rs`. Verified moves and targeted deletes: `verified_move.rs`, `targeted_expunge.rs` |
| **Sending mail** | `src/dashboard/services/smtp/` sends; `outbox_queue.rs` and `outbox_worker/` beside it queue and retry |
| **Mail accounts** | The file `config/accounts.json`: `src/dashboard/services/account_store/`. The service and its database copy: `src/dashboard/services/account/`. Finding a provider's settings: `src/dashboard/services/autodiscovery/` |
| **Microsoft sign-in** (OAuth) | The routes: `src/dashboard/api/oauth.rs`. The flow: `src/dashboard/services/oauth_service/`, `oauth_config.rs`, `token_refresh_worker.rs`. Using the token: `src/imap/oauth2.rs`, `src/imap/xoauth2.rs`, `src/dashboard/services/smtp_auth.rs`. The Mac app's side: `macos/Sources/RustyMailShell/MicrosoftSignIn.swift` |
| Stored passwords (encryption at rest) | `src/dashboard/services/encryption.rs` |
| **Attachments** | Saving and reading files: `src/dashboard/services/attachment_storage/`. Download routes: `src/dashboard/api/attachments.rs` |
| An **AI provider** | One file or folder each in `src/dashboard/services/ai/provider/`. Read from the environment by the list in `provider_manager/env_providers.rs` |
| The rule that **mail only goes to local models** | `src/dashboard/services/ai/local_only.rs`, and `src/triage/model.rs` for triage |
| The **dashboard assistant** (chat) | `src/dashboard/services/ai/`: `query.rs` answers, `chat_tool_gate.rs` decides what happens to a tool call, `untrusted.rs` fences tool results as data |
| The **agent** (`process_email_instructions`) | `src/dashboard/services/ai/agent_executor/`, started from `src/dashboard/api/high_level_tools/agent.rs` |
| **Drafting** replies and new mail | `src/dashboard/services/ai/email_drafter/`, `src/dashboard/api/high_level_tools/drafting.rs`, and `src/dashboard/services/smtp/drafts.rs` saves the draft |
| **Background jobs** | `src/dashboard/services/jobs/`; routes in `src/dashboard/api/handlers/jobs.rs` |
| **Live updates** to the dashboard | The event bus: `src/dashboard/services/events.rs`, `event_integration.rs`. Sending them to browsers: `src/dashboard/api/sse/` |
| **Triage** rules and behaviour | `src/triage/` (see below) |
| A **dashboard screen** | `frontend/rustymail-app-main/src/dashboard/components/` (see below) |
| How the dashboard **calls the server** | `frontend/rustymail-app-main/src/dashboard/api/` |
| The **Mac app** | `macos/Sources/` (see below) |
| Building, signing, releasing the Mac app | `macos/scripts/` |

## `src/`: the Rust library

```
src/
  main.rs            the server's entry point: loads settings, builds the services, starts workers, serves HTTP
  lib.rs             the library's module list
  config.rs          the server's settings, read from the environment
  bin/               the other four programs (see "The five programs")
  api/               what is shared by every HTTP entry: API key, rate limits, errors, MCP over HTTP
  dashboard/         the dashboard API and every service behind it (most of the code)
  imap/              talking to mail servers
  triage/            inbox sorting
  metadata_export/   export a folder's metadata to a file
  utils/             decoding MIME-encoded headers
```

Single files at the top of `src/` that are one feature each: `batch_synopsis.rs`,
`filter_emails.rs`, `evidence_export.rs`, `forensic.rs` (archive before deleting),
`cache_flags.rs`, `backoff.rs`, `sqlite_pool.rs` (opening the shared database),
`transport.rs`.

### `src/dashboard/api/`: routes and tools

| Folder or file | Holds |
|---|---|
| `routes.rs` | Every `/api/dashboard/...` route and the handler it calls |
| `handlers/` | The route handlers, one file per area: `emails.rs`, `folders.rs`, `sync.rs`, `jobs.rs`, `ai_models.rs`, `sampler.rs`, `subscriptions.rs`, `chat_stream.rs`, `mail_storage.rs` |
| `handlers/tools/` | The low-level MCP tools, one function per tool, grouped by area |
| `handlers/tool_schemas/` | The descriptions and parameters of those tools, in the same areas |
| `high_level_tools/` | The high-level MCP tools and their descriptions |
| `tool_dispatch.rs` | Runs a tool by name through whichever set has it |
| `accounts/` | Account routes: `reading.rs`, `changes.rs` |
| `attachments.rs`, `oauth.rs`, `config.rs`, `health.rs` | Their routes |
| `session.rs`, `auth_middleware.rs` | Sign-in and the guard on every route |
| `sse/` | The live event stream to dashboard clients |
| `models.rs`, `errors.rs`, `middleware.rs` | Shared request and reply types, API errors, request metrics |

### `src/dashboard/services/`: what the routes and tools call

`mod.rs` defines `DashboardState`, the one struct that holds every service, and `init`,
which builds them at startup. Handlers and tools reach services through it.

| Folder or file | Holds |
|---|---|
| `cache/` | The SQLite mail cache: reading, writing, search, folders, sync progress |
| `email/` | `EmailService`: fetching, flags, moves, folders. Uses the cache and `src/imap/` |
| `sync/` | `SyncService`: syncing a folder from inside the server |
| `smtp/`, `outbox_queue.rs`, `outbox_worker/`, `smtp_auth.rs`, `message_id.rs` | Sending mail |
| `account/`, `account_store/`, `autodiscovery/`, `mail_provider.rs` | Mail accounts |
| `connection_status.rs`, `connection_status_store.rs` | Whether each account connects, and remembering it |
| `oauth_service/`, `oauth_config.rs`, `token_refresh_worker.rs` | Microsoft sign-in |
| `encryption.rs` | Encrypting stored passwords and tokens |
| `attachment_storage/`, `attachment_presence.rs`, `mail_store_usage.rs` | Attachment files and disk use |
| `ai/` | Everything AI (next table) |
| `jobs/` | Background jobs and their storage |
| `events.rs`, `event_integration.rs` | The event bus |
| `health/`, `metrics.rs`, `clients.rs` | Health checks, request metrics, connected clients |
| `dashboard_sessions.rs` | Browser sessions |
| `sync_binary.rs`, `sync_backoff.rs`, `child_reaper.rs`, `cache_prune.rs` | Running the sync program and cleaning up after it |
| `config.rs` | The settings the dashboard can show and change |

### `src/dashboard/services/ai/`

| Folder or file | Holds |
|---|---|
| `provider/` | One file or folder per model server or company (Ollama, LM Studio, llama.cpp, model_serve, and the cloud ones the local-only rule refuses for mail) |
| `provider_manager/` | Which providers exist, which is current, and generating a reply. `env_providers.rs` is the list read at startup; `registration.rs` adds a provider, `config_update.rs` changes one |
| `local_only.rs` | The local-models-only rule |
| `tool_policy.rs`, `chat_tool_gate.rs`, `untrusted.rs` | What a model may do on its own, and fencing mail content as data |
| `query.rs`, `email_context.rs`, `email_context_data.rs`, `mcp_tools.rs`, `tool_prompt.rs`, `chat_closing.rs` | The dashboard assistant |
| `agent_executor/` | The agent's tool-calling loop |
| `email_drafter/` | Drafting |
| `nlp_processor/` | Reading intent out of a plain-language request |
| `sampler_config/`, `model_config.rs` | Per-model sampling settings and which model does which job |
| `mock_replies.rs` | Canned replies when no model is set up, and in tests |

The parent file `services/ai.rs` holds `AiService`, which ties these together.

### `src/imap/`

| Folder or file | Holds |
|---|---|
| `session/` | `connect.rs` opens a session (TLS, STARTTLS, password or XOAUTH2); `ops.rs` is every IMAP command; `mod.rs` is the trait they implement |
| `client.rs` | `ImapClient`, the higher-level wrapper |
| `types/` | `Email`, `Folder`, MIME parts, search criteria |
| `account_connect.rs` | Load the active accounts and open sessions for them (used by the sync program) |
| `verified_move.rs`, `targeted_expunge.rs`, `atomic.rs` | Moves that are checked, deletes that touch only the named messages |
| `flag_changes.rs`, `special_folders.rs`, `folder_paths.rs`, `message_id_lookup.rs` | Flags, the server's Sent/Drafts/Trash/Junk, folder paths, finding by Message-ID |
| `oauth2.rs`, `xoauth2.rs` | Microsoft tokens for IMAP |
| `error.rs` | `ImapError` |

### `src/triage/`

A run goes: `scan.rs` (which messages) → `rules.rs`, `lists.rs`, `codes.rs` (decide from
headers) → `classifier.rs` with `decision.rs` or `model.rs` (ask a local model) →
`second_pass.rs` (a larger model when unsure) → `guards.rs` (overrule the model where
facts say otherwise) → `store.rs` (record the proposal). `runner/` drives that:
`mod.rs` runs an account and a folder pass, `batch.rs` classifies one batch and records
the proposals.
`apply.rs` then moves what was approved, using `destinations.rs` and `folders.rs`, and
`report.rs` prints the review.

The other files are the facts the guards use: `people.rs` (who the owner writes to),
`answered.rs`, `counterparty.rs`, `pinned.rs`, `injection.rs` (mail that addresses the
sorter), `spam_tag.rs` and `untag_move.rs` (rescuing mail a spam filter tagged).
`config.rs` reads the `TRIAGE_*` settings; `message.rs` parses a message.

## `tests/`

| Path | Holds |
|---|---|
| `tests/unit/` | Tests of one piece at a time. `mod.rs` lists them; a file is named after what it tests |
| `tests/integration/` | Tests that start the server or a fake mail server. `fake_imap_server.rs` and `fake_smtp_server.rs` are the fakes; `mcp_http/` and `security_tests/` are groups |
| `tests/ai_provider_init_env/` | Pins what the server reads from the environment for each AI provider |
| `tests/utils/` | The mock IMAP session shared by tests |
| `tests/unit/no_hollow_tests.rs`, `tests/hollow_test_allowlist.txt` | Fails on any test that cannot fail |
| `tests/unit/hardcoded_detection.rs` | Fails on a hardcoded account ID |
| `*.rs.disabled` | Old tests that are not compiled |

Many source folders also have a `tests.rs` beside the code they test.

Run everything with `IMAP_ADAPTER=mock cargo test --all-targets`. Tests marked
`#[ignore]` need a live server or real mail. `tests/README.md` describes an older layout.

## `frontend/rustymail-app-main/`: the dashboard

One page (`src/App.tsx` → `src/dashboard/components/Dashboard.tsx`). It reads the
project root's `.env`; `npm run build` writes `dist/`, which the server serves.

| Path under `src/` | Holds |
|---|---|
| `dashboard/components/` | One file per panel or dialog: `TopBar`, `EmailList`, `EmailBody`, `SendMailDialog`, `AccountListPanel`, `AccountFormDialog`, `ChatbotPanel`, `JobsPanel`, `ModelsPanel`, `SamplerConfigPanel`, `McpTools`, `LoginGate` and others |
| `dashboard/components/dashboard/` | The layout: panes, tabs, the column splitter, deep links |
| `dashboard/components/emailList/` | The mail list's rows, search, paging, selection and move popup |
| `dashboard/components/chatbot/`, `accountForm/`, `samplerConfig/`, `syncMenu/` | The parts of those panels |
| `dashboard/api/` | Calls to the server: `client.ts` and `clientParts/` (one file per area), `hooks.ts` (React Query hooks), `eventStream.ts` (live events), `session.ts`, `authFetch.ts` |
| `dashboard/hooks/`, `dashboard/utils/` | Shared hooks; `sanitizeEmailHtml.ts` cleans mail before it is shown |
| `components/ui/` | Generic buttons, dialogs and inputs (shadcn/ui) |
| `contexts/` | The selected account and the light or dark theme |
| `types/`, `config/` | Shared types; the API's address |

Tests sit beside the code (`*.test.ts`, `__tests__/`). `npm run test:unit` runs the
plain TypeScript ones.

## `macos/`: the Mac app

`macos/README.md` is the guide. In short:

| Path | Holds |
|---|---|
| `Sources/RustyMailShell/` | Everything that works without a window: `ServerProcess` (start and stop the server), `ServerEnvironment` (its settings), `AppPaths`, `SecretStore` (Keychain), `ShellSettings`, `ServerClient`, `ClaudeSetup`, `MicrosoftSignIn`, `Triage`, `ProgramRunner`, `ModelServerProbe` |
| `Sources/RustyMail/` | The SwiftUI app: `RustyMailApp`, `AppModel` (shared state), `MainView`, `DashboardWebView`, `SettingsView`, `MicrosoftSettingsView`, `TriageView` |
| `Tests/RustyMailShellTests/` | `swift test` |
| `scripts/` | `build-app.sh`, `install-app.sh`, `release.sh`, `make-icon.swift` |
| `microsoft-client-id` | Not in the repository: an optional local file holding the client ID of a Microsoft app registration, which `build-app.sh` puts into the app unless `MICROSOFT_CLIENT_ID` is set |

## Other documents

| Document | Use it for |
|---|---|
| `README.md` | What the product does, installing, running, the tool list |
| `macos/README.md` | Using and building the Mac app, Microsoft accounts |
| `docs/LOCAL_MODELS.md` | Which model does what |
| `docs/PROFILING.md`, `docs/MEMORY_LEAK_ANALYSIS.md` | Measuring memory, and the leak fixed in October 2026 |
| `docs/dependency-pins.md` | Why certain dependencies are held at a version |
| `docs/deployment/` | Running the server on its own, in Docker or Kubernetes (upstream's) |
| `.repowise/decisions.yaml` | Accepted design decisions, each with the files it covers |
| `CLAUDE.md` | Working rules, including the file-length limits |

Older status notes in `docs/` (`plan.md`, `system_info.md`, the `ACCOUNT_INTEGRATION_*`
and `OAUTH2_IMPLEMENTATION_STATUS` files) describe past work and may not match the code.

## Folders you can usually ignore

| Path | What it is |
|---|---|
| `archive/` | Old planning notes |
| `backup/` | One old copy of a test file |
| `.taskmaster/` | Upstream's task list and product documents |
| `.cursor/`, `.giga/`, `pinokio/`, `mcp_servers/` | Settings for other tools |
| `dashboard-static/` | An older built copy of the dashboard, written by `scripts/build-dashboard.sh`. The server serves `frontend/rustymail-app-main/dist` |
| `test_data/` | Files that test runs write |
| `scripts/` | Mostly upstream's test and deployment scripts. Still in use: `copy-api-key.sh`, `triage-daily.sh`, `install-triage-schedule.sh`, the profiling scripts |
| `.sqlx/` | Saved query checks, so the code builds without a database. Regenerate when a checked SQL query changes |
