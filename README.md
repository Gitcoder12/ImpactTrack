# ImpactTrack

<!-- BOOK-NAV-START -->
## Contents

| Chapter | Type |
|---|---|
| 01 · [Overview](#overview) | Chapter |
| 02 · [Core Features](#core-features) | Chapter |
| 03 · [MVP Scope](#mvp-scope) | Chapter |
| 04 · [Architecture (planned)](#architecture-planned) | Chapter |
| 05 · [Key Concepts](#key-concepts) | Chapter |
| 06 · [Future Enhancements](#future-enhancements) | Chapter |
| 07 · [Status](#status) | Chapter |
| 08 · [Goal](#goal) | Chapter |
| 09 · [AI-maintained project notes (secondary — 2026-11-13)](#ai-maintained-project-notes-secondary-2026-11-13) | Chapter |
| 10 · [Engineering Audit & Handover — 2026-11-17](#engineering-audit-handover-2026-11-17) | Chapter |
| 11 · [Confirmed findings](#confirmed-findings) | Section |
| 12 · [Next actions](#next-actions) | Section |
| 13 · [Examples Used](#examples-used) | Chapter |
<!-- BOOK-NAV-END -->

---


ImpactTrack is a transparency layer for charitable giving.
It enables tracking of donations, fund allocation, and real-world impact through structured updates.

---

## Overview

The platform connects donors with verified causes and provides visibility into how funds are used over time.

---

## Core Features

* Cause listing with basic verification
* Donation tracking per user and per project
* Impact updates (text, images, progress)
* Simple dashboard for activity and history

---

## MVP Scope

* Static or seeded causes
* Simulated or external payment flow
* Manual impact updates
* Basic user profiles

---

## Architecture (planned)

Frontend:

* React / Next.js

Backend:

* Firebase (Auth, Firestore) or Supabase

Data:

* Users
* Causes
* Donations
* Updates

---

## Key Concepts

* **Cause**: A project or initiative requesting support
* **Donation**: A transaction linked to a user and cause
* **Update**: Proof of progress or fund usage
* **Tracking**: Mapping donations to visible outcomes

---

## Future Enhancements

* Payment integration (Stripe / Razorpay)
* Verification workflows (KYC / admin approval)
* Real-time updates and notifications
* Public impact timelines
* Analytics and reporting

---

## Status

Early-stage MVP in development

---

## Goal

Provide a simple, extensible foundation for transparent donation tracking.


---

## AI-maintained project notes (secondary — 2026-11-13)

This section supplements the maintainer-authored README above. The original text has been restored verbatim from Git-history baseline `3a0533b97a7843002a3f1f87c9ce8a6183a25835`; this addendum does not replace or certify the original claims.

- The source tree, runtime data and tests are the implementation source of truth. Do not treat roadmap items, draft PRs or AI-generated descriptions as shipped features.
- Preserve existing maintainer-provided data. Never replace real data with synthetic or placeholder records. Any test fixture must be clearly labelled and isolated from runtime data.
- Mark unverified sources, IDs, records, metrics and external claims as unknown/unverified rather than guessing.
- Verify installation, execution, tests and public claims against the exact current commit before presenting this project to recruiters, researchers or professors.
- See [MODEL_AUDIT_ROUTER.md](MODEL_AUDIT_ROUTER.md) for the independent multi-model review and merge gate.

---

## Engineering Audit & Handover — 2026-11-17

**Review scope:** default branch `main`; static inspection of `causes.json`. Runtime tests were not executed.

### Confirmed findings
- The inspected file contains three cause records with funding goals, raised amounts, and progress updates.
- Two records set `verified: true`, but the inspected JSON does not include verification evidence, verifier identity, verification date, or source links.
- The figures and progress updates therefore cannot be independently substantiated from this file alone. Do not present them as verified real donations or impact.

### Next actions
1. Label current records as demo/sample data unless independently substantiated.
2. Add a verifiable audit trail: evidence URLs/documents, verifier, timestamp, and verification status.
3. Separate payment-provider transaction records from manually entered progress; add tests for amount validation and status transitions.

**Verification status:** data-file inspection only; payment flow, persistence, and tests remain unverified.

---

## Examples Used
- Tracking donations to a community water project
- Following fund allocation for disaster relief
- Recording evidence-backed project progress

