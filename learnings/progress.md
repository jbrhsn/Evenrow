# Progress

Status: `todo` → `learning` → `drafted` → `mastered`. Mark mastery from the chapter completion check; file checkboxes track material, not demonstrated learning. Tier reached records the level demonstrated.

| Section | Module | Chapter | Topics | Tier reached | Status |
|---|---|---|---|---|---|
| SQL Across Two Engines | Agreeing On Values | Same Text From Both Engines | 4 | none | todo |
| SQL Across Two Engines | Agreeing On Values | Hashes That Agree | 4 | none | todo |
| SQL Across Two Engines | Agreeing On Values | Finding Differences With Buckets | 4 | none | todo |
| SQL Across Two Engines | Agreeing On Periods | Period Totals In Two Dialects | 4 | none | todo |
| Rust Foundations | First Programs | A Small Command-Line Tool | 4 | none | todo |
| Rust Foundations | First Programs | Ownership And Borrowing | 4 | none | todo |
| Rust Foundations | First Programs | Modelling With Enums And Errors | 4 | none | todo |
| Rust Foundations | Bigger Programs | Traits For Swappable Drivers | 4 | none | todo |
| Rust Foundations | Bigger Programs | Async Without Surprises | 4 | none | todo |
| TypeScript And React | The Language | JavaScript And TypeScript Basics | 4 | none | todo |
| TypeScript And React | The Language | Types That Describe States | 4 | none | todo |
| TypeScript And React | The Screens | React Components And State | 4 | none | todo |
| TypeScript And React | The Screens | Styling From Tokens | 4 | none | todo |
| TypeScript And React | The Screens | Loading Data Behind An Interface | 4 | none | todo |
| TypeScript And React | The Screens | Forms And Validation | 4 | none | todo |
| TypeScript And React | The Screens | Testing What Users See | 4 | none | todo |
| A Rust Service | Requests And Data | HTTP Endpoints With Axum | 4 | none | todo |
| A Rust Service | Requests And Data | PostgreSQL With SQLx | 4 | none | todo |
| A Rust Service | Requests And Data | Login Checks And Ownership | 4 | none | todo |
| A Rust Service | Handling Danger | Keeping Secrets | 4 | none | todo |
| A Rust Service | Handling Danger | Building SQL Safely | 4 | none | todo |
| A Rust Service | Handling Danger | Background Runs That Recover | 4 | none | todo |
| Proving And Shipping | Evidence | Tests Across Two Databases | 4 | none | todo |
| Proving And Shipping | Evidence | Measuring Time And Memory | 4 | none | todo |
| Proving And Shipping | Release | Deploying And Watching | 4 | none | todo |
| Proving And Shipping | Release | Explaining The Project | 4 | none | todo |

## Chapter checklist

### SQL Across Two Engines › Agreeing On Values › Same Text From Both Engines

- [ ] Demonstrate: Given ten mixed values, write the T-SQL and Databricks SQL that turn them into identical text, and explain two that nearly went wrong.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Decimal scale and negative zero
- [ ] Dates, timestamps and precision
- [ ] Empty values and length prefixes
- [ ] Rounding rules

</details>

### SQL Across Two Engines › Agreeing On Values › Hashes That Agree

- [ ] Demonstrate: Make both engines return the same SHA-256 for a word with an accent and an emoji, and explain each conversion.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] UTF-16 and UTF-8
- [ ] Collations and trailing spaces
- [ ] HASHBYTES and sha2
- [ ] Collisions and why they can be ignored here

</details>

### SQL Across Two Engines › Agreeing On Values › Finding Differences With Buckets

- [ ] Demonstrate: Given row counts and a change rate, estimate how many rows are fetched for 256 and 4,096 buckets, then check with a query.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Hash buckets
- [ ] Sums that ignore order
- [ ] Tolerance steps
- [ ] When it stops paying off

</details>

### SQL Across Two Engines › Agreeing On Periods › Period Totals In Two Dialects

- [ ] Demonstrate: Write both queries for sales by week ending Saturday in Stockholm time, and prove with a 23:30 UTC row that they agree.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Week ends without session settings
- [ ] Time zone names and summer time
- [ ] Windows time zone names
- [ ] Date ranges an index can use

</details>

### Rust Foundations › First Programs › A Small Command-Line Tool

- [ ] Demonstrate: From an empty folder, build a tool that reads two settings, prints a result and exits with 1 and a clear message when one is missing.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Cargo and crates
- [ ] Modules
- [ ] Reading environment variables
- [ ] fmt, clippy and test

</details>

### Rust Foundations › First Programs › Ownership And Borrowing

- [ ] Demonstrate: Fix five failing snippets, and say for each what would have gone wrong at run time in another language.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Moves and copies
- [ ] Shared and mutable borrows
- [ ] String and &str
- [ ] When to clone

</details>

### Rust Foundations › First Programs › Modelling With Enums And Errors

- [ ] Demonstrate: Model the five run states so that a failed run cannot hold a match %, and return errors without unwrap.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Structs and enums
- [ ] Exhaustive matching
- [ ] Option and Result
- [ ] The ? operator and error types

</details>

### Rust Foundations › Bigger Programs › Traits For Swappable Drivers

- [ ] Demonstrate: Define a trait with three implementations, one a fake, and test code that uses it without a database.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Traits and implementations
- [ ] Generics or dyn
- [ ] Async in traits
- [ ] Fakes for tests

</details>

### Rust Foundations › Bigger Programs › Async Without Surprises

- [ ] Demonstrate: Run two slow queries at once with a time limit, cancel both, and show that nothing keeps running.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Futures and await
- [ ] Tasks and Send
- [ ] Time limits and cancelling
- [ ] Blocking by accident

</details>

### TypeScript And React › The Language › JavaScript And TypeScript Basics

- [ ] Demonstrate: Write a typed function that groups sales by week, with tests, without using any.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Values, functions and modules
- [ ] Arrays and objects
- [ ] Promises and async
- [ ] Basic types and strict mode

</details>

### TypeScript And React › The Language › Types That Describe States

- [ ] Demonstrate: Type a run result so that reading its match % while it is running does not compile.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Unions and narrowing
- [ ] Interfaces for services
- [ ] Checking data with Zod
- [ ] Avoiding any

</details>

### TypeScript And React › The Screens › React Components And State

- [ ] Demonstrate: Build the even row from a list of periods, with a selected period, and explain what makes it render again.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Components and props
- [ ] State and events
- [ ] Lists and keys
- [ ] Effects, and when not to use them

</details>

### TypeScript And React › The Screens › Styling From Tokens

- [ ] Demonstrate: Rebuild one mockup card from tokens only, at two widths, passing the contrast check.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] CSS layout
- [ ] Tailwind theme
- [ ] Responsive rules
- [ ] Focus and contrast

</details>

### TypeScript And React › The Screens › Loading Data Behind An Interface

- [ ] Demonstrate: Swap a screen from mock to HTTP by one setting, with loading and error states working on both.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Adapters
- [ ] TanStack Query
- [ ] Polling a run
- [ ] Errors people can act on

</details>

### TypeScript And React › The Screens › Forms And Validation

- [ ] Demonstrate: Build a form that keeps its values after a failed test and ties each error to its field.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Form state
- [ ] Schemas
- [ ] Accessible errors
- [ ] Secrets in forms

</details>

### TypeScript And React › The Screens › Testing What Users See

- [ ] Demonstrate: Write a browser test from landing page to late row that fails when the highlight is missing.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Component tests
- [ ] Browser tests
- [ ] axe checks
- [ ] Avoiding flaky waits

</details>

### A Rust Service › Requests And Data › HTTP Endpoints With Axum

- [ ] Demonstrate: Build an endpoint with valid, invalid and missing cases, each with a test and a stable error code.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Routes and extractors
- [ ] Shared state
- [ ] Error responses
- [ ] Structured logs

</details>

### A Rust Service › Requests And Data › PostgreSQL With SQLx

- [ ] Demonstrate: Add a table by migration, write to two tables in one transaction, and show the index a list query uses.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Checked queries
- [ ] Migrations
- [ ] Transactions
- [ ] Indexes and partial unique indexes

</details>

### A Rust Service › Requests And Data › Login Checks And Ownership

- [ ] Demonstrate: Reject an expired, a forged and a foreign token, and show a test that fails if a query forgets its owner.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] What a token proves
- [ ] Keys and expiry
- [ ] Owner in every query
- [ ] 404 instead of 403

</details>

### A Rust Service › Handling Danger › Keeping Secrets

- [ ] Demonstrate: Encrypt a password so that a copied row cannot be decrypted for another user, and keep it out of the logs.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] AES-GCM and nonces
- [ ] Binding data to its owner
- [ ] Keys outside the database
- [ ] Types that hide values

</details>

### A Rust Service › Handling Danger › Building SQL Safely

- [ ] Demonstrate: Given a hostile table name and filter value, show the SQL that is sent and why neither can escape.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Names or values
- [ ] Quoting in both dialects
- [ ] Parameters
- [ ] Testing with random rules

</details>

### A Rust Service › Handling Danger › Background Runs That Recover

- [ ] Demonstrate: Stop the program during each step of a run and show that every run ends as failed, none as passed.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] States and transitions
- [ ] A queue in PostgreSQL
- [ ] Heartbeats
- [ ] Cancelling in the database

</details>

### Proving And Shipping › Evidence › Tests Across Two Databases

- [ ] Demonstrate: Plan which tests run on each push and which at night, and defend it on time, cost and risk.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Fixed expected values
- [ ] Containers in CI
- [ ] Nightly runs
- [ ] Failures nobody notices

</details>

### Proving And Shipping › Evidence › Measuring Time And Memory

- [ ] Demonstrate: Name the slowest step of a run with evidence, change one thing, and show the effect over several runs.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Fair benchmarks
- [ ] Peak memory
- [ ] Finding the slow step
- [ ] Reporting honestly

</details>

### Proving And Shipping › Release › Deploying And Watching

- [ ] Demonstrate: Deploy a bad version on purpose, notice it without looking, and roll back in under 10 minutes.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] Container images
- [ ] Deploy order
- [ ] Uptime checks
- [ ] Rolling back

</details>

### Proving And Shipping › Release › Explaining The Project

- [ ] Demonstrate: Explain the hardest decision in the project in two minutes to someone who has not seen it, and answer three hard questions.
- [ ] learning.md
- [ ] examples.md
- [ ] practice.md

<details><summary>Topics in learning.md</summary>

- [ ] A README people finish
- [ ] A two-minute demo
- [ ] Trade-offs and limits
- [ ] Interview questions

</details>
