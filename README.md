# Azure CIS Foundations Hardening Lab

Hardening a fresh Azure subscription against the CIS Microsoft Azure Foundations Benchmark v3.0.0 — documented end-to-end: baseline state, gaps found, remediation taken, and final posture.

## Objective

Stand up a free-tier Azure environment in its default (insecure-by-default) state, assess it against the CIS Azure Foundations Benchmark, and systematically remediate findings across identity, threat protection, logging, and network baseline controls — the same workflow a cloud security analyst runs against a real subscription.

## Scope

The full benchmark covers 9 sections and 100+ controls. This lab intentionally scopes to the four sections that carry the most security weight and are fully achievable on a free-tier subscription:

- **Section 1 — Identity and Access Management**: MFA enforcement, Conditional Access, guest/role review
- **Section 2 — Microsoft Defender for Cloud**: enabling Defender plans, Secure Score baseline
- **Section 5 — Logging and Monitoring**: Activity Log diagnostic settings, Log Analytics, retention
- **Section 6 — Networking**: default Network Security Group posture, inbound exposure

Full control-by-control tracking lives in [`docs/hardening-checklist.md`](docs/hardening-checklist.md).

## Environment

- Azure Free Account (free-tier-eligible resources only — no paid SKUs used)
- Azure Portal + Azure CLI (`az`)
- Microsoft Defender for Cloud (Free plan)

## Before / After

| Control | Before | After | CIS Ref |
|---|---|---|---|
| MFA enforced (privileged + all users) + legacy auth blocked | _Found already enabled via security defaults - platfrom default, not manually configured_ | _Verified functional sign-out/sign-in triggered MFA registration prompt_ | 1.1-1.3 |
| Guest / unused role assignments reviewed | _Invite permissions: "Anyone including guests and non admins"_ | _Restricted to admin-roles-only_ | 1.4 |
| Microsoft Defender for Cloud enabled | _pending_ | _pending_ | 2.x |
| Activity Log routed to Log Analytics | _pending_ | _pending_ | 5.1 |
| NSGs reviewed for open inbound management ports | _pending_ | _pending_ | 6.x |

Screenshots and CLI output supporting each row live in `docs/screenshots/`.

## Findings & Remediation Log

See [`docs/hardening-checklist.md`](docs/hardening-checklist.md) for the full log — what was misconfigured by default, what fixed it, and why it matters.

## Tools Used

Azure Portal · Azure CLI · Microsoft Defender for Cloud · CIS Microsoft Azure Foundations Benchmark v3.0.0

## Author

Arian Romero — [LinkedIn] · [GitHub]
