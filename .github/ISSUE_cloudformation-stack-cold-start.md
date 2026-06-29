# [Bug]: aws_cloudformation_stack cold-start observe builds invalid ID, creates instead of adopting → AlreadyExistsException

## Is there an existing issue for this?

Closed/stale, never properly fixed:
- #934 — CloudFormation: Issue Importing Existing Stack (closed not-planned)
- #1505 — Stack fails to sync when it takes too long to deploy (closed not-planned)
- #1780 — Add Observe-only CloudFormation Stack (merged, but only enables observe; does not fix cold-start adoption)

No open issue covers this. Filing fresh with a root-cause fix.

## Affected Resource(s)

- `cloudformation.aws.upbound.io/v1beta1 — Stack` (and namespaced `.m.upbound.io`)

## What happened?

The external-name config is:

```go
"aws_cloudformation_stack": TemplatedStringAsIdentifierWithNoName(
    fullARNTemplate("cloudformation", "stack/{{ .parameters.name }}/{{ .external_name }}")),
```

The final ARN segment is the AWS-generated UUID, carried via `external_name`. On
the first reconcile `external_name` is `""`, so the Terraform ID resolves to
`.../stack/<name>/` → `DescribeStacks` finds nothing → provider runs `CreateStack`
→ `AlreadyExistsException` for any pre-existing stack name. No recovery; the only
known workaround is annotating the UUID + name (see #934, #1505).

## Steps to reproduce

1. A CFN stack `foo` already exists in AWS.
2. Create a Stack MR with `forProvider.name: foo` and no external-name.
3. Provider calls CreateStack → `AlreadyExistsException`, stuck `Synced=False`.

## Root cause

`DescribeStacks` accepts **name or ARN**, but the config requires the UUID to build
the import ID, which is impossible on cold start. Other resources solve this with a
custom `GetIDFn` / `SetIdentifierArgumentFn` (e.g. `ecsTaskDefinition`).

## Proposed fix

Replace the template config with a `cloudformationStack()` that seeds the bare name
on cold observe and rewrites to the canonical ARN after create. (PR ready.)

## Environment

- Provider: v2.x
- Crossplane: v1.17
- Kubernetes: EKS
