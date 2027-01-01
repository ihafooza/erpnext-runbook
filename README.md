# ERPNext runbook

The operational notes I actually use running ERPNext v15 in production on a self-managed Ubuntu server — backups, restores, upgrades, monitoring, incident response and hardening.

Written for the person who inherits the server, not for a certification exam. Every command here has been run on a live bench.

## Contents

| Doc | What it covers |
|---|---|
| [Backup and restore](docs/backup-and-restore.md) | Nightly backups, off-site copies, and the restore you only get one shot at |
| [Upgrading](docs/upgrading.md) | Bench update, the app order that matters, and how to back out |
| [Monitoring](docs/monitoring.md) | What to watch, what to alert on, and what to ignore |
| [Incident response](docs/incident-response.md) | The first five minutes when the site is down |
| [Security hardening](docs/security-hardening.md) | Closing the API surface without breaking the integrations |
| [Bench cheatsheet](docs/bench-cheatsheet.md) | The twenty commands that cover 95% of the work |

## The assumptions

- ERPNext v15, Frappe v15, a bench at `~/frappe-bench-v15`, a site called `site.local`
- Ubuntu server, supervisor managing the bench processes, nginx in front
- At least one custom app, because a bare ERPNext install is the easy case

Substitute your own paths and site name as you read.

## The three things that actually cause downtime

In my experience, in this order:

1. **A custom app that fails to import.** One syntax error in a hooks file takes the whole site to a 500 for every visitor. Keep a backup of the app directory, and check the syntax before you restart.
2. **A database that fills the disk.** MariaDB does not fail politely; it starts returning errors that look like application bugs.
3. **An integration that writes in a loop.** A sync job that retries without a backoff will eat CPU and connection slots until nothing else can get through.

Everything else is recoverable in an afternoon.

## License

MIT
