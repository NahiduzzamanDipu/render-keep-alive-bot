# Render Keep-Alive Bot

A small GitHub Actions workflow that sends an HTTP GET to a Render-hosted app every 10 minutes. It can help reduce idle cold starts during development and testing. It does **not** guarantee uptime: GitHub may delay or skip scheduled runs, and Render can still restart or sleep a free service.

The workflow calls the app's lightweight `/healthz` endpoint by default. In this Django app, `/healthz` returns plain-text `ok` with HTTP 200, does not require login, and does not query or change the database. Set `HEALTH_PATH=/` to check the homepage instead.

## Repository contents

```text
.github/
└── workflows/
    └── keep-alive.yml
README.md
LICENSE
```

## Setup

1. Create a new GitHub repository. Private is a good default for a personal utility repo. For example, with GitHub CLI:

   ```sh
   gh repo create NahiduzzamanDipu/render-keep-alive-bot --private
   git clone https://github.com/NahiduzzamanDipu/render-keep-alive-bot.git
   cd render-keep-alive-bot
   ```

2. Add `.github/workflows/keep-alive.yml`, `README.md`, and `LICENSE` from this project and push them to the repository's default branch:

   ```sh
   git add .
   git commit -m "Add Render keep-alive workflow"
   git push -u origin main
   ```

3. In the repository, open **Settings → Secrets and variables → Actions → Variables** and select **New repository variable**. Add:

   | Name | Value |
   | --- | --- |
   | `TARGET_URL` | `https://shonali-shopno.onrender.com/` |
   | `HEALTH_PATH` (optional) | `/healthz` |

   `HEALTH_PATH` defaults to `/healthz`; use `/` for the homepage. Do not put credentials or tokens in the URL. This workflow needs no secrets.

4. Open the **Actions** tab. If GitHub asks, enable Actions for the repository. The scheduled run uses the default branch, so keep the workflow file on that branch.

## Run and inspect

- **Manual test:** open **Actions → Render keep-alive → Run workflow**, choose the default branch, then select **Run workflow**.
- **Logs:** open the run, select the **Check Render endpoint** job, and expand **Send HTTP GET and report result**. Logs show only the final HTTP status, response time, and success/failure. The URL is omitted.
- **Automatic runs:** the workflow schedule is `*/10 * * * *` (every 10 minutes). GitHub Actions schedules are best-effort and can be delayed during busy periods. A manual run is useful for an immediate check.

## Change the interval

Edit the `cron` expression in `.github/workflows/keep-alive.yml` and push the change to the default branch. For example, `*/15 * * * *` runs every 15 minutes. GitHub scheduled workflows have a minimum practical interval of five minutes, but they are not precise timers.

The workflow uses a concurrency group so only one check for this repository can run at a time. Each request follows redirects, has a 10-second connection timeout and 25-second total timeout, and retries failures twice. HTTP 5xx responses and connection errors fail the run after retries. A successful check requires a final HTTP 2xx response.

## Limitations

- GitHub schedule timing is not guaranteed; runs may be delayed or dropped.
- This can reduce cold starts during development, but it cannot guarantee that Render remains awake or available.
- The workflow consumes GitHub Actions minutes. Check your account's current included usage and limits.
- No paid uptime service, Redis, or credentials are required.