# Supabase Keep-Alive + Backup to Google Drive

Stop a free-tier Supabase project from being paused for inactivity, and keep an encrypted, off-site backup of its database — on a schedule, for free, with a single GitHub Actions workflow.

A GitHub Actions workflow that, every 3 days:
1. Pings the Supabase database (prevents the project from being paused after 7 days of inactivity)
2. Runs a full `pg_dump` of the database
3. Encrypts the dump with GPG (AES-256, password-based)
4. Uploads the encrypted backup to Google Drive via rclone
5. Rotates the backups: keeps only the last 30

On top of that, the workflow **keeps itself alive**: every ~45 days it makes an empty commit so GitHub does not disable the scheduled cron after 60 days of repository inactivity. Without it, after 60 days the Supabase pings would stop and the project would be paused within a week (see the **Avoiding auto-disable** section below).

---

## Why you'd want this

Supabase's free tier **pauses a project after 7 days of inactivity** — "inactivity" meaning no requests reach the database. Plenty of healthy projects simply don't get traffic every day, and once a project is paused the next request fails (or hits a slow cold start) until you manually resume it from the dashboard.

That's especially annoying for **personal, low-traffic projects whose database holds data you don't want to lose**. A concrete example is **Open Brain** — a modified version of [OB1](https://github.com/NateBJones-Projects/OB1) by Nate B. Jones — a personal "second brain" MCP server: it stores your captured thoughts, their embeddings and metadata in Supabase (Postgres + `pgvector`). You might go several days without capturing or searching anything — on the free tier that's enough for Supabase to pause the project, so the next time your AI client calls the server it's down. And since your *entire* note history lives in that one database, losing it means losing the whole second brain.

This workflow fixes both problems in one scheduled run:

- **Keep-alive** — a trivial `SELECT NOW()` every 3 days counts as activity, so Supabase never pauses the project. Three days leaves a wide margin under the 7-day limit, even when GitHub delays a scheduled run.
- **Off-site backup** — the same run takes a full, GPG-encrypted `pg_dump` and ships it to Google Drive, so even if the project is deleted, corrupted, or locked behind a billing problem, your data is recoverable.

Everything runs on the GitHub Actions free tier: no server to maintain, nothing to pay for.

---

## Repository layout

Place the workflow file here:

```
.github/
  workflows/
    supabase-keepalive-backup.yml
```

---

## Setup — 5 steps

### 1. Get your Supabase connection string

From the Supabase dashboard → **Settings** → **Database** → **Connection string** section.

**Important:** use the **Session pooler** string (not the "Direct connection"), because GitHub Actions does not guarantee IPv6 connectivity and Supabase's direct connection is IPv6-only on the free plan. The pooler, on the other hand, answers over IPv4.

Typical format:
```
postgres://postgres.PROJECTREF:PASSWORD@aws-0-REGION.pooler.supabase.com:5432/postgres
```

Replace `[YOUR-PASSWORD]` with your database password (the one you set when creating the project; if you don't remember it, you can reset it from the same panel).

> **Watch out for special characters in the password.** If the password contains `@`, `#`, `%` or other characters reserved in URLs, the connection string will be malformed and the connection will fail. The simplest fix is to use a password without special characters (letters and digits only). Alternatively, you can URL-encode the problematic character (e.g. `@` → `%40`, `#` → `%23`).

Test it locally before moving on:
```bash
psql "postgres://postgres.xxx:yyy@aws-0-zzz.pooler.supabase.com:5432/postgres" -c "SELECT 1;"
```

### 2. Configure rclone for Google Drive (on your machine, once)

Install rclone:
- macOS: `brew install rclone`
- Windows: `winget install Rclone.Rclone`
- Linux: `curl https://rclone.org/install.sh | sudo bash`

Then start the interactive configuration:
```bash
rclone config
```

Answer as follows:
- `n` (new remote)
- Name: **`gdrive`** ← use exactly this name, the workflow expects it
- Storage: look for `drive` in the list (Google Drive)
- `client_id` / `client_secret`: leave empty (press Enter)
- Scope: `1` (full access)
- Service account: leave empty
- Edit advanced config: `n`
- Use web browser to automatically authenticate: `y`
- The browser will open: log in with your Google account and authorize
- Shared drive: `n` (unless you want to use a Google Workspace shared drive)
- Is this OK: `y`
- Quit: `q`

Check that it works:
```bash
rclone lsd gdrive:
```

### 3. Encode `rclone.conf` in base64

The file is here:
- macOS/Linux: `~/.config/rclone/rclone.conf`
- Windows: `%APPDATA%\rclone\rclone.conf`

Encode it in base64 (single line):

**macOS/Linux:**
```bash
base64 -w 0 ~/.config/rclone/rclone.conf
# macOS doesn't have -w, use:
base64 -i ~/.config/rclone/rclone.conf | tr -d '\n'
```

**Windows PowerShell:**
```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("$env:APPDATA\rclone\rclone.conf"))
```

Copy the output (a long string).

### 4. Configure the secrets on GitHub

In your repo: **Settings** → **Secrets and variables** → **Actions** → **New repository secret**.

Create these three secrets:

| Name | Value |
|------|-------|
| `SUPABASE_DB_URL` | The session pooler connection string (step 1) |
| `RCLONE_CONF_B64` | The base64 of `rclone.conf` (step 3) |
| `BACKUP_PASSPHRASE` | A strong password to encrypt the backups (generate it with a password manager, at least 25 characters) |

**Save the `BACKUP_PASSPHRASE` in your password manager NOW.** Without it the backups are unusable. There is no recovery.

### 5. Commit and test

The workflow is already in the right place (`.github/workflows/supabase-keepalive-backup.yml`), so you just need to commit it:

```bash
git add .github/workflows/supabase-keepalive-backup.yml
git commit -m "Add Supabase keep-alive + encrypted backup workflow"
git push
```

Then go to **Actions** in your repo → select the workflow → **Run workflow** to run it manually right away and check that everything goes smoothly. After the first run you should see the file on Google Drive under `/Backups/Supabase/`.

---

## How to restore a backup

Download the `.gpg` file from Google Drive, then:

```bash
# 1. Decrypt
gpg --batch --passphrase "YOUR_PASSPHRASE" \
    --decrypt supabase-YYYYMMDD-HHMMSS.sql.gpg > backup.sql

# 2. Restore (to a new Supabase project or the same one)
psql "postgres://postgres.xxx:yyy@...pooler.supabase.com:5432/postgres" -f backup.sql
```

The dump uses `--clean --if-exists`, so it will drop and recreate existing objects. Restoring onto an empty database works just as well.

---

## Quick customizations

In the workflow file:

- **Frequency**: change the `cron` (`on:` section). `'17 4 */3 * *'` = every 3 days at 04:17 UTC. For every 2 days: `'17 4 */2 * *'`. Syntax reference: https://crontab.guru
- **Google Drive path**: edit `GDRIVE_PATH` (`env:` section). E.g. `"gdrive:/Personal/Backups/MyApp"`.
- **Retention**: edit `RETENTION` (`env:` section). Default 30.
- **Repo keep-alive threshold**: in the "Keep repository active" step, the `45` in `[ "$DAYS" -ge 45 ]` sets after how many days without a commit the keep-alive commit is made. Keep it under 60.

---

## Avoiding auto-disable (the 60-day rule)

GitHub **automatically disables scheduled workflows after 60 days without new commits** in the repo. The tricky part: only *commits* count. Cron runs — and even runs triggered manually with "Run workflow" — do **not** reset the counter.

For this workflow it's a double risk: if it gets disabled, the Supabase pings stop and the project is paused within 7 days.

The workflow defends itself with its last step, **Keep repository active**: once ≥ 45 days have passed since the last commit, it makes an empty commit and pushes it to the default branch, resetting the 60-day counter. The commit is made with the `GITHUB_TOKEN`, which counts as repo activity **but does not re-trigger the workflow**, so no loops are created.

For this to work, the workflow already has:
- `permissions: contents: write` (at the top of the file) — authorizes pushing the commit;
- the first step `actions/checkout@v4` — provides the repo and the credentials needed to push.

You don't have to do anything manually: every ~45 days you'll see a `chore: keepalive (avoid 60-day auto-disable)` commit appear in the history, authored by `github-actions[bot]`.

**If for any reason you find it already disabled**, re-enabling it is immediate: **Actions** tab → select the workflow → **Enable workflow**, or from the terminal `gh workflow enable "Supabase Keep-Alive + Backup"`. This also restarts the 60-day window.

---

## Troubleshooting

**`pg_dump: error: server version mismatch`**
The Ubuntu runner already has a preinstalled version of `pg_dump` that takes precedence. The workflow works around this by using the full path `/usr/lib/postgresql/17/bin/pg_dump`. If Supabase upgrades to PostgreSQL 18, you'll need to change both the package (`postgresql-client-17` → `postgresql-client-18`) and the path in the workflow (`/usr/lib/postgresql/17/` → `/usr/lib/postgresql/18/`).

**`FATAL: Tenant or user not found`**
You're probably using the "Direct connection" string instead of the "Session pooler". Grab the correct string from the dashboard.

**`could not translate host name "RpbP7P3@aws-..."` or a similar error in the keep-alive**
The database password contains a special character (typically `@`) that breaks URL parsing. Reset the Supabase password using only letters and digits, then update the `SUPABASE_DB_URL` secret on GitHub.

**`rclone: Failed to create file system: couldn't find...`**
The `RCLONE_CONF_B64` secret isn't encoded correctly, or the remote isn't named `gdrive`. Double-check steps 2/3.

**The workflow started hours late**
Normal for GitHub Actions cron during load spikes: scheduled times aren't guaranteed. That's why we run every 3 days instead of every 6 — there's slack.

**Google Drive says "quota exceeded"**
Google Drive gives you 15 GB for free (shared with Gmail and Google Photos). If the quota runs out, lower `RETENTION` or limit the dump to specific schemas with `--schema=public` in the `pg_dump` command.

**The "Keep repository active" step fails with `403` / `Permission denied` / `unable to push`**
The `GITHUB_TOKEN` doesn't have write permission. Make sure the workflow contains the `permissions: contents: write` block (it already does) and, at the repo level, that **Settings → Actions → General → Workflow permissions** is set to *Read and write permissions* (or that no organization policy blocks writes).

---

## What this workflow does NOT cover

- **Supabase Storage** (user-uploaded files): `pg_dump` only saves the Postgres database, not the files in Storage. If you use Storage significantly, you'll need a second job that downloads the bucket (via the `supabase` CLI or the S3-compatible API).
- **Edge Functions code**: it should already be in git, no need to back it up.
- **Auth users from other providers**: users live in the `auth.*` tables of the database, so they're in the dump. Fine.

---

## License

Released under the [Functional Source License (FSL-1.1-MIT)](LICENSE.md) — © 2026 Stefano Chiarelli.

You may freely use, modify and redistribute it for any purpose **except a "Competing Use"** (reselling it, or offering it as a competing commercial product or service). Internal use, education, research and professional services are allowed. Two years after each release, that version automatically becomes available under the [MIT License](https://opensource.org/license/mit).
