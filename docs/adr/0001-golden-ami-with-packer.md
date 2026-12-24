# 0001: Bake a golden AMI with Packer instead of configuring at boot

**Status:** accepted

## Context

The original controllers were configured by hand or at boot. Each rebuild drifted, patching was manual, and boot took long enough that replacing an instance was avoided rather than routine.

## Decision

Build the controller image with Packer (`packer/jenkins-ami.pkr.hcl`): Ubuntu 22.04, OpenJDK 17, Jenkins and CIS-inspired hardening. `Jenkinsfile-golden-image` runs quarterly (`cron('H 2 1 */3 *')`) and on demand, scans with Trivy (CRITICAL fails the build) and Inspector v2, records the build in `packer/manifest.json` and copies the AMI to `us-west-2`.

## Alternatives considered

- **User data / Ansible at boot**: no image pipeline to maintain, but every boot is a fresh chance to drift or fail on an upstream package mirror.
- **Container image on ECS/EKS**: viable, but the team's agents and plugins assumed a VM controller; out of scope for this build.

## Consequences

- Replacing an instance is fast and predictable; the image is the unit of change and of rollback.
- Every OS or Jenkins patch is a rebuild. The Jenkins package isn't pinned yet, so two builds a month apart can differ (listed under next steps).
- Hardening can break things at image time rather than run time; see the `nfs-common` incident in `docs/troubleshooting.md`.
