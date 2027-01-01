# Bench cheatsheet

The commands that cover almost everything.

## Everyday

```bash
bench --site site.local clear-cache          # after any config or CSS change
bench restart                                # after any Python change
bench --site site.local migrate              # after pulling a schema change
bench build                                  # after any JS/CSS asset change
bench --site site.local console              # an interactive shell with frappe loaded
```

## Looking at things

```bash
bench --site site.local doctor               # MariaDB status, slow queries, connections
bench --site site.local show-pending-jobs    # what the scheduler has queued
bench --site site.local mariadb              # a SQL prompt on the right database
bench --site site.local backup --with-files  # before anything risky
tail -f logs/web.log                         # the log you will actually need
```

## Configuration

```bash
bench --site site.local set-config developer_mode 1
bench --site site.local set-config --add disable_apps '["broken_app"]' --parse
bench --site site.local set-config --remove disable_apps
bench --site site.local get-config scheduler_enabled
```

`site_config.json` is the source of truth; these commands edit it safely.

## Running code without the UI

```bash
bench --site site.local execute frappe.utils.now
bench --site site.local execute my_app.api.my_method --kwargs '{"arg": "value"}'
bench --site site.local execute my_script.py        # a file with a `def run():`
```

This is how you test a whitelisted method without going through HTTP — and how you find out whether a failure is in the method or in the route to it.

## Users and permissions

```bash
bench --site site.local list-apps
bench --site site.local set-admin-password '<new password>'
bench --site site.local execute frappe.db.get_value --kwargs '{"doctype":"User","filters":{"name":"a@b.c"},"fieldname":"enabled"}'
```

## When something is wrong

```bash
bench --site site.local doctor
supervisorctl status
tail -100 logs/web.log
python3 -m compileall apps/my_app -q     # catch a syntax error before restarting
```

## Sites

```bash
bench new-site test.local --db-root-password '<pw>' --admin-password '<pw>'
bench --site test.local --force restore <dump> --with-public-files <files>
bench drop-site test.local --db-root-password '<pw>'
```

A throwaway site is the cheapest way to test a restore, an upgrade, or a migration you are nervous about.
