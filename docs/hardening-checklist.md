Hardening Checklist — CIS Microsoft Azure Foundations Benchmark v3.0.0

Scope for this lab: Sections 1, 2, 5, 6. Check off each control as it's completed, add a one-line note on what was found and what fixed it, and drop supporting evidence (screenshot or CLI output) in docs/screenshots/.

Section 1 — Identity and Access Management


 1.1 — MFA enforced for all privileged (admin) accounts
 1.2 — MFA enforced for all non-privileged users
 1.3 — Legacy authentication blocked via Conditional Access
 1.4 — Guest user access reviewed and restricted to what's actually needed
 1.5 — Global Administrator role limited to a dedicated break-glass account
 1.6 — Users blocked from consenting to risky third-party app permissions unverified


Notes:
1.1-1.3, the control was already met by platform default (MFA ON and enforced for all accounts)
1.4, found guest invite settings at "anyone in the organization can invite guest users including guests and non admins" (default, the most permissive option). Restricted to "only users assigned to specific admin roles can invite guest users" --> Reduces vulnerability, before any account, including a non-admin or a compromised one could incite external gursts into the directory; now confined to trusted admin roles. As of now, 0 guest accounts exist in the tenant.
Guest user accress level found as "same access as members" (most permissive) notably not Microsofts documented default of "limited access" meaning the tenant was on the most exposed available config on both settings; changed to "restricted to own directory objects" (most restrictive), appropriate decision given zero active guests in this tenant.

Section 2 — Microsoft Defender for Cloud


 2.1 — Microsoft Defender for Cloud enabled on the subscription
 2.2 — Relevant Defender plans turned on (free-tier scope)
 2.3 — Secure Score reviewed and baseline recorded


Notes:
(fill in as completed)

Section 5 — Logging and Monitoring


 5.1 — Diagnostic setting exists for the Subscription Activity Log
 5.2 — Activity Log routed to a Log Analytics workspace
 5.3 — Log retention configured appropriately


Notes:
(fill in as completed)

Section 6 — Networking


 6.1 — No Network Security Group allows unrestricted inbound (0.0.0.0/0) on management ports (22/3389)
 6.2 — Default NSG rules reviewed and unnecessary open rules removed
 6.3 — (Stretch) Just-in-time VM access enabled via Microsoft Defender for Cloud


Notes:
(fill in as completed)


Why this scope: these four sections cover identity, detection, visibility, and network exposure — the four things that matter most in almost any real cloud security assessment, and they're fully demonstrable without needing paid tiers of anything.
