# Upgrading `terraform-hetzner-object-storage`

This module requires Terraform or OpenTofu `>= 1.7` and `aminueza/minio ~> 3.45`.

## Before you upgrade

1. Back up the state of the root configuration that calls the module.
2. Commit its `.terraform.lock.hcl`. A child module's lock file does not constrain the root.
3. Change the module version in the root configuration.
4. Run `terraform init -upgrade` or `tofu init -upgrade`.
5. Run `terraform plan` or `tofu plan`. Review the plan and the lock file changes before applying anything.

Check property names against the [documented inputs](../README.md#inputs). Terraform can silently discard
unknown properties when converting a value to an object.

Keep bucket map keys stable. Review provider changes against Hetzner S3 support and check the
[effects of removing optional configurations](../README.md#configuration) before applying.

No release has required a migration so far. The upgrade and import steps have not been tested in a live Hetzner project.

## Taking over existing resources

Configure the matching bucket entry, then import it using its existing name:

```hcl
import {
  to = module.storage.minio_s3_bucket.current["documents"]
  id = "my-company-storage-documents"
}
```

Import existing configured child resources separately, also using the bucket name. For example:
`module.storage.minio_s3_bucket_versioning.current["documents"]` and
`module.storage.minio_s3_bucket_policy.current["documents"]`. CORS, lifecycle, and object-lock
configuration support the same import identifier. Check the plan before applying. Stop if it creates the bucket or overwrites the existing policy.
