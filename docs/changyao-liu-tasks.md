# Changyao Liu tasks

Source: Capstone Phase 2 proposal and timeline, *RustWatch Passport* (Lemmer Spray Systems). Team member named in the document: Liu Changyao. These 13 tasks are the ones assigned to Changyao. Alain Claude Ebanda owns the other 13. Total estimated effort for Changyao is 104 hours.

Role in the timeline: dataset audit; model evaluation (baseline and per-condition); review interface and PDF report; integration design and prototype; edge feasibility; security testing; model card and governance documents; user guide; final presentation; weekly status notes.

## Task schedule

| ID | Task | Start | End | Hours | Depends on | Deliverable |
| --- | --- | --- | --- | ---: | --- | --- |
| 1.4 | Dataset audit: coverage per condition, labeling quality plan | Oct 21 | Oct 26 | 8 | 1.1 | Dataset audit report |
| 2.1 | Baseline model evaluation on the held-out test set (precision, recall, F1, mAP50 mask) | Oct 27 | Nov 6 | 10 | 1.4 | Baseline metrics report |
| 2.4 | Review workflow UI: review history, search and filters | Oct 29 | Nov 10 | 10 | 1.3 | Improved Passport interface |
| 2.5 | Adapt the PDF inspection report to the client's format and test it | Nov 12 | Nov 18 | 6 | 2.2 | Final report generator |
| 2.6 | Per-condition model testing (lighting, wet, snow/salt, angle) | Nov 9 | Nov 17 | 12 | 2.1 | Condition-slice results |
| 3.2 | Integration design: Passport to client Asset ID / service history; interface spec | Nov 12 | Nov 20 | 8 | 1.2, 1.3 | Integration specification |
| 3.3 | Integration prototype (import/export or API) | Nov 23 | Dec 1 | 10 | 3.2 | Working integration prototype |
| 3.5 | Edge feasibility test (model size, inference speed) | Nov 24 | Dec 2 | 8 | 2.1 | Feasibility findings |
| 3.6 | Security testing and dependency audit | Dec 1 | Dec 3 | 4 | 3.1 | Security test report |
| 4.3 | Model card and governance documents (policies finalized) | Nov 18 | Dec 1 | 8 | 2.6 | Model card, policy set |
| 4.4 | User guide and installation instructions | Dec 7 | Dec 9 | 8 | 4.2 | User guide |
| 4.6 | Final presentation and demo preparation | Dec 4 | Dec 10 | 8 | 4.2 | Presentation and demo |
| 5.1 | Weekly status notes and risk register update | Oct 19 | Dec 11 | 4 | — | Status notes (8 weeks) |

## Weeks each task is active

Week starts: W1 Oct 19, W2 Oct 26, W3 Nov 2, W4 Nov 9, W5 Nov 16, W6 Nov 23, W7 Nov 30, W8 Dec 7.

| ID | W1 | W2 | W3 | W4 | W5 | W6 | W7 | W8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1.4 | yes | yes | | | | | | |
| 2.1 | | yes | yes | | | | | |
| 2.4 | | yes | yes | yes | | | | |
| 2.5 | | | | yes | yes | | | |
| 2.6 | | | | yes | yes | | | |
| 3.2 | | | | yes | yes | | | |
| 3.3 | | | | | | yes | yes | |
| 3.5 | | | | | | yes | yes | |
| 3.6 | | | | | | | yes | |
| 4.3 | | | | | yes | yes | yes | |
| 4.4 | | | | | | | | yes |
| 4.6 | | | | | | | | yes |
| 5.1 | yes | yes | yes | yes | yes | yes | yes | yes |

Planned hours by week: W1 6.5, W2 9.2, W3 11.6, W4 15.3, W5 16.2, W6 16.2, W7 14.0, W8 14.9.

## Risks owned by Changyao

| ID | Risk | Mitigation |
| --- | --- | --- |
| R1 | Training data is too small or unbalanced for some conditions | Dataset audit (1.4); per-condition testing (2.6); state limits honestly in the model card |
| R2 | Model performs worse in field conditions than on the test set | Test lighting, wet, snow and salt, and angle; human review stays mandatory; monitor rejection rate |
| R4 | Integration details with the client's system stay unknown | Early requirements meeting; keep the Passport loosely coupled; define an import/export fallback |
| R10 | Ultralytics YOLO is AGPL-3.0 with a separate commercial license | Review with the client before any commercial use; document in the governance package |

## Linked milestones

- MS2, Nov 6: task 2.1, baseline model metrics published.
- MS3, Nov 20: tasks 2.6 and, with Alain, 2.3, 2.5, and 2.7. Core features done and thresholds agreed.
- MS4, Dec 1: task 3.3, integration prototype working.

Task 3.3 is on the critical path: 3.2 (Nov 12–Nov 20) then 3.3 (Nov 23–Dec 1), then Alain's acceptance session. If the client's integration details are late, 3.2 falls back to a file import/export design so 3.3 can still finish by December 1. Task 3.5 is one of the two lowest-priority tasks and is dropped first if time runs out.
