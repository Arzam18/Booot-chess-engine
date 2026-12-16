# Booot 7.4 C++ port audit (uploaded source snapshot)

## Scope and confidence

Compared the Pascal source at repository root with the C++ implementation under `cpp-port/`. This is a source audit, not a production-network strength benchmark. The archive does not contain `booot2.nn`, `booot4.nn`, or `booot58.nn`, so real-network search speed and score parity cannot be measured from this snapshot.

## Confirmed functionality gaps

1. **Multithreading is not ported.** Original `uThread.pas` creates/stops worker threads and `uUci.pas` accepts `Threads` up to `MaxThreads`. C++ advertises `Threads` with max 1 and rejects every value other than 1.
2. **Pondering is not ported.** Original UCI advertises `Ponder`, supports `go ponder`, waits for `ponderhit`, and resumes the saved clock budget on `ponderhit`. C++ does not advertise a Ponder option, rejects `go ponder`, and reports `ponderhit` as unsupported.
3. **UCI `searchmoves` is not supported.** C++ explicitly rejects it. This is an additional UCI limitation; the inspected original Pascal parser does not show a corresponding `searchmoves` implementation.
4. **Original diagnostic/utility commands are absent from the C++ UCI layer.** Pascal parser includes `eval`, `perft`, and `bench`; the C++ UCI command dispatcher does not implement those commands. Pascal also contains FEN/game-generation routines (`FenGenerator`, `SingleGenerator`, `gamegen`) which are not part of the C++ engine executable.

The core C++ implementation is substantial: board representation, legal move generation, hashing, tactics/SEE, KPK/endgames, NNUE loading and incremental updates, evaluation, move ordering, alpha-beta/PVS, quiescence, FV/NextFV, correction history, ProbCut, singular extensions, pruning/reductions, aspiration search, and clock management are present. However, the project should not be described as a feature-complete port while the above differences remain.

## Why the C++ build can reach lower depth

Depth alone cannot establish a speed regression; search selectivity and node counts must also be compared. The source does reveal several concrete performance risks:

1. **Large NNUE undo snapshots remain on every search edge.** `NNUEUndo` contains a complete `NNUEState`, including both accumulators, and is documented as roughly 2 KiB. Search creates this object in recursive move paths. Stage 19 already identifies replacing this snapshot with compact/reversible feature deltas as unfinished. This is a high-priority profiling target.
2. **NNUE feature updates still scan the full board.** `update_nnue_state_for_move()` compares all 64 squares for each perspective before applying feature deltas. The compact board `Undo` already records move deltas, so this scan is avoidable for ordinary moves. King-bucket changes and network-slot changes still need special handling.
3. **The original Pascal NNUE has AVX2-specialized activation, accumulator, feature-update, and dense-layer routines.** The C++ ARM64 path has a NEON/SDOT first dense layer and NEON 32-bit multiply/reduce helpers for later layers, but its activation clamping/packing and feature-delta loops are scalar. On a device without SDOT, the first layer uses NEON widening multiplies. The later layers do not use SDOT because their values are 32-bit.
4. **Search parity was still being repaired in Stage 21.** The latest stage specifically corrects interior-node history updates, futility/SEE pruning depth inputs, and clock allocation. That is evidence that earlier C++ builds could search a different tree and therefore reach a different depth at the same time, even at similar NPS.
5. **The C++ port is single-thread only.** This does not explain a comparison made with one thread on both engines, but it will lose throughput if compared against a multithreaded Pascal configuration.

## Required fair benchmark

Use the exact three original networks and identical FEN, one thread, hash size, time control, move overhead, Android device, and similar thermal state. Record final depth, nodes, elapsed time, and NPS for at least three runs. Also compare nodes at a fixed depth. A lower depth with similar nodes/time points to search-tree differences; lower NPS at a fixed depth points to implementation throughput. Do not tune search thresholds until this distinction is measured.

## UCI identification change

The UCI name is now exactly `Booot 7.4` (no `C++ Port` suffix). The UCI regression test and Stage 16 integration assertion were updated accordingly.

## Validation performed for this change

- Stage 16 build-integration / no-network UCI handshake: PASS.
- Stage 18 embedded-NNUE fixture test: PASS (synthetic fixtures only; not production network validation).
- Stage 19 fixed-buffer / compact-undo tests: PASS.
- Stage 19 AArch64 SDOT code-generation probe: PASS.
- Stage 17 permission-robustness script did not complete within the available test window; no pass is claimed.
- Android NDK build, actual Android runtime, original-network parity, and phone benchmark: NOT RUN.
