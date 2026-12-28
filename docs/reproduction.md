# Reproducing the measurements

Start from the [Release build](../README.md#build-and-run) and run commands from the repository root in Bash. Use fresh output directories. The L2 driver recreates `build/l2-optimized` and `build/l2-baseline`. Keep personal files outside those folders. Historical `evidence_m*.sh` scripts regenerate tracked logs and remove build trees. Run those only in a disposable checkout. The examples below keep new measurements separate from the committed evidence.

## Replay without a download

```bash
out=$(mktemp -d)
build/gcc-release/bench/lob_itch_bench --messages 100000 --seed 1 --write "$out/feed.itch"
for mode in single pipeline; do
  build/gcc-release/apps/lob_itch --mode "$mode" --input "$out/feed.itch" --symbol SYM1
done
```

Compare the event and book hashes for the same symbol. Timing and queue occupancy may differ. To compare trading outcomes as well, use the [synthetic benchmark](../bench/itch_bench.cpp).

## Public market data

The [market survey](../scripts/itch_market_survey.sh) needs curl, gzip, bc, standard Linux utilities, network access to Nasdaq and enough memory for multiple sets of books. The historical feed is several gigabytes compressed. Confirm data access and usage terms before downloading.

```bash
out=$(mktemp -d)
SKIP_BENCH=1 scripts/itch_market_survey.sh "$out"
cat "$out/status.txt"
cmp "$out/hashes_single.txt" "$out/hashes_shards4.txt"
```

Check that **every** run 1 process exited with zero status and the counts match the [daily report](../MODULE_NOTES/L3.md). Matching partial files alone cannot establish a complete replay. Omit `SKIP_BENCH=1` to request the stream a second time for the 3 GB prefix benchmark. Inspect `bench.out` and compare summary hashes before comparing throughput. Early pipe closure is expected for the prefix only.

## Session storage and recovery

The original session implementation copied a growing record buffer. Compare it with geometric capacity growth using [the baseline driver](../scripts/l2_reproduce.sh). It builds with `LOB_BASELINE` on and off, checks equivalence and collects timing and RSS. Select an allowed CPU for `BENCH_CPU` (default 2).

```bash
QUICK=1 scripts/l2_reproduce.sh "$(mktemp -d)"
```

Omit `QUICK=1` for measurements. The full baseline run can take over an hour. See the [equivalence report](../MODULE_NOTES/L2_EQUIVALENCE.md) and [benchmark methodology](../BENCHMARK.md).

## Additional checks

| Command | Requirements and scope |
| --- | --- |
| `scripts/check.sh --tsan` | GCC and Clang with sanitizer runtimes. Six build presets, then the concurrency subset under TSan for both compilers. |
| `scripts/icount_gate.sh` | The exact [compiler, Valgrind and libc versions](../bench/icount_baseline.txt). Exit 3 indicates a version mismatch. |
| `scripts/fuzz_itch.sh 60` and `scripts/fuzz_ouch.sh 60` | Clang with libFuzzer. Each command requests a 60-second session. |
| `scripts/soak.sh "$(mktemp -d)"` | Run after the build matrix. Exercises the [testkit workload profiles](../MODULE_NOTES/M4_testkit.md). |

The [module notes](../MODULE_NOTES/) preserve historical build counts. The [acceptance criteria](../ROADMAP.md) distinguish implemented work from proposals.
