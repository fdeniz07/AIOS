# Repository Onboarding

Status: Draft

Version: 0.1

Category: Methodology

---

# Purpose

The Repository Onboarding methodology defines the standard process for starting work on an existing repository.

Its objective is to build understanding before implementation.

The reusable outcome of the discovery portion is a **Project Intelligence Report**: an evidence-based picture of the Consumer repository, including technology, architecture, documentation, APIs, operational configuration, and access references where evidence exists.

How to produce that report is defined by the Repository Analysis Skill ([`../skills/repository_analysis.md`](../skills/repository_analysis.md)). This methodology sequences the work. It does not replace the Skill, and it is not a Workflow, Checklist, or executable scanner.

---

# Philosophy

Every repository has its own architecture, conventions, and history.

Understanding these elements before making changes reduces implementation risk and improves software quality.

AIOS provides reusable methods and standards. Project-specific content stays in the Consumer repository. Existing Consumer documents remain Consumer-owned.

---

# Standard Workflow

Discovery is **read-only by default**. The analysis report is **not** authorization to modify Consumer files.

## Step 1

Repository discovery

Inspect the repository without changing it:

- Root and version-control context, when available
- Directory structure that is actually present
- Manifests and configuration samples
- Documentation that already exists, at its real paths

Do not assume a universal directory layout. Do not install packages.

---

## Step 2

Project and technology inventory

Record only what was observed:

- Project identity, purpose, audience, and scope, where evidenced
- Languages, frameworks, and versions
- Build, test, and runtime tooling

Mark missing information **Unknown**. Do not invent versions.

---

## Step 3

Architecture and component analysis

Describe architecture and major components only where evidence supports the claim.

Include component and dependency relationships, entry points, and integration boundaries when they are visible. If the style is unclear, say so.

---

## Step 4

Documentation inventory

List existing project documents and their locations.

Examples include BRD, roadmap, stack notes, architecture, ADR, FRD, history, changelog, API documentation, operations documentation, and Compose documentation. These names are examples, not required files.

Reuse those documents. Do not create a duplicate set during discovery. Duplicate documents, missing ownership, missing cross-references, conflicts, and freshness follow the documentation inventory in [`../skills/repository_analysis.md`](../skills/repository_analysis.md). Detecting an existing duplicate does not authorize merging or deleting it.

---

## Step 5

API and operations inventory, where relevant

When the repository contains the evidence, inventory:

- APIs and external integrations
- Data and persistence artifacts
- Test, quality, and CI/CD configuration
- Runtime and deployment configuration (Compose, Dockerfiles, Kubernetes or Helm, environment samples, OpenAPI)

Use the API inventory fields defined in [`../skills/repository_analysis.md`](../skills/repository_analysis.md) Step 3. Do not restate those fields here.

Use the service-inventory fields and the **Configured** / **Running** / **Reachable** distinction in [`../skills/repository_analysis.md`](../skills/repository_analysis.md). A configured service is not proof that it is running or reachable.

Do not start services, connect to databases, or run live infrastructure checks as part of default discovery.

Do not print or persist secret values. Variable names and secret references may be recorded. Demo credentials are not assumed safe to publish.

---

## Step 6

Risk assessment

Identify:

- Architectural risks supported by evidence
- Missing documentation
- Technical debt signals
- Repository inconsistencies

Flag security review areas. Do not claim a vulnerability solely because a dependency or configuration file exists.

---

## Step 7

Evidence review and uncertainty classification

Separate claim type from information status:

- Claim type: **Fact**, **Inference**, **Recommendation**
- Information status: **Verified**, **Inferred**, **Unknown**, **Conflict**, **Stale**

These dimensions are related and not interchangeable. Cite paths. Add line references when available and useful. Do not invent evidence, dates, versions, ports, or line numbers.

---

## Step 8

Documentation plan

Propose which Consumer documents to create or update, and which existing documents to cite instead.

The plan is advisory. Proposed document creation or updates require the applicable approval. Discovery itself does not apply those writes.

---

## Step 9

Human review and approval

The Product Owner or other authorized Consumer owner reviews the report and any documentation plan.

Use the approval boundaries that already exist in [`../AGENTS.md`](../AGENTS.md) §8 and Consumer ADRs / local policies. This methodology does **not** change §8 and does **not** create a new approval gate.

---

## Step 10

Implementation strategy and vision alignment

After understanding is in place, define — as a decision, not as an automatic change:

- Development phases, priorities, dependencies, and sequence
- Repository goals, audience, long-term vision, and expected outcomes

Confirm alignment with Consumer-owned decisions ([`../docs/FRAMEWORK_CONTRACT.md`](../docs/FRAMEWORK_CONTRACT.md) L0–L7: Consumer ADRs at L2 and adopted local policies at L3 outrank generic AIOS guidance).

Proceed with implementation according to the current task authorization and applicable existing approval boundaries. This methodology does not independently require a separate strategy approval or create a new approval gate. The Project Intelligence Report does not authorize repository modifications.

---

## Step 11

Verification

After approved implementation, verify:

- Implementation quality
- Documentation
- Consistency
- Completion of objectives

Verification checks the approved work. It does not expand scope.

---

# Relationship with RDIV

Repository Onboarding is the practical application of [RDIV](rdiv.md) when starting work on an existing repository.

| RDIV | Onboarding steps |
|------|------------------|
| **Review** | Steps 1–7: discovery through evidence classification. Read-only by default |
| **Decide** | Steps 8–10: documentation plan, human review, implementation strategy, and vision alignment |
| **Implement** | According to current task authorization and applicable existing approval boundaries. Not part of the intelligence report |
| **Verify** | Step 11 |

RDIV remains the engineering cycle. This methodology does not replace it and does not add a runtime.

---

# Boundaries

- Core, Modules, Packs, and the Consumer stay separate. This methodology is Core guidance (L6 unless a Consumer adopts it as local policy at L3).
- `aiosctl sync` is unchanged: `rules/*.md` copy to Consumer `.agents/`. This document is not a sync rule and does not change that contract.
- No Skill runner, resolver, scanner, documentation generator, or CLI command is introduced here.

---

# Final Principle

Never begin implementation until the repository has been properly understood.
