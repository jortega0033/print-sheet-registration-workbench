# Print Sheet Registration Workbench

Small print shop sheet alignment comparison. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8856/ in Chrome.

    python -m print_sheet_registration_workbench serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline registration engine that finds unknown mark pairings and an exact affine map, with checked search and grid ties. Extend it to repeated sheets, regional fits and proof comparisons.

**Score.** Count wrong coefficients, pairings, inlier counts and squared residual sums against independent exhaustive references. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Find exact affine registration and unknown mark pairings. Match exact coefficients, inlier set and squared residual on 280 paired sheets and 50 unknown-pair cases against independent exhaustive references. | 119 | [#1](https://github.com/jortega0033/print-sheet-registration-workbench/issues/1) |
| 2 | Repeated sheet batches. Seventy sheets match checked batch residual summaries. | 86 | [#9](https://github.com/jortega0033/print-sheet-registration-workbench/issues/9) |
| 3 | Regional distortion comparison. Sixty divided-sheet fixtures reproduce independent transforms. | 93 | [#10](https://github.com/jortega0033/print-sheet-registration-workbench/issues/10) |
| 4 | Linked alignment revisions. Fifty repeat measurements preserve match provenance and exact result deltas. | 89 | [#11](https://github.com/jortega0033/print-sheet-registration-workbench/issues/11) |
| 5 | Calibration archive. Eighty opened revisions retain exact measured coordinates. | 85 | [#12](https://github.com/jortega0033/print-sheet-registration-workbench/issues/12) |
| 6 | Print proof comparisons. Thirty offline reports reproduce every coefficient and rejection. | 90 | [#13](https://github.com/jortega0033/print-sheet-registration-workbench/issues/13) |

Phase 1 is estimated at 119 engineer hours. The full program is estimated at 562 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/print-sheet-registration-workbench/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
