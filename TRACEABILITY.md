# TMS Traceability Matrix

This matrix records the currently entered example requirements from Chapter 5. IDs and links below are live GitHub issues. Add the remaining approved TMS requirements before treating the baseline as complete.

## NEED → FEAT → UC → SUPL

| Level | Requirement | GitHub issue | Parent / child link |
|---|---|---:|---|
| NEED | NEED-01: Tự động hóa đăng ký môn học; xử lý từ 5 ngày xuống dưới 1 ngày | [#3](https://github.com/luuducttyb/tms-requirements/issues/3) | FEAT-01 |
| FEAT | FEAT-01: Đăng ký môn học trực tuyến | [#2](https://github.com/luuducttyb/tms-requirements/issues/2) | NEED-01; UC-DK-01; SUPL-P-01 |
| UC | UC-DK-01: Đăng ký môn học trực tuyến | [#1](https://github.com/luuducttyb/tms-requirements/issues/1) | FEAT-01; NEED-01 |
| SUPL | SUPL-P-01: Hiệu năng (FURPS-P), 5.000 CCU, avg ≤2s, p95 ≤3s | [#4](https://github.com/luuducttyb/tms-requirements/issues/4) | FEAT-01; UC-DK-01 |

## GAP review

- UC without FEAT: 0 of 1 entered UC. UC-DK-01 references FEAT-01 (#2).
- SUPL without UC: 0 of 1 entered SUPL. SUPL-P-01 references UC-DK-01 (#1).
- NEED/FEAT/UC/SUPL are connected by issue references and task lists.
- Automated weekly check: [Check Traceability workflow](https://github.com/luuducttyb/tms-requirements/actions/workflows/check-traceability.yml). It scans all issues and fails the run when it finds an unlinked UC or SUPL.

## Dashboard and weekly PO report

Project board: [TMS Requirement Management](https://github.com/users/luuducttyb/projects/1). Use the board status grouping to view backlog, active work, review, and done.

The weekly traceability report should show: number of UC by status, UC grouped by FEAT, MoSCoW distribution, and any GAPs from the workflow run summary. The PO uses this to track completion, see features with no child UC, and identify blocked or overdue must-have requirements. For MoSCoW reporting, add a Project single-select field named `MoSCoW` with Must/Should/Could and populate each UC; for counts by FEAT, add a `FEAT ID` field or group by the linked issue.

## Notes

This is a working example based on the registration flow and performance requirement stated in Chapter 5. The textbook scenario calls for 3 NEED, 8 FEAT, 10 selected UC, and 5 SUPL; the remaining approved items must be added from the earlier TMS requirement artifacts to complete that full dataset.
