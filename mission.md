
# Nexetra Course Automation Mission (Repo‑First)

## Mission Name
**PROJECT ATLAS‑R1**  
_Repository‑First Automated Course Engineering System_

---

## Mission Objective (Executive Summary)

Design and implement an automated, overnight‑capable system that:

1. Accepts a list of external course/training URLs
2. Extracts educational structure and concepts (not marketing copy)
3. Reduces and normalizes that content into a Nexetra‑standard course format
4. Creates one **GitHub repository per course** as the canonical source of truth
5. Verifies repository integrity, structure, and content quality
6. Produces a clear mission report indicating success or actionable errors

This mission deliberately **does NOT** publish full public websites (e.g. GitHub Pages).
Repositories are treated as **engineered artifacts**, not marketing assets.

---

## Strategic Rationale (Why Repo‑First)

This approach prioritizes:

- Reliability over presentation
- Determinism over autonomy
- Content engineering before publishing
- Auditability and version control as primary success metrics

Public web pages are deferred to a future mission once content quality and structure are stable.

---

## Core Design Principles

- **Pipeline‑driven execution**
  The system progresses through defined stages; agent reasoning supports but does not override control flow.

- **Overnight survivability**
  The mission can run unattended for extended periods, tolerate partial failures, and resume safely.

- **Transformative content only**
  Extracted material is structurally analyzed and rewritten into Nexetra originals.

- **Explicit checkpoints**
  Each course is validated stage‑by‑stage with clear success/failure criteria.

---

## High‑Level Architecture
Source URLs
↓
Extraction Agent
↓
Reduction / Normalization Agent
↓
Course Assembly Agent
↓
GitHub Repository Publisher
↓
Repository Validation & Testing
↓
Mission Report (Success / Errors)


Each stage operates independently and records state to disk.

---

## Mission Phases (Apollo Model)

### PHASE 0 — Mission Definition & Constraints
**Goal:** Establish non‑negotiable boundaries and success criteria.

Key Decisions:
- Repository‑first (no GitHub Pages)
- Markdown as canonical format
- README.md as primary course artifact
- One repository per course

Deliverables:
- Final course outline schema
- Standard repository layout
- Mission configuration files

---

### PHASE 1 — Source Ingestion
**Goal:** Reliably ingest and manage external course sources.

Tasks:
- Load source definitions from configuration
- Assign stable course IDs
- Validate URL reachability

Success Criteria:
- Each source has a unique, reproducible identifier
- Failed sources are logged and skipped cleanly

Deliverables:
- `sources.yml`
- Source ingestion log

---

### PHASE 2 — Content Extraction (Agent‑Assisted)
**Goal:** Extract educational signals without interpretation.

Extraction Targets:
- Headings and subheadings
- Module or unit boundaries
- Learning objectives
- Duration and audience indicators

Non‑Goals:
- Marketing copy
- Pricing
- Vendor‑specific branding language

Success Criteria:
- Raw extracted content stored per course
- No formatting assumptions applied yet

Deliverables:
- Raw extraction artifacts (JSON or structured text)

---

### PHASE 3 — Reduction & Normalization (Agent Reasoning)
**Goal:** Convert raw signals into Nexetra’s standard course model.

Agent Responsibilities:
- Remove fluff and redundancy
- Rewrite concepts into original phrasing
- Map content onto standard fields

Output Structure:
- Course overview
- Learning objectives
- Modules with titles and bullet topics
- Duration and delivery notes

Success Criteria:
- Output conforms to schema
- Missing or ambiguous fields are explicitly flagged

Deliverables:
- Normalized course data
- Reduction notes or warnings

---

### PHASE 4 — Course Assembly
**Goal:** Produce a clean, human‑readable repository.

Repository Structure:

README.md          ← canonical course outline
course.yml         ← structured metadata
modules/           ← optional deep‑dive material
CHANGELOG.md

Success Criteria:
- README.md renders cleanly in GitHub
- Structure is consistent across all courses

Deliverables:
- Fully assembled course directory per course

---

### PHASE 5 — GitHub Repository Publication
**Goal:** Create and populate one GitHub repository per course.

Tasks:
- Create repository via GitHub API
- Commit course artifacts
- Apply standard repository settings

Success Criteria:
- Repository exists and is accessible
- All expected files present on default branch

Deliverables:
- Repository URL
- Publication log

---

### PHASE 6 — Repository Validation & Testing
**Goal:** Ensure repositories are usable and correct.

Validation Checks:
- Repository reachable
- README.md exists and exceeds minimum length
- Required sections present
- No missing critical fields

Retry Strategy:
- Bounded retries for transient failures
- Permanent failures logged and bypassed

Success Criteria:
- Course marked SUCCESS only after validation passes

Deliverables:
- Validation results per course

---

### PHASE 7 — Mission Report & Sign‑Off
**Goal:** Provide clear output after unattended execution.

Mission Outputs:
- ✅ Successful repositories summary
- ❌ Error log indicating:
  - Course ID
  - Failure phase
  - Error description

Optional Metadata:
- Execution duration
- Number of courses processed
- Retry counts

Deliverables:
- `mission_report.json`
- `error_log.json`

---

## Agent & Automation Model

- The system is launched via a single automation command
- Execution can last hours without user interaction
- Agents assist with extraction and reduction ONLY
- All external side effects (GitHub operations) are scripted and deterministic

The automation layer owns:
- Scheduling
- Checkpointing
- Rerouting on failure
- Safe termination

---

## Explicit Non‑Goals (This Mission)

The following are intentionally excluded:

- GitHub Pages or public websites
- Online booking or payments
- LMS integration
- Slide or lab generation
- SEO or branding concerns

These become candidates for a future mission (e.g. PROJECT ATLAS‑R2).

---

## Definition of Mission Success

This mission is complete when:

- At least one full unattended run succeeds end‑to‑end
- Multiple course repositories are generated consistently
- Failures are isolated, logged, and reviewable
- The system can be safely rerun with new sources

---

## Immediate Next Steps

1. Commit this mission file
2. Define the final README.md course outline standard
3. Build a single‑course prototype run
4. Introduce agent‑assisted reduction
5. Scale to multiple overnight sources


How this helps you in VS Code + GitHub Copilot

Copilot can now:

Generate code phase‑by‑phase
Stay aligned with mission intent
Avoid scope creep


You get:

A permanent architectural reference
A clear stopping point for each build stage
A paper trail if you revisit decisions later




If you want, next I can help you:

Turn each PHASE into GitHub issues
Define the exact README.md course outline template
Create a minimal runnable pipeline skeleton
Design the agent/retry/checkpointing logic