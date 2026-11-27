# Repository Analysis Skill

| Field | Value |
|-------|-------|
| `id` | `repository-analysis` |
| `title` | Repository Analysis Skill |
| `status` | `draft` |
| `version` | `0.1.0` |
| `scope` | `core` |
| `summary` | A technology-agnostic procedure for inspecting software repositories and producing evidence-based architectural and engineering assessments. |
| `owner_role` | `core-maintainer` |

This document is a Core Skill **definition**. It follows [`../docs/SKILL_KNOWLEDGE_CONVENTIONS.md`](../docs/SKILL_KNOWLEDGE_CONVENTIONS.md).

**Authority:** Core Skill guidance is **L6** by default. It does not grant execution authority, replace Consumer ADRs (**L2**), override explicitly adopted Consumer local policies (**L3**), or weaken non-overridable **L0** constraints. Instruction precedence remains Framework Contract §7 / [`../AGENTS.md`](../AGENTS.md) §2. AI recommends; humans decide.

This Skill is **analytical and advisory**. It is not a Skill runner, Workflow orchestrator, Checklist, Prompt collection, or Knowledge article.

---

## 1. Purpose

Provide a reusable, stack-agnostic capability for systematically inspecting a software repository and producing an evidence-based architectural and engineering assessment.

The procedure is intended to work across diverse repositories (for example JVM / Spring, .NET / ASP.NET Core, Python, JavaScript / TypeScript, frontend or backend apps, monoliths or distributed systems, and infrastructure / DevOps repos). Those stacks are **illustrative only** — none is mandatory.

The reusable outcome is a **Project Intelligence Report**: an evidence-based understanding of a Consumer repository (identity, stack, architecture, documentation, APIs, operational configuration, and access *references*) that later work can reuse. The report is advisory. It does not authorize repository changes.

---

## 2. Intended outcome

A structured analysis report that:

- Summarizes repository purpose and shape from evidence
- Inventories technologies and tooling that were actually observed
- Describes architecture and boundaries only where evidence supports the claim
- Separates **facts**, **inferences**, and **recommendations**
- Separately records information status: **Verified**, **Inferred**, **Unknown**, **Conflict**, or **Stale** (see §8)
- Inventories existing documentation and operational configuration where evidence exists
- Names residual risks, gaps, and human follow-ups
- Cites relevant repository file paths, line references or ranges when available and useful, and symbols, sections, configuration keys or other identifiers where appropriate — without inventing line numbers, versions, ports, or dates

The outcome is understanding and advice — not repository modification.

---

## 3. When to use

- Before significant change work, when repository understanding is incomplete
- During onboarding to an unfamiliar codebase
- When preparing architecture, risk, or quality assessments for human review
- As supporting analysis inside Feature Development discovery stages (see Related references) without replacing the Workflow
- When a Product Owner or Consumer asks for a technology-agnostic repository assessment

---

## 4. When not to use

- As authorization to modify code, configs, CI, infrastructure, or dependencies
- As a substitute for Workflow orchestration or Checklist verification
- As a security penetration test, formal audit, or compliance certification
- As a live infrastructure probe: starting services, connecting to databases, or checking reachability is outside default discovery
- As authorization to copy secrets into documentation, including “demo” credentials
- When the task is already a narrowly scoped edit with adequate local context and no assessment was requested
- To invent Module packages, domain curricula, or Consumer product decisions

---

## 5. Inputs

- Target repository root (or clear path to analyze)
- Analysis goal / questions from the requester (scope, depth, focus areas)
- Any known constraints (read-only requirement, time box, areas to exclude)
- Access limited to what the operator is already authorized to inspect

Optional: existing ADRs, architecture docs, prior reports, or Consumer policies — use when present; do not fabricate them.

---

## 6. Outputs

Primary output: the Project Intelligence Report in the current session, following the recommended structure in §8 where evidence exists. No Consumer file is created automatically. A user-requested path is only a possible destination, not authorization to write. Writing remains subject to the current task authorization and [`../AGENTS.md`](../AGENTS.md) §8. This Skill creates no additional approval gate. Consumer-specific findings must not be copied into AIOS Core.

Each material claim should be labeled as:

| Label | Meaning |
|-------|---------|
| **Fact** | Directly observed in repository evidence (path, config, code, CI, docs) |
| **Inference** | Reasonable interpretation of evidence; uncertainty stated |
| **Recommendation** | Advisory suggestion; not an implemented change |

Also record **information status** for material findings (Verified, Inferred, Unknown, Conflict, Stale). Claim type and information status are related and **not interchangeable** — see §8.

Unavailable sections must be marked **unavailable**, **not found**, or **unverified** — do not invent content to fill the template.

---

## 7. Analysis procedure

Perform steps in order. Adjust depth to repository size and requester goals. Prefer repository evidence over assumptions ([`../AGENTS.md`](../AGENTS.md); [`../methodology/architecture_first.md`](../methodology/architecture_first.md)).

### Step 1 — Repository discovery

- Identify the repository root and VCS context when available
- Inspect top-level and relevant nested directory structure
- Identify project and configuration manifests (build, package, workspace, environment samples)
- Identify documentation and architectural guidance where it actually exists (for example README, docs trees, ADRs). Do **not** assume a universal directory layout
- Begin the documentation inventory (completed in Step 6): record documents that are present and their paths; do not create duplicates

### Step 2 — Technology inventory

- Languages and frameworks **observed**
- Build and package tooling
- Runtime and deployment configuration artifacts
- External services and integrations referenced in config or code
- Dependency inventory sources (lockfiles, manifests) — list what exists; do not install packages

### Step 3 — Architecture analysis

- Identify architectural style **only where evidence supports it**
- Identify major components / modules and stated or evident responsibilities
- Examine dependency direction and boundaries where structure reveals them
- Identify entry points and major execution paths
- Examine API and integration boundaries (HTTP, messaging, CLIs, jobs, etc.)

When HTTP evidence exists, record an API inventory with exactly these fields:

| Field | Record |
|-------|--------|
| **HTTP Method** | Method evidenced for the endpoint |
| **Endpoint / Path** | Path evidenced for the endpoint |
| **Source** | Evidence file path and, when available, the line or symbol |
| **Authentication Type** | Mechanism name only. Never a secret value |

If a field cannot be established from the evidence, mark it **Unknown**. **Not inspected** means the relevant source has not been inspected. **Inspected, not found** means the relevant source was inspected, but the information was not found. Both cases keep the field value **Unknown**. Do not infer or fabricate a value. If sources disagree, mark **Conflict** and cite each source. Do not guess a method, path, or mechanism.

Do not perform live HTTP calls, network scans, or runtime probing. An endpoint recorded from repository evidence may be **Configured**. That does not mark it **Running** or **Reachable**.

### Step 4 — Data and persistence

- Identify persistence technologies and storage clients when present
- Identify data access patterns from code/layout evidence
- Identify migrations and schema artifacts where available
- Distinguish confirmed persistence facts from inferred domain models

### Step 5 — Quality and testing

- Identify test types and frameworks when present
- Examine CI/CD configuration as evidence of quality gates
- Review static analysis and quality tooling configuration when present
- Identify observability and operational practices reflected in the repo
- Note CI/CD workflow files as **configured** evidence only. A workflow file does not prove a pipeline run succeeded or that a service is running

### Step 6 — Documentation inventory

Identify existing project documents and their **actual locations**. Reuse and cite Consumer-owned documents. Do not create a second copy of the same content and do not assume every repository has the same folders or filenames.

Examples of relevant artifacts (not a mandatory file list):

- BRD
- Roadmap
- Stack notes
- Architecture descriptions
- ADR
- FRD
- History
- Changelog
- API documentation
- Operations documentation
- Compose documentation

For each item found, record the path and what role it appears to serve. If a class of document is absent, mark that class **not found**. If two documents disagree, mark **Conflict** and cite both paths. Do not silently reconcile them.

Also record these documentation observations when they apply:

- **Duplicate documents.** If two documents appear to serve the same role or describe the same fact, cite both paths. Do not merge or delete them.
- **Missing ownership.** Record an owner only when the document states one. Otherwise mark ownership **Unknown**. Do not invent an owner or a date.
- **Missing cross-references.** Record a missing link between related documents. Relationship meanings stay in [`../knowledge/project_knowledge_standards.md`](../knowledge/project_knowledge_standards.md) §2.6. Do not restate that section.
- **Conflicting statements.** The disagreement rule above remains the record. Do not restate Knowledge §2.6.
- **Stale information.** Use the freshness rule in §11. A document is not **Stale** merely because it has not changed. Do not invent a review date.

### Step 7 — Operations and service inventory

When the repository contains operational evidence, inspect it. Do not require these files to exist:

- Docker Compose files
- Dockerfiles
- Kubernetes manifests and Helm charts
- Application configuration
- Environment samples (names and structure only — do not dump values)
- CI/CD workflows
- OpenAPI and Swagger definitions
- Runtime and deployment configuration

Where a service is declared, a service inventory may include only fields supported by evidence:

| Field | Record |
|-------|--------|
| Service name and purpose | Name and stated or evident role |
| Category and technology | For example application, database, cache, proxy — only when evidenced |
| Version | Only when a version is evidenced. Do not guess |
| Runtime / deployment source | Path of the compose file, Dockerfile, manifest, chart, or workflow |
| Container hostname and port | Name and port **inside** the container network, when declared |
| Host binding and port | Host address and published port, when declared |
| Browser URL or connection endpoint | Only if host, port, and path are evidenced. Label it **Configured** |
| Health-check configuration | As declared in the artifact |
| Authentication type | Mechanism name only (for example password, token, mTLS). Never the secret |
| Credential reference | Variable name or secret reference (for example an environment key). Never the value |
| Evidence source | Repository path; line reference when available and useful |

Keep these distinctions explicit:

- **Host address** versus **container address**. Do not treat them as the same endpoint.
- **Configured** versus **Running** versus **Reachable**.

| Status | Meaning |
|--------|---------|
| **Configured** | Declared in a repository artifact |
| **Running** | Observed as a live process. **Not** established by default discovery |
| **Reachable** | A live connection or health probe succeeded. **Not** established by default discovery |

A configuration entry does **not** prove that a service is currently running or reachable.

Default discovery must **not** start services, connect to databases, run migrations, or perform live infrastructure checks.

### Step 8 — Risk assessment

- Architectural risks supported by evidence
- Maintainability concerns
- Dependency and security **review areas** (flag for human review; do not claim a vulnerability merely because a dependency or config exists)
- Testing gaps relative to critical paths
- Potential technical debt signals

### Step 9 — Findings and recommendations

- Prioritize findings by impact and confidence
- Explain impact and cite evidence
- Keep facts, inferences, and recommendations visually distinct
- Provide relevant repository file paths; add line references or ranges when available and useful; include symbols, sections, configuration keys or other identifiers where appropriate; never invent line numbers
- Identify areas requiring human investigation or approval before action

---

## 8. Evidence and reporting requirements

### Project Intelligence Report

The primary report is a **Project Intelligence Report**. Include a section only when there is evidence, or explicitly mark it **unavailable**, **not found**, or **unverified**. Do not require sections the repository cannot support.

Recommended sections:

1. Executive Summary
2. Project identity, purpose, audience, and scope
3. Technology stack, versions, and tooling
4. Repository structure
5. Architecture and major components
6. Component and dependency relationships
7. API and external integration inventory
8. Data and persistence
9. Testing, quality, and CI/CD
10. Operations and runtime configuration (service inventory when evidence exists)
11. Existing documentation inventory
12. Risks, gaps, and recommendations
13. Evidence and limitations

Section 7 uses the API inventory fields defined in Step 3. It does not define a second API table.

Repository Overview, Technology Inventory, Architecture Overview, API and Integration Overview, and CI/CD and Operations remain valid ways to title the matching sections above. Do not invent a parallel document set inside the Consumer repository.

### Claim type and information status

These dimensions are related and **not interchangeable**.

| Dimension | Question it answers | Labels |
|-----------|---------------------|--------|
| **Claim type** | What kind of statement is this? | **Fact**, **Inference**, **Recommendation** |
| **Information status** | What is the state of the supporting evidence? | **Verified**, **Inferred**, **Unknown**, **Conflict**, **Stale** |

| Information status | Meaning |
|--------------------|---------|
| **Verified** | The claim was checked against evidence that was actually inspected |
| **Inferred** | The information status rests on interpretation. Use together with claim type **Inference** when that is the case. Do not relabel an inference as a fact because it seems likely |
| **Unknown** | Not inspected, or inspected and not found. Say which |
| **Conflict** | Evidence sources disagree. Cite each source. Do not silently pick one |
| **Stale** | A source exists, and other inspected evidence shows it is out of date. Do not invent freshness dates |

**Fact** does not always mean **Verified** for the whole system: a fact can be true of a file and still **Stale** relative to code, or in **Conflict** with another file. **Recommendation** is never itself **Verified** repository behavior.

### Evidence rules

- For material **facts**, cite:
  - relevant repository file paths
  - line references or line ranges whenever available and useful
  - symbols, sections, configuration keys or other identifiers where appropriate
- If line references cannot be established, do **not** invent them; still provide file paths and any available identifiers
- Keep a clear distinction between directly observed evidence (**facts**) and interpretation (**inferences**)
- State what was **not** inspected when scope was limited
- Do not present inferences as facts
- Do not claim tests, scans, or audits that were not run
- Do not present a **Configured** endpoint as **Running** or **Reachable**
- Do not dump or paraphrase secrets, credentials, tokens, API keys, private keys, or signing secrets
- Do not dump `.env` or equivalent secret files. Record that a secret file exists, plus variable **names** or secure secret references when useful
- Username visibility follows Consumer policy and explicit permission. Do not publish usernames by default when policy is silent or restrictive
- Never write secret **values** into a persistent Project Knowledge document, report file, or other durable artifact — even if the requester asks for a documentation exception
- Do not infer that demo, sample, or test credentials are safe to publish
- When sensitive material appears, report only that it is present and needs human handling

---

## 9. Constraints and safety boundaries

**Default mode: read-only inspection.**

This Skill must **not** independently:

- Modify repository files
- Generate or apply code fixes as part of the Skill
- Install packages or dependencies
- Execute database or schema migrations
- Change infrastructure or cloud resources
- Modify CI/CD pipelines
- Create commits, branches, or tags
- Push or publish changes
- Access secret stores beyond incidental file sighting, or expose sensitive values in reports
- Start services or perform live connectivity, health, or database checks as part of default discovery
- Install a Skill runner, resolver, scanner runtime, automatic documentation generator, or CLI command

Respect Consumer ADRs (**L2**), explicitly adopted Consumer local policies (**L3**), the Framework Contract, and [`../AGENTS.md`](../AGENTS.md). Precedence remains **L0–L7**. Recommendations stay advisory. This Skill adds no approval authority.

Do not treat this Skill as:

- A Workflow execution engine
- A Checklist completion authority
- A Prompt pack
- A Knowledge document
- Permission to create a `modules/` tree or Module packages

Stack examples (Java, .NET, Python, JS/TS, etc.) are non-mandatory illustrations of applicability.

---

## 10. Human approval requirements

Human approval gates in [`../AGENTS.md`](../AGENTS.md) §8 remain authoritative. This Skill creates **no** new approval authority.

If deeper investigation would require a potentially destructive, externally impactful, or approval-listed operation (for example repository-wide restructuring, public contract breaks, or irreversible actions), **stop** and request applicable human / Consumer-owner authorization **before** proceeding.

Analysis recommendations that would change durable Consumer ADRs or local policies must be framed as recommendations only until an authorized owner decides.

Final review of analysis does not retroactively authorize repository modifications.

Producing or accepting a Project Intelligence Report does **not** authorize creating or updating Consumer documents. Those writes need the applicable existing approval. This Skill does not add a gate and does not change [`../AGENTS.md`](../AGENTS.md) §8.

---

## 11. Failure and uncertainty handling

- If the repository root cannot be determined, stop and ask for a path
- If access is insufficient, report blocked areas rather than guessing
- If evidence conflicts (docs vs code), report **Conflict** with paths. Do not silently reconcile
- If a document looks outdated relative to code or other docs, mark **Stale** only when that comparison was actually inspected. Do not invent an “as of” date
- If architecture style is unclear, say so; do not force a label
- If security concerns are only heuristic, label them as review areas — not confirmed vulnerabilities
- If time-boxed, state truncated steps and residual unknowns in Evidence and Limitations

---

## 12. Related references

Link only — do not duplicate methodology or workflow bodies:

- Conventions: [`../docs/SKILL_KNOWLEDGE_CONVENTIONS.md`](../docs/SKILL_KNOWLEDGE_CONVENTIONS.md)
- Concept meanings / precedence: [`../docs/FRAMEWORK_CONTRACT.md`](../docs/FRAMEWORK_CONTRACT.md) §6–§7
- Operating manual and approvals: [`../AGENTS.md`](../AGENTS.md) (especially §8)
- Methodology: [`../methodology/rdiv.md`](../methodology/rdiv.md), [`../methodology/architecture_first.md`](../methodology/architecture_first.md), [`../methodology/repository_onboarding.md`](../methodology/repository_onboarding.md), [`../methodology/ai_collaboration.md`](../methodology/ai_collaboration.md)
- Related Workflow (orchestration, not a substitute): [`../workflows/feature_development.md`](../workflows/feature_development.md)
- Related Checklist (verification after change, not a substitute): [`../checklists/review.md`](../checklists/review.md)

---

## Non-goals

- Skill runtime / runner / CLI execute
- Resolver, scanner runtime, or automatic documentation generator
- Automatic remediation or “fix the findings” authority
- Knowledge article authoring inside this Skill
- Prompt migration or replacement of `prompts/`
- Module catalog creation

---

End of Repository Analysis Skill `repository-analysis` v0.1.0 (`draft`).
