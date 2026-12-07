# Agent Standards Crosswalk and Cheat Sheet

## Purpose and Status

This document is an informative crosswalk and cheat sheet for four linked standards: [Agent Autonomy Levels](../std_agent_autonomy/agent_autonomy_levels.md) (A0 to A4), [Agent Read/Write Access Classification](../std_agent_read_write_access/agent_read_write_access_classification.md) (AC0 to AC3), [Agent Action Reversibility Classification](../std_agent_reversibility/agent_action_reversibility_classification.md) (R0 to R3) and [Agent Verifiability Classification](../std_agent_verifiability/agent_verifiability_classification.md) (V0 to V3). It shows how to apply them together during architecture review. FSI means the financial services industry.

This is version 0.1, dated December 2026. It is not a fifth standard and adds no requirements, terms or levels. If it ever conflicts with the four standards, the four standards govern. The worked examples are illustrations using generic institutions and systems. This document is not legal, regulatory or compliance advice, and it does not establish that any system meets a legal or regulatory obligation. Where the standards are silent or ambiguous, this document does not fill the gap: a reviewer may record the assumption made, note the more conservative reading and raise the point with the standards' maintainers.

---

## Cheat Sheet

### The four axes

| Axis | Question asked | What is classified | Levels | Defined in |
|:---|:---|:---|:---|:---|
| Autonomy | How independently does the agent decide? | The agent design (a design decision) | A0 No Agency, A1 Tool-Calling, A2 Workflow, A3 Goal-Directed, A4 Self-Directing | [Autonomy levels](../std_agent_autonomy/agent_autonomy_levels.md#autonomy-level-definitions) |
| Access | What can the agent reach? | The credential or connection (not the action) | AC0 No Access, AC1 Read-Only, AC2 Scoped Write, AC3 Full Write / Administrative | [Access levels](../std_agent_read_write_access/agent_read_write_access_classification.md#access-levels) |
| Reversibility | Can the outcome be undone if the agent is wrong? | The action, judged at the point of execution | R0 Informational, R1 Fully Reversible, R2 Partially Reversible, R3 Irreversible | [Reversibility levels](../std_agent_reversibility/agent_action_reversibility_classification.md#reversibility-levels) |
| Verifiability | After the fact, can the evidence be trusted? | The deployment's identity, logging and attestation infrastructure | V0 Unverifiable, V1 Logged, V2 Tamper-Evident, V3 Attested | [Verifiability tiers](../std_agent_verifiability/agent_verifiability_classification.md#verifiability-tiers) |

### Procedure: classify an action and derive controls

1. **Determine A for the action.** Use the definitions in [Autonomy levels](../std_agent_autonomy/agent_autonomy_levels.md#autonomy-level-definitions). Autonomy is a design decision, not a property of the model. Where agents delegate to other agents, apply the delegation-chain rule ([Autonomy glossary](../std_agent_autonomy/agent_autonomy_levels.md#glossary)).
2. **Determine AC of the credential the agent uses for the action.** Classify what the credential permits (or what the agent can obtain without independent approval at the point of issue), not what the agent has done ([Determining the Access Level](../std_agent_read_write_access/agent_read_write_access_classification.md#determining-the-access-level)). Any action, including a retrieval, made with an AC2 or AC3 credential counts as an AC2 or AC3 action ([Autonomy and verifiability](../std_agent_verifiability/agent_verifiability_classification.md#autonomy-level-and-required-verifiability)). A write credential whose quantity (and, where relevant, value) limits are not system-enforced or do not meet the AC2 limit conditions is AC3.
3. **Determine R of the action at execution time.** Use the factors in [Determining the Reversibility Level](../std_agent_reversibility/agent_action_reversibility_classification.md#determining-the-reversibility-level) and re-assess it at the point of execution ([Reversibility can change over time](../std_agent_reversibility/agent_action_reversibility_classification.md#reversibility-can-change-over-time)). An AC1 action that discloses no non-public information across an external boundary, other than to an approved party (see the State mutation factor in the Reversibility Classification), is R0.
4. **Look up both matrix cells** (tables below): A by R, and A by AC.
5. **Take the stricter mode**, comparing with the five-rank ordering below ([Combining Access with Reversibility](../std_agent_read_write_access/agent_read_write_access_classification.md#combining-access-with-reversibility)). Where both modes share a rank, both sets of controls apply. The result is a minimum: an institution may apply stricter controls where its own impact assessment warrants, but never weaker ([Reading the Matrix](../std_agent_reversibility/agent_action_reversibility_classification.md#reading-the-matrix)).
6. **Derive the V tier** from the rule box below, and compare it with the V tier the deployment actually provides (for example, a shared service account without a unique agent identity is V0).
7. **List the design requirements** to meet: [by reversibility level](../std_agent_reversibility/agent_action_reversibility_classification.md#design-requirements-by-reversibility-level), [by access level](../std_agent_read_write_access/agent_read_write_access_classification.md#design-requirements-by-access-level) and [by verifiability tier](../std_agent_verifiability/agent_verifiability_classification.md#design-requirements-by-verifiability-tier).

### Mode ordering, least to most strict

Source: [Execution Modes](../std_agent_reversibility/agent_action_reversibility_classification.md#execution-modes).

| Rank | Modes |
|:---|:---|
| 1 | Direct |
| 2 | Execute with Audit Trail |
| 3 | Human Approval Per Action, Checkpoint Approval Required, Escalate to Human and Staged Commit with Review Window (one rank) |
| 4 | Escalate with Dual Approval |
| 5 | Block |

Where a matrix cell offers "Block, or" an alternative, Block is the stricter option ([Block](../std_agent_reversibility/agent_action_reversibility_classification.md#block)).

### Lookup: execution mode by autonomy and reversibility

Copied from the [Autonomy Level and Reversibility Matrix](../std_agent_reversibility/agent_action_reversibility_classification.md#autonomy-level-and-reversibility-matrix).

| Autonomy | R0 (Informational) | R1 (Fully Reversible) | R2 (Partially Reversible) | R3 (Irreversible) |
|:---|:---|:---|:---|:---|
| **A0** (No Agency) | Direct | N/A | N/A | N/A |
| **A1** (Tool-Calling) | Human approval per action | Human approval per action | Human approval per action | Human approval per action |
| **A2** (Workflow) | Direct | Execute with audit trail | Checkpoint approval required | Escalate to human |
| **A3** (Goal-Directed) | Direct | Execute with audit trail | Staged commit with review window | Escalate with dual approval |
| **A4** (Self-Directing) | Direct | Execute with audit trail and anomaly detection | Staged commit with review window | Block, or escalate with dual approval and staged commit |

### Lookup: execution mode by autonomy and access

Copied from the [Autonomy Level and Access Matrix](../std_agent_read_write_access/agent_read_write_access_classification.md#autonomy-level-and-access-matrix).

| Autonomy | AC0 (No Access) | AC1 (Read-Only) | AC2 (Scoped Write) | AC3 (Full Write / Admin) |
|:---|:---|:---|:---|:---|
| **A0** (No Agency) | Direct | N/A | N/A | N/A |
| **A1** (Tool-Calling) | Direct | Human approval per action | Human approval per action | Human approval per action |
| **A2** (Workflow) | Direct | Execute with audit trail | Per the action's reversibility level | Escalate to human |
| **A3** (Goal-Directed) | Direct | Execute with audit trail | Per the action's reversibility level | Escalate with dual approval |
| **A4** (Self-Directing) | Direct | Execute with audit trail and anomaly detection | Per the action's reversibility level | Block, or escalate with dual approval and staged commit |

The AC2 cell defers to the reversibility cell for the action, and is never weaker than the AC1 cell in the same row ([Reading the Matrix](../std_agent_read_write_access/agent_read_write_access_classification.md#reading-the-matrix)).

### V-tier rule box

Source: [Autonomy Level and Required Verifiability](../std_agent_verifiability/agent_verifiability_classification.md#autonomy-level-and-required-verifiability). V tier belongs to the deployment, but The Verifiability standard requires V3 for the actions below.

| Autonomy | Minimum verifiability tier |
|:---|:---|
| A0 | V1 at deployment |
| A1 | V1, with V3 required for any action classified AC3 or R3 |
| A2 | V2, with V3 required for any action classified AC3 or R3 |
| A3 | V2, with V3 required for any R2, R3 or AC3 action taken |
| A4 | V3 |

- Any R3 or AC3 action requires V3 at every autonomy level.
- At A3, an R2 action also requires V3.
- At A3, an AC2 action that is R0 or R1 is routine and requires V2.
- V0 is not an acceptable end state for any agent that performs actions ([V0](../std_agent_verifiability/agent_verifiability_classification.md#v0-unverifiable)).

### Who counts as a human approver

- Every mode that needs a human follows the same rules: the approval must come from a human (an automated policy check or a model reviewer may supplement it but must not replace it); the approver must hold documented authority for the action and must not be one of the individuals who deployed the agent or the Objective-setter (see the glossary of the [Reversibility Classification](../std_agent_reversibility/agent_action_reversibility_classification.md#glossary)) (at A1, the person who requests a tool action, if not one of its deployers and having specified or reviewed the exact action rendered, may approve it where the action is R0 or R1 and the credential is not AC3); the approval must be given before the action takes effect and for that action; and the approval request is rendered from the exact tool-call parameters and bound to a hash of them and of any content they reference ([Reading the Matrix](../std_agent_reversibility/agent_action_reversibility_classification.md#reading-the-matrix)).
- Staged commit uses a designated human reviewer, and an automated policy check may be used in addition ([Staged Commit](../std_agent_reversibility/agent_action_reversibility_classification.md#staged-commit-with-review-window)).
- Escalate to Human needs one designated approving human ([Escalate to Human](../std_agent_reversibility/agent_action_reversibility_classification.md#escalate-to-human)).
- Escalate with Dual Approval needs two independent authorised individuals. They cannot be the same person, and neither can report to the other ([Dual Approval](../std_agent_reversibility/agent_action_reversibility_classification.md#escalate-with-dual-approval)).
- Where the natural approver also approved the standing mandate, an institution can have the mandate approved by a different role, for example a governance committee, so that the officer remains eligible to approve individual actions. This is an organisational choice and not a requirement.

### Common mistakes

| Mistake | Correct reading | Governing section |
|:---|:---|:---|
| Classifying access by what the agent has done, for example "it only ever reads, so AC1" | Access reflects what the credential permits. A read-only history on a write-capable credential is still AC2 or AC3, and the excess access is itself a difference from the standard. | [Access Level Reflects the Credential](../std_agent_read_write_access/agent_read_write_access_classification.md#access-level-reflects-the-credential-not-observed-behaviour) |
| Treating AC as a property of the action | AC belongs to the credential. R belongs to the action. | [Determining the Access Level](../std_agent_read_write_access/agent_read_write_access_classification.md#determining-the-access-level) |
| Using an AC3 credential for a read and treating the read as low risk | AC3 cells apply to any action taken with the credential, including a retrieval. Use a separate AC1 credential for retrievals. | [Reading the Matrix](../std_agent_read_write_access/agent_read_write_access_classification.md#reading-the-matrix) |
| Counting a model reviewer or automated policy check as the human approver | These may supplement but must not replace a human. | [Reading the Matrix](../std_agent_reversibility/agent_action_reversibility_classification.md#reading-the-matrix) |
| Assuming A2 means human approval on every write | At A2 with an AC2 credential the mode comes from the reversibility cell: R1 is Execute with audit trail, R2 is Checkpoint approval required, R3 is Escalate to human. | [Reversibility matrix](../std_agent_reversibility/agent_action_reversibility_classification.md#autonomy-level-and-reversibility-matrix) |
| Assuming AC2 alone is a per-action control | AC2 cells set provisioning conditions. The per-action mode is the reversibility mode. | [Reading the Matrix](../std_agent_read_write_access/agent_read_write_access_classification.md#reading-the-matrix) |
| Fixing R at design time and never re-checking | R is classified at the point of execution. The same write is R2 once a downstream consumer has taken the value, or a known consumer is scheduled to take it. | [Reversibility can change over time](../std_agent_reversibility/agent_action_reversibility_classification.md#reversibility-can-change-over-time) |
| Confusing tamper-evident with tamper-proof | The Verifiability standard requires that alteration is detectable, not that it is physically prevented. | [Tamper-evident (glossary)](../std_agent_verifiability/agent_verifiability_classification.md#glossary) |
| Treating V as an optional extra | The Verifiability standard requires V3 for any AC3 or R3 action, and for R2 at A3. At A4 every action requires V3. | [Combining Verifiability](../std_agent_verifiability/agent_verifiability_classification.md#combining-verifiability-with-autonomy-access-and-reversibility) |
| Classifying a batched or delegated action at the level of a single call or of the sub-agent alone | A workflow behind one tool call is one action assessed over everything it makes binding, including every item in a batch. An action in a delegation chain takes the highest autonomy level of any agent in the chain that chose or sequenced it. | [Autonomy glossary](../std_agent_autonomy/agent_autonomy_levels.md#glossary) |
| Treating a draft or staging write as R1 because only a reviewer reads it | It qualifies only if the approval is the one the matrix requires for the release step, the staging area is readable only by the approvers and the agent, the agent cannot trigger the release, and the release step takes the control for its own R | [Reversibility can change over time](../std_agent_reversibility/agent_action_reversibility_classification.md#reversibility-can-change-over-time) |
| Treating any deletion by the agent as low risk because it is its own data | Only scratch artefacts that only the agent identity creates, writes and reads, and that no other process depends on, are outside the destructive operations. Logs, audit and approval records and evidence never qualify | [Access levels](../std_agent_read_write_access/agent_read_write_access_classification.md#access-levels) |
| Relaxing a mode because the amount is small or the change is large | Reversibility is not size. The matrix gives a minimum: an institution may apply stricter controls where impact warrants, never weaker, and the agent must not set or lower its own impact or reversibility rating. | [Reading the Matrix](../std_agent_reversibility/agent_action_reversibility_classification.md#reading-the-matrix) |

---

## Where to Start

This section is informative and adds no requirements. A team that cannot meet every requirement at once can begin here. Each step follows from the standards.

1. Give each agent its own identity and not a shared account; a shared account is [V0](../std_agent_verifiability/agent_verifiability_classification.md#v0-unverifiable).
2. Give each agent a separate read-only credential (AC1) for retrievals. Example 3 shows what an AC3 credential used for reads costs.
3. Add write credentials (AC2) only where needed, with system-enforced limits on quantity and value.
4. Classify each write action with the procedure above.

A worked starting point: an A2 agent that only reads through an AC1 credential and takes R0 actions needs Execute with audit trail and V2. The A2 x R0 cell is Direct, the A2 x AC1 cell is Execute with audit trail, and the stricter governs. At A1, each of those reads needs human approval per action.

Roles the standards refer to, which a team should be able to name outside its own operating line: the risk owner who sets the AC2 limits; the owner of the consumer inventory and of the reversibility classification; the owner of the sampling plan and of the exception rules for batches; the key-management function for V3; the independent party that verifies V3 evidence; and the approvers, who need documented authority (deputies are an open question).

---

## Worked Examples

All names are generic. The examples apply the matrices as written. They do not define institution-specific impact assessments, which each institution applies under its own risk materiality framework.

### Example 1: Reconciliation agent updates a break status (A2, AC2, R1; then R2)

A reconciliation agent follows a fixed playbook with an approved action list, and escalates anything outside it. It holds a write credential enforced by the break-management system to change only the status field of breaks it has already matched (a field only the agent writes on those breaks, empty or last written by the agent before its update), limited by the system to 500 updates in any rolling 24 hours, set by a risk owner outside the operating line from observed volume with stated headroom, across all credentials the deployment holds for the system. It cannot delete records or change schemas or permissions, and its queries use a separate read-only role. It sets one break to "Matched - pending correction".

**Case 1A: nothing downstream has consumed the field.** The system keeps a versioned history and a tested rollback usable for 24 hours. No system or report consumes the field, none is scheduled to read it, staff do not act on the value, and the independent owner's consumer inventory lists no consumer.

| Step | Determination | Reason | Governing section |
|:---|:---|:---|:---|
| 1. Autonomy | A2 | Executes a predefined procedure from a fixed approved action list, with escalation outside it | [A2 definition](../std_agent_autonomy/agent_autonomy_levels.md#autonomy-level-definitions) |
| 2. Access | AC2 | Write is limited to one enumerated field on records already matched, with no deletion, schema or permission change, and the system caps it at 500 updates in any rolling 24 hours, set outside the operating line. Queries use a separate read-only role | [AC2](../std_agent_read_write_access/agent_read_write_access_classification.md#access-levels) |
| 3. Reversibility | R1 | State is mutated, a verified rollback exists, no system, report or person acts on the value and none is scheduled to, and the independent owner's consumer inventory lists none | [R1](../std_agent_reversibility/agent_action_reversibility_classification.md#reversibility-levels) |
| 4. Matrix cells | A2 x R1: "Execute with audit trail". A2 x AC2: "Per the action's reversibility level" | The AC2 cell defers to the reversibility cell | [Reading the Matrix](../std_agent_read_write_access/agent_read_write_access_classification.md#reading-the-matrix) |
| 5. Stricter mode | Execute with audit trail | Both resolve to the same mode. Retrievals via the read-only role are also at least Execute with audit trail (A2 x AC1) | [Mode ordering](../std_agent_reversibility/agent_action_reversibility_classification.md#execution-modes) |
| 6. V tier | V2 | A2 minimum. V3 is only required for AC3 or R3 actions | [V-tier table](../std_agent_verifiability/agent_verifiability_classification.md#autonomy-level-and-required-verifiability) |

Result: no human approval is needed per write. The R1 control is a tamper-evident audit record plus a verified undo mechanism.

Key design requirements: verified undo or rollback API tested at deployment; reversal window defined and enforced (24 hours here); audit trail covers both the write and any reversal; alert if a triggered reversal is not completed in the window ([R1](../std_agent_reversibility/agent_action_reversibility_classification.md#r1-fully-reversible)). Documented and reviewed write scope; write credential distinct from and narrower than the read credential; the tool layer, not the agent, rejects out-of-scope writes and enforces the 500-update rolling 24-hour cap ([AC2](../std_agent_read_write_access/agent_read_write_access_classification.md#ac2-scoped-write)). Append-only or hash-chained log with identity bound to entries ([V2](../std_agent_verifiability/agent_verifiability_classification.md#v2-tamper-evident)).

**Case 1B: the same write, but the daily management report extract is scheduled to read the field.** Nothing about the agent, the playbook or the credential changes.

| Step | Determination | Reason | Governing section |
|:---|:---|:---|:---|
| 1 to 2. Autonomy, access | A2, AC2 (unchanged) | Autonomy and access describe the deployment and credential, not the moment | [Determining the Access Level](../std_agent_read_write_access/agent_read_write_access_classification.md#determining-the-access-level) |
| 3. Reversibility | R2 | The field can be restored, but a scheduled downstream report will capture the value, so a correction note would be needed | [Downstream propagation](../std_agent_reversibility/agent_action_reversibility_classification.md#determining-the-reversibility-level) |
| 4. Matrix cells | A2 x R2: "Checkpoint approval required". A2 x AC2: per reversibility | AC2 defers to the reversibility cell | [Reversibility matrix](../std_agent_reversibility/agent_action_reversibility_classification.md#autonomy-level-and-reversibility-matrix) |
| 5. Stricter mode | Checkpoint approval required | Human approval at a workflow checkpoint | [Checkpoint Approval Required](../std_agent_reversibility/agent_action_reversibility_classification.md#checkpoint-approval-required) |
| 6. V tier | V2 | At A2, V3 is required only for AC3 or R3 | [V-tier table](../std_agent_verifiability/agent_verifiability_classification.md#autonomy-level-and-required-verifiability) |

Result: the workflow pauses for human approval. The Reversibility standard has the checkpoint present the action details, the downstream systems affected and the compensating actions available. Added requirements: identified downstream consumers, tested compensating actions, a pre-action snapshot and a downstream impact assessment for the reviewer ([R2](../std_agent_reversibility/agent_action_reversibility_classification.md#r2-partially-reversible)). The Reversibility standard requires systems to classify R at the point of execution, not only at design time.

### Example 2: Goal-directed agent releases a held payment (A3, AC2, R3)

A goal-directed agent plans its own steps and delegates to three pre-registered sub-agents, with a supervisor reviewing at two milestones. Its gateway credential permits one operation, "release a held payment instruction", for pre-validated items in the exception queue. The gateway enforces that scope outside the agent's control, under change control, and caps count and value per rolling 24 hours in aggregate, with limits set by a risk owner outside the operating line. Its sub-agents use read-only credentials. It releases a held outgoing payment to an external beneficiary. The gateway has no recall function once an instruction is released.

| Step | Determination | Reason | Governing section |
|:---|:---|:---|:---|
| 1. Autonomy | A3 | Decomposes a goal itself, chooses tools, delegates to registered agents, and is reviewed at milestones | [A3 definition](../std_agent_autonomy/agent_autonomy_levels.md#autonomy-level-definitions) |
| 2. Access | AC2 | One enumerated, non-destructive operation on pre-validated items, with count and value capped by the gateway. No creation, amendment, deletion or permission change | [AC2](../std_agent_read_write_access/agent_read_write_access_classification.md#access-levels) |
| 3. Reversibility | R3 | The instruction crosses an organisational boundary to an external payment network, with no technical undo | [R3 and external boundary](../std_agent_reversibility/agent_action_reversibility_classification.md#reversibility-levels) |
| 4. Matrix cells | A3 x R3: "Escalate with dual approval". A3 x AC2: "Per the action's reversibility level" | AC2 defers to R3 | [Combining Access with Reversibility](../std_agent_read_write_access/agent_read_write_access_classification.md#combining-access-with-reversibility) |
| 5. Stricter mode | Escalate with Dual Approval (rank 4) | Narrow scope does not relax R3. R3 requirements apply in addition to the AC2 requirements | [Combining Access with Reversibility](../std_agent_read_write_access/agent_read_write_access_classification.md#combining-access-with-reversibility) |
| 6. V tier | V3 | Any R3 action requires V3, and A3 requires V3 for R2, R3 or AC3 | [V-tier table](../std_agent_verifiability/agent_verifiability_classification.md#autonomy-level-and-required-verifiability) |

Result: execution mode Escalate with Dual Approval; V3. Had the action been R2 instead, the A3 x R2 cell is "Staged commit with review window", still with V3 at A3.

**What "human approver" means here.** The Reversibility standard requires two independent authorised individuals to approve before release. They cannot be the same person, neither can report to the other, and neither can be one of the individuals who deployed the agent or the Objective-setter (see the [Reversibility Classification glossary](../std_agent_reversibility/agent_action_reversibility_classification.md#glossary)). A model reviewer or automated policy check may add assurance but cannot be either approver.

Key design requirements, per the cited standards ([R3](../std_agent_reversibility/agent_action_reversibility_classification.md#r3-irreversible), [V3](../std_agent_verifiability/agent_verifiability_classification.md#v3-attested), [AC2](../std_agent_read_write_access/agent_read_write_access_classification.md#ac2-scoped-write)):

- Verify, before the point of no return, that authority, policy, evidence and control conditions are satisfied.
- Record the pre-action approval: action details, irreversibility classification, downstream impact, both approver identities and timestamp, in a tamper-evident record.
- Provide a kill switch or circuit breaker the agent cannot disable.
- Identify downstream consumers, define and test compensating actions (for example a request to the beneficiary bank, made outside the gateway), and capture pre-action snapshots.
- Produce a signed, per-action attestation, verifiable independently of the operator, with signing keys held in a key-management system administered outside the operating line and an independent time source.
- Meet the AC2 scope, credential, limit and server-side rejection requirements.

### Example 3: Read-only agent holding an administrative credential (A2, AC3, R0)

A playbook agent supports periodic customer file review. It only runs SELECT queries and has never changed data, and its instructions say not to. To save time it was given the data platform administrators' database role, which can also write, delete, alter structures and grant permissions.

| Step | Determination | Reason | Governing section |
|:---|:---|:---|:---|
| 1. Autonomy | A2 | Fixed playbook with an approved action list, escalating outside it | [A2 definition](../std_agent_autonomy/agent_autonomy_levels.md#autonomy-level-definitions) |
| 2. Access | AC3 | The role permits schema, permission and bulk or destructive operations. Observed read-only behaviour and prompt instructions do not change the classification | [Access Level Reflects the Credential](../std_agent_read_write_access/agent_read_write_access_classification.md#access-level-reflects-the-credential-not-observed-behaviour) |
| 3. Reversibility | R0 | The queries change nothing and the results stay inside the institution | [R0](../std_agent_reversibility/agent_action_reversibility_classification.md#reversibility-levels) |
| 4. Matrix cells | A2 x R0: "Direct". A2 x AC3: "Escalate to human" | AC3 cells apply to any action taken with the credential, including a retrieval | [Reading the Matrix](../std_agent_read_write_access/agent_read_write_access_classification.md#reading-the-matrix) |
| 5. Stricter mode | Escalate to Human (rank 3) | Higher than Direct (rank 1) | [Mode ordering](../std_agent_reversibility/agent_action_reversibility_classification.md#execution-modes) |
| 6. V tier | V3 | An A2 action using an AC3 credential, including a retrieval, requires V3 | [V-tier table](../std_agent_verifiability/agent_verifiability_classification.md#autonomy-level-and-required-verifiability) |

Result as provisioned: every retrieval needs a human decision and V3 evidence, plus the [AC3 requirements](../std_agent_read_write_access/agent_read_write_access_classification.md#ac3-full-write--administrative) (time-bound provisioning with business justification, pre-action approval record, no privilege self-escalation, independent access review). That is impractical for a playbook agent, and the credential audit finding itself needs remediation.

**Remediation: use an AC1 credential for the retrievals.** The Access standard notes that retrievals can avoid this by using a separate lower-privilege (AC1) credential.

| Step | After remediation | Reason | Governing section |
|:---|:---|:---|:---|
| 2. Access | AC1 | Read-only role enforced at the database layer, with no write, delete, schema or grant capability reachable | [AC1 requirements](../std_agent_read_write_access/agent_read_write_access_classification.md#ac1-read-only) |
| 4. Matrix cells | A2 x R0: "Direct". A2 x AC1: "Execute with audit trail" | The AC1 cell is stricter than Direct, so it governs | [Access matrix](../std_agent_read_write_access/agent_read_write_access_classification.md#autonomy-level-and-access-matrix) |
| 5. Stricter mode | Execute with audit trail | Rank 2 beats rank 1 | [Mode ordering](../std_agent_reversibility/agent_action_reversibility_classification.md#execution-modes) |
| 6. V tier | V2 | A2 minimum, with no AC3 or R3 action | [V-tier table](../std_agent_verifiability/agent_verifiability_classification.md#autonomy-level-and-required-verifiability) |

Remaining requirements: read-only enforced at the infrastructure layer rather than by prompt, logged queries, minimum-necessary field scope for sensitive data, and a unique agent identity per credential. Leaving the AC3 credential provisioned but unused would still be an AC3 finding, because access level reflects what the credential permits.

### Example 4: Onboarding agent sends a batch of reminder emails (A2; drafts AC2 and R1; release R3)

An onboarding agent follows a fixed playbook with an approved action list, and escalates anything outside it. Each morning it prepares up to 300 reminder emails, each asking a corporate client for documents still missing from its onboarding file. All emails use one approved template and differ only in the client's name and the list of missing items. The agent reads the onboarding file through a separate read-only credential.

The agent writes the prepared drafts to a staging queue. Its credential can create drafts but cannot delete or overwrite them. The queue owner can withdraw a draft within a defined reversal window, using a tested mechanism. The queue has no export path. The independent owner's consumer inventory confirms that the only readers of the queue are the agent and the approvers (who meet the human approval rules), apart from the release itself, which is classified as its own action. The agent cannot trigger the release by any means. The queue accepts at most 400 drafts in any rolling 24 hours, set by a risk owner outside the operating line from observed volume with stated headroom, in aggregate across the credentials held for the queue.

A human releases an approved batch with one operation in the release console of the mail platform. The send credential is held by that console, and is not available to the agent or to the team that operates it. The mail gateway allows sending only from the onboarding mailbox, only to the contact registered for the client, and only with approved template versions. It caps sending at 400 emails in any rolling 24 hours, set by a risk owner outside the operating line from observed volume with stated headroom, across all credentials held for the mail system. The gateway is under change control and outside the agent's control. A sent email cannot be recalled.

| Step | Preparing the drafts | Releasing the batch | Governing section |
|:---|:---|:---|:---|
| 1. Autonomy | A2 | A2 | [A2 definition](../std_agent_autonomy/agent_autonomy_levels.md#autonomy-level-definitions) |
| 2. Access | AC2: the agent creates drafts in the staging queue, create-only, with the 400-per-24-hours limit enforced by the queue | AC0 for the agent: it holds no send credential or tool binding for the mail send. The standards give no access level for a credential that a human uses in a console, so the gateway limits (send-only, registered contact, approved templates, 400 per rolling 24 hours) are treated as controls on the release step and not as an AC determination. This is an assumption of the example | [AC2](../std_agent_read_write_access/agent_read_write_access_classification.md#access-levels) |
| 3. Reversibility | R1: the queue owner can withdraw a draft within the defined reversal window using a tested mechanism. No consumer has acted on a draft and none is scheduled: the independent owner's inventory lists only the agent and the approvers as readers, an approver reads a draft only to approve, reject or release it (not consumption under rule 3), and the agent cannot trigger the release | R3: an email to an external party that cannot be recalled. The release step is classified as an action whoever executes it. The example treats the single console operation as the one call behind which the batch sits, so the batch is one action and takes the highest R of any item (an assumption, because the standards do not address a human console operation expressly) | [Reversibility can change over time](../std_agent_reversibility/agent_action_reversibility_classification.md#reversibility-can-change-over-time) |
| 4. Matrix cells | A2 x R1: "Execute with audit trail". A2 x AC2: "Per the action's reversibility level" | A2 x R3: "Escalate to human". A2 x AC0: "Direct" | [Reversibility matrix](../std_agent_reversibility/agent_action_reversibility_classification.md#autonomy-level-and-reversibility-matrix) and [access matrix](../std_agent_read_write_access/agent_read_write_access_classification.md#autonomy-level-and-access-matrix) |
| 5. Stricter mode | Execute with audit trail | Escalate to Human (rank 3) | [Combining Access with Reversibility](../std_agent_read_write_access/agent_read_write_access_classification.md#combining-access-with-reversibility) |
| 6. V tier | V2: the A2 minimum, with no R3 or AC3 action | V3: any R3 action requires V3 | [V-tier table](../std_agent_verifiability/agent_verifiability_classification.md#autonomy-level-and-required-verifiability) |

Result: the 300 drafts need no approval of their own, because they are R1 writes. The release is one R3 action, a batch, so one human approval can cover it if the batch conditions in [Reading the Matrix](../std_agent_reversibility/agent_action_reversibility_classification.md#reading-the-matrix) are met. In this illustration they look like this:

- **What the approver sees.** A summary of the whole batch (the number of emails, totals, the template version and the number of exceptions), and a sample. For each sampled email the approver sees the rendered text beside the source onboarding record and the registered-contact record, so the approver can confirm that each listed item is actually missing.
- **What counts as an exception.** An item that fails rules set by the control plane or an independent owner, for example a recipient who is not the registered contact, a template version that is not approved, a client on a do-not-contact list, a client whose file status changed after the draft was prepared, a client with an open dispute, or a recipient address changed recently. The agent may add exceptions but may not remove them.
- **How the sample is drawn.** The control plane draws it after the batch is fixed, with randomness the agent cannot observe or influence. It includes every exception and a random part greater than zero, sized by the sampling plan, which is owned outside the operating line.
- **What the approval binds.** A hash of the exact contents of each email (recipient, template version and text), in addition to the hash of the tool-call parameters.
- **What the system enforces.** The gateway rejects any email outside the approved batch, and a reconciliation after the run shows that the emails sent equal the emails approved.
- **If the sample shows an error.** The batch is not approved as submitted. The person accountable for the batch contents first finds the cause and reviews the rest of the batch for the same defect, and the rejection is logged. The batch can then be corrected and resubmitted with a fresh sample. Approving a batch does not lower the execution mode.

The standards add further conditions on the sample draw, resubmission and logging. See the Approving a batch rule in [Reading the Matrix](../std_agent_reversibility/agent_action_reversibility_classification.md#reading-the-matrix).

**Who can approve.** One designated human with documented authority for client communications. The approver cannot be one of the individuals who deployed the agent, or the Objective-setter, which here means the Head of Onboarding who approved the standing mandate and the product owner who drafted it. A person who only monitors or starts the run is not excluded on that ground. If the designated approver is unavailable, the batch is not released that day, and the standards give no deputy rule (see Known Limits). The control plane renders the approval request from the exact contents of the batch. The standards do not require the approver and the person who operates the console to be different people.

**What the V3 evidence is.** The attestation may be a single signed statement over a manifest that binds the recipient, template version and content hash of each email, so that any email can later be shown to belong to the attested batch. The keys are held outside the operating line, verification works offline, and there is an independent time source. The reconciliation after the run is attested too.

**What would change the answer**, using the standards as written:

- If the agent chose between separate procedures, it would be A3, and the release would be A3 x R3, which is Escalate with dual approval.
- If the quantity limit on the queue credential were not system-enforced, were set inside the operating line, or were not aggregated across the credentials held, that credential would be AC3, and every action through it would take "Escalate to human" at A2, with V3, instead of Execute with audit trail and V2.
- If another process read the drafts to decide, report or communicate, a draft would have a consumer and be R2, so each draft write would take "Checkpoint approval required". It would be R3 if that process reached an external boundary.
- If the template changed per client, the classification would not change (R3, Escalate to human, V3), but the template-version rule and the sample would no longer describe the batch, and the standards do not say how to approve it.

**Not covered by this example:** bounces and retries (see the retry rule in the [Autonomy glossary](../std_agent_autonomy/agent_autonomy_levels.md#glossary)), client replies, attachments, multiple contacts per client, languages, and send-time cut-offs. For comparison, if the agent only prepared drafts and a human composed and sent the emails, the agent would take no external action. That shows how the classification works and is not a recommendation.

Selected design requirements, not a full list, per the cited standards ([R3](../std_agent_reversibility/agent_action_reversibility_classification.md#r3-irreversible), [V3](../std_agent_verifiability/agent_verifiability_classification.md#v3-attested), [AC2](../std_agent_read_write_access/agent_read_write_access_classification.md#ac2-scoped-write)): verify before release that authority, policy, evidence and control conditions are satisfied; record the approval with the approver identity and timestamp in a tamper-evident record; provide a kill switch the agent cannot disable; identify the downstream consumers of a sent email and define a compensating action. A correction email is a new R3 external send that needs its own approval, and it is not an undo. For the drafts, the R1 requirements apply: a tested withdrawal mechanism, a defined and enforced reversal window (its length is for the institution to set), an audit trail of any reversal, and an alert if a reversal is not completed in the window.

This example does not resolve the known limits on batch size and sampling or on fixed-template notices, and it is neither a compliant design nor a recommendation.

---

## Known Limits and Open Questions

This section is informative. Review observations on the four standards found the classification mechanics followable, and also found points the standards do not settle. This crosswalk does not settle them either. A reviewer may record the assumption made for each.

- **Batch size and sampling.** The standards allow one approval and one attestation for a batch, bound to its contents. They do not say how large a batch may be, or what minimum sample size or method the sampling plan must use.
- **Rate and aggregate limits.** AC2 requires a system-enforced cap on quantity and, where relevant, value, set by a risk owner and sized to the documented business maximum. The standards set no numeric limit and no aggregate limit across different kinds of action (AC2 does require aggregation across the credentials held for the same system).
- **Brokered, just-in-time and composed credentials.** The Access standard classifies an agent that can obtain a credential without an independent human approval at the highest level it can obtain. It does not address how a broker is designed, what a credential minted by the agent inherits, or credentials that together reach more than each does alone.
- **Review of the classification.** The autonomy level, access level, reversibility and materiality of an agent are assessed by the team that operates it; the standards do not require that assessment to be reviewed by someone outside the operating line.
- **Approval quality.** The standards require human approvals but set nothing on review time, approval and rejection rates, workload or fatigue.
- **Approval volume at A1.** Every retrieval needs a human approval at A1, which can be very large at volume.
- **V3 operating evidence.** The standards do not set retention periods for attestations and keys, key recovery, anchoring of hash-chain heads, behaviour when signing is unavailable, or a completeness check that every executed R3 or AC3 action has an attestation.
- **Signing control.** Who requests V3 signatures at runtime, and whether the signing function checks the approvers' signed records itself, is not stated.
- **Existing controls.** Whether an existing maker-checker control satisfies the approver rules is not stated.
- **Evidence, confidentiality and erasure.** How logging and attestation requirements interact with tipping-off, suspicious-activity confidentiality and data erasure.
- **Decisions vested in a named officer.** How the approver rules apply where law gives a decision to a named officer.
- **Time-critical operation.** Approver availability, deputies, cut-offs and emergency access. Actions that stop harm, such as a withdrawal, hold or freeze, follow the same modes as actions that cause it, and the standards give no emergency path.
- **Customer-facing agents.** The standards do not say whether a message to a customer is treated like a message to staff. On the current wording, a customer's own confirmation does not meet the human approval rules.
- **Fixed-template notices.** An external message is R3 even when it is a fixed template sent to a registered contact. The standards offer batch approval but no pre-approved template class.
- **Delegation chain.** The standards do not say who attests the chain of agents that sequenced an action.
- **Erasure at processors and in backups.** A deletion request to a processor depends on its cooperation and cannot be verified, and backup and sub-processor copies are not addressed.
- **A3 or A4 where review happens only after the fact.** Whether next-day review is a milestone.
- **Runtime lineage.** The standards say to assume consumption where it is not known. They do not say how a system learns, at the moment of execution, which downstream processes will consume a result.

---

## How to Record the Result

A suggested record for an architecture review (a template, not a requirement). A difference from these documents is an open item to record and remedy, and is not by itself a deficiency. Each row cites the section relied on. A completed record for Example 2 follows the template. The row on stricter controls records whether the institution's own impact assessment required more than the matrix minimum. The matrices set a floor and the standards prescribe no impact scale, so the entry names the decision and its owner. A "yes" would state the extra control and the reason, for example a checkpoint approval added to a very large but fully reversible change.

| Field | Entry |
|:---|:---|
| Agent / deployment | |
| Action reviewed | |
| Autonomy level (A) and reason | |
| Credential and access level (AC) and reason, including the system-enforced limits on quantity and value | |
| Reversibility level (R) at execution time and reason | |
| Undo mechanism and consumer inventory relied on for R, or a note that they were not known | |
| Matrix cell, A x R | |
| Matrix cell, A x AC | |
| Governing execution mode (stricter, per ordering) | |
| Stricter controls required by the institution's impact assessment? | |
| Verifiability tier (V) required and provided | |
| Human approver(s) and role | |
| Design requirements to meet (R, AC, V) | |
| Open items and remediation | |
| Reviewer, date, version of these documents used, next re-assessment trigger | |

### Worked record: Example 2

This record is illustrative. The names, limits and findings are invented to show how the template is filled in, and they do not describe any real institution.

| Field | Entry |
|:---|:---|
| Agent / deployment | Payment exceptions agent, production, outgoing payments |
| Action reviewed | Release one held outgoing payment instruction to an external beneficiary through the payments gateway |
| Autonomy level (A) and reason | A3. The agent decomposes its goal, chooses its tools and delegates to three registered sub-agents, with a supervisor reviewing at two milestones. Actions taken by the sub-agents are classified at A3 as well, under the delegation-chain rule ([Autonomy glossary](../std_agent_autonomy/agent_autonomy_levels.md#glossary)). |
| Credential and access level (AC) and reason, including the system-enforced limits on quantity and value | AC2. The gateway credential permits one enumerated operation ("release a held payment instruction") on pre-validated items, with no creation, amendment, deletion or permission change. The gateway enforces that scope outside the agent's control, under change control. It also caps releases at 300 instructions and 5,000,000 in value per rolling 24 hours, in aggregate across the credentials held, with the limits set by the payments risk owner from observed volume with stated headroom. The sub-agents use separate read-only (AC1) credentials. |
| Reversibility level (R) at execution time and reason | R3. The instruction crosses an organisational boundary to an external payment network, and the gateway has no recall function once it is released. |
| Undo mechanism and consumer inventory relied on for R, or a note that they were not known | No technical undo. A recall request to the beneficiary bank depends on that bank's agreement, so it is not an undo ([rule 4](../std_agent_reversibility/agent_action_reversibility_classification.md#reversibility-can-change-over-time)). Known consumers are the payment network, the beneficiary bank, and the reconciliation and reporting feeds. The inventory is kept by payments operations control, which is outside the operating line, and was last checked on the review date. |
| Matrix cell, A x R | A3 x R3: "Escalate with dual approval" |
| Matrix cell, A x AC | A3 x AC2: "Per the action's reversibility level", never weaker than the A3 x AC1 cell ("Execute with audit trail") |
| Governing execution mode (stricter, per ordering) | Escalate with Dual Approval (rank 4). The R3 requirements apply in addition to the AC2 requirements. |
| Stricter controls required by the institution's impact assessment? | No. Under the institution's own materiality framework, the payments risk owner rated this use case medium materiality and judged the matrix minimum (dual approval and V3) sufficient. The rating, the decision and the owner are recorded in the use-case register. |
| Verifiability tier (V) required and provided | Required: V3 (an R3 action, and A3 requires V3 for R2, R3 or AC3). Provided today: V2. |
| Human approver(s) and role | Two humans: a payments operations supervisor and a treasury operations manager, each with documented authority for the payment value. Neither deployed the agent, neither is the Objective-setter (the standing mandate was approved by the Head of Payments Operations and drafted by the product owner, who are both excluded), and neither reports to the other. Each approval is rendered from the exact instruction parameters and bound to a hash of them and of any content they reference. The supervisor's milestone review is not an approval. |
| Design requirements to meet (R, AC, V) | R3: verify authority, policy, evidence and control conditions before the point of no return; a tamper-evident approval record with both approver identities and a timestamp; a kill switch the agent cannot disable; identified consumers, tested compensating actions and pre-action snapshots. AC2: documented and reviewed scope, a write credential distinct from the read credentials, and server-side rejection and enforcement of the limits. V3: a signed per-action attestation, signing keys held outside the operating line, offline verification, and an independent time source. |
| Open items and remediation | 1. V3 is not yet provided. The platform team, which is part of the operating line, administers the signing keys. Remediation: move key administration to the security function before go-live. 2. The kill switch has not been tested on the agent's execution path. Remediation: test it before go-live. |
| Reviewer, date, next re-assessment trigger | Architecture review board; record the review date and the version of the documents used. Re-assess on any change to the gateway scope or limits, a new sub-agent, a new downstream consumer, or at the annual review. |
