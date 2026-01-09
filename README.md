# Week 13 — Day 2: Feature Store Patterns

## Goal
Understand feature store patterns used in production ML:
- **offline store** (training features)
- **online store** (low-latency serving features)
- point-in-time correctness (no leakage)
- feature versioning and reproducibility

This lab is offline and uses a synthetic event log to simulate real feature engineering.

## Outcome
By the end you will be able to:
- Explain offline vs online feature stores and why they diverge
- Implement point-in-time joins over an event stream
- Demonstrate and detect feature leakage / training-serving skew
- Propose a feature store data model (entities, feature views, materialization)

## How to Start
Open:
- `featstore_student_lab.ipynb`

Run top-to-bottom.

## Lab Rules
- Offline-only.
- Deterministic RNG.
- No hardcoded outputs.

## Case Study
**User churn prediction** with event logs:
- `login` events
- `purchase` events
- labeled churn at a cutoff time

We build features like:
- 7-day login count
- 30-day spend

---

## Sections / Tasks

### 0 — Data
- Create an event log with timestamps and user IDs

### 1 — Offline features (point-in-time)
- Implement point-in-time aggregation at label time
- Verify no future events leak

### 2 — Bad features (leaky)
- Implement a leaky join (uses future events)
- Show inflated offline metrics

### 3 — Online features
- Materialize rolling aggregates
- Serve features for “now” and compare to offline

### 4 — Skew + fixes
- Identify sources of skew (windows, timezones, missing events)
- Add consistency checks

---

## Submission Expectations
- Completed notebook
- Demonstrated at least 1 leakage bug and fixed it
- Wrote 2+ design takeaways (how you’d build a real feature store)

## Stretch Problems
- Add feature versioning (v1 vs v2 windows).
- Add late-arriving events and backfill.
- Add an online/offline reconciliation test.
