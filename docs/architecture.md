# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `print_sheet_registration_workbench/server.py` | SR-01 | Loopback entry point and static resource allowlist. |
| `print_sheet_registration_workbench/marks.py` | SR-01 | Define exact mark coordinates and tolerances. |
| `print_sheet_registration_workbench/affine.py` | SR-02 | Generate admissible exact affine transforms. |
| `print_sheet_registration_workbench/scoring.py` | SR-03 | Score inliers and prove the selected hypothesis. |
| `print_sheet_registration_workbench/oracle.py` | SR-04 | Check exact registration independently. |
| `print_sheet_registration_workbench/browser.py` | SR-05 | Build the sheet marks and alignment comparison. |
| `print_sheet_registration_workbench/verification.py` | SR-06 | Connect offline replay and measurement export. |

The input module freezes data shapes used by the engine. Tests compute expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
