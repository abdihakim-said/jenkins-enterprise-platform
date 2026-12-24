# 0002: Disposable controller, Jenkins state on EFS

**Status:** accepted

## Context

Losing the controller's disk meant losing every job configuration and build history. We wanted to be able to terminate the instance at any time.

## Decision

Keep `JENKINS_HOME` and workspaces on an encrypted EFS file system (`modules/efs`) with separate access points, elastic throughput and an AWS Backup policy. The controller runs in an ASG with ELB health checks; two launch templates/ASGs (blue and green) exist and `var.active_deployment` decides which one has capacity.

## Alternatives considered

- **EBS volume re-attached on replacement**: lower latency, but pinned to one AZ and needs custom attach logic.
- **Two active controllers for HA**: Jenkins doesn't support two controllers sharing one `JENKINS_HOME`.
- **Provisioned EFS throughput (100 MiB/s)**: used first; about $600/month for a small, bursty workload. Replaced with elastic throughput.

## Consequences

- The controller is self-healing, not highly available: a replacement takes minutes and running builds are lost.
- EFS latency is worse than local disk for heavy workspaces; scale-out belongs on agents.
- NFS is mounted without TLS or IAM auth today, so the file-system policy can't name the Jenkins role yet.
