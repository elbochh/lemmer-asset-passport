# Governance: roles, privacy and audit

Lemmer Asset Passport, capstone project, SAIT Integrated Artificial Intelligence, Fall 2026.
Team: Alain Claude Ebanda, Changyao Liu. Client: Lemmer Spray Systems.

This document describes the governance rules that the application enforces in its code. It
summarizes how roles, privacy, audit and AI review work, and points to the files that
implement each rule. It follows the NIST AI Risk Management Framework (AI RMF 1.0):
Govern, Map, Measure and Manage.

## 1. Governance roles

| Role | Responsibility |
| --- | --- |
| Data Steward | Dataset licence and attribution, duplicate-free train / validation / test splits, no customer data in the repository |
| Model Owner | Model file and model card (`server/models/rust_detector.json`), threshold chosen on validation, release decision |
| Security and Privacy Lead | Role and permission policy, customer-facing privacy rules, audit requirements, backup and restore checks |
| Technician | Final human decision on every rust scan and every repair report |
| Super-user | Staff accounts, approval of shared procedures, audit and usage views |
| Client sponsor (Lemmer) | Approval of severity thresholds, scope changes, licensing and final acceptance |

## 2. Application roles and permissions

Roles are defined in `server/access.py` (`STAFF_ROLES = ["reception", "technician", "superuser"]`)
and checked on every request with `require(...)`. An action outside a role's permissions
returns HTTP 403. Customer accounts never gain staff permissions.

| Role | Can | Cannot |
| --- | --- | --- |
| Reception | Customers, equipment, intake, original scans, assignments, receipts and tags, parts enquiries | Internal AI review, knowledge import, final repair reports |
| Technician | Service records, internal documents, AI evidence review, rust scans and their review, repair reports | Approve shared knowledge, manage accounts |
| Super-user | Staff management, technical and privacy review of procedures, imports, corrections, audit and usage views | — |
| Customer | Read-only view of their own assets and confirmed work; service and parts requests | See internal notes, AI suggestions or unreviewed scans |

Sessions recheck the user's active membership on every request. Changing a role or
disabling an account ends that user's earlier sessions. In production mode (`DEMO_MODE=0`,
`server/production.py`) only real accounts exist, the first super-user is created from
`ADMIN_EMAIL` / `ADMIN_PASSWORD` (at least 10 characters) and passwords are stored hashed.

## 3. Human review of AI output

AI output is advisory. A person makes every final decision.

- **Rust scans** (`docs/RUST_SCAN.md`, tested in `tests/test_rust_scan.py`): every scan is
  stored as pending. The technician records **Confirm & record**, **Rejected** or
  **Needs Review**, with name, time and optional notes. Only a confirmed scan becomes a
  passport event. A confirmed scan cannot be re-reviewed or re-scanned. A new photo discards
  the current unconfirmed scan and any AI wording drawn from it.
- **AI wording suggestions** (Gemini): shown in a separate block from the technician's own
  fields and never published. A separate judge model and code-level checks withhold
  unsupported technical content.
- **Severity** (Low / Medium / High at 20 % / 35 % of the photo) is labelled as indicative
  only. It is not a Lemmer standard until Lemmer approves the thresholds.

## 4. Privacy

- **Data minimization for customers:** the customer work report requires an account created
  from that asset's QR code and shows confirmed work only. Internal notes, AI suggestions and
  pending, rejected or needs-review scans are never included.
- **Local inference:** the rust detector runs inside the server with onnxruntime. Photos are
  not sent to an outside service for detection.
- **Repository hygiene** (`CONTRIBUTING.md`): never commit credentials, `.env` files,
  customer or employee records, uploaded service papers, database exports or backups. Use
  synthetic data and a separate development database.
- **Legal basis:** the rules follow the data-minimization and safeguarding principles of
  PIPEDA and Alberta PIPA. Lemmer must confirm the QR visibility policy before real customer
  data is used.

## 5. Audit trail

- Every audited action stores the actor, action, object, before and after values, time and
  reason (`audit(...)` in `server/access.py`, table `audit_entries`).
- The audit table is **append-only at the database level**: a PostgreSQL trigger
  (`immutable_audit`, created in `server/migrations.py`) raises an error on any `UPDATE` or
  `DELETE`, including accidental writes from the application.
- Corrections to repair reports are added as amendments; the original stays in the history.

## 6. Model release gate

A new rust model file is promoted only if:

1. it is evaluated with `ml/rust/evaluate.py`, the same code the server uses;
2. it beats the current model on the **validation** split (current model: AP50 0.32);
3. the threshold is chosen on validation and the test split is scored once;
4. `server/models/rust_detector.json` (model card: dataset, threshold, metrics, limitations)
   is updated with it.

Retrains that did not pass (YOLO11n and YOLO11s, validation AP50 0.21 and 0.23) were not
deployed.

## 7. Licensing

- Dataset: *Rusted_Cars v3* by szymon-pgasw (Roboflow Universe), **CC BY 4.0**. Attribution
  is required.
- Ultralytics YOLO11 and its weights are **AGPL-3.0**. Lemmer must confirm licensing before
  any commercial use of the model.
- Dependencies are pinned in `requirements.txt`.

## 8. Backup, cost and availability

- `scripts/backup_db.sh` makes a `pg_dump` backup. In production it should run on a schedule,
  with copies kept off the host, and a restore should be tested.
- A shared ceiling of 30 AI provider requests per rolling day limits cost. Approved records,
  checklists and reports stay available if the AI provider is unavailable.

## 9. NIST AI RMF mapping

| Function | In this project |
| --- | --- |
| Govern | Named roles, release gate, licensing review, client sign-off, contribution rules |
| Map | Risks: missed rust (safety), false alarms (cost), customer privacy, AI cost |
| Measure | Validation-chosen threshold, held-out test metrics, documented limitations |
| Manage | Technician review, immutable audit log, customer data minimization, backups |

## 10. Open items before real-world use

- [ ] Lemmer approves the severity thresholds and the QR visibility policy
- [ ] Retrain and evaluate on real Lemmer undercarriage photos, including clean vehicles
- [ ] Lemmer completes the AGPL-3.0 licensing review
- [ ] Schedule backups and run a restore test on Lemmer's hosting
- [ ] Add drift monitoring based on the rate of rejected scans
