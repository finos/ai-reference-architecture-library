# Agent Standards

Four linked classifications for AI agents in financial institutions, and an informative crosswalk that shows how to apply them together.

## About this draft

Version 0.1 (December 2026), a draft for community review. These documents give financial institutions a common way to decide how much control an AI agent's action requires and what evidence to retain. Institutions may adopt them in full, tailor them, or draw on individual parts. Feedback and contributions are welcome. The documents are guidance and are not legal, regulatory or compliance advice.

## Reading order

| # | Document | Question it answers | Levels |
|:---|:---|:---|:---|
| 1 | [Agent Autonomy Levels](std_agent_autonomy/agent_autonomy_levels.md) | How independently does the agent decide? | A0 to A4 |
| 2 | [Agent Read/Write Access Classification](std_agent_read_write_access/agent_read_write_access_classification.md) | What can the agent reach? | AC0 to AC3 |
| 3 | [Agent Action Reversibility Classification](std_agent_reversibility/agent_action_reversibility_classification.md) | Can the outcome be undone if the agent is wrong? | R0 to R3 |
| 4 | [Agent Verifiability Classification](std_agent_verifiability/agent_verifiability_classification.md) | After the fact, can the evidence be trusted? | V0 to V3 |
| 5 | [Agent Standards Crosswalk and Cheat Sheet](std_agent_crosswalk/agent_standards_crosswalk.md) (informative) | How do the four apply together to a real use case? | Not applicable |

The crosswalk adds no requirements. If it conflicts with the four standards, the four standards govern.

## Where to begin

If you are new to these documents, read the crosswalk's [Where to Start](std_agent_crosswalk/agent_standards_crosswalk.md#where-to-start) section, then the [worked examples](std_agent_crosswalk/agent_standards_crosswalk.md#worked-examples): a reconciliation agent, a payment release, a read-only agent holding an administrative credential, and a batch of reminder emails. The [record template](std_agent_crosswalk/agent_standards_crosswalk.md#how-to-record-the-result) is followed by a completed record for one of them.

## Open questions

The standards do not settle everything. The crosswalk's [Known Limits and Open Questions](std_agent_crosswalk/agent_standards_crosswalk.md#known-limits-and-open-questions) lists what is left open, including review of the classification itself, approval quality, batch size and sampling, brokered credentials, and customer-facing agents.

## Relationship to existing practice

These documents adapt established controls for AI agents rather than replace them: least privilege, change-management backout, maker-checker (dual authorisation) and tamper-evident audit logging. They add a way to classify an agent action on four axes and to combine the results. They are meant to be used alongside frameworks such as the NIST AI Risk Management Framework and the supervisory guidance that the standards cite.

## Licence

Released under the repository's [Apache-2.0 licence](../../LICENSE).
