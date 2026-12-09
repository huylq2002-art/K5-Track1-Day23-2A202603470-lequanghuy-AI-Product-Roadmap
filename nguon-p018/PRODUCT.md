# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- Superadmin creates company workspaces and the first lead HR account, without access to company business content.
- Lead HR manages HR accounts in one company and has HR business permissions.
- HR prepares approved knowledge, employee records, lessons and onboarding journeys, then follows employee progress.
- Employee uses their own approved journey, assigned learning, work, contacts and scoped knowledge support during onboarding.

Manager, IT and Buddy are contact or task relationships, not independent login roles in the approved current scope. See `docs/product-requirements.md` and `docs/specs/01-identity-organization.md`.

## Product Purpose

Onboarding Buddy combines an HR knowledge workspace with employee onboarding and learning. HR prepares trustworthy company material and an approved path for each employee. Employees can see what to learn or do next, complete quizzes and assigned work, and find relevant support. The wider ERP/LMS vision does not authorize payroll, attendance, leave, finance or HRIS integrations in the current product scope.

## Positioning

The approved v1 mechanism is position-first onboarding from internal, HR-approved company, department and exact-position sources. It reuses eligible approved lesson and quiz versions, creates drafts only for missing Four C coverage, and requires HR approval of new artifacts and the employee's pinned journey before account access. This is a product contract, not a claim that the full flow has passed release acceptance. See DEC-054 in `docs/decisions.md` and `docs/specs/20-personalized-onboarding.md`.

## Operating Context

1. HR maintains the company structure and uploads one document for an intended Four C category. HR reviews processing evidence, audience, dates and conflicts before publishing a source.
2. HR creates a pending employee record with an active position. The system reports eligible source coverage and gaps, reuses approved lessons where possible, and lets HR review missing drafts.
3. HR approves exact lesson and quiz versions in a Four C journey. Identity provisioning and temporary-password handoff follow that approval; first login requires a password change.
4. Employee works from their own journey, takes quizzes, reads eligible documents and asks scoped Buddy questions. HR reviews learning and work progress.
5. A serious source correction hides only affected sources and lessons while HR reviews a successor and explicitly transfers affected journeys. Historical quiz attempts remain; the new lesson version requires a new pass.

These are approved workflows. Individual route availability, local preview behavior and end-to-end verification vary; use source code and `implementation/QA-REPORT.md` for current implementation evidence.

## Capabilities and Constraints

- Four C means Compliance, Clarification, Culture and Connection. Company content is supplied and approved by HR. The v1 journey uses internal approved sources only.
- The backend enforces tenant, role, audience, approval and version rules. Employees can access only their own records and assignments. Superadmin cannot read tenant business content.
- Lessons are versioned interactive slide artifacts with 5–7-question quizzes. Passing requires at least 70%; retries are unlimited. A quiz can be taken before viewing every slide.
- Unsupported knowledge questions receive a clear refusal rather than an unsupported policy answer. Lesson Buddy must use only the employee's entitled, pinned lesson sources.
- Employee profile data for first-release acceptance is synthetic or anonymized, apart from the approved account email exception and its safeguards.
- CV assessment, external source discovery, broad emergency hold, full HRIS, real HR data expansion and Tutor are outside current v1 scope or behind separate decisions. Deadline, waiver, checklist and handbook behavior has separate milestone gates.
- The frontend has live API, standalone preview and authenticated preview modes. Preview content and simulated behavior must remain clearly distinguished from verified live behavior.

## Brand Commitments

The product name is **Onboarding Buddy**. Existing product copy and the application language are Vietnamese. The approved design authority is `docs/ui-design-system.md`; this product record does not replace its visual rules.

## Evidence on Hand

- Approved product contract: `docs/product-requirements.md`, `docs/specs/00-authority.md`, affected `docs/specs/`, and `docs/decisions.md`.
- Current frontend structure and behavior: `web/app/`, `web/components/`, `web/lib/`, `web/src/themes/onboarding-buddy/`, and `web/tests/`.
- Current verification and open gates: `implementation/PROGRESS.md` and `implementation/QA-REPORT.md`. Release acceptance must be read from these records, not inferred from routes or previews.
- `web/public/hr-materials/` and local preview fixtures provide development content, not evidence of real customer use or production readiness.

## Product Principles

1. Publish and answer from approved, scoped, versioned evidence.
2. Let HR review consequential artifacts and journeys before employee access.
3. Keep each employee's learning, work and history tied to their own identity and exact versions.
4. Explain unavailable sources, missing coverage and pending review instead of presenting fabricated completion.
5. Preserve audit history when a source, lesson or assignment changes.

## Accessibility & Inclusion

The project design system targets WCAG AA contrast, keyboard access, visible focus, accessible names and responsive use at phone, tablet and desktop widths. Vietnamese text and diacritics must remain readable and able to wrap.
