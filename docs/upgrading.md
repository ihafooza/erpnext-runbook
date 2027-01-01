# Upgrading

## Before anything

```bash
bench --site site.local backup --with-files
cd apps && tar czf ~/apps-before-upgrade-$(date +%F).tar.gz */
```

The second one matters more than the first. A bench backup does not include your custom apps, and a failed upgrade usually breaks an app, not the database.

## The upgrade

```bash
cd ~/frappe-bench-v15
bench update --reset
```

`--reset` stashes local changes in every app and resets to the remote branch. If you have uncommitted work in a custom app, commit it first — `--reset` will throw it away.

To upgrade a single app without touching the rest:

```bash
bench update --apps my_custom_app --reset
```

## Order matters

Frappe and ERPNext move together. A custom app written against v15 will usually survive a minor bump and will usually break on a major one. If you maintain one:

1. Upgrade frappe and erpnext first
2. Run `bench --site site.local migrate`
3. Only then upgrade the custom app
4. Run `bench build` and `bench restart`

## The failure you will hit

A syntax error or a bad import in a custom app does not fail the upgrade — it fails the **restart**, and then every request returns a 500. The site looks completely dead.

Find it before restarting:

```bash
python3 -m compileall apps/my_custom_app -q
```

And if it is already down:

```bash
# what actually broke
tail -100 ~/frappe-bench-v15/logs/web.log
# disable the offending app on this site
bench --site site.local set-config --add disable_apps '["my_custom_app"]' --parse
bench --site site.local clear-cache
bench restart
```

Re-enable with `bench --site site.local set-config --remove disable_apps` once the app imports cleanly.

## After the upgrade

```bash
bench --site site.local migrate
bench build
bench --site site.local clear-cache
bench restart
```

Then check, in this order:

- The site loads as a logged-in user and as a guest
- One list view renders and one document opens
- A scheduled job ran (look at `bench --site site.local show-pending-jobs`)
- The integrations still authenticate — an upgrade that rotates a signing key shows up here, not in the UI

## Rolling back

There is no `bench downgrade`. The real options are:

```bash
bench --site site.local --force restore <the backup you took>
cd apps && tar xzf ~/apps-before-upgrade-$(date +%F).tar.gz
bench restart
```

Which is why the two commands at the top of this page are not optional.
