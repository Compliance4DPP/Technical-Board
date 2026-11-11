---
Decision Record Template

id: ATDR-NNNN
title: "<Short title: the problem solved and the solution chosen>"
status: proposed            # proposed | accepted | rejected | deprecated | superseded by ATDR-XXXX
category: architecture      # architecture | technical | data-model | security | interoperability | tooling
date-proposed: YYYY-MM-DD
date-decided: YYYY-MM-DD    # leave empty until the board decides
proposer: "<Name, Partner organisation>"
owner: "<Person responsible for implementation>"
work-packages: [WP-x]
deciders: [ "<Partner A>", "<Partner B>", "<Partner C>" ]   # board members entitled to vote
consulted: [ ]              # experts / partners whose input was sought (two-way)
informed: [ ]               # stakeholders kept up to date (one-way)
supersedes: [ ]             # ATDR ids replaced by this record
related: [ ]                # related ATDRs, GitHub issues, PRs
review-by: YYYY-MM-DD       # optional: date to re-validate the decision
---

<!--
HOW TO USE THIS TEMPLATE
1. Open a GitHub issue labelled `atdr-request` describing the blocker.
2. Copy this file, fill in at least sections 1–5, and open a pull request.
   The PR is the discussion venue; status stays `proposed`.
3. The Architecture and Technical Decision Board (ATDB) decides in its session
   (or asynchronously in the PR within the agreed deadline).
4. Fill in sections 6–7, set status + date-decided, and merge the PR.
5. Accepted records are immutable. To change a decision, write a new ATDR that
   supersedes it and set the old record's status to `superseded by ATDR-XXXX`.
Delete this comment and any guidance text in <angle brackets> before merging.
-->

# ATDR-NNNN: <Title>

## 1. Context and Problem Statement

<Describe the situation and the problem in 2–5 sentences. What has to be decided, and why now?
Phrase the core question explicitly, e.g. "Which identifier scheme do we use for DPP product instances?">

## 2. Blocker and Impact

| Item | Details |
|---|---|
| What is blocked | <Components, tasks, deliverables or milestones that cannot proceed> |
| Affected partners | <Which consortium members are affected> |
| Decision needed by | <YYYY-MM-DD and the reason, e.g. milestone MS-x, deliverable D-x.y> |
| Cost of delay | <What happens if no decision is taken in time> |

## 3. Decision Drivers

<List the forces and criteria that the options are evaluated against. Prioritise them.>

- **Regulatory compliance:** <e.g. ESPR requirements, delegated acts, applicable harmonised standards>
- **Interoperability:** <e.g. alignment with relevant standards, data spaces, existing partner systems>
- **Data sovereignty and security:** <access control, confidentiality, trust model>
- **Feasibility:** <effort, skills, timeline within the project>
- **Sustainability beyond the project:** <maintainability, licensing, exploitation>
- <further project-specific drivers>

## 4. Considered Options

1. **Option A:** <short name>
2. **Option B:** <short name>
3. **Option C:** <short name>

<Including "do nothing / defer" as an option is encouraged if it is realistic.>

## 5. Pros and Cons of the Options

### Option A: <name>

<Short description, link to spec or prototype if available.>

- ✅ Good, because <argument>
- ✅ Good, because <argument>
- ❌ Bad, because <argument>
- ⚖️ Neutral, because <argument>

### Option B: <name>

- ✅ Good, because <argument>
- ❌ Bad, because <argument>

### Option C: <name>

- ✅ Good, because <argument>
- ❌ Bad, because <argument>

### Comparison (optional)

| Decision driver | Option A | Option B | Option C |
|---|---|---|---|
| Regulatory compliance | ++ | + | o |
| Interoperability | + | ++ | – |
| Feasibility | o | – | ++ |

<Scale: ++ strong fit, + fit, o neutral, – poor fit, –– blocking>

## 6. Decision Outcome

**Chosen option:** Option <X>, because <justification referencing the decision drivers>.

<Scope of the decision: what it applies to and, explicitly, what it does NOT cover.>

### Consequences

- **Positive:** <what becomes easier or possible>
- **Negative:** <trade-offs, technical debt, risks accepted>
- **Risks and mitigations:** <risk → mitigation>

### Follow-up Actions

| Action | Owner | Due | Tracking |
|---|---|---|---|
| <e.g. update reference architecture diagram> | <Name / Partner> | YYYY-MM-DD | #<issue> |
| <e.g. adapt API specification> | <Name / Partner> | YYYY-MM-DD | #<issue> |

### Validation

<How will we confirm the decision works as intended? e.g. passing integration test, pilot result, review at milestone MS-x.>

## 7. Board Decision Record

| Field | Value |
|---|---|
| Decided in | <ATDB meeting #N on YYYY-MM-DD / asynchronously in PR #N> |
| Quorum reached | <yes / no – x of y partners represented> |
| Decision rule applied | <e.g. consensus / simple majority / qualified majority per board rules> |
| Result | <accepted / rejected / deferred to YYYY-MM-DD> |

### Votes

| Partner | Representative | Vote | Comment |
|---|---|---|---|
| <Partner A> | <Name> | Approve | |
| <Partner B> | <Name> | Approve | |
| <Partner C> | <Name> | Abstain | <reason> |
| <Partner D> | <Name> | Object | <see dissenting opinions> |

### Dissenting Opinions and Conditions

<Document objections, minority positions and any conditions attached to the approval.
Recording dissent keeps the decision transparent and makes later reviews easier.>

## 8. References

- <Links to GitHub issues, PRs, meeting minutes, specifications, standards, prototypes>

## 9. Change Log

| Date | Change | Author |
|---|---|---|
| YYYY-MM-DD | Initial proposal | <Name> |
| YYYY-MM-DD | Accepted by ATDB | <Name> |
