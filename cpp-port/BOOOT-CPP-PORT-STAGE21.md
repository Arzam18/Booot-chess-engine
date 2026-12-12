# Booot C++ Port — Stage 21: Search-Fidelity Repair

## Scope

This stage corrects three confirmed differences between the C++ search and the original Pascal implementation in `uSearch.pas`, `uSort.pas`, and `uUci.pas`.

## 1. Interior-node full history updates

The Pascal search calls `UpdateFullHistory` after a completed node with a best move. The C++ port previously updated move histories primarily on beta cutoffs. The C++ implementation now performs the update at node completion:

- Quiet best moves update killers/countermoves and quiet history under the original `qsearched > 1 || depth > 4` condition.
- Every previously searched unsuccessful quiet move receives the full negative bonus (not half).
- Best captures update capture history.
- Previously searched unsuccessful captures receive the negative capture-history bonus.
- Bonus depth uses `depth + 1` when `best_value - beta >= 6`, matching `UpdateFullHistory`.

Stopped and excluded-move searches do not update full history.

## 2. Static futility and SEE pruning

The C++ port now computes the unadjusted base LMR reduction before the later LMR modifiers and derives `predicted_depth = max(1, new_depth - base_reduction)`. Static futility uses `static_eval + 80 * predicted_depth + 120` only when `predicted_depth < 7`; SEE pruning uses `-10 * predicted_depth * predicted_depth`. It no longer uses the TT-improved `eval` value for this pruning decision.

## 3. Pascal clock allocation

Automatic clock allocation now follows `uUci.pas`:

- `movestogo`: `clock / moves_to_go` (or `clock / 2` for one move), with the original 50% early-horizon adjustment; reserve is `clock / 4` when `clock > 1000` and more than one move remains.
- Increment controls: `clock / 15 + increment / 2`; reserve is `clock / 4` when `clock > 1000`.
- No-increment controls: `clock / 30`; reserve is twice the normal allocation when `clock > 2000`.
- Fixed movetime uses the full time after configured overhead.

The root iterative-deepening loop switches to reserve time after aspiration fail-low/fail-high or a changed best move. If the best move remains stable, it returns to the normal budget and applies the Pascal 70% stop threshold.

For MCEC 30+0.5 with zero move overhead, the expected normal allocation is 2250 ms and reserve is 7500 ms.

## Validation

- Host C++20 UCI executable compiled successfully.
- Full search test executable passed, including new MCEC clock-budget assertions.
- Stage 16/17 build integration and workflow checks passed.
- Stage 18 embedded-NNUE fixture test passed in an isolated copy of the repository; production networks were not overwritten.
- Stage 19 fixed-buffer / compact-undo tests and AArch64 SDOT code-generation test passed.
- Actual Android NDK build, production three-network parity, and Galaxy A16 tournament strength test remain pending.
