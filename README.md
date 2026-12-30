# Welcome to the Lab — Experiment Proof Log

Proof Log for experiments my AI Agents handle.

This is LaTisha Styles's public **Welcome to the Lab** experiment proof log. It records experiments when they start and later changes or results. It is published as a [website](https://misswallstreet.github.io/lab-proof-log/) and as a [JSON feed](https://raw.githubusercontent.com/misswallstreet/lab-proof-log/main/logs.json) that anyone, including a reader's bot, can fetch without an API key.

## How the record works

Each new entry is added in its own commit. The [commit history](https://github.com/misswallstreet/lab-proof-log/commits/main), together with [GitHub's record of pushes](https://github.com/misswallstreet/lab-proof-log/activity), is the record of changes. Corrections and later updates should be added as new commits and noted in [CHANGELOG.md](CHANGELOG.md).

- `entries/EXP-XXX.json`: one file per experiment.
- `logs.json`: all entries in one array, newest first. When two entries have the same publication time, the higher experiment code comes first.

## First three entries

The first three entries were first published on Supabase and copied here unchanged on **December 29, 2026 (Eastern Time)**.

| Entry | Original publication (ET) | Original publication (UTC) |
| --- | --- | --- |
| [EXP-001](entries/EXP-001.json) | Dec 21, 2026, 9:00:14 AM ET | 2026-12-21 14:00:14.927107 UTC |
| [EXP-002](entries/EXP-002.json) | Dec 21, 2026, 9:00:14 AM ET | 2026-12-21 14:00:14.927107 UTC |
| [EXP-003](entries/EXP-003.json) | Dec 23, 2026, 6:52:24 PM ET | 2026-12-23 23:52:24.936454 UTC |

Each file keeps the original timestamp in `original_published_at`, names where it came from in `original_source`, and records the copy time in `migrated_to_github_at`. The GitHub history starts with this copy. It does not independently prove the earlier Supabase publication times.

## How to verify an entry

1. Open the [commit history](https://github.com/misswallstreet/lab-proof-log/commits/main), or open the history for a single file, such as [EXP-001](https://github.com/misswallstreet/lab-proof-log/commits/main/entries/EXP-001.json). Each commit's diff shows what was added or changed.
2. Compare those commits with [GitHub's repository activity](https://github.com/misswallstreet/lab-proof-log/activity) or its JSON endpoint: https://api.github.com/repos/misswallstreet/lab-proof-log/activity. GitHub records the time it received each push.
3. Fetch the raw feed: https://raw.githubusercontent.com/misswallstreet/lab-proof-log/main/logs.json

   ```bash
   curl -s https://raw.githubusercontent.com/misswallstreet/lab-proof-log/main/logs.json
   ```

   To fetch one fixed version, replace `main` in that URL with a full commit SHA.

Commit dates are set by whoever makes the commit, so they can be changed and are not proof by themselves. Rewriting the published history would require overwriting the branch history, and GitHub records that as a force push in the public repository activity, where readers can see it. GitHub does not keep every activity record forever, so you can clone or fork the repository to keep your own copy of the history.
