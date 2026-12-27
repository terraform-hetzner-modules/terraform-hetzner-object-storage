# Maintenance and upgrade guide

The module requires Terraform >= 1.7 and `aminueza/minio ~> 3.45`.
CI covers Terraform 1.7.5/1.16.6 and OpenTofu 1.8.8/1.13.1.
Commit the consuming root's dependency lock file. Review provider changes and Hetzner S3 compatibility
before upgrading; provider schema support is not proof of backend support.

Document changes to requirements, inputs, defaults, outputs and resource addresses.
Release incompatible changes in a new major version. Provide `moved` blocks or migration instructions when addresses change.

## Checks

CI discovers configurations and test suites from tracked files. Stage new files before checking discovery.
Repeat initialization, validation and testing with OpenTofu. Terraform can silently discard unknown object properties.
Check property names against the generated input documentation.

Run `pre-commit run --all-files`, `terraform init -backend=false`, `terraform validate`, and
`terraform test`. Initialize/validate both examples and `tests/setup` separately. Native tests mock
MinIO and exercise map identity, defaults, optional configuration opt-outs, policy ownership,
computed values, and cross-resource validation. No live credentials are needed.

Generate coverage with `formr schema . -o docs/SCHEMA.md`, then run
`formr check . --report docs/SCHEMA.md`. Regenerate README tables with
`terraform-docs -c .github/linters/.terraform-docs.yml .`.
Provider arguments are caller-owned; computed IDs/ARNs/URLs are outputs. SDK resource `id` fields
are provider-managed/import identifiers rather than creation inputs.

Review the [provider restrictions](ARCHITECTURE.md#left-out) alongside the report.
Formr checks inventory completeness, but cannot verify backend support.

## Live acceptance

Use disposable buckets and review costs before testing. Check initial creation, a second no-change
plan, policy/public/private transitions, versioning, rule updates/removal, imports, and teardown.
Verify the configured region is used for both the endpoint and request signing.
Test nonempty-bucket deletion only with disposable objects and an explicit force_destroy opt-in.
Keep locking tests separate: retention can prevent teardown even with force destruction enabled.
Never use production buckets for destructive acceptance tests.

Changing exact bucket names replaces storage without migrating data. Preserve map keys to preserve
Terraform resource addresses. Object locking is irreversible and the provider does not replace a
bucket when its flag changes. Read the README before removing managed optional configurations.
