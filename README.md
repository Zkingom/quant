# Deterministic order matching and market replay

A C++20 trading systems simulator for Linux. Replay Nasdaq TotalView-ITCH 5.0, reconstruct order books across worker threads, and route risk-checked orders to an **epoll** exchange over **OUCH 4.2 and SoupBinTCP 3.00**.

**Can parallel replay preserve the same book as a single thread?** Across three recorded Nasdaq sample days, single-threaded and four-shard replay produced byte-identical per-instrument hash files for **26,460 instrument-days**. On January 30 alone, the replay processed 368,366,634 frames and tracked up to 1,742,866 live orders. [Daily counts, hashes and recovery cases](MODULE_NOTES/L3.md)

[Build and run](#build-and-run) · [Architecture](#two-order-books-two-jobs) · [Measurements](#measurements) · [Tests](#correctness-and-recovery)

## Build and run

Use Linux, CMake 3.25+, Ninja, Python 3 and GCC 13+ or Clang 18+. The preset below uses GCC. CMake looks for GoogleTest 1.11+ and otherwise downloads a checksum-pinned 1.14.0 archive.

```bash
cmake --preset gcc-release
cmake --build --preset gcc-release -j 2
ctest --preset gcc-release --output-on-failure
build/gcc-release/bench/lob_itch_bench --quick
```

The last command generates a 20,000-message stream. Look for matching event and book hashes across single, pipelined and paced modes, then matching trading hashes. This smoke run requires no market data.

## Two order books, two jobs

| Path | How it works | Where to inspect |
| --- | --- | --- |
| Match new orders | A single writer walks ordered price levels and FIFO queues. An ID index points directly to resting orders. Integer prices and monotone sequence numbers keep wall time out of priority decisions. | [Book layout](include/lob/book/order_book.hpp) · [Matching engine](src/engine/matching_engine.cpp) |
| Reconstruct public liquidity | The feed handler applies exchange events to a separate book. For market-wide replay, stock locate modulo shard count selects one worker per instrument. FIFO delivery preserves order within each book. | [Feed](src/md/feed.cpp) · [Market pipeline](include/lob/pipeline/market_pipeline.hpp) |
| Generate and check orders | A market maker reacts to the reconstructed book. The risk gate checks trading state, size, notional, price bands, position and order rate. Stale data can trip the kill switch. | [Trading stage](include/lob/sim/trading.hpp) · [Risk gate](src/risk/risk.cpp) |
| Route and acknowledge | The gateway encodes a subset of OUCH over a SoupBinTCP session. A single-threaded simulated exchange handles loopback TCP connections. | [Gateway](src/gateway/gateway.cpp) · [epoll server](src/net/epoll_server.cpp) · [Session design](docs/design/L4_DESIGN.md) |

A bounded [lock-free SPSC ring](include/lob/concurrent/spsc_queue.hpp) separates decoder and consumer. The producer and consumer own separate cache lines and refresh their cached peer indices on full or empty. Saturating the queue improves throughput in the recorded synthetic run but adds waiting time. Use paced traffic to study handoff latency.

## Measurements

### Synthetic replay on WSL2

Intel Core i7-12700H, Ubuntu 24.04 on WSL2, GCC 13.3 Release, revision `ee03bd5`. Each run uses one million synthetic messages across four instruments and follows one symbol. Values are medians of three runs, each reporting the median of five repetitions. Hop times subtract timer overhead.

| Metric | Recorded result |
| --- | ---: |
| Single thread, decode and book processing | **9.66 million messages/s** |
| Saturated decoder and book pipeline | **11.38 million messages/s** |
| Single-thread decode, p50 / p99 | 18 / 67 ns |
| Single-thread book hop, p50 / p99 | 12 / 237 ns |
| Queue p50, saturated / paced at 1 message per µs | 1.38 ms / 104 ns |

[Raw log](MODULE_NOTES/evidence/local_wsl2_2026-11-05/raw.log) · [Run summaries](MODULE_NOTES/evidence/local_wsl2_2026-11-05/summary.json) · [Method and ranges, §§13–15](BENCHMARK.md)

### Market-wide replay in a four-vCPU cloud container

The throughput experiment held the **first 3 GB** of the decompressed 2019-01-30 Nasdaq sample in memory. Replay reached 1.35, 2.42 and 3.11 million frames/s with one thread, two shards and four shards respectively. One shard plus routing was slower than one thread alone. The full-day comparison above checks correctness separately.

![Throughput and routing overhead for the same in-memory Nasdaq prefix](docs/charts/market_throughput.svg)

[Chart data and build revision](docs/charts/data/market_throughput.csv) · [Streaming survey](scripts/itch_market_survey.sh)

### Tick-to-trade endpoints

The synthetic order-entry run starts timing at frame decode. The first outbound message can be a cancellation. A local send can return long before an acknowledgement arrives.

| Median p50 over three runs, 200,000 messages, seed 1 | WSL2 | Cloud VM |
| --- | ---: | ---: |
| In-process, first message encoded | 0.37 µs | 0.46 µs |
| Loopback, first send returns, epoll wait | 1.4 µs | 9.1 µs |
| Loopback, first send returns, busy polling | 1.4 µs | 3.0 µs |
| New order, acknowledgement decoded, epoll wait | 447 µs | 28 µs |

Busy polling reduced send latency only on the cloud VM. These windows exclude a physical network and a live venue. [Measurement boundaries and tail distributions](BENCHMARK.md)

To repeat the synthetic runs, choose available CPUs with `taskset -pc $$`. The recorded WSL2 machine used the IDs below. Repeat each command three times for the same aggregation.

```bash
taskset -c 2,4 build/gcc-release/bench/lob_itch_bench --messages 1000000 --reps 5
taskset -c 1,2 build/gcc-release/bench/lob_t2t --client-cpu 1 --server-cpu 2
taskset -c 1,2 build/gcc-release/bench/lob_t2t --client-cpu 1 --server-cpu 2 --busy-poll
```

## Correctness and recovery

- [Differential tests](tests/engine/test_engine_differential.cpp) compare the matching engine against a reference implementation. [Allocation failure](tests/engine/test_engine_alloc_failure.cpp) and [I/O fault injection](tests/io/test_io_faults.cpp) exercise failure boundaries.
- [Resume tests](tests/md/test_resume_grace.cpp) cover a real edge case. The SXTC book remained crossed just after trading resumed, until execution reports arrived. A bounded grace period avoids prematurely declaring the feed stale. [Event timeline](docs/charts/sxtc_resume.svg)
- [Lockstep tests](tests/net/test_lockstep.cpp) compare loopback and in-process outcomes. Free-running acknowledgements depend on scheduling, so this mode uses invariants instead of requiring identical hashes.
- [CI](.github/workflows/ci.yml) runs GCC and Clang presets including ASan/UBSan, selected concurrency tests under TSan, and a separate Cachegrind instruction-count gate. The gate rejects mismatched toolchains. Instruction counts do not measure elapsed time.

Replay a price-priority fixture, verify its journal and recover from a snapshot in a fresh directory.

```bash
work=$(mktemp -d)
replay=build/gcc-release/apps/lob_replay
"$replay" run --commands tests/golden/priority.cmd --journal "$work/journal" --snapshot "$work/snapshot" --echo
"$replay" verify --commands tests/golden/priority.cmd --journal "$work/journal"
"$replay" recover --journal "$work/journal" --snapshot "$work/snapshot"
```

## Scope and documentation

This simulator models execution and recovery. It has no live exchange connection, venue certification or demonstrated power-loss durability. MoldUDP64 packet parsing is covered by tests. Dual multicast feed arbitration remains a [design proposal](docs/design/L5_DESIGN.md).

[Reproduction guide](docs/reproduction.md) · [Architecture 中文](ARCHITECTURE.md) · [Contracts and complexity 中文](DESIGN.md) · [Design decisions 中文](DECISIONS.md) · [Contributions and AI assistance](AI_USAGE.md)
