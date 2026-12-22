# Medium backlog

100 article topics. Status: `idea` → `draft` → `published` (add the link). See [README](README.md) for how to use this.


## Before the build

| ID | Ready after | Working title | Answer this first | Status |
|---|---|---|---|---|
| M001 | Now | Why I am building a reconciliation tool from scratch | What two totals have you seen disagree at work, and what did it cost? | idea |
| M002 | Now | Cutting a six-month plan down to evenings and weekends | What did you move out of release 1, and which cut hurt? | idea |
| M003 | Now | Writing requirements for a team of one | Which requirement changed your mind once you had to write a test for it? | idea |
| M004 | Now | What existing reconciliation tools already do well | Which tools did you compare, and where did yours look unnecessary? | idea |
| M005 | Now | Red means failed: choosing colours for a tool that reports problems | How did your red references change once red had a meaning? | idea |

## Phase 1: foundation and parity

| ID | Ready after | Working title | Answer this first | Status |
|---|---|---|---|---|
| M006 | U01 | A web project from zero for someone who has never used React | Where did the setup stop making sense, and what fixed it? | idea |
| M007 | U01 | Publishing before there is anything to publish | What did deploying an empty page on day one save or cost? | idea |
| M008 | U01 | Building in public with an empty repository | What did you hesitate to show? | idea |
| M009 | U02 | My first useful Rust program reads two databases | How long from empty folder to first row, and where did the time go? | idea |
| M010 | U02 | Choosing a SQL Server driver in Rust when the options are new | What did each driver fail or pass in your test? | idea |
| M011 | U02 | Ownership explained with the bug I wrote | Which compiler error taught you the idea? | idea |
| M012 | U02 | Calling Databricks from Rust with plain HTTP | What surprised you about waiting for a statement or warehouse? | idea |
| M013 | U02 | Building on free databases without a surprise bill | Which limits did you hit, and which setting protects you? | idea |
| M014 | U03 | The same word, two hashes: SQL Server and Databricks | Which exact value first disagreed, and what bytes did each side hash? | idea |
| M015 | U03 | Turning every value into the same text | Which type took the most tries? | idea |
| M016 | U03 | Trailing spaces and the lie of equals | What did your test with a trailing space show? | idea |
| M017 | U03 | Timestamps that agree until the seventh digit | What did you decide to cut, and what is lost? | idea |
| M018 | U03 | Emoji in a key column, and other traps worth testing | Which trap did you nearly leave out? | idea |
| M019 | U03 | Rust enums made a wrong state impossible | Which state could no longer be written down? | idea |
| M020 | U03 | Types I chose not to support | Which type did you give up on, and why is that honest? | idea |
| M021 | U03 | Testing a comparison tool: who checks the checker? | How do you know the expected values are right? | idea |
| M022 | U04 | Finding a thousand changed rows in a million | How many rows did you fetch in the end, and how long did it take? | idea |
| M023 | U04 | Why a sum can stand in for a sort | Did you believe it at first, and what test convinced you? | idea |
| M024 | U04 | Tolerance breaks hashing. A step fixes it | What did your two tolerance tests measure? | idea |
| M025 | U04 | When bucket hashing stops paying off | At what share of changed rows was it slower than plain fetching? | idea |
| M026 | U04 | Choosing 256 or 4,096 buckets with measurements | What did each count cost on each side? | idea |
| M027 | U04 | A spike that could have ended the project | What result would have made you stop? | idea |
| M028 | U05 | React for someone who thinks in SQL | Which comparison to SQL helped, and which misled you? | idea |
| M029 | U05 | The even row: a chart made for one question | What did you try before it, and what does it hide? | idea |
| M030 | U05 | From design tokens to a page that matches the mockup | Where did the build drift from the mockup? | idea |
| M031 | U05 | Accessible from the first component | What did axe or the keyboard find that you had missed? | idea |
| M032 | U06 | A demo that works when the server is asleep | What did you have to fake, and what stayed real? | idea |
| M033 | U06 | Making sample data people believe | Which made-up number gave the data away? | idea |
| M034 | U06 | Types that keep loading, failed and ready apart | Which impossible screen could you no longer draw? | idea |
| M035 | U06 | One interface, two implementations: mock and real | What did writing the interface first reveal? | idea |

## Phase 2: core screens

| ID | Ready after | Working title | Answer this first | Status |
|---|---|---|---|---|
| M036 | U07 | Problems first: designing a home page for bad news | What did you remove from the first version? | idea |
| M037 | U07 | Loading, empty, failed: the screens everyone forgets | Which state took longest? | idea |
| M038 | U08 | Never round 99.96 up to 100 | Where else do you round in your favour? | idea |
| M039 | U08 | Every way a run can end | Which ending did you forget at first? | idea |
| M040 | U08 | Following a long job from the browser | How often do you ask, and when do you stop? | idea |
| M041 | U09 | From a wrong total to its rows in one press | What was in between before you removed it? | idea |
| M042 | U09 | "Worth checking" is not "wrong" | What can the tool not know? | idea |
| M043 | U09 | Browser tests for the only path that matters | What did the test catch that you would have shipped? | idea |
| M044 | U10 | Error messages that name the cause | Which vague error did you replace, and with what? | idea |
| M045 | U10 | Asking strangers for a database password | What would make you trust this form? | idea |
| M046 | U11 | Rules a finance person can read back | Who read the sentence, and what did they say? | idea |
| M047 | U11 | Pairing columns without AI | How often was the simple guess right? | idea |
| M048 | U12 | A delete button that tells the truth | What did you list in the confirmation? | idea |
| M049 | U12 | History that shows when a problem began | What does the second-last result tell you that the last one cannot? | idea |
| M050 | U13 | I watched five people use my demo | Where did they stop, and what did you want to say? | idea |
| M051 | U13 | What I changed after five people got stuck | Which change was smallest for its effect? | idea |
| M052 | U13 | Would you let my tool read your database? | What did data people say, in their words? | idea |

## Phase 3: backend foundation

| ID | Ready after | Working title | Answer this first | Status |
|---|---|---|---|---|
| M053 | U14 | My first Rust web service | How long to first healthy deploy? | idea |
| M054 | U14 | Async Rust for people who wait on databases | What kept running after you cancelled it? | idea |
| M055 | U14 | SQL checked before the program runs | Which mistake did it stop? | idea |
| M056 | U14 | A Rust service in 512 MB | What did you measure at rest and under load? | idea |
| M057 | U14 | Error replies that help without leaking | What did an early error reply give away? | idea |
| M058 | U15 | The test that fails when a query forgets its owner | Did it catch you? | idea |
| M059 | U15 | What a login token proves, and what it does not | Which forged token did you try? | idea |
| M060 | U15 | Using a hosted login without giving away the database | What was open by default? | idea |
| M061 | U16 | Storing other people's database passwords | What happens if your database leaks? | idea |
| M062 | U16 | A Rust type that cannot be printed | Where had a secret almost reached a log? | idea |
| M063 | U16 | One trait, two databases, one fake | What did the trait get wrong the first time? | idea |
| M064 | U16 | When users choose the address your server calls | Which address did you try against yourself? | idea |
| M065 | U17 | Slow starts, expired tokens and polite retries | Which failure did you see for real? | idea |
| M066 | U18 | Reading two catalogs that describe types differently | Which type had no partner? | idea |

## Phase 4: make it real

| ID | Ready after | Working title | Answer this first | Status |
|---|---|---|---|---|
| M067 | U19 | Why old results must remember old rules | When did a changed rule make an old result confusing? | idea |
| M068 | U19 | Settings as data that can grow | What will you regret about the format? | idea |
| M069 | U20 | A program that writes SQL, safely | Which hostile input came closest? | idea |
| M070 | U20 | One rule, two SQL dialects | Where did the same words mean different things? | idea |
| M071 | U20 | Random tests found the rule I got wrong | What input broke it? | idea |
| M072 | U20 | Rounding half up, or half to even? | Did both databases agree on 1.005? | idea |
| M073 | U20 | Time zones: one name is not enough | Which zone name failed, and where? | idea |
| M074 | U21 | A job queue in PostgreSQL, without a broker | What did you not have to install? | idea |
| M075 | U21 | Killing my own program at every step | Which step left a mess? | idea |
| M076 | U21 | Cancel means cancel in the database too | What was still running, and what did it cost? | idea |
| M077 | U21 | State machines without the theory | Which transition did you ban? | idea |
| M078 | U22 | Weeks that end on Saturday in two databases | What does each database think a week is? | idea |
| M079 | U22 | The late row: ordered Saturday, loaded Monday | How would you have found it by hand? | idea |
| M080 | U22 | Rows with no date still count | How many did your data have? | idea |
| M081 | U22 | Do not trust first day of week settings | What changed when the setting changed? | idea |
| M082 | U23 | Proving a copy is exact | What would convince an auditor? | idea |
| M083 | U23 | Duplicate keys: stop, do not guess | What would a guess have reported? | idea |
| M084 | U23 | Comparing a million rows in little memory | What was the peak, and what caused it? | idea |
| M085 | U24 | Showing live values next to an old result | When did they differ for you? | idea |
| M086 | U24 | A CSV export can carry an attack | What did the spreadsheet do with your test cell? | idea |
| M087 | U25 | The first real wrong total I traced | How long did it take, press by press? | idea |
| M088 | U25 | Fast drill-through needs the right filter | What did the query plan show? | idea |
| M089 | U26 | Storing less on purpose | What do you lose by not keeping values? | idea |
| M090 | U27 | One query for a whole home page | What did the first version run? | idea |

## Phase 5: harden and launch

| ID | Ready after | Working title | Answer this first | Status |
|---|---|---|---|---|
| M091 | U28 | Five planted errors, checked every night | Which one did the suite miss at first? | idea |
| M092 | U28 | A nightly test nobody reads is not a test | How would you know it had stopped running? | idea |
| M093 | U29 | My comparison tool, measured | Did it meet five minutes and 400 MB? | idea |
| M094 | U29 | DuckDB or plain Rust: deciding with numbers | Which numbers decided it? | idea |
| M095 | U30 | Attacking my own tool for a weekend | What did you find? | idea |
| M096 | U30 | A security checklist for a one-person product | Which item did you skip, and why? | idea |
| M097 | U31 | A keyboard, a phone and a screen reader | What did you only notice on a phone? | idea |
| M098 | U32 | Eight months, evenings only: what I shipped | Planned against real: hours, units, dates? | idea |
| M099 | U32 | What Rust cost me and what it gave back | Would you choose it again for this? | idea |
| M100 | U32 | A README and a video for people with two minutes | What did you cut from the first version? | idea |
