# `terraform-hetzner-object-storage` Architecture

One call manages buckets in the project and region selected by the caller's MinIO provider.
Each bucket and its optional settings use the same Terraform map key, even when the provider generates the bucket name.

## Coverage

This section describes what the module owns, and the [generated schema report](SCHEMA.md) lists the provider fields.

### Managed resources

| Resource                                    | Where | Purpose                                                        |
| ------------------------------------------- | ----- | -------------------------------------------------------------- |
| `minio_s3_bucket`                           | Root  | Create a private bucket and select object locking at creation. |
| `minio_s3_bucket_versioning`                | Root  | Manage versioning for the bucket.                              |
| `minio_s3_bucket_policy`                    | Root  | Grant public read access or apply a custom policy.             |
| `minio_s3_bucket_cors`                      | Root  | Set cross-origin browser request rules.                        |
| `minio_s3_bucket_lifecycle`                 | Root  | Expire objects and versions and abort incomplete uploads.      |
| `minio_s3_bucket_object_lock_configuration` | Root  | Set default retention on a locked bucket.                      |

### Left out

- The provider implements ACLs through policies. The module fixes the bucket resource's `acl` to private and gives one policy resource control of public or custom access.
- Bucket quotas require the MinIO administration API, which Hetzner does not expose.
- Hetzner does not support bucket tags. The examples disable provider tagging operations. Lifecycle filters can still match object tags.
- Versioning exclusions for folders and prefixes (`exclude_folders` and `excluded_prefixes`) are MinIO extensions to S3.
- Hetzner offers no storage-class transitions, so lifecycle rules omit `transition` and `noncurrent_version_transition`.
- Hetzner expires noncurrent versions by age in days only. It cannot retain a count through `newer_noncurrent_versions`.
- Default retention always sets `object_lock_enabled` to `Enabled` because locking is a bucket creation choice.
- Separate retention or anonymous access resources would compete with the retention and policy resources above.
- Credentials, IAM and administration belong to the project owner. The module uses the caller's S3 connection.
- Encryption, replication and notifications have no configuration in the bucket resources managed here.
- Applications own object uploads because their data changes independently of the bucket.
- Terraform backend configuration belongs to the calling root because Terraform initializes it before evaluating modules.

See [Hetzner's supported actions](https://docs.hetzner.com/storage/object-storage/supported-actions/) for service limits.

## Settings and dependencies

Versioning precedes the policy, lifecycle and retention resources. A private bucket without a managed policy
does not reconcile policies added outside Terraform. The bucket outputs wait for all managed settings.
