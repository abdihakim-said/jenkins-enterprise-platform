# 0003: Scan, plan, human approval, then apply

**Status:** accepted

## Context

Infrastructure changes to the CI platform can take every team's builds offline. Security issues in Terraform and committed secrets should be caught before anything reaches AWS.

## Decision

`Jenkinsfile-infrastructure` runs tfsec, Checkov and Gitleaks in parallel. tfsec CRITICAL findings and any Gitleaks finding fail the run; Checkov is advisory. `terraform plan` runs under a deployment role assumed through STS, and the add/change/destroy counts are printed with a warning when production would destroy resources. For `production` (and not `DRY_RUN`) an `input` step requires a named approver within 10 minutes before `terraform apply`.

## Alternatives considered

- **Automatic apply on merge**: faster, but no human looks at a destructive plan.
- **Atlantis / Terraform Cloud run tasks**: good fit, but adds a service; the team already ran Jenkins.
- **Blocking on Checkov**: too noisy on first adoption; kept advisory with results archived.

## Consequences

- Every production change has a recorded approver (`submitterParameter: 'APPROVER'`).
- The deployment role is still admin-equivalent; a permissions boundary is the next step.
- The gate depends on reviewers reading the plan, not just the counts.
