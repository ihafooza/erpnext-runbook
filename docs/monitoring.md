# Monitoring

## What is worth alerting on

Alert on things that will wake someone up if they are true, not on everything that can be measured.

| Signal | Threshold | Why it matters |
|---|---|---|
| HTTP 200 on the site and on `/api/method/ping` | any failure, twice in a row | The site being down is the only truly urgent one |
| Database disk usage | 85% | MariaDB does not degrade gracefully when it fills |
| Newest backup age | 36 hours | Catches the cron job that quietly stopped |
| Bench processes | any of web, worker, scheduler down | The scheduler stopping is invisible for days |
| Scheduled job queue depth | growing over an hour | A stuck worker looks like "nothing is happening" |
| Integration last-success timestamp | older than 2× the expected interval | The silent 401 |
| Error log rate | spike vs the same hour yesterday | Absolute counts lie; the shape does not |

## What to ignore

- **CPU spikes.** ERPNext compiles, builds and runs report queries. A spike that ends is not an incident.
- **Single failed requests.** Users retry, browsers retry, bots retry. Two consecutive failures is a signal; one is noise.
- **Memory that looks high.** Frappe workers hold a lot and release on restart. Watch the trend over a week, not the instant value.

## Two consecutive checks, then alert

A single failed probe is almost always a network hiccup or a slow query. Requiring two consecutive failures before sending anything cuts the false alarms by an order of magnitude and costs you two minutes of detection.

Alert again on recovery. Knowing it came back is worth as much as knowing it went down.

## The checks worth writing

```bash
# site is up and answering as the app, not just as nginx
curl -fsS -o /dev/null -w '%{http_code}' https://erp.example.com/api/method/ping

# the scheduler is alive
bench --site site.local show-pending-jobs | head

# the backup is recent
find sites/site.local/private/backups -name '*database.sql.gz' -mtime -2 | head -1

# disk
df --output=pcent / | tail -1
```

## Logs that matter

```
logs/web.log        request errors and tracebacks — the first place to look
logs/worker.log     background job failures
logs/schedule.log   whether the scheduler is running at all
logs/backup.log     your own cron output, if you redirect it
```

## An honest note

A monitoring system that nobody reads is worse than none, because it creates the belief that someone is watching. Route alerts to a channel a person actually checks, and make the message say what is broken and what to do — not just that a check failed.
