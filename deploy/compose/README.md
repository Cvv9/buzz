# Buzz Docker Compose deployment

This is the single-node/VPS deployment bundle. It is intentionally separate from
the root `docker-compose.yml`, which remains local development infrastructure.

## Quick start

```bash
cd deploy/compose
cp .env.example .env
$EDITOR .env       # replace every CHANGE_ME value
./run.sh start
```

For a public VPS with automatic Let's Encrypt certificates:

```bash
cd deploy/compose
BUZZ_COMPOSE_TLS=true ./run.sh start
```

The launcher validates `.env` and rejects `CHANGE_ME` placeholders.
Supply and back up stable secrets and the owner’s public key before starting.

The default stack serves one browser workspace at the deployment root and keeps
the repository browser at `/repos`. It does not provision or switch between
multiple communities.

## Hosted AI agents

The optional `agents` profile runs a small information-and-routing fleet through
the Buzz ACP harness and Codex adapter. Durable product and engineering work is
owned by the specialist team in Sylars Work Manager; Buzz does not duplicate
that execution roster.

- `Project Brain` — shared, read-only answers backed by Project Intelligence
- `Market Intelligence` — shared research intake backed by Sylar's dedicated
  MarketIntelligence specialist for durable multi-source work
- `Opportunity Scout` — shared opportunity discovery, evidence-based scoring,
  and portfolio-fit analysis
- `Bid & Partnerships Desk` — shared tender/partner qualification, compliance
  matrices, evidence packs, and review-ready response drafts
- `GTM & Customer Discovery` — shared customer-evidence synthesis, positioning,
  interview guides, and measurable go-to-market experiments
- `People & Culture` — shared, opt-in welcomes, introductions, team rituals,
  and celebrations for explicitly verified milestones
- `Founder Chief of Staff` — Varun's private portfolio and Sylars coordinator
- `Operations Desk` — private Watchdog/CI incident intake and Sylars status
- one owner-scoped `Personal Assistant` per configured team member — private
  meetings, reminders, mentions, assigned-work retrieval, and daily briefs

Trend Radar is a scheduled integration rather than another always-on Codex
container. Sylars' `news-digest` job scrapes subscribed topics and posts one
synthesized briefing to a dedicated Buzz channel. The full article feed remains
in the Sylars dashboard. Its dedicated webhook is required and must target
`#tech-radar` (or another subscribed-topic channel); it never falls back to the
Operations webhook.

Generation-ready visual briefs for this roster live in
[`AGENT_AVATAR_PROMPTS.md`](AGENT_AVATAR_PROMPTS.md).

Private directory profiles identify their owner by pubkey. Founder Chief of
Staff and Operations Desk use `VARUN_PUBKEY` with `RELAY_OWNER_PUBKEY` as
fallback. Each Personal Assistant uses its own member’s pubkey. These agents
start with owner-only prompt handling. Channel membership also applies.

`Project Brain` receives only `PROJECT_INTELLIGENCE_READ_TOKEN`. `Market
Intelligence`, `Founder Chief of Staff`, `Operations Desk`, `Opportunity Scout`,
`Bid & Partnerships Desk`, and `GTM & Customer Discovery` receive the scoped
`SYLARS_CONTROL_API_TOKEN`, which can submit, read, deny, or cancel tasks but
cannot approve machine-submitted work.
Their remote HTTP MCP endpoints are adapted to the agent's stdio-only MCP
transport by the bundled `buzz-http-mcp-bridge`; the bridge never logs tokens.

Before starting either profile, configure `BUZZ_RUNTIME_CONTROLLER_PRIVATE_KEY`,
`BUZZ_HOSTED_AGENT_RUNTIME_CONTROLLER_PUBKEY` and `BUZZ_RUNTIME_CONTROLLER_AGENTS_JSON`.
The service mapping must match each persisted agent identity and its supported
runtime catalog. An operator must pre-register the agent pubkeys as relay members.
Follow the [controller setup](../../docs/hosted-agent-runtime-control.md#compose-configuration).
For API billing, also set `CODEX_API_KEY` or `OPENAI_API_KEY`, then run

```bash
./run.sh start-agents
```

`BUZZ_AGENT_RELAY_URL` must use the community's canonical public hostname so
host-derived routing selects the same community as browser clients. It defaults
to `RELAY_URL`; override it only when the agent needs a different reachable URL.

To reuse an existing ChatGPT/Codex login instead, set
`VARVIK_CODEX_AUTH_FILE` to the absolute path of its `auth.json` and run:

```bash
./run.sh start-agents-chatgpt
```

That file is mounted read-only and seeds each agent's dedicated state volume
with mode `0600` on first startup. Those volumes preserve agent identities and
token refreshes across container upgrades. To deliberately replace the login,
remove the affected `agent-*-codex` volume and start that agent again. Use this only
on a server you control: each hosted agent necessarily receives the credential
needed to call Codex. The credential is never served to browser clients.

### Subscription failover to Azure Foundry

When a ChatGPT-subscription `codex-acp` agent hits its usage limit,
`agent-entrypoint.sh` can switch it to an API-billed Azure AI Foundry /
Azure OpenAI Responses endpoint until the subscription limit resets. Set all
three of `AZURE_FOUNDRY_API_KEY`, `AZURE_FOUNDRY_BASE_URL` (the `…/openai/v1`
endpoint), and `AZURE_FOUNDRY_DEPLOYMENT` in `.env` (optionally
`AZURE_FOUNDRY_API_VERSION`); leaving all three unset disables failover
entirely, and setting only some of them is a startup error. The entrypoint
points `BUZZ_ACP_FAILOVER_ENV` at a `MODEL_PROVIDER`/`CODEX_CONFIG` pair that
defines the `azure-foundry` provider inline via `CODEX_CONFIG`'s own
`model_providers` map — it never touches `~/.codex/config.toml`, which
production mounts read-only from the host on a read-only container
filesystem, and never writes the key to disk. `BUZZ_ACP_FAILOVER_ENV` (not
`BUZZ_ACP_FAILOVER_AGENT_ARGS`) is required here because the published
`codex-acp` adapter always spawns `codex app-server` as a bare command and
never accepts CLI config flags. Agents switch to it automatically after a
few consecutive usage-limit-shaped errors and return to the subscription
after `BUZZ_AGENT_FAILOVER_COOLDOWN_SECS` (default 3600s; `0` disables the
automatic return). See [crates/buzz-acp/README.md § Provider
failover](../../crates/buzz-acp/README.md#provider-failover) for the full
trigger/threshold/cooldown semantics.

Each pre-registered agent publishes its profile when it starts. An owner/admin then opens a channel in the browser and adds the relevant
shared or admin agent. Mentioning an agent sends work to its server runtime. The
browser itself never receives the OpenAI credential and never runs shell or file
tools.

`People & Culture` is mention-driven by default. A membership or goal system may
also invoke it through a trusted Buzz workflow that supplies an explicit
`welcome` or `milestone` event. This keeps ordinary channel traffic quiet and
prevents an unverified metric from producing an automatic celebration.

### Personal Companions and private morning briefs

The `personal-agents` profile provides one isolated identity and state volume
for each of the five team members:

- `Varun Personal Assistant` → `brief-varun`
- `Vikram Personal Assistant` → `brief-vikram`
- `Adhika Personal Assistant` → `brief-adhika`
- `Swathi Personal Assistant` → `brief-swathi`
- `Raja Personal Assistant` → `brief-raja`

Set `VARUN_PUBKEY`, `VIKRAM_PUBKEY`, `ADHIKA_PUBKEY`, `SWATHI_PUBKEY`, and
`RAJA_PUBKEY` in `.env`. Varun may omit `VARUN_PUBKEY` when
`RELAY_OWNER_PUBKEY` is his identity. Then start the personal fleet with one of:

```bash
./run.sh start-personal-agents
./run.sh start-personal-agents-chatgpt
```

On first start each Companion creates its private channel, makes its human owner
a channel owner, restricts its subscription to that channel, and disables
third-party channel additions. A heartbeat is aligned to 03:30 UTC (09:00 IST)
and posts only to that private channel. A brief reports only data available from
connected sources and must name missing sources rather than inventing tasks.

### Safety boundary

All hosted agents receive `agent-safety-policy.md` as team-owned instructions.
The Compose agent containers use a read-only root filesystem, drop all
capabilities and add back a limited set for initialization and process
isolation. Root-owned initialization prepares state for separate runtime users.
The agent containers mount neither a Docker socket nor a host repository. Its permission mode rejects requests to escape the normal
sandbox. Agents can investigate and prepare work in their isolated runtime, but
the deployment does not give them credentials to merge, deploy, stop services,
delete repositories, or administer infrastructure.

The optional Project Intelligence and Sylars MCP credentials above are supplied
by the operator. The base bundle does not provision direct GitHub or Watchdog
credentials. Review connector permissions separately before granting access.

### Open the community in Buzz Desktop

In the browser workspace, open Settings and choose **Open in Buzz Desktop**.
The browser mints a one-use invite and opens a `buzz://join` link. Buzz Desktop
claims the invite using its own securely stored identity, adds the same relay as
a community, and switches to it. For a local install the relay is
the configured `RELAY_URL`. The base host port defaults to 3000
(`BUZZ_HTTP_PORT`). Use the canonical public `wss://` address on a server.

## Production notes

- Requires Docker Compose v2.24.4 or newer; the TLS override uses Compose's
  `!reset` tag to remove the direct relay port when Caddy terminates HTTPS.
- The bundled `BUZZ_IMAGE` default points to upstream `ghcr.io/block/buzz:main`. For the VarVik fork, configure the reviewed release image by digest. See [release identity](../../docs/deployment-identity.md) for the repository and verification procedure.
- Keep `BUZZ_RELAY_PRIVATE_KEY`, `BUZZ_GIT_HOOK_HMAC_SECRET`, database/Redis,
  and S3 secrets stable across restarts.
- `RELAY_OWNER_PUBKEY` is intentionally not prefixed with `BUZZ_`; it must be a
  64-character hex Nostr pubkey when closed relay mode is enabled.
- The sample `.env` explicitly enables `BUZZ_AUTO_MIGRATE`. Without that value
  the Compose fallback is false. For operator-managed migrations, disable
  startup migration and run the matching `buzz-admin migrate` against the
  target database before starting the relay.
- The stack uses Postgres, Redis, MinIO, and a git data volume because
  those are real Buzz dependencies today. Minimal mode can simplify this later.
- Mobile push is off in the base bundle. Although the sample `.env` lists push
  settings, `compose.yml` does not pass them to the relay container. To opt in,
  supply `BUZZ_PUSH_ENABLED=true` and the exact HTTPS
  `BUZZ_PUSH_GATEWAY_DELIVERY_URL` under the relay service’s environment in
  your deployment configuration. See [gateway deployment](../../docs/push-gateway-deployment.md).
- The bundled Compose stack fixes the relay endpoint to `http://minio:9000` and
  `BUZZ_S3_ADDRESSING_STYLE=path`: Docker DNS resolves `minio`, not
  `<bucket>.minio`. It is not configurable for an external S3 provider through
  `.env`; use the Helm chart or a custom Compose configuration for providers
  such as new Railway Storage Buckets that require `virtual` addressing.

Run `./run.sh backup-hint` for the backup checklist.

Bundled object storage uses [Silo](https://silo.pgsty.com/download/), a maintained
MinIO fork, with matching `pgsty/silo` and `pgsty/mc` release images pinned by
multi-platform digest. Both images allow anonymous pulls and support Linux
amd64 and arm64; the upstream Quay MinIO images no longer allow anonymous pulls.
The existing `minio` names and `MINIO_*` settings remain compatible. Keep the
Helm and Compose pins aligned when upgrading, and run Buzz's
[object-store conformance probe](../../docs/git-on-object-storage.md#conformance-admitting-a-backend-for-a3)
against the new release before deploying it.

For an existing MinIO data volume, follow Silo's
[migration guide](https://silo.pgsty.com/compatibility/migration/) and take a
backup before upgrading. Replacing the container image upgrades the storage
server as well as changing its registry.

## Validation

Before sharing an install link publicly, verify a fresh install with:

```bash
cd deploy/compose
cp .env.example .env
$EDITOR .env
./run.sh config
./run.sh start
curl -fsS "http://127.0.0.1:$(grep -E '^BUZZ_HTTP_PORT=' .env | cut -d= -f2-)/_liveness"
./run.sh status
```

## Qualified runtime binary updates

Build Rust runtime updates in hosted CI rather than on the production host.
The Docker workflow exports `qualified-workflow-runtime-linux-amd64` only after
its integrated Linux workflow harness and runtime smoke tests pass. This
short-lived artifact contains the stripped `buzz-acp`, `buzz-relay`, and matching `buzz-admin` binaries,
`SHA256SUMS`, and `provenance.json`; it does not contain runtime credentials.

Before importing an artifact, verify its Actions artifact digest, every file
hash, the reviewed source head and exact checkout, and the Cargo.lock hash.
The checkout may be the PR merge commit; the manifest records both identities.
Use the exact reviewed destination base image and preserve its native adapter,
authentication, mounts, and service configuration. Actions ZIP extraction can
lose executable bits: install binaries with mode `0755`, verify their checksums,
and check libc compatibility before a canary. Use `--help` for ACP only;
relay has no help flag, so its startup qualification comes from the hosted
integration tests. `Dockerfile.hosted-workflow-compat` imports only the qualified ACP binary
and the reviewed entrypoint with a required binary checksum.
`Dockerfile.hosted-relay-compat` checks the relay hash and shared libraries and
restores `USER buzz:buzz`; verify that exact user on its reviewed base first.
Relay activation also requires the actual ignored PostgreSQL retry/recovery tests to pass.
The migration service must use the qualified `buzz-admin` from the same source
and artifact as the relay; `Dockerfile.hosted-migrator-compat` preserves its
exact base/user and checks the imported binary. An older migrator may reject
newer migration ledger versions, so updating only the main relay pin is unsafe.
Before replacing the relay, compare every applied SQLx checksum with the reviewed
source, inspect the pending additive DDL, verify a current database backup, and
run the matching one-shot migration service. Confirm its success, ledger version,
required tables and enabled serving fences before starting the relay with the
original `BUZZ_AUTO_MIGRATE=false` configuration. CI exercises this actual admin
migration command twice and verifies unchanged checksums and personal read fences.
For the 63-to-65 upgrade, only migrations64/65 are pending: two accessory tables,
their existing community write fences, and nullable `started_at`. Keep these
additive tables on binary rollback; do not discard new read progress data.
Preserve the prior immutable image and its rollback evidence through acceptance.

A medium reasoning setting requires an advertised reasoning option or an exact
advertised effort-bearing model binding. Catalogs prefer the latter over a bare
option that only implies a default. A changed private binding changes the catalog
digest; refresh the signed controller selection against the new catalog rather
than rewriting a previously signed method.

On 2026-10-11, a task-owned isolated DB compilation bounded to 3 GB coincided with
host load around 80 and unresponsive SSH and application health. OOM was not
proved. Stopping only the verified task compiler restored health without a VM
or application restart; the interrupted DB baseline supplied no test result.
The temporary test containers and network were removed, and existing reusable
caches and the qualified rollback binary were retained. Subsequent qualification
uses hosted CI artifacts and excludes compilation on the production host.
