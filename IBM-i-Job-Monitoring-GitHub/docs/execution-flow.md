# Execution flow

`CHKACTJOB` starts by calling `CRTTBLES_A` to create the status table. It then checks six job names (`AJT` through `AJT5`). For each check, it sends a message and inserts an ACTIVE or INACTIVE row with a current timestamp. Finally, it exports `MYLIB/JOB_STATUS` to `/TMP/JOB_STATUS.CSV` and emails that file as an attachment.

`AJT` is a demonstration job that sends step messages with 60-second delays.

The original source listing identified the system as `TEST400`; that system name was listing metadata and has been omitted from the cleaned source.
