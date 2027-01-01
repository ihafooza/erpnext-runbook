# Backup and restore

## What a bench backup actually contains

```
bench --site site.local backup --with-files
```

Produces three files in `sites/site.local/private/backups/`:

| File | Contents |
|---|---|
| `*-database.sql.gz` | The MariaDB dump |
| `*-files.tar` | Public files (`sites/site.local/public/files`) |
| `*-private-files.tar` | Private files (`sites/site.local/private/files`) |

Without `--with-files` you get the database only. That is not a backup of an ERPNext site: invoices, item images and PDFs live in the files directory.

## Verify the backup, do not assume it

A backup you have not opened is a hope.

```bash
ls -lh sites/site.local/private/backups | tail -5
zcat sites/site.local/private/backups/<db>.sql.gz | head -20
tar -tf sites/site.local/private/backups/<files>.tar | head
```

The dump should start with a `-- MariaDB dump` header and contain `CREATE TABLE`. A 20-byte `.sql.gz` is an empty backup and it will fail silently on the night you need it.

## Schedule it

Cron, 02:30, and delete anything older than 14 days:

```cron
30 2 * * * cd /home/erpnext_user/frappe-bench-v15 && bench --site site.local backup --with-files >> /home/erpnext_user/backup.log 2>&1
45 2 * * * find /home/erpnext_user/frappe-bench-v15/sites/site.local/private/backups -type f -mtime +14 -delete
```

## Get a copy off the machine

A backup on the same disk as the database is not a backup. Either sync it to another host:

```bash
rsync -az --delete \
  ~/frappe-bench-v15/sites/site.local/private/backups/ \
  backup@other-host:/srv/backups/site.local/
```

or push it to object storage with `rclone`. Whichever you choose, put a check somewhere that alerts you when the newest backup is older than 36 hours — that alert catches the cron job that stopped running six weeks ago.

## Restore

**Take a backup of the current state first**, even the broken one. You will want it.

```bash
bench --site site.local --force restore \
  ~/frappe-bench-v15/sites/site.local/private/backups/20270101_023000-site_local-database.sql.gz \
  --with-public-files ~/frappe-bench-v15/sites/site.local/private/backups/20270101_023000-site_local-files.tar \
  --with-private-files ~/frappe-bench-v15/sites/site.local/private/backups/20270101_023000-site_local-private-files.tar \
  --db-root-password '<root password>'
```

`--force` drops the existing database first. Without it, the restore refuses if the site already has data.

Then:

```bash
bench --site site.local migrate
bench --site site.local clear-cache
bench restart
```

## The part nobody tests

Do a restore into a **throwaway site** once a quarter:

```bash
bench new-site restore-test.local --db-root-password '<pw>' --admin-password '<pw>'
bench --site restore-test.local --force restore <the same three files>
bench --site restore-test.local migrate
```

Log in, open a Sales Invoice, check an attachment opens. Then `bench drop-site restore-test.local`.

The first time you run a real restore should not be during an outage.

## What a backup does not cover

- **The apps directory.** `apps/` holds your custom code, and a bench backup does not include it. Keep it in git, and keep a tarball of the working copy before every upgrade.
- **`site_config.json`.** Contains the database password and API keys. Back it up separately, and never commit it.
- **The bench itself.** Python version, node version, the venv. Rebuilding those is the slow part of a disaster recovery, so write down how the server was built.
