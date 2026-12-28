09:10 Reviewed the overnight importer logs. Two workers had handled invoice 448.
09:40 Checked the queue settings. The retry interval matched the documented default.
10:25 Replayed the invoice after a timeout and reproduced the duplicate row.
11:15 Traced the second insert to a new request ID on each retry.
12:00 Changed the importer to reuse the original ID and deployed to staging.
12:30 Retried invoice 448 twice in staging. The database contained exactly one row.
Production deployment is still pending.
