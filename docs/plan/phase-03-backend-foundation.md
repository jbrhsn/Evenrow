# Phase 3: Backend foundation

- **Goal:** A signed-in user can save tested connections in a deployed Rust service.
- **Exit criteria:** The service's health check answers in production; a user can sign up, add both connections and browse their tables; another user cannot see them.
- **Target date:** 31 May 2027
- **Estimate:** 52 hours of building, 26 hours of learning

---

### U14 · A service that deploys itself

- **Status:** todo
- **Depends on:** U02
- **Covers:** NFR-009
- **Goal:** Merging to main puts a healthy Rust service online.
- **Estimate:** 14 hours
- **Learn first:** [Async Without Surprises](../../learnings/02-rust-foundations/02-bigger-programs/async-without-surprises/learning.md), [HTTP Endpoints With Axum](../../learnings/04-a-rust-service/01-requests-and-data/http-endpoints-with-axum/learning.md), [PostgreSQL With SQLx](../../learnings/04-a-rust-service/01-requests-and-data/postgresql-with-sqlx/learning.md)

**Steps**
1. Add Axum with `/api/health`, configuration and structured logs.
2. Add SQLx, the first migration and the PostgreSQL container.
3. Add the error type and its JSON form (SPEC §7).
4. Write the Dockerfile; deploy to Render after checks pass and wait for health.

**Files**
- `development/api/src/main.rs`
- `development/api/src/http/` (new)
- `development/api/migrations/` (new)
- `development/api/Dockerfile` (new)
- `development/compose.yaml` (new)
- `.github/workflows/ci.yml`

**Tests**
- [ ] integration: Given the database is down, when health is asked, then it returns 503.
- [ ] unit: Given any internal error, when it is returned, then the body has a code and action and no internal detail.
- [ ] NFR-009: Given the image, when it starts on the free plan, then it stays under 512 MB.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U14 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U15 · Accounts and private data

- **Status:** todo
- **Depends on:** U12, U14
- **Covers:** FR-001, NFR-004
- **Goal:** Each user has a private workspace.
- **Estimate:** 12 hours
- **Learn first:** [Login Checks And Ownership](../../learnings/04-a-rust-service/01-requests-and-data/login-checks-and-ownership/learning.md)

**Steps**
1. Connect sign up and log in to Supabase Auth.
2. Check the token in the service: signature, issuer, audience, expiry.
3. Make `user_id` a required argument of every query; turn on row-level security.
4. Write the cross-account test helper every later endpoint uses.

**Files**
- `development/api/src/http/auth.rs` (new)
- `development/web/src/features/session/http.ts` (new)

**Tests**
- [ ] FR-001/AC1: Given a new email and a password of at least 12 characters, when I sign up and confirm the email, then I reach an empty home page.
- [ ] FR-001/AC2: Given a wrong password or an unknown email, when I log in, then I see the same error in both cases.
- [ ] FR-001/AC3: Given two accounts, when one requests a connection, flow or run belonging to the other, then the response is "not found".
- [ ] NFR-004: Given a token of user B, when any endpoint is called with an id of user A, then it returns 404.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml && pnpm --dir development/web check
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U15 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U16 · SQL Server connection, encrypted

- **Status:** todo
- **Depends on:** U10, U15
- **Covers:** FR-002, FR-004, NFR-003, NFR-008
- **Goal:** A SQL Server connection can be tested and saved, and its password never comes back.
- **Estimate:** 12 hours
- **Learn first:** [Traits For Swappable Drivers](../../learnings/02-rust-foundations/02-bigger-programs/traits-for-swappable-drivers/learning.md), [Keeping Secrets](../../learnings/04-a-rust-service/02-handling-danger/keeping-secrets/learning.md)

**Steps**
1. Define the Warehouse trait; move the spike's SQL Server code behind it.
2. Encrypt secrets (SPEC §9); add the Secret type.
3. Add the connection endpoints with the host allowlist.
4. Map failures to codes; check write permission.
5. Write audit events in the same transaction.

**Files**
- `development/api/src/warehouse/` (new)
- `development/api/src/connections/` (new)

**Tests**
- [ ] FR-002/AC1: Given valid server, database and login details, when I save the connection, then it appears in my list and I can browse its schemas, tables and columns.
- [ ] FR-002/AC2: Given a wrong password, unreachable server or blocked firewall, when I test the connection, then I see which of the three it was, within 30 seconds.
- [ ] FR-002/AC3: Given a connection used by a flow, when I delete it, then I am told which flows use it and nothing is deleted.
- [ ] FR-004/AC1: Given a saved connection, when I open or edit it, then the secret is shown only as "saved" and can be replaced but not read.
- [ ] FR-004/AC2: Given any response, log line or error message, when it is inspected, then it contains no secret.
- [ ] FR-004/AC3: Given a login that can write to the database, when I test the connection, then I see a warning that recommends read-only access.
- [ ] NFR-003: Given a saved connection, when the stored bytes are read, then the password is not in them and decrypting with another user's id fails.
- [ ] NFR-008: Given a connection is added, changed or deleted, when the audit log is read, then it holds who, what and when, and no name or secret.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U16 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U17 · Databricks connection

- **Status:** todo
- **Depends on:** U16
- **Covers:** FR-003, FR-004
- **Goal:** A Databricks connection can be tested and saved.
- **Estimate:** 8 hours

**Steps**
1. Move the spike's Databricks code behind the trait.
2. Handle a starting warehouse, back-off and expired tokens.
3. Switch the connections feature to live.

**Files**
- `development/api/src/warehouse/databricks.rs` (new)
- `development/web/src/features/connections/http.ts` (new)

**Tests**
- [ ] FR-003/AC1: Given a valid workspace address, warehouse and token, when I save the connection, then I can browse its catalogs, schemas, tables and columns.
- [ ] FR-003/AC2: Given an expired token or a warehouse I may not use, when I test the connection, then I see which it was.
- [ ] FR-003/AC3: Given a stopped warehouse, when I test the connection, then I see "warehouse starting" and the test waits up to 5 minutes before it fails.
- [ ] contract: the connections suite passes on the mock and the HTTP adapter.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml && pnpm --dir development/web check
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U17 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U18 · Browse tables and columns

- **Status:** todo
- **Depends on:** U17
- **Covers:** FR-002, FR-003
- **Goal:** Tables and columns come from the real databases.
- **Estimate:** 6 hours

**Steps**
1. Read schemas, tables, columns and types from both catalogs.
2. Mark each column supported or give the reason.
3. Cache per connection for 5 minutes.

**Files**
- `development/api/src/connections/catalog.rs` (new)

**Tests**
- [ ] FR-002/AC1: Given valid server, database and login details, when I save the connection, then it appears in my list and I can browse its schemas, tables and columns.
- [ ] FR-003/AC1: Given a valid workspace address, warehouse and token, when I save the connection, then I can browse its catalogs, schemas, tables and columns.
- [ ] unit: every type in both databases maps to supported or to a reason.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
# needs both real databases
cargo test --manifest-path development/api/Cargo.toml -- --ignored
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U18 in your own words.
- Status set to `done` and `check_plan.py --write` run.
