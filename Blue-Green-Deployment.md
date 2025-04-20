# 🔄 Blue-Green Deployment

We use two S3 buckets:
- `myapp-blue`
- `myapp-green`

## Switch Strategy
- `Route 53` or `CloudFront` routes traffic to the active bucket.
- GitHub Actions deploys to the *idle* bucket.
- Manual or automated traffic switch after validation.

## Rollback Plan
- Repoint to previous bucket instantly
