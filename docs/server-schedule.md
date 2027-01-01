# Server schedule

Everything that runs automatically on the server, in German time.

- **Winter** is UTC+1, **summer** is UTC+2. The server runs on UTC, so most jobs move one hour later in summer. Mealie's and Paperless's own tasks stay at the same German time.
- Backup messages in Telegram show UTC.
- **Should take** comes from real runs up to 2027-01-01. "Not recorded" means the server keeps no run time for that task.

## Daily and weekly

| Winter | Summer | What happens | Should take | Longest so far | Effect on apps |
| --- | --- | --- | --- | --- | --- |
| 03:00 | 04:00 | Backup: ExcaliDash | 3–6 s | 6 s | ExcaliDash offline for about 3 s |
| 03:10 | 04:10 | Backup: Mealie | 7–9 s | 9 s | Mealie offline for about 10 s |
| 03:20 | 04:20 | Backup: Paperless database | 2–3 s | 3 s | None |
| 03:30 | 04:30 | Backup: Paperless documents | 10–11 s, longer with more documents | 11 s | Paperless offline for about 25 s |
| 03:40 | 04:40 | Backup: Dokploy | 2–3 s | 3 s | None |
| 06:00 | 07:00 | System: restart, only if an update needs it | 1–2 min (estimate) | – | Everything offline |


## When to take a closer look

- **Fewer than five Telegram messages** by 03:45 in winter or 04:45 in summer: a backup failed or the server was down.
- **An app is still offline** five minutes after its backup or a restart.
- **A backup suddenly takes several times longer** without new data in the app.
