# Product Constitution

> **Document status:** Draft v1.0  
> **Last updated:** 2026-06-26  
> **Audience:** Founders, product, engineering, design, future employees  
> **Related documents:** [Product Vision](./product-vision.md) · [MVP Scope](./mvp-scope.md) · [PRD](./prd.md)

---

## Executive Summary

This document defines the **non-negotiable principles** that govern every product, engineering, and business decision for the music intelligence platform. It is the company's constitution — not a feature list, not a roadmap, and not subject to short-term commercial pressure.

We are building **the persistent intelligence layer for music education**. Our core technology is the **Music Memory Engine (MME)**, which reasons over a student's complete musical history to produce context-aware recommendations. Our competitive advantage is accumulated educational intelligence — not any single AI model.

These principles exist because music education is a human profession. Teachers carry expertise that cannot be automated away. Students — many of them minors — deserve systems that earn trust before they earn scale. And a platform whose value compounds over years must be built on foundations that do not erode under growth pressure.

Every person who joins this company — engineer, designer, product manager, or founder — is expected to understand and uphold this constitution. When two options are technically viable, choose the one that honors these principles.

---

## Purpose of This Document

### What This Is

- A permanent statement of **what we believe** and **what we will not compromise**.
- A decision-making framework for product, engineering, and architecture choices.
- A onboarding document for future employees and collaborators.
- A reference for resolving disagreements when trade-offs arise.

### What This Is Not

- A product requirements document (see [PRD](./prd.md)).
- A list of MVP features (see [MVP Scope](./mvp-scope.md)).
- A marketing document.
- A document that expires after launch.

### How to Use It

When evaluating a feature, architecture, partnership, or business decision, ask:

1. Does this honor the non-negotiable principles below?
2. Does it strengthen the Music Memory Engine, help teachers teach better, or help students learn better?
3. Does it build trust or erode it?
4. Would we be comfortable explaining this decision to a teacher, a student, or a parent?

If the answer to any of these is no, the decision does not proceed — regardless of how fast, cheap, or impressive the alternative appears.

```mermaid
flowchart TD
    A[New Proposal] --> B{Honors non-negotiable principles?}
    B -->|No| C[Reject]
    B -->|Yes| D{Serves teachers, students, or MME?}
    D -->|No| C
    D -->|Yes| E{Builds trust?}
    E -->|No| C
    E -->|Yes| F{Explainable to users?}
    F -->|No| C
    F -->|Yes| G[Proceed with implementation]
```

---

## Non-Negotiable Principles

These principles cannot be overridden by roadmap pressure, investor expectations, competitive urgency, or engineering convenience.

### 1. Teachers Are the Final Authority

Teachers always remain the final authority on educational content that enters a student's official learning record.

- AI **assists** teachers; it **never replaces** them.
- Human expertise **always overrides** AI output when they conflict.
- The platform must never present AI-generated performance feedback to students without teacher approval.
- The AI Coach must never override, contradict, or supersede teacher feedback.
- No feature may assign grades, certifications, or lesson objectives without explicit teacher action.

**This principle is permanent.** It is not an MVP constraint to be relaxed after launch.

```mermaid
graph LR
    AI[AI Generates Draft] --> TR[Teacher Reviews]
    TR -->|Approves| LR[Official Learning Record]
    TR -->|Modifies| LR
    TR -->|Rejects| X[Discarded — Not Shown to Student]
    LR --> ST[Student Sees Approved Content]
```

---

### 2. Human-in-the-Loop for All Performance-Derived Output

All outputs derived from uploaded performance recordings require teacher review before becoming part of the student's official learning record:

- Performance analysis
- Lesson summaries generated from recordings
- Homework generated from performance analysis
- Recurring mistake classifications that affect student-facing recommendations

**May reach students without additional teacher approval:**

- General music theory explanations
- Practice reminders and motivational coaching
- Previously approved feedback referenced in new contexts
- Progress visualizations based on already-approved data

---

### 3. The Music Memory Engine Is the Core Asset

Our competitive advantage is **not the AI model**. It is the **Music Memory Engine** — the system that reasons over a student's complete musical history.

- Every feature must either make teachers more effective, help students learn better, or improve the Music Memory Engine.
- We do not build features that generate short-term engagement without strengthening longitudinal intelligence.
- Third-party AI providers are interchangeable infrastructure. The MME is not.
- We optimize for **compounding educational data**, not ephemeral automation.

| Invest In | Do Not Optimize For |
|---|---|
| Persistent learning history | Flashy one-session scoring |
| Teacher-validated feedback loops | Unreviewed AI output velocity |
| Cross-session pattern detection | Generic template recommendations |
| Music Memory Engine depth | Feature count |

---

### 4. Long-Term Intelligence Over Short-Term Automation

Long-term educational intelligence is more valuable than short-term automation.

- A feature that saves a teacher five minutes today but produces low-quality learning data is a net loss.
- A feature that requires slightly more teacher interaction but generates high-quality validated signal is a net gain.
- We measure success by whether the Music Memory Engine becomes richer and more accurate over time — not by whether we eliminate human steps.

---

### 5. Build for Trust Before Scale

Trust is a prerequisite for scale, not a consequence of it.

- Teacher confidence in AI output must be earned through accuracy, explainability, and respect for professional judgment.
- Student data — especially for minors — must be handled with care, consent, and transparency.
- We do not sacrifice privacy, security, or pedagogical integrity to accelerate user acquisition.
- We do not ship features that teachers would not trust with their professional reputation.

**Trust indicators we protect:**

- Teachers approve AI suggestions with minimal modification over time.
- Students receive only teacher-validated performance feedback.
- Organizations control their data and retention policies.
- AI recommendations are explainable, not opaque.

---

### 6. Every Important AI Recommendation Must Be Explainable

Teachers and students must be able to understand **why** the system made a recommendation.

- Performance analysis must reference specific observations — not vague generalities.
- Homework recommendations must connect to identified weaknesses or teacher objectives.
- Progress summaries must cite historical evidence from the student's learning record.
- The AI Coach must not present unsupported claims as fact.

If we cannot explain a recommendation, we do not ship it as an important output.

---

### 7. Simplicity Over Unnecessary Features

A focused product that teachers rely on weekly beats a feature-rich product they abandon.

- Every feature adds maintenance cost, cognitive load, and potential trust erosion.
- We say no to features that do not serve teachers, students, or the Music Memory Engine.
- We prefer one workflow done excellently over five workflows done adequately.
- UI complexity must not exceed what a busy teacher can learn in one session.

---

### 8. Organization-Centric Data Ownership

Student learning history belongs to the **Organization**, not to an individual teacher.

- Data persists when teachers leave an organization.
- Role-based access controls enforce who can see what from day one.
- Many-to-many teacher–student relationships are supported architecturally from the start.
- Data deletion, retention, and transfer follow organizational policy and applicable law.

---

### 9. Privacy by Design

Privacy is not a compliance checkbox — it is a product commitment.

- Consent mechanisms for minors are supported from the beginning.
- Only minimum necessary data is sent to third-party AI providers.
- Individual student data remains under organizational control.
- Aggregated, anonymized learning patterns may improve platform intelligence; individual records may not be exposed without consent.
- Data residency is configurable to support India-first launch and international expansion.

---

### 10. Provider-Agnostic Infrastructure

No vendor lock-in on cloud, storage, AI, or authentication providers.

- AI providers must be replaceable through an abstraction layer without redesigning the Music Memory Engine.
- Storage, compute, and deployment components must be loosely coupled.
- Business logic must not depend on a specific cloud region or provider API.

---

## Design Philosophy

These principles guide how we design and evaluate features. They complement the non-negotiable principles above and apply to everyday product decisions.

| Principle | In Practice |
|---|---|
| **Every feature must serve teachers, students, or the MME** | Before building, identify which of the three outcomes a feature advances. If none, do not build it. |
| **AI assists teachers; it never replaces them** | UI copy, workflows, and defaults position AI as a draft assistant, not an authority. |
| **Long-term intelligence over short-term automation** | Prefer workflows that generate validated learning signal over workflows that skip human review for speed. |
| **Build for trust before scale** | Launch to small cohorts; validate teacher trust before broad marketing. |
| **Explainable AI recommendations** | Every analysis, homework suggestion, and coaching response includes reasoning traceable to data. |
| **Human expertise overrides AI** | UI must make it effortless for teachers to edit, override, or reject AI output. |
| **Simplicity over unnecessary features** | Default to the smallest feature set that completes the core product loop. |

---

## What We Will Not Do

This list is explicit. These are permanent exclusions unless this constitution is formally amended.

| We Will Not | Reason |
|---|---|
| Replace human music teachers | Teachers are the authority; we assist them |
| Show unreviewed performance analysis to students | Human-in-the-loop is non-negotiable |
| Allow the AI Coach to override teacher feedback | Preserves teacher authority and student trust |
| Assign grades or certifications without teacher action | Educational judgment belongs to professionals |
| Optimize for engagement metrics at the expense of learning quality | Long-term intelligence is the goal |
| Train or claim to train foundation models on student data without explicit governance | Educational intelligence, not model training, is our focus |
| Store media files in application servers or databases | Architecture requires object storage separation |
| Ship features we cannot explain to teachers | Explainability is required |
| Compromise minor student privacy for growth | Trust before scale |
| Build real-time live lesson feedback in MVP | Scope discipline; async by default |
| Expand MVP scope without updating [MVP Scope](./mvp-scope.md) | Scope changes require explicit documentation |

---

## Authority Hierarchy

When systems or actors conflict, this hierarchy determines precedence:

```mermaid
graph TD
    T[Teacher Judgment] --> O[Organization Policy]
    O --> P[Product Constitution]
    P --> PRD[PRD & MVP Scope]
    PRD --> AI[AI Output]
    AI --> SYS[System Defaults]

    style T fill:#1565c0,color:#fff
    style AI fill:#f5f5f5
```

| Priority | Source | Example |
|---|---|---|
| **1 (Highest)** | Teacher judgment | Teacher modifies AI homework before assigning |
| **2** | Organization policy | Academy retention rules for student records |
| **3** | Product Constitution | Human-in-the-loop requirement |
| **4** | PRD and MVP Scope | Feature availability in current release |
| **5** | AI output | Draft analysis awaiting teacher review |
| **6 (Lowest)** | System defaults | Generic practice reminders |

---

## Core Product Loop Commitment

Every feature we build must support, strengthen, or fit within the core product loop:

```mermaid
flowchart TD
    A[Student Practices] --> B[Recording Uploaded]
    B --> C[AI Analysis]
    C --> D[Teacher Review]
    D --> E[Homework Generated]
    E --> F[Student Practices Again]
    F --> G[Learning Profile Improves]
    G --> H[AI Recommendations Improve]
    H --> A
```

Features outside this loop require explicit justification against the three outcomes: **teacher effectiveness**, **student learning**, or **Music Memory Engine improvement**.

---

## Amending This Constitution

This document is designed to be stable. Changes are intentional and rare.

**May be amended when:**

- A fundamental shift in company strategy is approved by the founder
- A principle is found to be technically infeasible and an alternative is proposed that preserves the underlying intent
- Regulatory requirements necessitate a documented change

**Amendment process:**

1. Propose the change in writing with rationale and impact assessment.
2. Identify which non-negotiable principle is affected and whether the underlying intent can be preserved.
3. Update this document with a new version number and changelog entry.
4. Update all dependent documents ([Product Vision](./product-vision.md), [PRD](./prd.md), architecture docs) for consistency.

**May not be amended to:**

- Remove teacher authority
- Bypass human-in-the-loop for performance-derived output
- Deprioritize the Music Memory Engine as the core asset
- Eliminate privacy-by-design requirements

---

## Relationship to Other Documents

| Document | Relationship |
|---|---|
| [Product Vision](./product-vision.md) | Vision and strategy; this constitution defines the rules the vision operates under |
| [MVP Scope](./mvp-scope.md) | What we build in v1; must comply with this constitution |
| [PRD](./prd.md) | Detailed requirements; must comply with this constitution |
| Architecture documents | Technical implementation; must enforce constitutional principles |
| ADRs | Record specific technical decisions; must not contradict this constitution |

When documents conflict, **this Product Constitution takes precedence** over PRD and architecture documents. The [Product Vision](./product-vision.md) and this constitution should be aligned; if they diverge, resolve the conflict before proceeding.

---

## Document History

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | 2026-06-26 | Architecture | Initial draft derived from Product Vision v2.0 and discovery sessions |
