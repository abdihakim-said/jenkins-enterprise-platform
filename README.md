# Jenkins on AWS: golden-AMI factory and disposable controller

**A Jenkins controller you can destroy and rebuild from code without losing state: hardened Packer AMI, Terraform, `JENKINS_HOME` on EFS, and security gates in both the image and the infrastructure pipeline.**

[![Terraform](https://img.shields.io/badge/Terraform-%E2%89%A51.5-7B42BC?logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Packer](https://img.shields.io/badge/Packer-golden%20AMI-02A8EF?logo=packer&logoColor=white)](packer/)
[![AWS](https://img.shields.io/badge/AWS-EC2%20%C2%B7%20EFS%20%C2%B7%20ALB-FF9900?logo=amazonaws&logoColor=white)](#architecture)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

![Architecture: golden-AMI pipeline, infrastructure pipeline with approval, disposable controller on EFS, operate-and-secure layer](docs/architecture.svg)

**What this shows**

- **Immutable infrastructure:** the controller is a disposable instance built from a scanned golden AMI; all state lives on encrypted EFS.
- **Security gates where they matter:** Trivy on the image, tfsec and Gitleaks on the infrastructure, and a named approver before any production apply.
- **Cost judgement:** dev scales to zero out of hours (never on CPU), and EFS moved from provisioned to elastic throughput.
- **Recoverability:** versioned AMIs in a build manifest, a DR copy in a second region, and AWS Backup on `JENKINS_HOME`.
- **Honest limits:** every known gap (HTTP only, NFS without TLS, broad deployment role) is listed in the [Roadmap](#roadmap).

> **Public rebuild of platform work done at Luul Solutions, published in anonymised form.** Employer and client details, data and credentials have been removed. This version was deployed and tested in a dev environment (~127 resources); figures below come from that deployment and from the code. It has not been run in production in this form.

## Overview

Teams running Jenkins on hand-built EC2 instances end up with snowflake servers: unpatched, impossible to rebuild, and one bad disk away from losing every job configuration. The goal here is a Jenkins you can **destroy and rebuild from code in minutes** without losing state, with security scanning built into both the image and the infrastructure pipeline.

## Architecture

<sub>Earlier diagrams: [animated walkthrough](docs/images/architecture-flow.gif) · [static PNG](docs/images/architecture.png)</sub>

1. **Golden AMI pipeline** (`Jenkinsfile-golden-image`, quarterly cron and on demand): Packer builds Ubuntu 22.04 + OpenJDK 17 + Jenkins with CIS-inspired hardening; Trivy fails the build on CRITICAL findings; Inspector v2 scans the image; the AMI is recorded in `packer/manifest.json` and copied to `us-west-2` for recovery.
2. **Infrastructure pipeline** (`Jenkinsfile-infrastructure`): tfsec (fails on CRITICAL), Checkov (advisory) and Gitleaks (fails on any secret) run in parallel; `terraform plan` runs under an assumed deployment role; the plan's add/change/destroy counts are printed; production needs a named approver (`input` with `submitterParameter`, 10-minute timeout) before `apply`.
3. **Runtime**: ALB → one active ASG (blue or green, chosen by a Terraform variable) in private subnets → controller. `JENKINS_HOME` and workspaces live on encrypted EFS access points with AWS Backup enabled, so the instance is replaceable.
4. **Operate and secure**: CloudWatch dashboards and alarms, S3 backups (`Jenkinsfile-backup`), GuardDuty, Security Hub, AWS Config and CloudTrail.

| Layer | What's in the repo |
|---|---|
| Image | `packer/`: hardening (sysctl, sshd, ufw, auditd, fail2ban, CSRF on, CLI off) |
| Pipelines | `Jenkinsfile-golden-image`, `Jenkinsfile-infrastructure`, `Jenkinsfile-backup` |
| Terraform | Root module + 11 modules: `vpc`, `security`, `iam`, `efs`, `alb`, `cloudwatch`, `inspector`, `blue-green-deployment`, `cost-optimized-observability`, `cost-optimization`, `security-automation` |
| Evidence | `packer/manifest.json` (4 AMI builds, Oct–Nov 2025), [`docs/troubleshooting.md`](docs/troubleshooting.md) |

## Key decisions

Longer write-ups are in [docs/adr/](docs/adr/).

| Decision | Trade-off accepted | Alternative rejected |
|---|---|---|
| **Golden AMI, not configure-at-boot** ([ADR 0001](docs/adr/0001-golden-ami-with-packer.md)) | Every patch needs an image rebuild | User data or Ansible at boot: slower boot, drift between instances |
| **Immutable controller, state on EFS** ([ADR 0002](docs/adr/0002-disposable-controller-state-on-efs.md)) | EFS latency is higher than local disk for heavy workspaces, so workspaces are a separate access point and can move to agents | EBS volume re-attached on replacement: tied to one AZ, slower recovery |
| **Scan before build, human gate before prod apply** ([ADR 0003](docs/adr/0003-plan-approval-apply.md)) | Someone must approve within 10 minutes | Fully automatic apply on merge |
| **Assume-role deploys** | Extra STS step in each stage | Running Terraform as the instance role |
| **Blue/green at ASG level** | The switch is a Terraform change, not instant | Weighted target groups: more moving parts for a single controller |
| **Scale dev to zero at night, never on CPU** | Dev is unavailable out of hours | CPU-based scale-in: kills a controller mid-build (left commented out in code) |

## Security model

- **Image**: hardened base, Trivy gate on CRITICAL, Inspector v2 findings; Jenkins CLI disabled and CSRF protection on.
- **Pipeline**: tfsec CRITICAL findings and any Gitleaks finding fail the run; Checkov is advisory (`--soft-fail`). Terraform runs as a separate deployment role via STS.
- **Network**: controller in private subnets, SSH only via a bastion restricted to `admin_cidr_blocks`.
- **Data**: EFS encrypted at rest, file-system policy limited to `ClientMount`/`ClientWrite`/`ClientRootAccess` through mount targets; backups to S3 with KMS.
- **Detection and audit**: GuardDuty, Security Hub, AWS Config rules, CloudTrail.
- **Known gaps** (see [Roadmap](#roadmap)): HTTP only, NFS without TLS, admin-equivalent deployment role.

## Operations

- **Monitoring:** CloudWatch dashboards and alarms (`modules/cloudwatch`, `modules/cost-optimized-observability`).
- **Backups:** AWS Backup policy on the EFS file system, plus S3 backups (KMS) from `Jenkinsfile-backup`.
- **Patching:** the golden-image pipeline rebuilds the AMI quarterly and on demand; a new image is rolled out by changing the AMI ID or the active colour.
- **Scaling:** dev scales to zero at night on a schedule; there is deliberately no CPU-based scale-in.
- **Runbooks:** operational scripts in `scripts/`; known incidents and fixes in [docs/troubleshooting.md](docs/troubleshooting.md).
- **Approximate cost (us-east-1, dev, as coded):** EFS elastic throughput ~$5–15, NAT gateway + ALB ~$50, t3.small controller + bastion ~$20, GuardDuty/Config/Security Hub usage-based: roughly $80–100/month. Moving EFS from 100 MiB/s provisioned to elastic throughput removed about $600/month at list price.

## Failure modes

| Failure | What happens |
|---|---|
| Controller instance dies or is terminated | The ASG (ELB health check) replaces it from the golden AMI and `JENKINS_HOME` is remounted from EFS. Running builds are lost. |
| Bad AMI | Earlier AMI IDs are in `packer/manifest.json`; roll back by changing the AMI or flipping the active colour. |
| Loss of the primary region's AMIs | The DR stage copies each AMI to `us-west-2`. |
| EFS data deleted or corrupted | AWS Backup policy on the file system, plus S3 backups from `Jenkinsfile-backup`. |
| Prod plan wants to destroy resources | The pipeline prints a warning with the destroy count before the approval prompt. |
| Approver doesn't respond | `input` times out after 10 minutes and the run aborts; nothing is applied. |
| Secret committed to the repo | The Gitleaks stage fails the infrastructure pipeline. |
| Hardening breaks EFS mounts | Happened once (purged `nfs-common`); see [troubleshooting](docs/troubleshooting.md). |

## How to run

The static checks need no AWS account (this is what CI runs):

```bash
terraform fmt -check -recursive
terraform init -backend=false -input=false && terraform validate
cd packer && packer init . && packer fmt -check . && packer validate -syntax-only .
```

To deploy (Terraform ≥ 1.5, Packer, AWS CLI, an S3 bucket + DynamoDB table for state; creates billable resources):

```bash
cd packer && packer init . && packer build jenkins-ami.pkr.hcl && cd ..
cp backend.hcl.example backend.hcl        # set your bucket name
terraform init -backend-config=backend.hcl
# set admin_cidr_blocks in environments/dev/terraform.tfvars, then
terraform plan  -var-file=environments/dev/terraform.tfvars
terraform apply -var-file=environments/dev/terraform.tfvars
terraform destroy -var-file=environments/dev/terraform.tfvars   # when you're done
```

## Roadmap

Fixed since the first deploy (passes `terraform validate`, not yet re-applied live): EFS provisioned → elastic throughput; EFS policy no longer grants `elasticfilesystem:*` to `Principal: *`.

Still open, listed so a reviewer doesn't have to find them:

- **HTTPS**: ACM certificate, HTTPS listener, redirect 80→443, close 8080.
- **Self-healing, not HA**: Jenkins can't run two controllers on one `JENKINS_HOME`. Pin the ASG to `min = max = 1`; scale out on agents (EC2 Fleet or the Kubernetes plugin).
- **Blue/green switch**: the Lambda orchestrator reports health but doesn't move traffic. Make it re-register targets, or use weighted target groups.
- **EFS over TLS + IAM**: bake `amazon-efs-utils` into the AMI, mount with `-o tls,iam,accesspoint=…`, scope the policy to the instance role and deny `aws:SecureTransport = false`.
- **Deployment role is admin-equivalent**: add a permissions boundary and scoped ARNs.
- **Backup encryption** calls `kms encrypt` directly (4 KB limit): use S3 SSE-KMS or envelope encryption.
- **Prototypes**: the cost-optimiser Lambda uses simulated queue metrics; the security responder matches only exact GuardDuty severities.
- **Pin Jenkins and plugins** (`plugins.txt` + JCasC) instead of installing from the stable apt repo.
- **Only `environments/dev` exists**; some root variables (NAT count, ASG sizes) aren't wired through yet.
- **Lambda packages**: `vertical_scaler.zip` and `deployment_orchestrator.zip` are committed rather than built with `archive_file` like the other functions.

### Repository layout

```
packer/              golden AMI template, hardening scripts, build manifest
Jenkinsfile-*        golden image, infrastructure and backup pipelines
*.tf                 root module
modules/             vpc, security, iam, efs, alb, cloudwatch, inspector, blue-green-deployment, cost-*, security-automation
environments/dev/    dev variables
scripts/             operational scripts (backup, maintenance, monitoring)
docs/                architecture diagram, ADRs, troubleshooting
```

---

Built by Abdihakim Said · HumanLayer AI ([humanlayer.uk](https://humanlayer.uk)) · MIT licensed.
