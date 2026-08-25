# SQL Server Backup Automation Suite

A production-ready T-SQL solution for automating SQL Server backups, delivered in two separate variants depending on the target environment: **High Availability** (Always On Availability Groups) and **Standalone** (a single instance with no AG).

![Job Pipeline Architecture](docs/architecture-diagram.svg)

---

## Motivation

Any production environment that depends on a database needs a reliable backup strategy — but most hand-written backup scripts run into the same recurring problems:

- They need a manual update every time a new database is added.
- They don't distinguish between a standalone server and one that's part of an Availability Group, which leaves them exposed to duplicate backups running on more than one replica at the same time.
- They treat "no error was returned" as proof the backup succeeded, with no actual check that the file is restorable.
- They have no cleanup logic, so disk space fills up with old backup files and `msdb` keeps growing until backup-related queries start to slow down.

This project addresses exactly those four problems with a set of T-SQL scripts run as **SQL Agent Jobs**, where each job owns one clear stage of the backup lifecycle: taking the backup, verifying it, and cleaning it up once its retention window has passed.

## Why Two Separate Versions?

An **Always On Availability Group** environment needs one extra safeguard that a **Standalone** environment doesn't: confirming that the current server is actually the **Primary Replica** before it takes any backup at all. The reasoning:

> AG Backup Preference is commonly set to "Any Replica" (so a temporarily unavailable secondary doesn't cause backup failures). But that setting alone allows more than one replica to attempt a backup of the same database at the same time. Rather than relying on the AG-level setting, every job in the HA version opens with an explicit check: if this server isn't currently PRIMARY, the job stops immediately and does nothing further.

The **Standalone** version skips this step entirely, since there's no AG to check — its scripts are one step shorter per job.

Splitting the two into separate folders instead of merging everything into one script full of conditional `IF` branches means anyone opening the repo immediately knows which version fits their environment, without needing to read every line to figure out which parts apply to them.

## Architecture

The solution is built around **4 SQL Agent Jobs** per variant, plus one script that runs on demand:

| Job | Purpose | Suggested Frequency |
|---|---|---|
| **Job 1 — Setup** | Switches any database on SIMPLE recovery model to FULL, then immediately takes a Full Backup for that database only (databases already on FULL are left untouched) | On demand, not part of the daily schedule |
| **Job 2 — Full Backup** | Full backup of every online database, immediate integrity verification, deletion of files past their retention window, and cleanup of backup history in `msdb` | Weekly |
| **Job 3 — Differential Backup** | Differential backup for databases that already have a prior full backup, with the same verify-and-clean pattern | Daily |
| **Job 4 — Log Backup** | Transaction log backup for databases not on SIMPLE recovery, with the same verify-and-clean pattern | Every 15–30 minutes |

Each job is built as a sequence of SQL Agent steps, so if one step fails, the Job History shows exactly which step and which database failed — without stopping the rest of the databases from completing.

## Key Features

- **Automatic coverage of every database** — a cursor scans all online databases, so there's no manual list to update whenever a new database is created.
- **Safe in AG environments** — an explicit check step prevents duplicate backups across replicas, regardless of the AG's own "Any Replica" backup preference.
- **Resilient to partial failure** — each database is wrapped in its own `TRY/CATCH`, so one failing database doesn't stop the rest of the batch.
- **Verified, not just "completed"** — every backup is followed by `RESTORE VERIFYONLY WITH CHECKSUM`, confirming the file is actually restorable, not just that the command didn't error.
- **Storage-conscious** — `COMPRESSION` on every backup, automatic deletion of old files on disk, and a separate cleanup routine for `msdb` backup history.
- **Clear job history** — explicit `PRINT` messages per database and per step make failures easy to diagnose without extra tooling.
- **Portable by design** — every server-specific path and value is defined as a variable at the top of each script, so moving the project to a new server takes a couple of edits, not a rewrite.

## Prerequisites

- SQL Server 2016 or later (uses `COMPRESSION`, dynamic SQL, and Always On DMVs).
- `sysadmin` rights, or equivalent, to run `xp_create_subdir` / `xp_delete_file` and `sp_delete_backuphistory`.
- A backup destination (local disk or network share) reachable by the SQL Server service account with write access.
- For the HA version: databases already joined to an Availability Group. The AG Backup Preference can safely remain "Any Replica" since the project's own check step handles preventing duplicate backups.

## Repository Structure

```
SQL-Server-Backup-Automation/
├── README.md
├── LICENSE
├── docs/
│   └── architecture-diagram.svg
├── High Availability/
│   ├── Job1-Change Recovery Model from SIMPLE to FULL/
│   │   └── Step1-Change Recovery Model from SIMPLE to FULL.sql
│   ├── Job2-Full_Backup/
│   │   ├── Step1-Check-Primary-Replica.sql
│   │   ├── Step2-Full_Backup.sql
│   │   ├── Step3-Delete-Old-Backup-Files.sql
│   │   └── Step4-Cleanup-History.sql
│   ├── Job3-Diffe_Bckup/
│   │   ├── Step1-Check-Primary-Replica.sql
│   │   ├── Step2-Diffe_Backup.sql
│   │   └── Step3-Delete-Old-Backup-Files.sql
│   └── Job4-Log_Backup/
│       ├── Step1-Check-Primary-Replica.sql
│       ├── Step2-Log_Backup.sql
│       └── Step3-Delete-Old-Backup-Files.sql
└── StanAlone/
    ├── Job1-Change Recovery Model from SIMPLE to FULL/
    │   └── Step1-Change Recovery Model from SIMPLE to FULL.sql
    ├── Job2-Full_Backup/
    │   ├── Step1-Full_Backup.sql
    │   ├── Step2-Delete-Old-Backup-Files.sql
    │   └── Step3-Cleanup-History.sql
    ├── Job3-Diffe_Bckup/
    │   ├── Step1-Diffe_Backup.sql
    │   └── Step2-Delete-Old-Backup-Files.sql
    └── Job4-Log_Backup/
        ├── Step1-Log_Backup.sql
        └── Step2-Delete-Old-Backup-Files.sql
```

## Deployment

1. Open each script and update the placeholder values (e.g. `<BackupShareServer>`, `<ServerName>`) with your actual environment details.
2. Review the retention windows (7 days for physical files, 60 days for `msdb` history) and adjust them to match your business requirements or compliance policy.
3. Create the 4 SQL Agent Jobs listed in the [Architecture](#architecture) table, one job step per script, in the folder order shown.
4. Schedule them according to the suggested frequency above, or your own RPO policy.
5. Periodically test a full restore drill from the generated backup files — `RESTORE VERIFYONLY` proves the file isn't corrupt, it doesn't prove your end-to-end recovery procedure works when you actually need it.
6. Run `Job 1` only when needed (for example, after creating a new database that defaults to SIMPLE recovery and you want to switch it to FULL for point-in-time recovery).

## Known Limitations

- `master`, `model`, and `msdb` are intentionally excluded from Job 2/3/4 (they need different handling), but no job currently backs them up — consider adding a small dedicated step for system databases.
- The Primary Replica check assumes a single Availability Group per instance. If your instance hosts more than one AG, the role lookup needs a small change to join against the specific AG rather than any local AG.
- If the Full Backup job stops running for longer than the `msdb` history retention window (60 days), the Differential and Log jobs will silently stop processing the affected database once its backup history ages out — worth adding an alert if a job processes zero databases.

## Roadmap

This project is under active development. Feedback and suggestions are welcome. Planned next steps include:

- Connecting the backup metadata to **Power Automate** to generate daily reports.
- Sending an automatic email notification whenever a backup job fails.
- Ongoing improvements to the existing scripts as they get used in real environments.

## License

MIT — see [LICENSE](LICENSE).
