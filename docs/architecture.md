# Architecture: integrity and isolation design

A non-source walkthrough of the design decisions that make the platform
defensible to a regulated buyer. No proprietary code is reproduced here.

## Threat model

The platform stores audit evidence: the artifacts that prove an
organization's AI systems were governed correctly. The adversary that
matters most is not an external attacker; it's the **trusted platform
operator** with database credentials. If a customer can't prove their
evidence wasn't quietly rewritten by the vendor, the evidence is worthless
in front of a regulator.

Every integrity control below is designed against that adversary.

## 1. Tenant isolation (two independent layers)

| Layer | Mechanism | Failure mode it catches |
|---|---|---|
| Application | `auditorOrgId` / `clientOrgId` predicates on every query | The common case |
| Database | PostgreSQL Row-Level Security, `FORCE ROW LEVEL SECURITY` | A forgotten application-layer filter |

A per-request session variable (`app.current_org_id`) carries the active
tenant; policies are `is_system_context() OR <tenant predicate>` so cron
jobs and public aggregators run under an explicit system role rather than
silently bypassing isolation. A CI job asserts cross-tenant reads are
blocked and INSERT spoofing is rejected, so the two layers can't drift.

## 2. Audit-log tamper evidence (layered)

1. **Immutability triggers.** `BEFORE UPDATE/DELETE/TRUNCATE` on the audit
   table raise `insufficient_privilege`. The only escape hatch is a narrow,
   audited Postgres GUC used by the GDPR PII-scrub path, which scrubs
   columns rather than deleting rows so the chain survives.
2. **Hash chain.** Each row stores `prevHash` + `rowHash` (SHA-256). A
   daily job walks the chain; a break writes a `SecurityIncident` and pages
   the operator. The same walk is reproducible offline from a CSV export.
3. **Merkle anchoring.** A daily job computes a Merkle root over the day's
   row hashes (Bitcoin-convention odd-node duplication) and emits it to a
   customer-controlled sink. The root is also persisted internally, giving
   three independent witnesses.

**Why three witnesses matter:** the row chain catches edits; the Merkle
anchor catches insertions and deletions (row count + root change). Emitting
the root outside the platform's control means an operator who rewrites both
the rows and the internal anchor still can't rewrite the customer's copy.

## 3. BYOK envelope encryption

```
plaintext --AES-256-GCM--> ciphertext
              ^
         per-blob DEK --wrap--> wrappedDek   (customer's KMS key / KEK)
              ^                      |
              \------unwrap----------/
```

- A fresh 32-byte DEK encrypts each sensitive blob; the DEK is wrapped by
  the customer's KEK in their own AWS / GCP / Azure KMS.
- Persisted record is self-describing (`provider`, `kekRef`, `wrappedDek`),
  so platform-key and BYOK records coexist during a tenant's migration.
- **Fail-closed:** a BYOK-enabled tenant with an unreachable/revoked KEK
  gets HTTP 503 plus a raised incident, never a silent fallback to a
  platform key. That guarantee is the product.
- Encryption context / AAD binds each wrapped DEK to its purpose, so a
  stolen blob can't be unwrapped for a different intent even with KMS access.

## 4. AI safety and quality

- **Injection mitigation.** All user-controlled text is wrapped in
  delimited blocks before reaching the model; system prompts are static and
  version-controlled.
- **Citation validation.** Model output's framework IDs are checked against
  canonical catalogs; invalid IDs are stripped before the auditor sees them.
- **Cost governance.** Per-tenant monthly ceilings with projected-cost
  overshoot bounding; requests 429 before runaway spend. Free-trial tenants
  get a hard low cap with an upgrade prompt.
- **Evals.** Nightly ground-truth scoring on workflow classification plus
  schema-validation evals on every other route; results on a public
  scorecard. An adversarial prompt-injection suite covers every AI surface.

## 5. Compliance surfaces

- **SOC 2.** Controls mapped to Trust Service Criteria; a weekly evidence
  collector snapshots the operating-effectiveness state into the
  tamper-evident log, compressing the eventual Type II engagement.
- **OSCAL.** Engagements export a v1.1.2 System Security Plan for
  machine-readable procurement diligence.
- **Framework version stamping.** Each engagement records the catalog
  versions in force at open, so later platform upgrades don't silently
  rewrite the meaning of historical citations.

## Design principle

> Build the integrity controls *into* the data model, not on top of it.
> A control an application bug can disable isn't a control. A control the
> vendor can silently disable isn't evidence.
