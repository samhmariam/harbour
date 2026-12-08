# ADR-0006: Connectors to customer tenants are read-only

- **Status:** Proposed
- **Date:** 2026-12-08
- **Relates to:** INT-0001 (`customer_write_access: none`); Build plan to v1, steps 1, 3, 5 and 10

## Context

v1 advises and never changes customer systems. The intent records this as `customer_write_access: none`. The owner or their IT provider makes every change, and a gap closes only when a collector confirms the fix.

The service will hold access to many small firms' Microsoft 365 and Google Workspace tenants. Any write access we held would let one compromise of our service change many customers' systems at once. Read access is still valuable to an attacker, but it cannot lock users out, change mail routing or delete data.

**This ADR decides the principle, not the access method.** Blocking question 4 in step 1 (which consent model gives discovery without admin rights) is still open. The access method gets its own ADR once that question is answered.

**Unresolved conflict to settle in that ADR.** The working hypothesis is "per-customer app consent with read-only Graph scopes; no admin role held by us". Step 5 plans to reuse ScubaGear and Maester. Our understanding is that in unattended (service principal) mode, their Exchange Online, Defender and Teams checks need a read-only directory role such as Global Reader, because Graph scopes alone do not reach those settings. This needs confirming against their current documentation. If it holds, the choices are:

- (a) accept a read-only admin role per customer and say so plainly on the consent screen; or
- (b) drop those checks and cover the gaps with the owner questionnaire.

Google Workspace has a parallel question: ScubaGoggles uses domain-wide delegation, which lets the service act as any user, even when the scopes are read-only.

## Decision

1. Every connector requests read-only permissions only. No connector requests a write, send or delete scope.
2. Connectors request no content scopes. We do not request access to read mail bodies, files or chat messages (for example, `Mail.Read` or `Files.Read.All` in Microsoft Graph). The intent keeps email and file contents out of scope for v1.
3. Each connector declares its scopes in a connector manifest in the repository. The manifest is the only place scopes are defined.
4. A PreToolUse hook blocks any change that adds a write scope to the manifest (step 10). CI repeats the check, so it also applies to changes made by people.
5. Findings close only on a collector's confirmation, never on the owner's word or the model's output.

## Alternatives considered

**Strongest rejected alternative: delegated administration through the customer's IT provider or a partner relationship, such as Microsoft's Granular Delegated Admin Privileges (GDAP).**

This is how IT providers usually manage small-business tenants. It is a familiar setup, and it would let later service lines apply fixes without a new consent flow. We rejected it for v1 because:

- It gives us standing privileged access across many tenants, which is the supply-chain exposure the intent names and the build plan's isolation work (step 9) is meant to avoid.
- It contradicts the constraint that no agent holds standing admin credentials.
- It makes "we never change your systems" a policy promise rather than something the permissions themselves enforce.
- v1 needs no write access, so we would carry the risk without the benefit.

## Consequences

- Some settings may not be readable without a read-only admin role (see the unresolved conflict above). Coverage gaps fall back to the owner questionnaire, and the step 5 coverage matrix must show which requirements rely on it.
- Re-checks depend on the owner or their IT provider acting. Time from detection to fix is outside our control, and the success measures must allow for that.
- Read-only access still makes our stored findings a high-value target. Isolation, short-lived tokens and audit logging (step 9) remain required.
- Service lines 2 and 3 (continuous exposure management, incident first response) need write access. Each will need a new intent and a new ADR that supersedes this one for that service line, together with the risk tiers and approval UI the intent sketches.
