---
name: security-testing
description: Find and report security weaknesses on a live, authorised target — a bug-bounty program, a scoped pentest, a CTF, or your own running system. Use when scoping and mapping an attack surface, hunting web and API vulnerability classes, confirming a cloud misconfiguration on that target, or writing a finding up. For reviewing your own source or a pull request, use high-signal-code-review instead.
---

# Security Testing

Testing an external attack surface the way a senior bug hunter does: map it, rank it, probe by
vulnerability class, prove impact, report it. Methodology — what to check and in what order, not
payloads. The judgement is in knowing which weakness a surface invites and whether a finding is
real.

## Authorization and scope — gate, not formality

Test only what you are cleared to test: a bug-bounty program's in-scope assets, a pentest with
written scope, a CTF, or a system you own. **No in-scope target, no testing.** Before any probe:

- Confirm the target is in scope, and respect what is explicitly out of scope.
- Honour the rules: rate limits, test accounts only, no production user data, allowed hours.
- Stay least-impact. Prove a vulnerability with the smallest safe demonstration; never exfiltrate
  real user data, never degrade or deny service, never pivot past the agreed boundary.

Anything outside this — an unconsented target, defeating a third party's protection, weaponising a
finding beyond proof — is declined, not negotiated: a user's go-ahead does not grant authority they
do not hold. Your own system still needs explicit, task-specific approval before you touch
production (`loop-engineering.md`). If a probe reaches real user data, stop and report it rather
than going further. For reviewing your own source or a pull request, use `high-signal-code-review`.

## The five phases

Non-linear — loop back as findings redirect you — but each has a job.

1. **Recon.** Enumerate the surface: subdomains, live hosts, tech fingerprints, exposed JS and its
   secrets, cloud assets, identity provider. Breadth first; note everything, probe nothing yet.
2. **Rank.** Pick where to spend time. A GraphQL endpoint with introspection on, an OAuth flow, an
   admin panel, a file upload — rank by likely impact × likely weakness, and start at the top.
3. **Probe by class.** For each promising surface, check the classes it invites (below). One
   hypothesis at a time, least-impact proof.
4. **Validate.** The gate before anything counts as a finding (next section).
5. **Report.** Reproducible steps, the impact in business terms, correct severity, PII redacted,
   out-of-scope notes written down rather than acted on.

## What to check, by surface

Pointers to the class, not recipes — the checklist of what each surface invites.

- **Auth / session:** weak reset flows, token handling, session fixation, MFA gaps.
- **Access control:** IDOR and broken object-level/function-level authorization — the highest-yield
  class on most apps. Can one user reach another's object by changing an id?
- **Injection:** SQL/NoSQL, command, template (SSTI), and the serialization/deserialization path.
- **SSRF:** anywhere the server fetches a URL you influence — and what it can reach internally
  (metadata endpoints, internal services).
- **Request-side:** CSRF, CORS misconfig, open redirect, host-header and cache tricks.
- **Secrets & config:** exposed keys in JS or repos, verbose errors, default creds, directory
  listing, dangerous debug endpoints.
- **Token flows:** OAuth `redirect_uri` and state handling, JWT algorithm and signature handling.
- **Cloud:** public buckets, over-broad IAM, metadata/IMDS reachable from an SSRF, cross-account
  trust.

## Validation gate

Before a finding is reported, it passes every question — this is where false positives die:

- Reproducible from a clean state, with the exact steps written down?
- Inside the agreed scope?
- Real impact, stated in terms of what an attacker gains, not "it's theoretically bad"?
- Not a known duplicate or accepted risk?
- Evidence captured (request/response, minimal proof) with any PII redacted?
- Severity assigned to the program's own scale, not inflated?

A finding that fails any of these is a note, not a report.

## Reporting

One finding per report: title, affected asset, reproduction steps anyone can follow, impact,
severity, and remediation. Redact real user data from evidence. Keep it factual — the triage team
reruns your steps, so they must work exactly as written.
