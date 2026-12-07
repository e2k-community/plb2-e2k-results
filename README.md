# PLB2 Results: Elbrus, LoongArch and x86-64 (2026)

This branch contains the 2026 results of the Programming Language Benchmarks
([PLB2](https://github.com/attractivechaos/plb2)) on three architectures, one core
each. The 2025 Elbrus results (Elbrus-2c3 and Elbrus-8c2) are in the
[`plb2-2025`](https://github.com/e2k-community/plb2-e2k-results/tree/plb2-2025) branch.

## Contents

* `Elbrus-8c2/`: Elbrus-8C2 (e2kv5, 1200 MHz), CollabOS 2.
* `LoongArch-3A6000/`: Loongson-3A6000 (LoongArch64, 2500 MHz), CollabOS 2.
* `x86-64/`: AMD Ryzen 5 PRO 5650G (Zen 3), CollabOS 2.
* `common-graphs/`: the three architectures on one graph, per test.
* `images/`: other pictures used in the article.

In each platform directory:

* `article-<platform>.json`: the data used in the article (10 runs per test, isolated core).
  Every entry records the compiler or interpreter version (`version` field). If a
  platform has several versions of one language, the version is part of the name
  (`c-lcc-1.31.05`, `c-clang-23.1.3`).
* `article-<platform>.json.md`: the same results as a table (mean ± standard deviation, seconds).
* `graphs/time-histogram-<test>.png`: all languages of the platform for one test.
* `graphs/target-test-graphs/<test>/<language>.png`: the individual runs of one language with the ±σ band.

`LoongArch-3A6000/results-20261103-124555-single-core-la64.json` is a run without core
isolation, kept for comparison.

## Notes

* The benchmarks were taken from [https://github.com/attractivechaos/plb2](https://github.com/attractivechaos/plb2).
  Our version with the run script and the compiler options:
  [e2k-community/plb2](https://github.com/e2k-community/plb2) ([build-dir/main-run-tests.sh](https://github.com/e2k-community/plb2/blob/master/build-dir/main-run-tests.sh)).
* All times are wall-clock times per core, without frequency correction.

## License

[Attribution-ShareAlike 4.0 International](LICENSE)
