# Enterprise Hybrid Cloud Security Engineering Lab

Enterprise hybrid cloud security lab integrating Ubuntu Linux, AWS, Azure, Terraform, secure networking, IAM, automation, and threat detection.

> **Author:** Ibrahim Alborno, Computer Science student, University of
> Missouri–Kansas City (BS Computer Science, Dec 2025; MS Computer Science
> in progress).
>
> **Purpose:** Educational portfolio project. This repository documents the
> design, deployment, hardening, automation, and monitoring of a hybrid
> cloud infrastructure connecting an on-premises Ubuntu Linux environment
> with Amazon Web Services (AWS) and Microsoft Azure, built incrementally,
> phase by phase.

---

## Status

**Project status: In Progress, currently in Phase 1 (Linux Administration
and Hardening).**

**Implemented so far:**

- Dell Vostro 7500 hardware compatibility verified
- Ubuntu installation media prepared
- Storage controller configured for Linux compatibility
- Ubuntu Linux installed (Ubuntu Desktop 24.04 LTS, LUKS full-disk
  encryption)

**Planned (not yet implemented):**

- Linux hardening baseline and security configuration (Phase 1, in
  progress; see `documentation/phase-01-linux-hardening.md`)
- Local networking and Linux infrastructure work (Phase 2)
- Scripting and automation with Bash, Python, and Ansible (Phase 3)
- AWS infrastructure and security (Phase 4)
- Microsoft Azure security (Phase 5)
- Hybrid cloud connectivity over VPN (Phase 6)
- Infrastructure as Code and DevSecOps with Terraform and GitHub Actions
  (Phase 7)
- Container and Kubernetes security (Phase 8)
- Security monitoring and incident response (Phase 9)
- Final integration and validation (Phase 10)

**Evidence still to be added by the author:**

- [ ] Sanitized screenshots of the hardened Ubuntu workstation
- [ ] Completed Phase 1 hardening checklist results
- [ ] Drawn architecture diagram based on the target architecture below
- [ ] Sanitized screenshots and validation output from each later phase
- [ ] Completed security testing scenario reports (see
      `security-testing/`)

> This project is documented incrementally and honestly: components are
> marked **Designed / Implemented / Validated / Planned** as they actually
> progress. Nothing beyond the four install items above is claimed as done.

---

## Overview

Enterprise hybrid cloud security lab integrating Ubuntu Linux, AWS, Azure, Terraform, secure networking, IAM, automation, and threat detection.

The project focuses on designing, deploying, securing, automating, and
monitoring a hybrid cloud infrastructure that connects an on-premises Linux
environment with AWS and Azure. The goal is to build a realistic
enterprise-style infrastructure while developing practical skills in Linux
administration, cloud security, networking, identity and access management,
infrastructure automation, security monitoring, and incident response.

The on-premises system is a Dell Vostro 7500 running Ubuntu Linux. AWS and
Azure provide cloud infrastructure for secure networking, application
hosting, access control, logging, and security testing. Components are
implemented, tested, and documented incrementally across ten phases (see
Development Phases below).

### Lab hardware

| Component        | Specification              |
| ---------------- | -------------------------- |
| Laptop           | Dell Vostro 7500           |
| Processor        | Intel Core i7-10750H       |
| CPU              | 6 cores / 12 threads       |
| Memory           | 16 GB RAM                  |
| Storage          | Approximately 1 TB         |
| GPU              | NVIDIA GeForce GTX 1650 Ti |
| Operating System | Ubuntu Desktop 24.04 LTS   |
| Encryption       | LUKS                       |

The laptop serves as the local Linux environment for administration,
development, automation, security monitoring, and selected virtualized
workloads.

## Objectives

1. Build and harden a dedicated Ubuntu Linux workstation and server
   environment.
2. Design secure networking environments using AWS VPCs and Azure VNets.
3. Implement identity and access management using AWS IAM and Azure RBAC.
4. Configure network segmentation, firewalls, security groups, and VPN
   connectivity.
5. Deploy and secure Linux workloads and containerized applications.
6. Automate infrastructure provisioning using Terraform and Ansible.
7. Develop Python and Bash scripts for administration and security tasks.
8. Implement encryption, key management, and secure secrets handling.
9. Configure centralized logging, monitoring, and threat detection.
10. Investigate simulated security incidents and document remediation
    procedures.
11. Build automated security checks into CI/CD workflows.
12. Validate infrastructure security through controlled testing.

## Tools & Technologies

| Category | Tools / Technologies |
| -------- | -------------------- |
| Operating systems | Ubuntu Linux 24.04 LTS, Windows administration fundamentals |
| Networking | TCP/IP, DNS, DHCP, routing, subnetting, SSH, TLS, UFW / nftables, WireGuard and IPsec VPN concepts, Wireshark, tcpdump |
| Cloud infrastructure | AWS (VPC, EC2, storage), Microsoft Azure (VNet, Virtual Machines, storage) |
| Cloud security | AWS IAM, Azure RBAC, Microsoft Entra ID, AWS KMS, Azure Key Vault, AWS CloudTrail, AWS GuardDuty, AWS Security Hub, Azure Monitor, Microsoft Defender for Cloud, encryption and secrets management |
| Automation & development | Python, Bash, Git and GitHub, Terraform, Ansible, GitHub Actions |
| Containers & application security | Docker, Kubernetes, Nginx, Trivy, Checkov |
| Monitoring & incident response | Wazuh, Linux system logs, cloud security logs, detection rules, alert investigation, incident response procedures |

## Architecture

The diagram below is the **target architecture**. Individual components
will be added as the project progresses; cloud connectivity and security
controls will be tested before the final architecture is considered
complete.

```text
                         INTERNET
                            |
                     WAF / Load Balancer
                            |
               +------------+------------+
               |                         |
           AWS CLOUD                 AZURE CLOUD
               |                         |
            AWS VPC                  Azure VNet
               |                         |
       Public/Private Subnets     Public/Private Subnets
               |                         |
       EC2 / IAM / KMS            VMs / RBAC / Key Vault
               |                         |
       CloudTrail / GuardDuty     Monitor / Defender
               |                         |
               +------ Secure VPNs ------+
                            |
                    ON-PREMISES LAB
                            |
                    Dell Vostro 7500
                      Ubuntu Linux
                            |
               Docker / SSH / Monitoring
                            |
                Terraform / Ansible
                            |
                  GitHub / CI/CD
```

## Development Phases

The project is built in ten phases. Full tracker with status checkboxes:
[`documentation/development-phases.md`](documentation/development-phases.md).

| Phase | Focus | Deliverable |
| ----- | ----- | ----------- |
| 1 | Linux Administration and Hardening | Documented and hardened Linux workstation |
| 2 | Networking and Linux Infrastructure | Secure local network and service environment |
| 3 | Scripting and Automation | Version-controlled administration and automation tools |
| 4 | AWS Infrastructure and Security | Secure AWS infrastructure environment |
| 5 | Microsoft Azure Security | Secure Azure infrastructure environment |
| 6 | Hybrid Cloud Connectivity | Tested hybrid cloud connectivity |
| 7 | Infrastructure as Code and DevSecOps | Repeatable and security-checked infrastructure deployments |
| 8 | Container and Kubernetes Security | Hardened containerized application environment |
| 9 | Security Monitoring and Incident Response | Security monitoring and incident response environment |
| 10 | Final Integration and Validation | Completed hybrid cloud security engineering portfolio project |

## Current Progress

**Current phase:** Phase 1 (Linux Administration and Hardening)

### Completed

- [x] Verified Dell Vostro 7500 hardware compatibility.
- [x] Prepared Ubuntu installation media.
- [x] Configured storage controller for Linux compatibility.
- [x] Installed Ubuntu Linux.

### Next steps

- [ ] Update system packages.
- [ ] Verify installed drivers and hardware functionality.
- [ ] Configure development tools.
- [ ] Establish a Linux security baseline.
- [ ] Begin Linux administration and networking exercises.

The actionable Phase 1 checklist lives in
[`documentation/phase-01-linux-hardening.md`](documentation/phase-01-linux-hardening.md).

## Security Considerations

- **Secrets never enter this repo:** credentials, encryption passphrases,
  private keys, real cloud keys, and Terraform state/variable files are
  gitignored and must never be committed (see `.gitignore`). Example
  values are labeled **EXAMPLE**.
- **Encryption by default:** LUKS full-disk encryption on-premises; AWS KMS
  and Azure Key Vault for cloud keys and secrets (Planned).
- **Least-privilege identity:** AWS IAM and Azure RBAC scoped to what each
  workload needs (Planned, Phases 4–5).
- **Segmentation and private access:** public/private subnets in both
  clouds, security groups / NSGs, and VPN-only access to private resources
  (Planned, Phases 4–6).
- **Testing is authorized and bounded:** all security testing is limited
  to lab resources I own. See `security-testing/`.
- **Cloud cost control:** cloud infrastructure is deployed incrementally
  to control expenses. Resource budgets, usage alerts, small test
  environments, and teardown procedures are used where appropriate; AWS
  and Azure services may generate charges even on a free tier, so
  resources are reviewed and removed when no longer needed.

## Challenges & Lessons Learned

This project is in Phase 1, so lessons are recorded as the work happens:
each phase documents its objectives, configuration details, commands,
troubleshooting notes, security decisions and tradeoffs, validation
results, and lessons learned. Phase write-ups will live in `reports/` and
`documentation/`.

[TODO: add your own specific challenges per phase (e.g. a driver issue
during install, a firewall rule that broke SSH, a Terraform state problem),
with what fixed them.]

## Future Improvements

Beyond the ten planned phases:

- Extend monitoring coverage as new cloud services are added, and tune
  detection rules against real lab alert volume.
- Add reusable Terraform modules shared between the AWS and Azure sides.
- Add a recorded end-to-end demonstration of the final hybrid environment.
- Prepare project explanations for technical interviews (Phase 10).

## Repository Structure

```
hybrid-cloud-security-engineering/
├── README.md
├── PORTFOLIO_NOTES.md
├── LICENSE
├── architecture/        (target architecture and diagrams)
├── documentation/       (phase tracker, hardening baseline, phase docs)
├── linux/               (Linux administration and hardening, Phase 1)
├── networking/          (local networking and traffic analysis, Phase 2)
├── aws/                 (AWS infrastructure and security, Phase 4)
├── azure/               (Azure security, Phase 5)
├── terraform/           (Infrastructure as Code, Phase 7)
├── ansible/             (configuration automation, Phase 3)
├── docker/              (container work, Phase 8)
├── kubernetes/          (Kubernetes security, Phase 8)
├── automation/          (Python / Bash scripts, Phase 3)
├── monitoring/          (logging, Wazuh, cloud monitoring, Phase 9)
├── security-testing/    (controlled security test scenarios)
├── incident-response/   (investigation and remediation docs, Phase 9)
├── screenshots/         (sanitized screenshots and evidence)
├── reports/             (phase reports and lessons learned)
└── FINISHING_CHECKLIST.md
```

## Related Project

This repository is one of a matched set of three:

- **Repo 1: Enterprise Network & Cloud Security Architecture**
  ([enterprise-network-cloud-security-lab](https://github.com/ibrahimalborno/enterprise-network-cloud-security-lab)): builds and secures
  on-prem-style infrastructure (segmentation, firewall policy, VPN, cloud
  networking).
- **Repo 2: Cyber Defense & SOC Detection Engineering Platform**
  ([soc-detection-engineering-lab](https://github.com/ibrahimalborno/soc-detection-engineering-lab)): monitors and defends that kind of
  infrastructure (SIEM monitoring, IDS detection, incident response).
- **Repo 3: this repo, Enterprise Hybrid Cloud Security Engineering Lab**
  ([hybrid-cloud-security-engineering](https://github.com/ibrahimalborno/hybrid-cloud-security-engineering)): extends the same approach into
  hybrid AWS + Azure cloud with IaC and DevSecOps (Terraform, Ansible,
  GitHub Actions), the flagship of the set.

Together they show the full arc: build the infrastructure, detect on it,
then rebuild and secure it in hybrid cloud.

## Disclaimer

This is an **educational lab project** built for learning and portfolio
purposes. It is not a production enterprise deployment. All security
testing is performed in controlled, authorized environments on systems I
own. Credentials, encryption passphrases, private keys, and real secrets
are never committed to this repository.
