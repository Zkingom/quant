# M6: benchmark harness. Needs the testkit only to GENERATE workloads before
# timing; no production target depends on it.
add_executable(lob_bench
  main.cpp
  bench_book.cpp
  bench_engine.cpp
  bench_io.cpp)
target_link_libraries(lob_bench PRIVATE lob::io lob::testkit lob_project_options)

# Smoke run (tiny sizes, one repetition): keeps the harness compiling and
# running on every preset. Its numbers are meaningless and not reported.
add_test(NAME bench.smoke COMMAND lob_bench --quick)

# L3' stage 2/3: pipeline latency waterfall on a synthetic ITCH stream.
add_executable(lob_itch_bench itch_bench.cpp)
target_link_libraries(lob_itch_bench PRIVATE lob::sim lob::testkit lob_project_options)
add_test(NAME itch_bench.smoke COMMAND lob_itch_bench --quick)
add_test(NAME itch_bench.zero_reps COMMAND lob_itch_bench --quick --reps 0)
add_test(NAME itch_bench.partial_number COMMAND lob_itch_bench --quick --messages 50x)
add_test(NAME itch_bench.short_stream COMMAND lob_itch_bench --quick --messages 1)
add_test(NAME itch_bench.missing_path COMMAND lob_itch_bench --quick --write)
add_test(NAME itch_bench.zero_pace COMMAND lob_itch_bench --quick --pace-ns 0)
add_test(NAME itch_bench.large_pace COMMAND lob_itch_bench --quick --pace-ns 18446744073709551615)
set_tests_properties(itch_bench.zero_pace itch_bench.large_pace PROPERTIES WILL_FAIL TRUE TIMEOUT 10)
set_tests_properties(itch_bench.zero_reps itch_bench.partial_number
  itch_bench.short_stream itch_bench.missing_path PROPERTIES WILL_FAIL TRUE)

# L3' stage 4: fixed workloads for the cachegrind instruction-count gate.
add_executable(lob_itch_icount itch_icount.cpp)
target_link_libraries(lob_itch_icount PRIVATE lob::sim lob::testkit lob_project_options)

# Real-data validation (D-054): one-pass survey of an ITCH stream on stdin
# (scripts/itch_real_survey.sh; results in MODULE_NOTES/L3.md).
add_executable(lob_itch_survey itch_survey.cpp)
target_link_libraries(lob_itch_survey PRIVATE lob::md lob_project_options)

# L4.6: tick-to-trade (in-process / loopback TCP / round trip), BENCHMARK §15.
# Smoke run keeps it compiling and running; its numbers are not reported.
add_executable(lob_t2t tick_to_trade.cpp)
target_link_libraries(lob_t2t PRIVATE lob::netstage lob::testkit lob_project_options)
add_test(NAME t2t.smoke COMMAND lob_t2t --messages 3000)
