# supabase-keepalive

This job stops free-tier Supabase projects from pausing.

Supabase pauses a free-tier project after 7 days without database activity. This job
connects to each project every day and does a small write, read and delete. That activity
resets the 7-day timer.

One repo can keep any number of projects active. The projects can be in different Supabase
accounts.

## Summary — setup

**Add a project:**

1. Copy the project's **Transaction pooler** connection string from the Supabase dashboard.
2. Add it as a GitHub secret named `SUPABASE_DB_URL_<PROJECT>`.
3. Add one line for that secret to the `env:` block in `.github/workflows/keepalive.yml`.
4. Add one entry for the project to `projects.json`.
5. Run `npm run check`.
6. Commit and push.
7. Start a manual run and make sure that the project shows `OK`.

Do the steps in this order. Each step is explained in [Add a project](#add-a-project).

**Decisions — use these values:**

| Decision | Recommendation | Reason |
|---|---|---|
| Schedule | Daily, `17 6 * * *` (06:17 UTC) | GitHub can delay or drop a scheduled run. Daily gives 6 spare days before a pause. |
| Connection type | Transaction pooler, port 6543 | GitHub Actions has IPv4 only. The direct connection is IPv6 only. |
| IPv4 add-on | Do not buy it | The pooler already works over IPv4. |
| `sampleTables` | `[]` (empty) | The repo is public. Row counts appear in logs that anyone can read. |
| Repo visibility | Public | Public repos get unlimited Actions minutes. The repo holds no secrets. |
| Failure alerts | Set `HEALTHCHECK_PING_URL` | It is the only alert that works when GitHub does not start the job. |
| Daily email | Set it up | It shows every project's status each day. It is optional. |

## How it works

For each project, each run does these steps:

1. **Set up.** Create the `keepalive` schema and the `keepalive.heartbeat` table, if they do
   not exist. The job never touches app data.
2. **Write.** Insert one heartbeat row.
3. **Read.** Count the heartbeat rows. Optionally, count the rows in the tables in
   `sampleTables`.
4. **Delete.** Delete heartbeat rows that are older than 30 days.

A deploy does not reset the timer. Only database activity does.

The job connects through the **Transaction pooler**. It uses `prepare: false`, which the
pooler requires.

If one project fails, the job still does the other projects. The run then fails, so that
you can see the problem.

## Add a project

The order of the steps is important. If `projects.json` lists a project that has no secret,
the run fails.

### Step 1 — Get the connection string

1. Open the project in the [Supabase dashboard](https://supabase.com/dashboard).
2. Click **Connect** in the top bar.
3. Set **Connection method** to **Transaction pooler**.
4. Set **Type** to **URI**.
5. Copy the string. It looks like this:
   ```
   postgresql://postgres.<ref>:[YOUR-PASSWORD]@aws-<n>-<region>.pooler.supabase.com:6543/postgres
   ```
6. Replace `[YOUR-PASSWORD]` with the database password. Remove the brackets too.
7. If the password contains `#`, `/`, `?` or `%`, percent-encode those characters. Do not
   encode other characters. See [the four characters](TROUBLESHOOTING.md#password-encoding--the-four-characters).

Check the string:

- It must contain `pooler.supabase.com`.
- It must not contain `db.<ref>.supabase.co`. That is the direct connection, and it fails
  in GitHub Actions.

The dashboard shows a banner that says the pooler uses IPv6. Ignore it. Do not buy the IPv4
add-on. See [TROUBLESHOOTING.md](TROUBLESHOOTING.md#ipv4-vs-ipv6--ignore-the-dashboard-banner).

**Optional: test the string on your computer.**

1. Copy `.env.example` to `.env.local`.
2. Add the line `SUPABASE_DB_URL_MY_PROJECT=<connection string>` to `.env.local`.
3. Check the structure. This does not show the password:
   ```bash
   npm run inspect SUPABASE_DB_URL_MY_PROJECT
   ```
4. Test a real connection:
   ```bash
   npm run keepalive:local
   ```

Never commit `.env.local`.

### Step 2 — Add the secret

Run this command:

```bash
gh secret set SUPABASE_DB_URL_MY_PROJECT --repo techsilon-ops/supabase-keepalive
```

Paste the connection string when the command asks for it.

Run this command in a normal terminal window. If the command does not ask for the value,
it saves an empty secret. This occurs in a shell that cannot ask for input, for example
the `!` prefix in Claude Code.

- Name the secret `SUPABASE_DB_URL_<PROJECT>`, in uppercase.
- Do not put the connection string on the command line.
- Do not pipe it.
- Do not put it in PowerShell double quotes. PowerShell changes the text after a `$`.

You can also use the web page: **Settings → Secrets and variables → Actions → New
repository secret**.

### Step 3 — Give the secret to the job

Add one line to the `env:` block of the *Ping all projects* step in
`.github/workflows/keepalive.yml`:

```yaml
SUPABASE_DB_URL_MY_PROJECT: ${{ secrets.SUPABASE_DB_URL_MY_PROJECT }}
```

Do not replace these lines with `SECRETS_JSON: ${{ toJSON(secrets) }}`. GitHub then blocks
the run. No job starts, and no log or email is sent. This stopped the job for 3 days in
September 2026.

### Step 4 — Add the project to `projects.json`

```json
{
  "label": "my-project",
  "envVar": "SUPABASE_DB_URL_MY_PROJECT",
  "sampleTables": []
}
```

- **`label`** — the name that the logs and the email show. Example: `sideproject-prod`.
- **`envVar`** — the secret name from Step 2. It must be an exact match.
- **`sampleTables`** — keep it `[]`. To count rows in an app table, add its full name, for
  example `"public.profiles"`. Anyone can read the counts in the logs.
- **`enabled`** — optional. Set `"enabled": false` to stop pinging a project but keep its
  entry.

### Step 5 — Check, commit and push

1. Run the offline check:
   ```bash
   npm run check
   ```
2. Commit the changes.
3. Get the latest bot commits:
   ```bash
   git pull --rebase origin main
   ```
4. Push.

### Step 6 — Do a real run

1. Start a run:
   ```bash
   gh workflow run keepalive.yml --repo techsilon-ops/supabase-keepalive
   ```
2. Wait for the run to end. Then look at the result:
   ```bash
   gh run list --repo techsilon-ops/supabase-keepalive --limit 1
   ```
3. Make sure that the result is `success`.
4. Make sure that the log shows `OK my-project: wrote #…` for the new project.

`npm run check` does not connect to the projects. Only a real run proves that a project
works.

## Schedule

The job runs every day at 06:17 UTC (`cron: '17 6 * * *'`). You can also start it
manually.

**Recommendation: keep the daily schedule.** GitHub often starts scheduled runs hours late,
and sometimes it does not start them. A daily run leaves 6 spare days before a project
pauses.

GitHub turns off the schedule of a public repo that has no activity for 60 days. To prevent
this, each run commits a small heartbeat file. That step has `if: always()`. Do not remove
it. Without it, one bad connection string can turn off the schedule for all projects.

**Public repo:** this repo is public. Public repos get unlimited Actions minutes. The repo
holds no secrets. Two rules apply:

- Use only the `schedule` and `workflow_dispatch` triggers. Never add `pull_request`. A pull
  request from a fork could then get the secrets.
- Keep `sampleTables` empty for business data. Anyone can read the logs.

## Alerts

There are three ways that a problem gets to you:

1. **Failure issue.** If a run fails, the job opens a GitHub issue with the label
   `keepalive-failure`. If the issue is already open, the job adds a comment. The next good
   run closes the issue.
2. **Dead man's switch.** After each good run, the job pings healthchecks.io. If no ping
   arrives for about 30 hours, healthchecks.io sends an alert. This is the only alert that
   works when GitHub does not start the job at all. The ping URL is in the
   `HEALTHCHECK_PING_URL` secret. If the secret is not set, the log says so.
3. **Daily email.** See the next section.

Do not remove the first two. GitHub's own failure emails did not get attention during an
18-day outage.

## Daily email

After each run, the job sends one email to `REPORT_EMAIL_TO`. The email shows:

- A one-line result. On a good day: "Normal day: nothing needs your attention".
- Each project, its last heartbeat, and the date it would pause if pings stopped
  ("Safe until").
- The error for each failed project, in red.

The email is optional. If Resend fails, the run does not fail.

To set it up:

1. Add the Resend API key. Paste the key when the command asks for it:
   ```bash
   gh secret set RESEND_API_KEY --repo techsilon-ops/supabase-keepalive
   ```
2. Set the address that gets the email:
   ```bash
   gh variable set REPORT_EMAIL_TO --repo techsilon-ops/supabase-keepalive --body "admin@techsilon.com"
   ```
3. Set the sender:
   ```bash
   gh variable set REPORT_EMAIL_FROM --repo techsilon-ops/supabase-keepalive --body "Techsilon Keepalive <keepalive@updates.techsilon.com>"
   ```

The Resend key must be able to send from `updates.techsilon.com`. Until all three values
exist, the step logs "not configured" and does nothing.

To see the email design on your computer, run `npm run email:preview`. It writes HTML files
to `test-results/email-preview/`.

## Test it

- **In GitHub:** Actions tab → *supabase-keepalive* → **Run workflow**. The log must show
  `OK <project>: wrote #… heartbeats=… pruned=… samples=…` for each project.
- **On your computer:** copy `.env.example` to `.env.local`. Add the connection strings.
  Run `npm run keepalive:local`.
- **In Supabase:** run this query in the SQL editor:
  ```sql
  select * from keepalive.heartbeat order by ran_at desc limit 5;
  ```

## Work on this repo

- **[CLAUDE.md](CLAUDE.md)** — rules, known problems, and when work is done. Read it before
  you change anything. `npm run check` must pass before each commit.
- **[tasks/NEXT_PRIORITIES.md](tasks/NEXT_PRIORITIES.md)** — current status and next work.

## When something breaks

Read **[TROUBLESHOOTING.md](TROUBLESHOOTING.md)**. It has:

- A table of error messages, their causes and their fixes.
- The password encoding rules.
- The IPv4 and IPv6 facts.
- The two ways that this job stopped without an alert, and how to find them.

## Registered projects

[`projects.json`](projects.json) is the only list of projects. Do not copy the list into
other files.

To see which secrets exist:

```bash
gh secret list --repo techsilon-ops/supabase-keepalive
```
