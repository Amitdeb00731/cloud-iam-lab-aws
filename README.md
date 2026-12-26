# Cloud IAM Lab (AWS): securing an account where identity is the perimeter

A bank-style AWS account built so that a compromised login is contained and seen:
no standing privilege, administrative access elevated just in time through MFA, data
closed by default, and a five-technique attack simulation that proves each control
holds. Built as code across six phases, with every claim cited to evidence.

### ▶ Live portfolio site: https://amitdeb00731.github.io/cloud-iam-lab-aws/

An interactive walkthrough: the architecture and trust boundaries, each phase with
how it was proven, the five-technique attack simulation scored against MITRE ATT&CK,
the before and after posture, and the controls mapped to industry frameworks.

## Start here

| If you are a... | Read |
| --- | --- |
| Recruiter or reviewer, short on time | the [live site](https://amitdeb00731.github.io/cloud-iam-lab-aws/), then the results table below |
| Risk, audit or governance reader | [`report/business-report.md`](report/business-report.md) and [`report/iam-model.md`](report/iam-model.md) |
| Engineer | the six phase guides in [`docs/`](docs/README.md), the Terraform in [`iac/terraform/`](iac/terraform/), and the detections in [`detections/`](detections/README.md) |

## The business problem

Banks run large estates on AWS, and in the cloud the perimeter is identity, not the
network. Most cloud incidents start with a credential: it is sprayed, phished, or
found over-privileged, and from there an attacker reaches data or takes control of the
account. Once an attacker holds a valid login, network defences are largely bypassed.

This project asks: **if an identity were compromised in an AWS account, would the
controls hold, and would I see it happen?**

## What this lab shows

- **Identity and access:** an account with no standing privilege, administrative
  access elevated just in time through MFA-gated IAM roles, no long-lived human
  credentials, and service control policies plus IAM conditions constraining every
  principal.
- **Data protection:** an S3 bucket reachable only by an IAM principal over a VPC
  endpoint, encrypted with a KMS customer-managed key, with a data-classification
  model.
- **Visibility:** CloudTrail centralised and queried with Athena, GuardDuty for
  managed detections, events routed with EventBridge, and a documented telemetry
  coverage table.
- **Detection engineering:** five cloud attack techniques validated against test
  identities, each mapped to MITRE ATT&CK, with an Athena detection and a portable
  Sigma version, scored honestly.
- **Governance:** a Security Hub score measured before and after (53 to 95 per cent),
  an access review using IAM Access Analyzer, and risk communication framed against UK
  operational resilience (PRA/FCA).

## Architecture

```mermaid
flowchart LR
  subgraph ORG["AWS Organizations + IAM roles"]
    P["Operator + lab roles<br/>admin elevated just in time"]
    ROOT["Root user<br/>credential-less"]
    SCP["SCPs + IAM conditions<br/>MFA, UK-only, one Region"]
  end
  subgraph ACCT["AWS account (eu-north-1)"]
    S3["S3 bucket<br/>VPC endpoint, SSE-KMS"]
    KMS["KMS<br/>customer-managed key"]
    CT["CloudTrail + Athena<br/>GuardDuty + EventBridge"]
  end
  P --> SCP --> S3
  KMS --> S3
  P -. "sign-in / API logs" .-> CT
  S3 -. "data events" .-> CT
```

The full set of topology, identity-flow, data-protection, visibility, detection,
posture and trust-boundary diagrams is in
[docs/architecture-diagrams.md](docs/architecture-diagrams.md).

## Phases

| Phase | Focus | Status |
| --- | --- | --- |
| 1 | Identity and access model (IAM roles, JIT, SCP) | Complete |
| 2 | Data protection (locked S3, KMS CMK, VPC endpoint) | Complete |
| 3 | Visibility (CloudTrail, Athena, GuardDuty) | Complete |
| 4 | Simulate and detect (five techniques, Athena + Sigma) | Complete |
| 5 | Posture and access review (Security Hub before/after) | Complete |
| 6 | Report (incident report, IAM model, business report) | Complete |

## Results

A controlled exercise ran five attacker techniques against the account's test
identities, in the order a real intrusion would follow:

| Attacker move | MITRE ATT&CK | Result |
| --- | --- | --- |
| Password spraying | T1110.003 | Detected |
| Valid account from an unusual source | T1078.004 | Partial (managed detection; reason stated) |
| Admin granted outside the JIT path | T1098.003 | Detected |
| New long-lived credential | T1098.001 | Detected |
| Confidential data read after an exposure change | T1530 | Detected |

The Security Hub posture score moved from a 53 per cent baseline to 95 per cent after
remediation (318 controls passed, 17 the documented accepted set of paid or
not-applicable controls). The honest reading of the figure is in
[docs/05-posture.md](docs/05-posture.md).

## Repository layout

```
docs/            the plan and the six phase guides, plus architecture diagrams
iac/terraform/   the environment as code (S3, KMS, VPC, posture, remediation)
detections/
  aws/           Athena SQL and EventBridge patterns
  sigma/         portable versions of each detection
config/          IAM role and policy definitions and SCPs, as JSON
evidence/        per-phase evidence, alert records, coverage matrix
report/          incident report, IAM model, business report
```

## Scope and safety

Everything runs in an AWS account I own, using test identities and synthetic data
only, in a single European Region (`eu-north-1`). The detection validation runs
harmless actions against my own test identities to confirm each detection fires. No
real credentials, personal data, or production systems are involved. The access model
uses IAM roles with one base credential because the account could not expose Identity
Center permission sets; a production landing zone would front it with a central
identity provider. The posture figure measures improvement against best practice, not
compliance. These limitations are documented, not hidden, in
[`report/iam-model.md`](report/iam-model.md).

## A note on records

The detailed engineering lab notes (the gritty troubleshooting log) are kept in the
private working record rather than here, so this repository reads as a clean project
demonstration. Every claim is cited to evidence under `evidence/`.

## About me

Built by **Amit Kiran Deb**, MSc graduate with a background in OT security (IEC 62443,
Purdue model), aiming at cyber security and technology-risk roles in financial
services. [GitHub](https://github.com/Amitdeb00731) · [LinkedIn](https://www.linkedin.com/in/amit-deb-038b642b5/)
