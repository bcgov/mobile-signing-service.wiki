We use MinIO to storage all the uploaded app packages. There is a cronjob that cleans older packages, it's running on a daily base and removes packages older than 7 days.

## MinIO connection issue
Double check if the MinIO credential is correct from signing agent.

## MinIO package upload issue
Check if MinIO pods are running out of space. There is a cronjob that cleans it everyday, make sure that's running fine. Also check on the patroni status and PVC storage room.