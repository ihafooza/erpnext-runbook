# Incident response

## The first five minutes

Do not start with the database. Work outward from the thing that is actually broken.

### 1. Is it the site, the network, or the app?

```bash
curl -I https://erp.example.com
curl -fsS https://erp.example.com/api/method/ping
systemctl status nginx
supervisorctl status | grep frappe
```

- **No response at all** → network, DNS, nginx, or the server is down
- **502 / 504** → nginx is up, the bench is not
- **500** → the app is running and raising. Go to the log.
- **200 but the page is blank** → an asset build problem, not a server problem

### 2. Read the actual error

```bash
tail -100 ~/frappe-bench-v15/logs/web.log
tail -50 ~/frappe-bench-v15/logs/worker.log
```

The traceback names the file and the line. Everything after that is mechanical.

### 3. Was anything changed?

The honest first question. Check, in order:

```bash
cd apps && git status --short          # uncommitted changes
ls -lt */                         # anything modified in the last hour
supervisorctl status              # what restarted and when
```

Most 500s on a bench that was fine an hour ago are a plugin or app that was just enabled.

## The failure modes and what they look like

### Site returns 500 for everyone

A custom app that fails to import. Disable it without touching the others:

```bash
bench --site site.local set-config --add disable_apps '["my_custom_app"]' --parse
bench --site site.local clear-cache && bench restart
```

### Site is slow, not down

Usually a report or a list view with a query that lost its index, or a background job holding a table lock.

```bash
bench --site site.local doctor     # MariaDB process list and slow queries
```

If one query is holding everything, kill the connection rather than restarting the bench — a restart rolls back the transaction but does not stop the query from being retried immediately.

### Orders or syncs stopped, site fine

The integration is failing silently. Check the last-success timestamp, then authenticate by hand:

```bash
curl -i -H "Authorization: token <key>:<secret>" https://erp.example.com/api/method/ping
```

A 401 here means the key was rotated or the user was disabled. That failure is invisible in the UI, which is exactly why it needs its own alert.

### Disk full

```bash
df -h
du -sh ~/frappe-bench-v15/logs ~/frappe-bench-v15/sites/*/private/backups
```

Old backups and logs are almost always the culprit. Clear them, then fix the retention so it does not come back.

## After

Write down, in the same hour: what broke, what you changed, what you checked, and what you would check first next time. An incident without a note is an incident you will have again.

## The rule

Fix the cause, not the symptom. Restarting the bench makes the 500 go away and teaches you nothing; the app that failed to import will fail again on the next restart.
