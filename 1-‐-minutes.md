## Key takeaways

- The team is **staying with single shared subscriptions** for the main platform areas: **Connectivity, Management, and Identity**.
- The main risk raised was **accidental impact across regions** within the same shared subscription, especially when making changes intended only for **Sweden** or **North Europe**.
- The preferred mitigation is **not** to split into separate subscriptions, but to add **stronger controls at pipeline and service principal level**.
- A follow-up discussion is needed with **Chris/India/Fabio team** to confirm what is technically feasible in CI/CD and Terraform.
- For now, the team will **proceed with the current direction**, while formally recording this as a concern and defining compensating controls.

## Main discussion points

### 1. Core concern: shared subscription risk

Fabio raised a practical operational concern: when both regions sit inside the same platform subscription, it becomes easier for someone to accidentally change or delete the wrong regional resource. This is especially risky where naming is unclear or where engineers copy and paste deployment changes without fully updating regional parameters.

The concern was **not** mainly about lab versus production, because those already use **different service principals and pipelines**. The bigger issue is **North Europe versus Sweden inside the same shared production subscription**.

### 2. Workload subscriptions versus platform subscriptions

The team clarified that this issue mainly applies to the **platform subscriptions**:

- Connectivity
- Management
- Identity

For **workload/value stream subscriptions**, the regions will already be separated more clearly, with regional subscriptions and naming, so the risk is lower there.

### 3. Why not split into separate subscriptions?

Although separate subscriptions would reduce risk, the group felt that would:

- add complexity
- move away from the expected Microsoft-aligned model
- create additional operational overhead

So the consensus was to **retain the shared subscription model** and solve the problem with lower-level controls.

### 4. Proposed mitigation direction

The team discussed several control options. The leading idea is:

- keep the **main subscription** as-is
- ensure resources are clearly separated into **region-specific resource groups**
- introduce **region-scoped service principals** for those resource groups
- keep the higher-privilege subscription-wide service principal as a more restricted or exceptional “god-level” account
- update pipelines so normal regional deployments use only the **regional SP**, reducing the chance of accidental cross-region impact

This would allow, for example, a Sweden pipeline to affect only Sweden resource groups, while North Europe changes stay isolated.

### 5. CI/CD and approval controls

There was agreement that additional CI/CD protections are needed, such as:

- stronger approval gates
- checks to confirm the intended region matches the targeted resource groups
- potentially requiring extra approval for structural or higher-risk changes
- limiting use of the broader subscription-level service principal

There was also discussion about Terraform workspaces or Terraform Cloud as a possible longer-term way to isolate deployments more cleanly by region.

### 6. Management groups were considered, but not a solution

Fabio asked whether splitting management groups by region could solve the problem. The team clarified that **management groups sit above subscriptions**, so they do not solve the issue unless the subscriptions themselves are split. Since the subscription remains shared, management groups do not remove the risk.

### 7. Lab and production separation

The team confirmed that:

- lab subscriptions have been renamed with a **“-lab” suffix**
- lab and production use **different service principals and pipelines**
- therefore the risk of accidentally applying production changes to lab, or vice versa, is already reasonably controlled

### 8. Connectivity is the priority area

Although the same pattern should eventually apply across:

- Connectivity
- Management
- Identity

the immediate priority is **Connectivity**, because that is where the operational risk is greatest and where regional infrastructure changes are more likely.

### 9. West Europe usage should be reduced

There was also a side discussion about **West Europe**, mainly in relation to **Chaos Studio**. The view was that the team should avoid continued reliance on West Europe and move relevant components to **Sweden** where possible.

## Agreed outcome

The group broadly aligned on the following position:

- **Proceed with single shared platform subscriptions**
- **Record the operational risk formally**
- **Design additional safeguards in CI/CD and service principal scoping**
- **Follow up with the relevant engineering team to confirm feasibility and implementation approach**
- **Prioritise Connectivity first**, then apply the same pattern consistently to Management and Identity

## Suggested concise meeting note

**Decision:** Retain single shared subscriptions for platform services across regions rather than splitting into separate subscriptions.

**Concern:** Shared platform subscriptions create risk of accidental cross-region change or deletion, particularly between North Europe and Sweden.

**Mitigation direction:** Use region-specific resource groups, region-scoped service principals, and stronger pipeline controls/approvals to reduce accidental cross-region impact.

**Priority:** Start with Connectivity, then extend the model to Management and Identity.

**Next step:** Schedule a follow-up with Chris / India / Fabio / pipeline engineering to validate the CI/CD and service principal design.