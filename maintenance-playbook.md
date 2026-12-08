# Maintenance Playbook

FTP will maintain the Canton x402 stack after Milestone 1.3 as open-source ecosystem infrastructure. Maintenance covers the Canton x402 facilitator, client SDK, resource server middleware, scheme specification, deployment documentation, and CanTrustAI reference implementation.

## 1. Maintenance Scope

Maintenance includes compatibility and operational updates required to keep Canton x402 usable as Canton, the token standard, and upstream x402 evolve.

FTP will maintain:

- compatibility with supported Canton Ledger API versions;
- compatibility with Canton Coin payment flows;
- compatibility with supported CIP-56 token flows;
- updates required by Token Standard V2 / CIP-112 as those changes become available in Canton tooling;
- updates required by upstream x402 specification or facilitator interface changes;
- updates to the Canton x402 payment scheme specification;
- fixes for facilitator /verify;

and keep builder-facing documentation current, including:

- facilitator deployment guide;
- SDK quickstart;
- middleware quickstart;
- Canton x402 payment-flow explanation;
- compatibility matrix;
- troubleshooting guide;
- security and audit status;
- examples for Canton Coin and supported CIP-56 / CIP-112 token flows.

## 2. Health checks

The facilitator serves `/ready` and `/metrics` on its own port (4022 by default). Keep both off the public edge; the hosted facilitator answers 404 for them by design. Read them on the host or over a private link:

```bash
docker compose exec facilitator wget -qO- http://127.0.0.1:4022/ready
docker compose exec facilitator wget -qO- http://127.0.0.1:4022/metrics
```

- `/ready` returns 200 when every dependency answers, and 503 with the failing check named otherwise. Checks: `token` (ledger auth), `participant`, `secondary_participant` (only when a second participant is configured), `scan`, `topology_reader` (only when a reader is configured) and `db` (only when Postgres is configured).
- `/health` is a static liveness answer and `/supported` is static config. Neither proves that the participant or Scan is reachable.
- `/metrics` is Prometheus. Useful series: `x402_facilitator_settle_total`, `x402_facilitator_settle_duration_seconds`, `x402_facilitator_breaker_open_total`, `x402_facilitator_inline_key_lookup_total` (payer key lookups; `unavailable` means the topology reader is down, `no_key` means topology has no key for the payer, `stale` means no reader gave a usable answer and the keys from the payer's earlier payment were used).
- `CANTON_X402_TOPOLOGY_READER_URL` takes a comma-separated list of readers in order of preference, with one shared token. When no reader answers, a payer verified within `CANTON_X402_TOPOLOGY_READER_STALE_HOURS` (default 168, 0 turns it off) keeps paying, and a first payment is refused.
- The real gate after any change is one live paid request to a 402 resource you control. Confirm the settlement `updateId` on the ledger or Scan. A success response alone is not proof.

## 3. Upgrade and rollback

The facilitator runs as a container. Its version is the image tag in the compose project's `.env`.

1. Back up `.env` and the compose file.
2. Build the new image with a new tag and set `IMAGE_TAG` in `.env`.
3. Recreate only the facilitator:
   ```bash
   docker compose up -d --no-deps --force-recreate facilitator
   ```
4. Deploy in two phases: first the new image with the old settings and a live check, then any new settings. This keeps a code regression apart from a config change.
5. Run the health checks above and one live payment.

Rollback: set the previous `IMAGE_TAG` and recreate the container the same way. Keep old images on the host. Postgres state survives image swaps.

Notes:

- Do not overwrite the host's `.env` or compose file with repository copies. Diff them. Host-only entries (for example Scan host mappings) are easy to lose and break every payment while `/health` stays green.
- A variable in `.env` reaches the container only if the compose file passes it in `environment:`. `docker restart` does not reread env; recreate the container.
- `CANTON_X402_SETTLE_ANSWERS` defaults to `spec`: a repeat of a settled payment is refused with its original `updateId`. `spec` needs `CANTON_X402_SETTLE_DISPATCH_MARK=enforce`, its default; with `off` or `observe` the facilitator refuses to start. Set `legacy` while any merchant runs `@ftptech/x402-canton-express` before 0.2.9 or `@ftptech/x402-canton-next` before 0.2.8.

## 4. Participant upgrade

A participant upgrade is the highest-risk change.

1. Read the Canton and Splice release notes for Ledger API and Scan changes.
2. Rehearse on a test network first. Avoid MainNet topology freeze and logical synchronizer upgrade windows.
3. Upgrade the facilitator image first if the new participant needs it (see section 5).
4. The Splice validator `start.sh` recreates its docker network and fails if containers from other compose projects are attached. Disconnect them first (for example a participant bridge or the topology reader), then reconnect and restart them after the upgrade.
5. Check that the topology reader still returns payer keys: `/ready` shows `topology_reader` as ok, and the `unavailable` and `stale` lookups stay flat. Payers seen before keep paying through a reader outage, so their payments do not prove the reader works. A new payer is refused as `invalid_exact_canton_signature_invalid` until the reader is back.
6. Check package vetting (section 6).
7. Run one live payment after each step.

With two participants: keep package vetting identical on both, and keep a retired participant configured as secondary for at least 600 seconds (the longest `executeBefore`) after its last settle.

## 5. Canton 3.6 and Splice 0.9

- Canton 3.6 disables `POST /v2/updates/transaction-by-id`; 3.7 removes it. Use `update-by-id`.
- Canton 3.6 rejects the top-level `filter` and `verbose` fields on `/v2/state/active-contracts`; 3.7 removes them. Send the filter inside `eventFormat`.
- Splice 0.9.0 removed Scan v0/v1 `holdings/state` and `/state/acs`. Use the v2 endpoints.
- `/v2/jose/jwks` is not in Splice-shipped participants. The facilitator gets payer signing keys from the topology reader, which reads the participant admin API.
- Participants cap list responses (commonly 200 elements). Read large ACS sets in bounded slices with `?limit=N`.
- Anything that talks to a 3.6 participant directly needs `@ftptech/x402-canton-ledger` 0.6.2 or later. Deploy a facilitator built on it before the participant moves to 3.6. Wallets and the MCP talk only to the relay and are not affected.

## 6. DAR duty

The payment path uses no custom DAR. The duty is to keep third-party packages vetted identically on every participant that hosts facilitator, agent or merchant parties:

- Splice release DARs.
- The DA Registry Utility bundle, for CIP-56 registry tokens.
- Token standard v1 and v2 interfaces.

Compare vetted packages across participants before a cutover and after every DAR upload. Before a network package-set change, confirm the participant has every DAR it needs; a missing one can put the participant into a crash loop. `canton-vetting-diff` from `@ftptech/canton-party-replication` compares the vetted packages of two participants, and `canton-upload-dars` uploads the missing DARs from a directory.

## 7. Protocol version 37 on MainNet

MainNet adopts protocol version 37 in a logical synchronizer upgrade on 2026-12-12 at 14:00 UTC. The topology is frozen for the 24 hours before it, from 2026-12-11 14:00 UTC. Payments go on during the freeze; at earlier upgrades, transactions paused for a few minutes at the switch. Dates: the Canton Foundation SV operations calendar (https://sv-cal.canton.foundation).

- Run Splice 0.10.x (Canton 3.7) on every participant before the freeze.
- During the freeze, topology changes wait: no new wallets (party allocation), no party moves (section 8), no package vetting.
- Set the freeze window in the facilitator's `.env` ahead of time and recreate the container:
  ```bash
  CANTON_X402_WALLET_ONBOARD_PAUSED_FROM=2026-12-11T14:00:00Z
  CANTON_X402_WALLET_ONBOARD_PAUSED_UNTIL=2026-12-12T15:00:00Z
  ```
  Inside the window `onboard/finalize` answers `503 onboarding_paused` with `Retry-After`; the wallet keeps its key and finishes on its next command after the window. The window ends by itself; clear both values at the next deploy.
- Keep `CANTON_X402_ONBOARD_TOPOLOGY_PV` at 36, its default. Agent wallets check a new party's topology in the v30 format. A protocol version 37 synchronizer still accepts v30, while the participant's own choice there, v31, is refused by the wallet. The setting needs Canton 3.7.1 or later; `auto` omits it and lets the participant choose.
- After the upgrade, check `/ready`, create a test wallet and run one live payment.

## 8. Moving a party to another node

`@ftptech/canton-party-replication` 1.1.0 moves an external party to a new participant by offline party replication. It needs Canton 3.7 or later, admin API v30 and Node 22 or 24. The party's owner checks and signs each step with `canton-agent-wallet rehost sign` (2.13.0 or later); the kit never sees a key. Steps, safety rules and rollback are in the package's `RUNBOOK.md`.

- Vet every package the party's contracts use on the target first.
- The target proposes the new hosting and waits until its node stores the proposal, then isolates.
- The target is isolated, with its validator app stopped, before the source loads the owner's signed proposal. It stays isolated until the import succeeds. Back up its database right after isolating.
- Import only with the sha256 the source sent in a separate message.

## 9. Relay keys and submission budget

A relay request whose `X-Agent-Key` is in `CANTON_X402_WALLET_TRUSTED_KEYS` (comma-separated, each at least 32 characters) skips the per-IP caps.

- Give each caller its own key (`openssl rand -hex 32`), so one can be revoked alone: drop it from the list and recreate the container. The caller sets its new key as `CANTON_AGENT_API_KEY`.
- Relay submissions share one ceiling a minute, `CANTON_X402_WALLET_SUBMIT_RATE_MAX_GLOBAL` (default 20). Callers without a key get three quarters of it, and one network a third of that: 5 a minute at the default. A caller whose wallets all submit from one server needs its own key: raise the ceiling, set `CANTON_X402_WALLET_SUBMIT_RATE_MAX_ANONYMOUS` (keep 15) so callers without a key do not grow with it, and cap each key with `CANTON_X402_WALLET_SUBMIT_RATE_MAX_PER_TRUSTED_KEY`.
- Every relay submission spends the participant's traffic. Watch its traffic balance after raising the ceiling.
