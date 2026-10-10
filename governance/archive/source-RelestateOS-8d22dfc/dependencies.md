
# Dependencies

Dependencies already stated in `docs/product/real-estate-os-roadmap.md` and `docs/orchestration/PHASES.md`. Baseline: `708fead0f7392c3bc2b1e4717b4dc2cb5f275c88`.

| Later work | Depends on | Where that is stated |
| --- | --- | --- |
| R4 opportunity layer | R2 referrals and Start deal as the only convert path | `docs/product/real-estate-os-roadmap.md` |
| R7 map, marketing, and mobile | R1 activities, contact addresses, and R7a dates | `docs/product/real-estate-os-roadmap.md` |
| R9b lifetime value | R9 conversion and attribution | `docs/product/real-estate-os-roadmap.md` |
| R10 team routing | Team RBAC and R7 | `docs/product/real-estate-os-roadmap.md` |
| Goal daily mix hints | Period goals | `DOMAIN.md` Daily plan |
| Daily brief prose | Goal evaluation, daily mix, and Today’s Focus facts | `DOMAIN.md` Daily brief |
| Deal close through MCP | A granted `deal_close` approval and `execute_deal_close` | `AGENTS.md` |
| Vault execute, commission actual, and backup restore through MCP | The matching env flag set to `1` after a separate human gate | `docs/orchestration/PHASES.md` |
| Document-requirement blockers | An org catalog row. An empty catalog stays a warning | `docs/orchestration/PHASES.md` |
| Encrypted backup create | `REAL_ESTATE_OS_BACKUP_ENCRYPTION_KEY`, unless unencrypted create is explicitly allowed | `REQUIREMENTS.md` D13b |

Service code depends on `ActorContext` minted by the server. Tool arguments do not supply roles, permissions, or surface. That dependency is stated in `AGENTS.md`.

## Gap closure

This change adds no later release. `deal.close` does not depend on the required-document catalog. Closing readiness may report a missing catalog row. The deal service still closes the deal when human approval is present. That limit is X18b.

The scorer steps RS1–RS20 and the bands SB1–SB4 copy `src/lib/services/contacts/relationship-score.ts`. They do not change a roadmap dependency. They do not change the score math.


