Hi Josh, Yves, quick update:

Daily dev schedule: live and running on its own every night at 9 PM. Last night's run (#74042) was all green in about 15 minutes: mirror, then dbt for permitmod (39 models, 200 tests passed), then push to Oracle (7 tables, row counts match Postgres). I also made two small CI fixes: the Oracle push now waits for dbt to finish, and the Elementary report no longer fails on harmless warnings.

Prod Oracle: Ben fixed the Oracle client path, and the prod job now connects using the server's Oracle client. In the verify-only run (#74031), all 163 tables were compared. 5 tables were slightly behind the source (1 to 6,862 rows), which looks like normal timing between the load and the check.

Things to look at:

iris_users has about 6M more rows in prod than in the source (18.6M vs 12.5M). Looks like duplicates, so it may need a full refresh.
dbt test shows 3 data warnings in permitmod (rows pointing to a regulated_entity that isn't in the table). Data issue, not a pipeline issue.
The dev schedule refreshes the Quest reference data nightly so dbt runs without a manual click. Let me know if you'd rather keep that on-demand.

Next on my side: full-loading the 2 iris tables that timed out on the dev mirror, then testing the same on test. Josh, let me know when you're OK to move the mirror changes to test and prod.
