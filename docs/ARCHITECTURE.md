# Aura Vault Protocol — Architecture

## 1. Purpose and scope

Aura Vault is a share-based yield vault on Stellar using Soroban smart contracts. A depositor supplies one supported SEP-41 token and receives vault shares representing a proportional claim on the vault's managed assets. Yield is introduced through permissionless keeper harvests; after a successful harvest, the value represented by each outstanding share increases, subject to the vault's fee and accounting rules.

The repository also contains an off-chain companion stack: an API, web applications, a reusable UI package, mobile application code, and supporting infrastructure. These components improve access, presentation, integration, monitoring, and operational workflows. They are not the source of truth for vault ownership or on-chain balances: the Soroban contract is authoritative for the on-chain vault state.

This distinction resolves an inconsistency in earlier architecture notes. The contract is designed to operate on Stellar without requiring the API or frontend to remain online. The wider product can nevertheless provide a full-stack experience through those optional off-chain services.

This document consolidates the two architecture variants supplied in the source pack. The uppercase architecture version describes the wider repository; the lowercase and stashed versions describe the on-chain core in more detail. Repeated material has been combined. Where source versions disagree or make deployment-specific claims that are not independently established by the source pack, the uncertainty is called out rather than silently treated as fact.

## 2. System at a glance

```text
                         USERS / INTEGRATORS / KEEPERS
                                     |
                  +------------------+------------------+
                  |                  |                  |
             Next.js web        React UI package   React Native app
             (frontend/)             (ui/)             (mobile/)
                  |                  |                  |
                  +------------------+------------------+
                                     |
                               HTTPS / REST
                                     |
                          Backend API (backend/)
                    Auth | Portfolio | Queues | Webhooks
                    Email | DeFi data | Cache / jobs
                                     |
                          Soroban RPC (JSON-RPC)
                                     |
                       STELLAR NETWORK / SOROBAN
                                     |
                          Aura Vault contract
                    Deposit | Withdraw | Harvest | Views
                    Shares | Yield accounting | Governance
                                     |
                           SEP-41 token contract

      Supporting services may include Redis, PostgreSQL, cloud hosting,
      object storage, email delivery, monitoring, and CI/CD.
      These services support the companion application; they do not
      replace the on-chain contract as the authority for vault state.
```

### Architectural boundaries

| Layer | Responsibility | Authority |
|---|---|---|
| Soroban contract | Custody/accounting, share balances, vault operations, yield and governance rules | Authoritative for on-chain state |
| Backend API | Authentication/session workflows, portfolio aggregation, queues, webhooks, cached external data | Application service; must reconcile with chain state |
| Web and mobile clients | Wallet interaction, user experience, transaction preparation/submission, portfolio display | Presentation and interaction |
| UI package | Shared components, design tokens, charts and reusable forms | Presentation |
| Infrastructure and operations | Hosting, data services, email, observability, deployment automation | Supports availability and operations |

## 3. On-chain architecture

### 3.1 Smart-contract responsibilities

The Soroban vault contract manages a single underlying SEP-41 token. It issues proportional shares on deposit and burns shares on withdrawal. Yield is accounted for by increasing the vault's managed-asset total after a keeper contributes yield; no new shares are minted for that yield, so the share-to-asset exchange rate increases for existing holders.

The source pack describes the following contract modules:

| Module | Responsibility |
|---|---|
| `aura-vault/src/lib.rs` | Contract entrypoints and main operation lifecycle: authorization, validation, arithmetic, storage updates, events and TTL maintenance |
| `aura-vault/src/interface.rs` | Public contract interface (`AuraVaultTrait`) |
| `aura-vault/src/storage.rs` | Storage keys, TTL constants, and typed storage accessors |
| `aura-vault/src/errors.rs` | Contract error definitions (`VaultError`) |
| `aura-vault/src/fee.rs` | Performance-fee arithmetic |
| `aura-vault/src/governance.rs` | Multi-signature proposal, voting and execution logic for governed parameter changes |
| `aura-vault/src/test.rs` | Unit and property-oriented contract tests |

The exact entrypoints and module contents must be checked against the current source code before treating this table as a complete ABI or implementation inventory.

### 3.2 Principal contract operations

- **Initialize:** configure the administrator and underlying token, and establish initial vault state.
- **Deposit:** accept the underlying token and mint shares in proportion to the existing share and asset totals. The first deposit uses a 1:1 seed ratio as described by the source.
- **Withdraw:** burn the requested shares and transfer the corresponding underlying-token amount to the user.
- **Harvest:** accept a yield contribution from a keeper, account for any configured performance fee, and increase managed assets by the net yield. The source describes harvest as permissionless with respect to keeper eligibility, while the caller must authorize the token transfer.
- **Pause / unpause:** provide an emergency operating control, subject to the contract's authorization rules.
- **Governance operations:** propose, vote on, and execute supported parameter changes where multi-signature governance is implemented.
- **Read operations:** expose balances, totals, configuration, and other views through the contract interface.

### 3.3 Share and asset accounting

Let:

- \(A\) be the vault's accounted managed assets before a deposit;
- \(S\) be the total shares outstanding before a deposit;
- \(d\) be the deposit amount.

For a non-empty vault, the source describes share issuance as:

\[
\text{shares minted} = \left\lfloor \frac{d \times S}{A} \right\rfloor
\]

For the initial deposit, the described seed rule is one share per underlying-token unit. The contract should reject a deposit if rounding would produce zero shares.

For a withdrawal of \(s\) shares, the source describes the redemption amount as:

\[
\text{assets returned} = \left\lfloor \frac{s \times A}{S} \right\rfloor
\]

A harvest increases accounted assets by the net yield after fees without minting additional shares. Consequently, the asset value represented by each share increases. Actual rounding, fee, and error behavior is governed by the deployed contract implementation.

### 3.4 Contract storage

The source versions describe global state in Soroban instance storage and per-user share balances in persistent storage.

| State item | Storage bucket in source | Meaning |
|---|---|---|
| Administrator | Instance | Address authorized for protected administration |
| Underlying token | Instance | SEP-41 token contract address |
| Total shares | Instance | Total outstanding vault shares |
| Total deposited / managed assets | Instance | Internal accounting total for principal and net yield |
| Pause state | Instance | Emergency pause flag |
| Treasury and fee parameters | Instance | Fee recipient and configured fee rates, where implemented |
| Total fees collected | Instance | Cumulative fee accounting, where implemented |
| User share balance | Persistent | Share balance associated with a user address |
| User yield/checkpoint state | Persistent | Per-user yield accounting where implemented |

The source pack contains different levels of detail for the storage schema. The table above is a conceptual summary, not a substitute for the current `DataKey` enum.

### 3.5 TTL and archival

Soroban storage entries have ledger-based time-to-live (TTL) behavior. The source documents describe separate TTL maintenance for shared instance state and per-user persistent entries, with threshold and bump-amount constants.

The design intent is to keep frequently used global state alive while allowing user-specific entries to have independent lifetimes. Mutating operations should maintain the relevant TTLs according to the current contract implementation. Exact durations and whether each entry is bumped on each operation must be verified against `storage.rs`; values in older documentation should not be assumed current.

### 3.6 Security design described by the sources

The source versions identify these design goals:

- **Checked arithmetic:** use checked multiplication and division for token/share calculations and return contract errors on overflow or invalid arithmetic.
- **Zero-share protection:** reject deposits that would mint zero shares after rounding.
- **Explicit authorization:** require the appropriate Soroban authorization for user and administrative actions.
- **Effects/interactions ordering:** preserve a deliberate order for storage effects and token transfers. The source describes burning shares before the outgoing transfer on withdrawal and receiving tokens before minting shares on deposit.
- **Pause control:** provide an emergency mechanism to halt selected operations.
- **Governance controls:** use proposal and quorum voting for supported sensitive parameter changes, if enabled in the deployed version.
- **No upgrade hook:** the source describes the core contract as non-upgradeable. Confirm the deployed WASM and admin configuration before relying on this property.
- **Internal accounting and balance-integrity guard:** the current `aura-vault/src/lib.rs` implementation reads the underlying token's live vault balance and compares it with `TotalDeposited` before `deposit`, `withdraw`, and `harvest`; the multi-token harvest path also checks the underlying balance. A mismatch emits a `suspicious` event and returns `BalanceMismatch`. Therefore, the older statement that the contract never reads the live vault balance is not accurate for the current source snapshot. `TotalDeposited` remains the internal accounting value used for share pricing and redemption; the live-balance comparison is an additional integrity guard, not a replacement for that accounting counter. Verify this behavior against the exact commit being built or deployed.

## 4. Off-chain companion architecture

The off-chain stack provides user-facing and operational capabilities around the contract. It should treat the Stellar ledger and Soroban contract as the source of truth for on-chain balances and transaction outcomes.

### 4.1 Backend API

The source pack describes an Express.js / Node.js API under `backend/src/`.

| Area / file described in source | Responsibility |
|---|---|
| `index.ts` | Express application setup, middleware, route mounting and lifecycle |
| `auth.ts` | JWT creation and validation, sessions and token revocation |
| `portfolio.ts` | User portfolio and vault-position aggregation |
| `services/defi.ts` | Asset-price and pool data retrieval with caching |
| `services/withdrawalQueue.ts` | Queueing and processing of selected large-withdrawal requests |
| `services/emailQueue.ts` | Email job enqueueing and retry handling |
| `services/emailService.ts` | Transactional email operations |
| `routes/emailRoutes.ts` | Email-related endpoints and webhook handling |
| `routes/withdrawalRoutes.ts` | Withdrawal submission and queue-status endpoints |
| `middleware/authMiddleware.ts` | Authentication checks for protected routes |
| `middleware/rateLimitMiddleware.ts` | IP-level and user-level request limiting |
| `cache.ts` | Cache access helpers |
| `queue.ts` | Background transaction/job queue utilities |
| `webhook.ts` | Outbound webhook delivery and signing |

These names and responsibilities are taken from the supplied architecture source. Confirm current paths and behavior against the repository before using them as an API contract.

### 4.2 Backend data services

The source describes Redis as supporting sessions, cache entries and job queues. It also describes PostgreSQL in the cloud deployment topology for persistent application data.

The source material mentions both in-memory portfolio caching and Redis-backed caching in different sections. The actual cache implementation should be treated as unresolved until checked in the backend code and deployment configuration.

### 4.3 Frontend and mobile clients

- **Next.js application (`frontend/`):** described as the primary web application, with wallet connection and vault actions such as deposit, withdraw and harvest. The source also mentions localization and theme support.
- **React/Vite UI package (`ui/`):** described as a reusable component library containing design tokens, primitives, composite vault forms/panels, charts and Storybook stories.
- **React Native application (`mobile/`):** described in the system overview as the mobile client. The source pack does not provide enough detail to specify its internal modules, wallet integration, or release/deployment process.

The clients should display transaction status based on confirmed chain results rather than treating a submitted transaction as successful before confirmation.

### 4.4 API interaction patterns described in the source

The source pack gives examples of these application flows:

1. A client authenticates through the API and receives access/refresh credentials.
2. The API validates protected requests and may consult session or blacklist state.
3. A portfolio request is authenticated, obtains vault information through Soroban RPC or an application data source, aggregates positions, and returns a paginated response.
4. A withdrawal request may be handled immediately or placed in a background queue according to an application-defined threshold.
5. Background workers process queued jobs and update their status.

These are documented application patterns, not guarantees that every route or queue is currently active. The API implementation and OpenAPI/route definitions remain authoritative.

## 5. Key end-to-end flows

### 5.1 Deposit

1. The user connects a Stellar wallet in a supported client.
2. The client prepares a deposit call for the vault contract.
3. The user authorizes the transaction.
4. The contract validates the request and calculates the shares to mint.
5. The underlying SEP-41 tokens are transferred to the vault.
6. The contract updates the user's share balance and global accounting, emits the relevant event, and maintains required storage TTLs.
7. The client waits for transaction confirmation and refreshes the user's position.

### 5.2 Withdrawal

1. The user selects the number of shares to redeem.
2. The client prepares the withdrawal transaction and the user authorizes it.
3. The contract validates the share balance and computes the underlying amount.
4. The contract updates share and asset accounting and transfers the underlying token, following the implementation's intended effects/interactions ordering.
5. The client displays the result after confirmation.

The backend may provide a queueing or transaction-preparation service for selected requests, but the contract remains responsible for enforcing the withdrawal rules.

### 5.3 Keeper harvest

1. A keeper determines that a yield contribution is ready to be supplied.
2. The keeper submits an authorized transaction invoking the harvest operation.
3. The contract validates the amount and applicable vault state.
4. The keeper transfers the yield token to the vault as required by the contract.
5. The contract accounts for fees and adds net yield to managed assets.
6. The contract emits an event and maintains relevant storage.
7. Existing shares represent a larger proportional claim on the vault's managed assets.

The source describes keeper participation as permissionless. This does not mean the keeper can bypass token authorization or contract validation.

### 5.4 Portfolio query

1. The client requests a portfolio view from the API.
2. The API authenticates the request.
3. The backend obtains relevant contract state through Soroban RPC and/or its indexed application data.
4. It aggregates positions and pagination metadata.
5. The response is returned to the client, optionally using a cache.
6. Cached data should have a clear freshness policy and should not override confirmed on-chain state.

## 6. Deployment and infrastructure

### 6.1 Stellar deployment

The source describes the core contract lifecycle as:

1. Build the contract for `wasm32-unknown-unknown` in release mode.
2. Upload the WASM to the Stellar network.
3. Deploy a contract instance.
4. Initialize the contract with its administrator and underlying token configuration.
5. Verify the deployed contract and its configuration before directing users to it.

The source's deployment sequence is: compile `aura_vault.wasm` from the Rust contract, upload the WASM to Stellar (the uploaded WASM has its own ledger TTL), deploy a contract instance (with instance storage TTL), and call `AuraVault.initialize()` to configure the administrator and underlying token. The current contract source also accepts the governance signer list during initialization. The exact Stellar CLI flags, network selection, contract IDs, signer configuration, and deployment authority must come from the current deployment scripts and environment configuration.

The smart contract's core lifecycle is independent of the companion API: a compatible Stellar wallet or SDK can call the contract directly, and a keeper can submit an authorized harvest transaction. Backend availability is not a prerequisite for the contract's on-chain deposit, withdrawal, or harvest logic.

### 6.2 Companion application hosting

The broader architecture source describes an AWS-oriented deployment with components such as:

- Route 53 for DNS;
- CloudFront for content delivery and edge protection;
- an Application Load Balancer and EC2 Auto Scaling Group for the backend API;
- RDS PostgreSQL for persistent application data;
- ElastiCache Redis for sessions, caching, or queues;
- S3 for static assets and build artifacts;
- SES and Lambda functions for selected email or operational tasks;
- CloudWatch for infrastructure monitoring.

This is a topology described in the source documentation. It should not be interpreted as proof that every component is currently provisioned or that AWS is the only supported hosting environment. Verify the Terraform modules and active deployment configuration.

### 6.3 Stellar and cloud boundary

The Stellar network is a separate dependency from the cloud application environment. The backend can communicate with Soroban through a configured RPC endpoint. If the API or cloud infrastructure is unavailable, users with a compatible wallet or SDK may still interact directly with the contract, subject to network availability and the contract's own rules.

## 7. Observability and delivery pipeline

### 7.1 Monitoring

The source pack describes a monitoring stack using:

- Prometheus for metrics collection;
- Grafana for dashboards;
- Alertmanager for alert routing;
- Loki and Promtail for log aggregation;
- Slack or PagerDuty as possible alert destinations.

Example alert categories listed in the source include elevated HTTP 5xx rates, Redis unavailability, high p99 response time, and database connection saturation. Confirm the actual configured rules and exporters before relying on these alert names or thresholds.

### 7.2 CI/CD

The source pack lists GitHub Actions workflows for combinations of:

- formatting, linting and static analysis;
- Rust contract tests and frontend tests;
- dependency/security and container scanning;
- WASM and Docker builds;
- staging deployment and smoke tests;
- manually approved production deployment;
- deployment rollback.

Workflow filenames listed in the source include `pipeline.yml`, `ci.yml`, `pr.yml`, `deploy.yml`, `docker-build.yml`, and `ci.backend-frontend.yml`. Confirm the current `.github/workflows/` directory for the authoritative workflow inventory and actual branch/deployment triggers.

## 8. Development setup

The source pack identifies these broad prerequisites:

- Rust stable toolchain and the `wasm32-unknown-unknown` target;
- Node.js (the source states version 20 or later);
- Stellar CLI;
- Docker for the described local full-stack environment.

A contributor should:

1. Clone the repository.
2. Read the root README and the relevant package-level README files.
3. Run the smart-contract tests from the contract workspace.
4. Build the contract WASM.
5. Install and test the relevant frontend/backend packages using the package manager and lockfiles in the repository.
6. Start supporting services only when working on the off-chain stack.
7. Run the applicable CI checks before submitting a pull request.

Use the repository's current lockfiles, scripts and contributor instructions rather than assuming that the example commands in older documentation are still current.

## 9. Design decisions and trade-offs

| Decision described in source | Reason or trade-off |
|---|---|
| One underlying SEP-41 asset per vault | Keeps the vault's accounting model focused and simpler to reason about |
| Proportional share accounting | Gives depositors a proportional claim on managed assets |
| 1:1 initial seed ratio | Simple initial exchange rate; must be paired with protections against zero-share deposits |
| Integer token/share accounting using `i128` | Aligns with the SEP-41 amount type described by the source |
| Checked arithmetic | Makes overflow and invalid arithmetic explicit |
| Permissionless keeper harvest | Avoids requiring a keeper allowlist; token authorization and contract guards still apply |
| Instance storage for global state and persistent storage for user state | Separates shared vault data from per-user entries and their TTL behavior |
| Non-upgradeable contract, as described by source | Reduces upgrade-authority risk but makes bug remediation and migration more difficult |
| Backend sessions and queues | Supports revocation, application workflows and background processing at the cost of additional operational dependencies |
| Off-chain companion separated from the contract | Enables richer user experiences without making the API a prerequisite for core on-chain custody and accounting |

## 10. Important items to verify against the repository

The source pack contains conflicting or potentially stale statements. Before treating this document as an implementation or security specification, verify these points against the current code and deployment configuration:

1. **Balance-integrity check:** the repository's current `aura-vault/src/lib.rs` source includes a live token-balance-versus-`TotalDeposited` guard on core operations. The older no-live-balance-read statement is stale for that source snapshot. Re-check the exact commit and tests used for any release.
2. **Backend cache:** one section describes an in-memory portfolio cache; another describes Redis as the cache service. Confirm the actual implementation.
3. **Governance and fees:** confirm which fee parameters, treasury settings, proposal rules and governance entrypoints exist in the current contract.
4. **Contract ABI:** confirm the exact public entrypoints and view functions from `interface.rs` and `lib.rs`.
5. **Storage schema and TTLs:** confirm current keys, buckets, thresholds and bump amounts in `storage.rs`.
6. **Mobile application:** inspect `mobile/` to document its actual framework, wallet integration, API use and release process.
7. **Cloud topology:** confirm which AWS services are provisioned by current Terraform and which are only proposed or documented examples.
8. **Monitoring and CI/CD:** confirm workflow filenames, triggers, metrics, alert rules and deployment environments from the current configuration.

## 11. Source consolidation note

This document was prepared from the four versions in `AURA_ARCHITECTURE_SOURCE_PACK.md`:

- Version 1: uppercase architecture file from Git HEAD, describing the wider full-stack repository.
- Version 2: lowercase architecture file from Git HEAD, describing the on-chain contract core.
- Version 3: stashed architecture version, duplicating the lowercase Git HEAD version in the supplied pack.
- Version 4: current working version, duplicating the wider full-stack architecture version in the supplied pack.

The two substantive variants have been reconciled into one document. Repeated diagrams and repeated explanations have been consolidated. Contradictions that cannot safely be resolved from the supplied text are explicitly listed in Section 10.

---

**Document status:** Consolidated architecture document with the balance-integrity conflict reconciled against the repository's current source snapshot. The remaining implementation and deployment checks in Section 10 still need confirmation before this document is treated as a complete release specification.
