# Print Sheet Registration Workbench

Phase 1 of [the program](https://github.com/jortega0033/print-sheet-registration-workbench/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Align one sheet pass to another | Try exact transforms from paired marks | The worked case maps four marks exactly |
| Find a bad measurement | Show an outlying ID and its squared residual | E is visibly outside the inliers |
| Share the measured alignment | Pin threshold, coefficients and mark IDs | The exported run reopens with the same score |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and saved results. Export includes the input revision and exact output.

Phase 1 accepts 3 to 35 paired marks, entered rational coordinates and one affine transformation. It takes entered point pairs and a squared distance tolerance.

### Core method

1. Normalize paired mark coordinates to exact fractions. For each sorted triple of source marks with nonzero triangle area, solve the two affine systems for six coefficients. Reject a fitted transform with a zero determinant. Keep the three anchor IDs.
2. Evaluate every hypothesis on every paired mark. Count squared residuals at or below the entered rational threshold as inliers. Rank by most inliers, then lowest sum of squared inlier residuals, then anchor ID tuple. Compute full coverage by trying every admissible triple.
3. Keep the chosen coefficients, per-mark squared residuals and rejected mark IDs. Independently use determinant formulas to enumerate the same finite hypothesis family and compare the exact result. Plot rounded screen coordinates only in the browser.

### Data contracts

- MarkPair has stable ID and rational source and target x and y values. Registration has six rational coefficients, sorted anchor IDs, inlier list and squared residuals.
- Run keeps the threshold, source revision and exact score.

### Local workflow and failure boundaries

Open the five-mark sheet, inspect the four fitting marks and E, then export the selected transform. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. A(0,0) maps to (2,1), B(1,0) to (4,1), C(0,1) to (2,4), and D(1,1) to (4,4). E(2,2) is marked at (99,99). At zero tolerance the affine map (2x+2,3y+1) fits four marks and E is outside.
2. All source marks on one line yield no admissible affine hypothesis. The result names the input set.
3. If a mark's squared residual equals the threshold, it is included.

Match selected coefficients, inlier set and squared error on 280 independent reference sheets. The worked case selects A through D inliers and rejects E.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/print-sheet-registration-workbench/issues/1) lists the finish line. Estimated effort is 81 engineer hours.

1. Match selected coefficients, inlier set and squared error on 280 independent reference sheets. The worked case selects A through D inliers and rejects E.
2. Verify threshold ties, degenerate sheets and exact residuals independently. Shuffling input leaves the result unchanged.
3. In offline Chrome, inspect the mark overlay, adjust tolerance, save and reopen the alignment and export its exact coefficients.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 SR-01 Define exact mark coordinates and tolerances | The current scaffold | 13 |
| 2 | #3 SR-02 Generate admissible exact affine transforms | #2 SR-01 | 13 |
| 3 | #4 SR-03 Score inliers and prove the selected hypothesis | #3 SR-02 | 16 |
| 4 | #5 SR-04 Check exact registration independently | #2 SR-01 | 13 |
| 5 | #6 SR-05 Build the sheet marks and alignment comparison | #4 SR-03 | 13 |
| 6 | #7 SR-06 Connect offline replay and measurement export | #5 SR-04, #6 SR-05 | 13 |

Freeze inputs in SR-01. The engine follows SR-02 and SR-03. Reference work in SR-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
