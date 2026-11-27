# IBM i Job Monitoring and Email Reporting

A small IBM i / AS400 CL project demonstrating job status checks, Db2 for i status logging, CSV export, and email reporting.

## Programs

| Source member | Purpose |
|---|---|
| `AJT.CLLE` | Demonstration job that sends progress messages and pauses for 60 seconds between stages. |
| `CHKACTJOB.CLLE` | Checks jobs `AJT` through `AJT5`, records ACTIVE/INACTIVE status with timestamps, exports a CSV, and emails it. |
| `CRTTBLES_A.CLLE` | Deletes the existing `MYLIB/JOB_STATUS` table (if present) and creates it again. |

## Technologies and commands

- IBM i Control Language (CL)
- Db2 for i / SQL via `RUNSQL`
- `CHKACTJOB`, `MONMSG`, `SNDPGMMSG`
- `CPYTOIMPF` for CSV export
- `SNDSMTPEMM` for email delivery

## Database table

`MYLIB/JOB_STATUS` contains:

| Column | Type |
|---|---|
| `JOB_NAME` | `CHAR(10)` |
| `STATUS` | `CHAR(8)` |
| `CHECK_TIME` | `TIMESTAMP` |

## Configuration before running

This repository contains source cleaned from an IBM i SEU listing. Listing metadata (including the originating system name `TEST400`) has been removed. The library names have been replaced with `MYLIB` as a placeholder. Update the library name, job names, email recipient, SMTP configuration, and permissions for your own IBM i environment before compiling or running.

The email recipient in `CHKACTJOB.CLLE` is intentionally set to `your.email@example.com`. Replace it with an appropriate recipient in your own environment.

## Processing flow

1. `CHKACTJOB` calls `CRTTBLES_A` to recreate the status table.
2. It checks the six named jobs (`AJT`, `AJT1`, `AJT2`, `AJT3`, `AJT4`, `AJT5`).
3. It inserts each job's ACTIVE or INACTIVE status and current timestamp.
4. It exports the table to `/TMP/JOB_STATUS.CSV`.
5. It sends the CSV file as an email attachment.

## Notes

- `DLYJOB DLY(60)` is a 60-second delay (one minute).
- The current implementation is a demonstration. Review error handling, table lifecycle, job-check behavior, and configuration before production use.
- The table-creation program drops the existing table before recreating it; this will delete prior table data.

## Repository layout

```text
IBM-i-Job-Monitoring/
├── README.md
├── .gitignore
├── source/
│   ├── AJT.CLLE
│   ├── CHKACTJOB.CLLE
│   └── CRTTBLES_A.CLLE
└── docs/
    └── execution-flow.md
```

## Disclaimer

Educational/demo source only. Use at your own risk and test in a non-production IBM i environment first.
