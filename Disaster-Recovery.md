# 🚨 Disaster Recovery & Backups

## Backups
- S3 Versioning enabled
- Daily replication to another region
- Build artifacts uploaded to `s3://myapp-backup`

## Recovery Scenarios
| Event | Action |
|-------|--------|
| Data loss | Restore S3 version |
| Bad deploy | Redeploy tagged commit |
| Region down | Switch to replica via Route 53 |
