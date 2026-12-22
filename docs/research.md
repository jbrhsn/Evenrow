# Research notes

Checked on 22 December 2026. Mostly from search summaries of the linked pages; versions come from the crates.io API. Recheck limits before relying on them.

## Database access from Rust

| Finding | Effect on Evenrow |
|---|---|
| Microsoft's [mssql-rs](https://github.com/microsoft/mssql-rs) is active. Its protocol crate `mssql-tds` is on crates.io (0.5.0, 25 Nov 2026); the repo also holds a driver with a Tiberius-style API | First candidate for the spike |
| [tiberius-ng](https://docs.rs/crate/tiberius-ng/latest) 0.14.0 (17 Dec 2026) is a community continuation of tiberius and accepts an Entra token | Second candidate |
| The original [tiberius](https://github.com/prisma/tiberius) shows a 0.13.0 release on 25 Sep 2026 | idea.md calls it unmaintained; that may be out of date. Still not the first choice |
| The Databricks [Statement Execution API](https://docs.databricks.com/api/workspace/statementexecution) returns up to 25 MiB inline; larger results come as links to files. Results last one hour; poll at least every 15 minutes | Fetch only differing buckets, so inline is usually enough |

## Hashing

SQL Server stores `nvarchar` as UTF-16, while Databricks hashes UTF-8 bytes, so the same text gives different SHA-256 values ([example](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-16235)). Converting to `varchar` under a UTF-8 collation before [HASHBYTES](https://learn.microsoft.com/en-us/sql/t-sql/functions/hashbytes-transact-sql) should fix it. **Not yet tested**; this is the first job of the spike.

## Free tiers

| Service | Limits | Effect |
|---|---|---|
| [Databricks Free Edition](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations) | One 2X-Small warehouse, no commercial use, no account-level APIs, restricted outbound internet | Fine for building; service principals unconfirmed (Q-001) |
| [Azure SQL free offer](https://learn.microsoft.com/en-us/azure/azure-sql/database/free-offer) | 100,000 vCore seconds and 32 GB a month per database; can pause when used up | Choose auto-pause, not paid overage |
| [Render free](https://render.com/docs/free) | 512 MB memory, 0.1 CPU, sleeps after 15 idle minutes, about a minute to wake | Memory target of 400 MB; the demo must not need the backend |
| [Supabase free](https://supabase.com/docs/guides/platform/free-project-pausing) | 500 MB database; pauses after a week of low activity | Store keys, not values |
| [GitHub Actions cron](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows) | At most every 5 minutes; can be late or dropped; [stops after 60 days](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows) without activity in a public repo | Schedules need catch-up logic; avoid the top of the hour |
| [Gemini API unpaid](https://ai.google.dev/gemini-api/terms) | Input may be reviewed by people and used to improve products | Invented data only on the unpaid tier |

## Publishing

- Medium: writing that is mainly AI-generated [cannot go behind the paywall](https://help.medium.com/hc/en-us/articles/22576852947223-Artificial-Intelligence-AI-content-policy), disclosed or not. Outlining and grammar tools are fine. Write the articles yourself.
- LinkedIn: Buffer's study of over 2 million posts links [2 to 5 posts a week](https://buffer.com/resources/how-often-to-post-on-linkedin/) with better reach per post than one a week. It shows correlation, not cause.
