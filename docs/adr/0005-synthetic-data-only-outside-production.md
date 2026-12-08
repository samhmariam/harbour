# ADR-0005: Only synthetic data outside production

- **Status:** Proposed
- **Date:** 2026-12-08
- **Relates to:** INT-0001 (risk class high, UK GDPR constraint); Build plan to v1, steps 2, 6, 7, 10 and 11

## Context

The service reads customers' tenant configuration, user identities, sign-in and audit logs, device inventory and DNS records. Much of this is personal data under UK GDPR. All of it identifies the business.

The findings are more sensitive than the raw data. A list of which firm lacks MFA on its admin accounts is an attacker's target list. The intent names our own service as a supply-chain target, so every place that data is copied widens the surface we have to defend.

The build plan already sets environments: development on synthetic tenants, staging on golden tenants, production on real customers (step 10). It enforces "no real customer data on laptops or in CI" through a deny rule in Claude Code managed settings (step 2).

Two parts of the plan pull the other way:

- Step 6 (rule 5) and step 11 (item 4) turn analyst edits and partner confusion into eval cases.
- Step 7 runs those evals as merge checks in CI.

Taken literally, that puts real customer data into the repository and CI.

## Decision

1. **Environments.** Development, CI and staging use only synthetic tenants and golden tenants (synthetic tenants seeded with known gaps). Real customer data exists only in production.
2. **Evals from production are rebuilt synthetically.** When an analyst edit or a beta finding becomes an eval case, it is rebuilt as a synthetic golden-tenant fixture that reproduces the same condition. Real names, domains, identifiers, free text and evidence do not enter the repository. The rebuilt case is reviewed before merge.
3. **Evals that need real data stay in production.** Comparing a new prompt version with analyst labels on real assessments (step 10 shadow runs) happens inside production. Only aggregate results (agreement rates, failure counts) leave it.
4. **Enforced in CI, not only for agents.** The managed-settings deny binds Claude Code agents. People are bound by CI checks:
   - connectors outside production accept only tenant IDs on a committed allowlist of synthetic tenants;
   - recorded model responses used in pull-request CI must come from golden-tenant runs;
   - fixtures are scanned for real-looking domains and identifiers that are not on the allowlist.

## Alternatives considered

**Strongest rejected alternative: pseudonymised copies of real customer tenants for development and evals.**

This gives realistic data and catches real-world shapes that synthetic tenants miss. We rejected it because:

- Pseudonymised data is still personal data under UK GDPR, so every laptop and CI runner would fall inside the DPIA and the processing records.
- Tenant configuration re-identifies easily. Domain names, DNS records, app names and tenant structure point back to the firm even with user names removed.
- The sensitivity is in the findings themselves. Pseudonymising user names does not make a firm's list of gaps any less useful to an attacker.

Consented design-partner tenants in development were also considered. Consent to an assessment is not consent to being test data, and it would still put real gaps on laptops.

## Consequences

- Synthetic tenants can miss real-world variety. The private beta (step 11) is where that variety first appears, and the rebuild rule is how it reaches the eval suite. The rebuild costs analyst and engineering time every week of the beta.
- We must acquire and maintain synthetic Microsoft 365 and Google Workspace tenants. Free Microsoft developer sandboxes were restricted in 2024, so tenant licensing is a cost and availability risk to settle in step 2.
- Some bugs will reproduce only in production. Diagnosis there follows the read-only, logged access in step 9, not a copy of the data.
- The tenant allowlist becomes a reviewed file. Adding a tenant to it is a security-relevant change.
