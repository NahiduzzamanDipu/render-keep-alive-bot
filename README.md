# Render Keep-Alive Bot

A small GitHub Actions workflow that sends an HTTP GET to a Render-hosted app on a 10-minute schedule, to reduce cold starts on Render's free plan.

**This is a best-effort workaround, not an uptime guarantee.** GitHub often delays or skips scheduled runs, sometimes for hours. Render's free plan sleeps a service after about 15 minutes without traffic, so the app will still sleep whenever GitHub leaves a gap longer than that.

## Repository contents

```text
render-keep-alive-bot/
├── .github/
│   └── workflows/
│       └── keep-alive.yml
├── LICENSE
└── README.md
```

## What each run does

- Sends a GET to `TARGET_URL` + `HEALTH_PATH` and follows HTTPS redirects.
- Allows 60 seconds per attempt, and retries up to 2 times with a 20-second wait between attempts.
- Logs the HTTP status, response time and curl exit code of every attempt, then `SUCCESS` or `FAILURE`.
- Exits 0 on a final HTTP 2xx response, and 1 otherwise.
- Never overlaps another run: a concurrency group makes a second run wait.

The default path is `/healthz`. In this Django app it returns `ok` without a login or a database query. Set `HEALTH_PATH` to `/` to request the homepage instead.

## Setup

These steps recreate the repository from scratch with [GitHub CLI](https://cli.github.com/). Replace `OWNER` with your GitHub username.

1. In a folder containing the files above, create the repository and push:

   ```sh
   git init -b main
   git add .
   git commit -m "Add Render keep-alive workflow"
   gh repo create OWNER/render-keep-alive-bot --private --source . --push
   ```

   Read [Actions minutes](#actions-minutes) before choosing `--private` or `--public`.

2. Add the repository variable:

   ```sh
   gh variable set TARGET_URL --repo OWNER/render-keep-alive-bot --body "https://shonali-shopno.onrender.com/"
   ```

   On the website: **Settings → Secrets and variables → Actions → Variables → New repository variable**.

   | Name | Required | Value |
   | --- | --- | --- |
   | `TARGET_URL` | Yes | `https://shonali-shopno.onrender.com/` |
   | `HEALTH_PATH` | No | Defaults to `/healthz` |

   Use the site's base URL. It appears in the run logs, so never put credentials in it. The workflow needs no secrets.

3. Open the **Actions** tab and enable workflows if GitHub asks. The schedule runs only from the default branch.

4. Test it:

   ```sh
   gh workflow run keep-alive.yml --repo OWNER/render-keep-alive-bot
   gh run list --repo OWNER/render-keep-alive-bot
   ```

   On the website: **Actions → Render keep-alive → Run workflow**.

5. Confirm the schedule is enabled. The workflow should be listed as `active`, and runs with the `schedule` event should appear over time:

   ```sh
   gh workflow list --all --repo OWNER/render-keep-alive-bot
   gh run list --event schedule --repo OWNER/render-keep-alive-bot
   ```

## Actions minutes

GitHub rounds each job up to a full minute. A run every 10 minutes is up to about 4,320 runs, so at least 4,320 minutes, in a 30-day month.

- **Private repository:** GitHub Free includes 2,000 minutes a month, shared by all your private repositories. If every scheduled run fires, the allowance runs out in about two weeks, and workflows in your other private repositories stop too.
- **Public repository:** standard runners are free. The workflow, the target URL and the run logs become visible to everyone. GitHub also disables schedules in public repositories after 60 days without repository activity; re-enable the workflow from the **Actions** tab.

To stay private within the allowance, use a longer interval. `*/30 * * * *` uses about 1,440 minutes, but is too infrequent to prevent sleeping.

## Troubleshooting

| Symptom | Meaning |
| --- | --- |
| `Set the TARGET_URL repository variable` | The variable is missing or does not start with `https://`. |
| HTTP 502 or 503, then success | The service was asleep and started during the retries. |
| HTTP 404 | `HEALTH_PATH` does not exist in the app. |
| Status 000 | Connection error or 60-second timeout. |
| No scheduled runs | GitHub is delaying or skipping them, the workflow is disabled, or the minutes are used up. |

To pause the bot, run `gh workflow disable keep-alive.yml --repo OWNER/render-keep-alive-bot`.
