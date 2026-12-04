# Print Sheet Registration Workbench

Phase 1 of [the program](https://github.com/jortega0033/print-sheet-registration-workbench/issues/8). The engine is planned. The runnable scaffold is available now.

## Product requirements

| User story | First-release behavior | Evidence |
| --- | --- | --- |
| As a print shop owner, I want to compare sheets without prelabeling corresponding marks | Search for pairs and the affine map together and return exact inliers | The 50 unknown-pair cases match independent exhaustive search |
| As a print shop owner, I want to trust a result on a grid with ties | Use exact rational residuals and a fixed tie rule. Separate degenerate input from a completed answer. | Shuffled order preserves the same coefficients, inliers and errors |
| As a print shop owner, I want to inspect and share the chosen fit | Show a local overlay with accepted and rejected marks and export the exact evidence | The saved overlay reopens with the same coefficients and mark IDs |

## Technical design

### Runtime and boundaries

Use Python 3.12 and the standard library. The local browser scaffold runs on 127.0.0.1. SQLite stores immutable scenario revisions and exact saved results.

Phase 1 accepts two sheets of up to 500 unlabeled rational points each with missing and extra marks. A paired mode covers 3 to 35 marked pairs. It searches affine maps determined by three noncollinear pairs. The 500-mark proof benchmark uses exact matches.

### Core method

1. Normalize each sheet as rational coordinates with unique local keys and positions. Local keys identify measurements without implying a pairing. A noncollinear source triple and a noncollinear target triple with an ordered bijection determine six affine coefficients. Reject singular maps and deduplicate by exact coefficient tuple. Keep a separate brute-force paired reference that tests every valid source triple on 3 to 35 paired marks.
2. Score each map with a one-to-one pairing, maximizing matched marks and then minimizing total squared residual within the entered closed rational threshold. Zero tolerance uses mapped coordinate lookup. Positive tolerance constructs a bipartite graph and solves exact maximum-cardinality minimum-cost matching. Break ties by coefficients and canonical pair keys. The small unknown-pair oracle independently enumerates every possible anchor pairing and feasible tiny matching.
3. Hash the exact barycentric coordinates of extra marks relative to an ordered noncollinear anchor triangle. A triangle defines the coordinate frame. Additional mark coordinates carry the affine-invariant signature. Index a five-point motif consisting of anchor points O, U, V and extras 2U minus O and 3V minus 2O. Look up matches in the target sheet before fitting the map. Accept a motif only when every exact point and its nondegenerate basis exist.
4. Prove exact zero-threshold search coverage by selecting disjoint source motifs. With n source marks and a known incumbent of k matches, n minus k plus one disjoint motifs guarantee every map matching at least k marks contains one whole motif. Enumerate all mappings of these motifs and score each distinct candidate. Use full triple enumeration for cases without a coverage certificate and for positive tolerances. An unfinished capped search reports its best checked candidate without a proof of optimality.

### Data contracts

- A sheet is a set of keyed rational x and y values. Paired mode has cross-sheet links. Unlabeled mode uses each sheet's own IDs and order-independent output.
- A run includes coefficients, ordered pairs, unmatched marks, exact squared residuals, score, search status and the coverage evidence used.

### Benchmark case

Use SR-Large with a 25 by 20 source grid of integer marks. Apply (2x+y+5,3y+7), remove the eight transformed marks at source x=0 through 7 on y=0, and add eight target marks (-1000-i,1000+i²) for i=0 through 7. Shuffle with seed 42. The planted map witnesses at least 492 exact inliers. Select at least nine disjoint source motifs. The run must prove its best score using certified coverage, retain deterministic ties and finish within 180 seconds on the recorded CPU. Record Python version, CPU, unique fitted maps, inlier count and proof status.

### Local workflow and failure boundaries

Keep the paired and unlabeled CLI inputs separate. Save both sheets, tolerance, selected exact result and proof evidence. The offline Chrome overlay displays original keys and rejected marks. Reopen after restart and export the same rational coefficients.

## Verification fixtures

These are expected results for the future engine. Keep the fixture expectations independent of production code.

1. Paired A(0,0), B(1,0), C(0,1), D(1,1) map to (2,1), (4,1), (2,4), (4,4). The E pair (2,2) to (99,99) is an outlier. At zero tolerance the expected map is (2x+2,3y+1), four inliers and zero residual.
2. Drop the explicit A to D pair labels, use unrelated target IDs and shuffle both sheets. The unknown-pair result agrees with the separate exhaustive unknown-pair oracle on the same finite hypothesis family and tie rule.
3. A collinear source sheet has no admissible affine basis. A point at exactly the squared threshold is eligible. Two source points cannot share a target even if both are eligible.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/print-sheet-registration-workbench/issues/1) lists the finish line. Estimated effort is 119 engineer hours.

1. Match exact coefficients, inlier set and squared residual on 280 paired sheets and 50 unknown-pair cases against independent exhaustive references.
2. Check degeneracy, one-to-one matches, exact thresholds and tie stability under shuffled input.
3. On the 500-mark-per-sheet SR-Large fixture, prove the best score and complete within 180 seconds on the recorded CPU. A failed coverage check or an unfinished result fails the benchmark.
4. In offline Chrome, inspect the overlay, save, reopen and export the same exact coefficients. Run the Python suite on Linux and Windows.

| Ticket | Work | Prerequisites | Estimated hours |
| --- | --- | --- | ---: |
| #2 SR-01 | Define exact marks, affine fits and paired oracle | Current scaffold | 20 |
| #3 SR-02 | Score pairings and resolve ties exactly | #2 | 19 |
| #4 SR-03 | Generate unknown-pair maps with affine hashing | #3 | 23 |
| #5 SR-04 | Verify exact maps, degeneracy and coverage | #4 | 20 |
| #6 SR-05 | Benchmark and stress the independent references | #5 | 21 |
| #7 SR-06 | Build the offline overlay, save and export | #6 | 16 |

SR-01 fixes exact inputs and the paired oracle. SR-02 freezes scoring before SR-03 candidate search. SR-04 proves and checks the chosen result. SR-05 adds the full reference runs and release benchmark before SR-06 exposes the offline view.
