# Project Knowledge Standards

| Field | Value |
|-------|-------|
| `id` | `project-knowledge-standards` |
| `title` | Project Knowledge Standards |
| `status` | `draft` |
| `version` | `0.1.0` |
| `scope` | `core` |
| `summary` | Reusable Core standard for what Consumer project knowledge should record, which documents are optional or conditional, and how evidence, ownership, and secrets are handled. |
| `owner_role` | `core-maintainer` |

This document is a Core Knowledge **definition**. It follows [`../docs/SKILL_KNOWLEDGE_CONVENTIONS.md`](../docs/SKILL_KNOWLEDGE_CONVENTIONS.md).

**Authority:** Core Knowledge is **L6** by default. It does not grant execution authority, replace Consumer ADRs (**L2**), override explicitly adopted Consumer local policies (**L3**), or weaken non-overridable **L0** constraints. Instruction precedence remains Framework Contract §7 / [`../AGENTS.md`](../AGENTS.md) §2. AI recommends; humans decide.

This document states **what** and **why**. It is not a Skill, Workflow, Checklist, template pack, or retrieval engine. How to inspect a repository remains [`../skills/repository_analysis.md`](../skills/repository_analysis.md).

---

## 1. Purpose and scope

**Project Knowledge** is the Consumer-owned record of a project: what it is, how it is built, which decisions stand, and where that information lives.

This standard helps humans and agents keep that record honest and reusable. It does not populate a Consumer repository and it does not require a fixed directory tree.

### In scope

- Which information matters
- When a separate file is justified
- How document types relate
- How evidence, freshness, language, and secrets are treated

### Out of scope

- Step-by-step repository analysis (use the Repository Analysis Skill)
- Templates for ADR, Stack, Architecture, or FRD (not part of this standard)
- A sample Project Knowledge Index
- Filled Consumer project content inside AIOS Core
- Automatic indexing, generation, or adoption

---

## 2. Information content

### 2.1 Core and Consumer ownership

| Owner | Provides | Does not provide |
|-------|----------|------------------|
| **AIOS Core** | This reusable standard | Filled project documents, product decisions, or local policy |
| **Consumer** | Project-specific documents and the decisions they record | An expectation that Core will store or update those documents |

Consumer ADRs stay **L2**. Explicitly adopted Consumer local policies stay **L3**. This standard stays **L6** unless a Consumer explicitly adopts it as local policy, in which case that adoption is Consumer-owned at **L3**.

Creating or updating Consumer documents follows the current task authorization and the approval boundaries already in [`../AGENTS.md`](../AGENTS.md) §8. This standard adds no approval gate and does not change §8.

### 2.2 README and the Project Knowledge Index

A **Project Knowledge Index** lists where project documents actually are.

**Product decision PD-02:** README may be that entry point. A separate index file is **not** mandatory when README already links the documents readers need.

If README is not enough, a separate index is optional. It should link existing documents. It should not copy them.

### 2.3 Mandatory information versus mandatory files

Some information should be findable when the project has it. That does **not** mean each topic needs its own file.

| Rule | Meaning |
|------|---------|
| **Mandatory information** | If the fact exists, readers can find it from the entry point, with a source |
| **Mandatory file** | A separate document is required. This standard requires **no** universal file set |
| **Absent is acceptable** | A topic that does not apply is omitted or marked not applicable. Do not invent a file to fill a list |

### 2.4 Classification

| Class | Meaning |
|-------|---------|
| **Mandatory** | The project must provide a discoverable entry point and make applicable project knowledge findable. This does not require a separate file for every information category. None of the document types below are universally mandatory files |
| **Optional** | Use when it helps. Skip when an existing document already covers it |
| **Conditional** | Use when the project actually has that concern |

### 2.5 Document types

Names are roles, not required filenames. Consumers choose paths. Do not assume `docs/` or any other single layout.

| Type | Class | Responsibility |
|------|-------|----------------|
| **Project Profile** | Optional | Identity, purpose, audience, and scope when README is not enough |
| **Stack** | Conditional | Technologies, versions, and the evidence source for each recorded technology or version. Record a version only when it is evidenced. Do not infer or invent an unknown version. A separate Stack template is **not** part of this standard (**PD-06**) |
| **Architecture** | Conditional | Components and boundaries. **Current State** is architecture evidenced by the inspected implementation and configuration. **Target State** is intended or proposed architecture and is not implemented merely because it is documented. Decisions and rationale stay in Consumer ADRs. A separate Architecture template is **not** part of this standard (**PD-06**) |
| **Project Structure** | Optional | Directory map when the tree is too large for README |
| **BRD** | Conditional | Business intent, scope, and non-goals for a product |
| **FRD** | Conditional | Functional requirements for a behavior or feature. The name is **FRD** (Functional Requirements Document), not FDR (**PD-03**) |
| **ADR** | Conditional | An approved decision and why. Consumer ADRs are **L2**. This standard includes **no** ADR template (**PD-05**) |
| **Roadmap** | Optional | Intent, phases, and status. A Core roadmap template already exists at [`../templates/roadmap_template.md`](../templates/roadmap_template.md). AIOS does not own the filled roadmap |
| **History** | Optional | Why the project changed over time. Summarize; do not repeat each ADR in full |
| **Changelog** | Optional | What shipped or changed. Do not paste the entire version-control log |

A general documentation shape, when a new prose document is useful, may follow [`../templates/documentation_template.md`](../templates/documentation_template.md). That template does not require these types to exist.

### 2.6 Relationships

Link to the document that owns the fact. Do not copy it.

- The entry point (usually README) points at the documents that exist.
- BRD states business scope. FRD states functional behavior. Neither replaces an ADR.
- ADR records the decision. Architecture and Stack describe the result and cite the ADR.
- Roadmap states intent and status. Changelog states what changed. History explains why, and points at ADRs instead of replacing them.
- Project Structure describes the tree. It does not decide architecture.

If two documents disagree, do not silently merge them. Mark the conflict and cite both paths. Classification of claims and freshness is defined in [`../skills/repository_analysis.md`](../skills/repository_analysis.md) (claim type: Fact, Inference, Recommendation; information status: Verified, Inferred, Unknown, Conflict, Stale). This standard does not restate that procedure.

**Product decision PD-W4-04:** One Consumer document may explicitly supersede another. Record that relationship with a cross-reference between the documents. Superseding is a relationship, not a lifecycle state. The previous document is not automatically deleted, archived, moved, or modified. Persistent decisions and conflict resolution stay with existing Consumer authority and [`../AGENTS.md`](../AGENTS.md) §8. This standard adds no approval gate.

### 2.7 Naming and language

**Product decision PD-04:** Multilingual documentation conventions are **Consumer-defined**.

Core does not require a language suffix, a locale folder, or a single source language. The Consumer states which convention it uses and keeps that convention consistent. Whichever pattern is chosen, each document should say which language it is in when more than one edition exists.

Filenames should stay stable and descriptive. This standard does not reserve a mandatory basename list.

### 2.8 Evidence and freshness

Project Knowledge should be traceable to repository evidence: paths, and line references when they are available and useful. Do not invent versions, ports, dates, or line numbers.

Reuse the Repository Analysis Skill for:

- what counts as a Fact, an Inference, or a Recommendation
- what counts as Verified, Inferred, Unknown, Conflict, or Stale
- how to record a configured service without claiming it is running or reachable

Onboarding order, when used, is [`../methodology/repository_onboarding.md`](../methodology/repository_onboarding.md). A Project Intelligence Report is not itself a Consumer knowledge base and does not authorize writes.

Revisit a document when code, ADRs, or the entry point show it may be out of date. Mark information **Stale** only when an actual comparison provides evidence that it is outdated. A document is not automatically Stale merely because it has not recently changed. Record a last-reviewed date only when a real review occurred. Do not invent an “as of” date.

### 2.9 Secrets

Never write actual passwords, tokens, API keys, private keys, signing secrets, or other secret values into Project Knowledge.

Do not copy `.env` contents or treat demo, sample, or lab credentials as safe to publish. A variable name or a secret reference may be recorded. The value may not.

### 2.10 Reuse and maintenance

Before adding a document, check whether README or an existing file already holds the information. Extend that file when it is the right owner. Do not create a second copy.

The Consumer maintains project documents. Core maintains this standard only. This file stores no Consumer-specific profile, stack, or decision.

---

## 3. References

- Conventions: [`../docs/SKILL_KNOWLEDGE_CONVENTIONS.md`](../docs/SKILL_KNOWLEDGE_CONVENTIONS.md)
- Precedence: [`../docs/FRAMEWORK_CONTRACT.md`](../docs/FRAMEWORK_CONTRACT.md) §7
- Approvals: [`../AGENTS.md`](../AGENTS.md) §2 and §8
- Evidence and freshness procedure: [`../skills/repository_analysis.md`](../skills/repository_analysis.md)
- Onboarding sequence: [`../methodology/repository_onboarding.md`](../methodology/repository_onboarding.md)
- Optional prose shape: [`../templates/documentation_template.md`](../templates/documentation_template.md)
- Optional roadmap shape: [`../templates/roadmap_template.md`](../templates/roadmap_template.md)

---

## 4. Source and provenance

This standard records Product Owner decisions for WP2:

| ID | Decision |
|----|----------|
| **PD-01** | Project Knowledge Standards belong in Core Knowledge |
| **PD-02** | README may be the entry point. A separate index is not mandatory when README is sufficient |
| **PD-03** | Functional requirements use the name **FRD**, not FDR |
| **PD-04** | Multilingual documentation conventions are Consumer-defined |
| **PD-05** | No ADR template is part of this standard |
| **PD-06** | Separate Stack and Architecture templates are deferred |

Those decisions are the authority for the rules above. This document does not claim they were derived from a Consumer repository.

---

## 5. Ownership and maintenance

| Item | Owner role |
|------|------------|
| This definition | `core-maintainer` |
| Filled project documents | Consumer owner |

Changes to lifecycle, placement, or L0–L7 meaning are outside this file. They follow [`../docs/SKILL_KNOWLEDGE_CONVENTIONS.md`](../docs/SKILL_KNOWLEDGE_CONVENTIONS.md) and the Framework Contract.

**Product decision PD-W4-05:** Record a named document maintainer only when the Consumer document, or an applicable Consumer policy, explicitly identifies one. If none is identified, record **Unknown**. Consumer ownership in the table above is unchanged. The Consumer records any later change of ownership or named maintainer. This standard creates no new role, authority, or approval gate.

---

## 6. Review and freshness

Review this standard when Repository Analysis evidence rules, approval boundaries, or the WP2 decisions change.

`status: draft` means the definition is not yet generally recommended for durable adoption. It is still the approved WP2 text. Moving it to `active` is a human decision, not an automatic result of this file existing.

Risk if left unchecked: readers may treat optional documents as a required tree, or may copy secrets into knowledge files because an example elsewhere did so. This standard forbids both.

---

## Non-goals

- ADR, Stack, Architecture, or FRD templates
- A Project Knowledge Index example
- Consumer-specific documents inside AIOS
- A required directory layout
- Skill runner, CLI, resolver, generator, or automation
- A new approval gate

---

End of Project Knowledge Standards `project-knowledge-standards` v0.1.0 (`draft`).
