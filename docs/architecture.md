# Architecture

Normalize each sheet as rational coordinates with unique local keys and positions. Local keys identify measurements without implying a pairing. A noncollinear source triple and a noncollinear target triple with an ordered bijection determine six affine coefficients. Reject singular maps and deduplicate by exact coefficient tuple. Keep a separate brute-force paired reference that tests every valid source triple on 3 to 35 paired marks. The engine and independent reference read the same input shapes. Keep their calculations separate. The browser uses the saved revision for inspection and export.

| Path | Ticket | Phase | Responsibility |
| --- | --- | ---: | --- |
| `print_sheet_registration_workbench/marks.py` | #2 SR-01 | 1 | Define exact marks, affine fits and paired oracle. |
| `print_sheet_registration_workbench/affine.py` | #2 SR-01 | 1 | Define exact marks, affine fits and paired oracle. |
| `print_sheet_registration_workbench/oracle.py` | #2 SR-01 | 1 | Define exact marks, affine fits and paired oracle. |
| `print_sheet_registration_workbench/scoring.py` | #3 SR-02 | 1 | Score pairings and resolve ties exactly. |
| `print_sheet_registration_workbench/registration.py` | #4 SR-03 | 1 | Generate unknown-pair maps with affine hashing. |
| `print_sheet_registration_workbench/proof.py` | #5 SR-04 | 1 | Verify exact maps, degeneracy and coverage. |
| `print_sheet_registration_workbench/benchmark.py` | #6 SR-05 | 1 | Benchmark and stress the independent references. |
| `print_sheet_registration_workbench/browser.py` | #7 SR-06 | 1 | Build the offline overlay, save and export. |
| `print_sheet_registration_workbench/verification.py` | #7 SR-06 | 1 | Build the offline overlay, save and export. |

The scaffold entry point starts a loopback server and serves its static page. The planned modules name their implementation tickets. See the [phase 1 plan](PROJECT-PLAN.md) for the engine contracts and fixture values.
