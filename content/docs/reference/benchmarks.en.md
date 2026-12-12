---
date: '2025-07-19T13:58:16+09:00'
description: Performance, accuracy, and memory benchmarks for the tzf v2 implementations in Go, Rust, and Python.
draft: false
lastmod: '2026-12-12T00:00:00+09:00'
seo:
  description: Benchmark results for tzf v2 — query latency, accuracy against full-precision ground truth, and memory for the default, embedded, and full finders in Go, Rust, and Python.
  noindex: false
  title: Benchmarks — Project tzf
summary: Query latency, accuracy, and memory for the tzf v2 finders, from the 2026-12-12 tz-benchmark snapshot.
title: Benchmarks
toc: true
weight: 5
---

There are two benchmark setups with different purposes.

**Continuous benchmark** — source and results at
<https://github.com/ringsaturn/tz-benchmark>, visualized at
<https://ringsaturn.github.io/tz-benchmark/>. It runs in GitHub Actions on each
release for cross-package comparison. Runner hardware differs from a developer
machine, so absolute numbers differ from local runs while the relative ordering
between packages is comparable. The continuous run has covered tzf v2 since
2026-09-11.

**Dated snapshots** — the directories under
[`snapshot/`](https://github.com/ringsaturn/tz-benchmark/tree/main/snapshot) are
captured locally on an Apple M3 Max. Everything on this page comes from the
`2026-12-12` snapshot, measured against the published tzf v2.3.1, tzf-rs 2.3.1 and
tzfpy 2.2.0 releases (lite and `+full` wheels), all on tzf-dist
`v0.0.2026-f-fix1`. That data release is the `2026f` boundary release built
again with the pipeline of tzf v2.3.1.

## Methodology

Each finder is initialized once and reused for all queries, matching the
documented production pattern. Queries sample two datasets: 170,540 world cities
(`gt_cities.csv`) and 23,408 border-adjacent points (`gt_edges.csv`), both
resolved against full-precision `2026f` ground truth. Accuracy also runs a
uniform random dataset of 1,000,000 points in Go.

Memory is measured per candidate in an isolated child process. Four columns
appear below, and they are not interchangeable:

| Column | Meaning |
| --- | --- |
| Baseline | RSS before the candidate is constructed |
| Init peak | High-water mark (`ru_maxrss`) reached while loading. A container memory limit has to accommodate this value, or the process is killed at startup even though its steady state would have fit |
| Live | Data the candidate retains once ready to serve queries, from language-native accounting: Go `HeapAlloc` after a forced GC, Rust a counting global allocator. `n/a` for Python, whose data lives outside the Python heap |
| RSS after load | What the OS reports for a process ready to serve queries. Closer to `Init peak` than to `Live`, because freeing memory does not shrink RSS: the allocator keeps the pages mapped for reuse |

`Live` is the smallest of the three figures for every candidate. `RSS after
load` is at most 0.4 MiB above `Init peak`.

## Query latency

Apple M3 Max, `2026f` dataset, 2026-12-12 snapshot.

### Go (tzf v2)

| Benchmark | ns/op | p50 (ns) | p99 (ns) | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `NewDefaultFinder`, world cities | 189.2 | 84.00 | 1000 | 0 | 0 |
| `NewDefaultFinder`, edge cities | 308.1 | 250.0 | 791.0 | 0 | 0 |
| `NewEmbeddedFinder`, world cities | 519.3 | 292.0 | 2375 | 0 | 0 |
| `NewEmbeddedFinder`, edge cities | 1161 | 1000 | 2625 | 0 | 0 |
| `NewFullFinder`, world cities | 200.8 | 83.00 | 1125 | 0 | 0 |
| `NewFullFinder`, edge cities | 347.3 | 250.0 | 1083 | 0 | 0 |

All three finders query without allocating.

### Rust (tzf-rs 2.3.1)

| Benchmark | ns/iter | stddev (ns) |
| --- | ---: | ---: |
| `DefaultFinder`, random city | 124.60 | 8.72 |
| `DefaultFinder`, random edge city | 345.08 | 32.00 |
| `EmbeddedFinder`, random city | 280.10 | 12.29 |
| `EmbeddedFinder`, random edge city | 665.09 | 8.70 |

### Python (tzfpy 2.2.0)

`pytest-benchmark`, one `get_tz()` call per round.

| Benchmark | Median (ns) | Mean (ns) | OPS (Kops/s) |
| --- | ---: | ---: | ---: |
| Random cities, lite | 499.9 | 586.2 | 1,705.9 |
| Random edge cities, lite | 625.2 | 708.1 | 1,412.1 |
| Random cities, `+full` | 667.1 | 797.2 | 1,254.4 |
| Random edge cities, `+full` | 1,082.9 | 1,151.7 | 868.3 |

Per-call overhead is comparable to the Rust figures; the difference reflects the
Python-to-Rust call cost through PyO3. The `+full` rows are the experimental
full-precision wheel from tzfpy's own index, which runs tzf-rs's
`EmbeddedFinder` over `full.tzb`.

## Accuracy

Wrong-answer rates against full-precision `2026f` ground truth. "Offset-eq"
counts wrong answers that resolve to the same UTC offset.

| Dataset | N | Candidate | Wrong | Wrong % | Offset-eq |
| --- | ---: | --- | ---: | ---: | ---: |
| cities | 170,540 | Go `NewDefaultFinder` (lite `.tzm`) | 2 | 0.0012 | 1 |
| cities | 170,540 | Go `NewEmbeddedFinder` (lite `.tzb`) | 2 | 0.0012 | 1 |
| cities | 170,540 | Go `NewFullFinder` (full `.tzb`) | 0 | 0.0000 | 0 |
| cities | 170,540 | Rust `DefaultFinder` | 2 | 0.0012 | 1 |
| cities | 170,540 | Rust `EmbeddedFinder` | 2 | 0.0012 | 1 |
| cities | 170,540 | tzfpy | 2 | 0.0012 | 1 |
| cities | 170,540 | tzfpy `+full` | 0 | 0.0000 | 0 |
| edges | 23,408 | Go `NewDefaultFinder` (lite `.tzm`) | 1 | 0.0043 | 1 |
| edges | 23,408 | Go `NewFullFinder` (full `.tzb`) | 0 | 0.0000 | 0 |
| edges | 23,408 | Rust `DefaultFinder` | 1 | 0.0043 | 1 |
| edges | 23,408 | tzfpy | 1 | 0.0043 | 1 |
| edges | 23,408 | tzfpy `+full` | 0 | 0.0000 | 0 |
| uniform | 1,000,000 | Go `NewDefaultFinder` (lite `.tzm`) | 21 | 0.0021 | 14 |
| uniform | 1,000,000 | Go `NewFullFinder` (full `.tzb`) | 0 | 0.0000 | 0 |

The lite and full finders differ only near borders. The simplification bound is
111.2 m; see [FAQ]({{< relref "../guides/faq#is-tzf-100-accurate" >}}) for the
full displacement table.

## Memory

Values in MiB.

### Go

| Candidate | Baseline | Init peak | Live | RSS after load |
| --- | ---: | ---: | ---: | ---: |
| Go runtime floor | 5.5 | 5.5 | 0.3 | 5.8 |
| `NewDefaultFinder` (lite `.tzm`) | 6.0 | 41.5 | 11.2 | 41.5 |
| `NewEmbeddedFinder` (lite `.tzb` in place) | 5.8 | 9.2 | 0.3 | 9.6 |
| `NewFullFinder` (full `.tzb`) | 6.2 | 254.4 | 147.8 | 254.4 |

### Rust

| Candidate | Baseline | Init peak | Live | RSS after load |
| --- | ---: | ---: | ---: | ---: |
| Rust runtime floor | 5.8 | 5.8 | 0.0 | 5.8 |
| `DefaultFinder` | 5.8 | 40.1 | 17.3 | 40.1 |
| `EmbeddedFinder` | 5.8 | 9.5 | 0.1 | 9.6 |

`EmbeddedFinder` retains 0.1 MiB live: its data is the `'static` embedded
slice, and the counting allocator sees only the open-time index (chunk skip
blocks and per-group latitude stripes) that tzf-rs has built since 2.1.

### Python

| Candidate | Baseline | Init peak | Live | RSS after load |
| --- | ---: | ---: | ---: | ---: |
| Python interpreter floor | 22.4 | 22.4 | n/a | 22.4 |
| tzfpy (lite) | 22.3 | 56.2 | n/a | 56.2 |
| tzfpy `+full` | 22.3 | 37.3 | n/a | 37.3 |

## Observations

- The in-place mechanism trades query latency for memory. In Go, init peak
  drops from 41.5 MiB to 9.2 MiB while the world-cities median rises from 84 ns
  to 292 ns and the edge-cities median from 250 ns to 1,000 ns.
- Against the 2026-11-01 snapshot (tzf v2.1.4, tzf-rs 2.1.4, tzfpy 2.1.2,
  tzf-dist `v0.0.2026-f`), the Go `NewDefaultFinder` world-cities median went
  from 208 ns to 84 ns and its edge-cities median from 500 ns to 250 ns;
  `NewFullFinder` went from 208 ns to 83 ns and from 500 ns to 250 ns. The Rust
  `DefaultFinder` random-city mean went from 225.62 ns to 124.60 ns and its
  edge-city mean from 489.33 ns to 345.08 ns. The tzfpy lite median went from
  666 ns to 500 ns on random cities and from 875 ns to 625 ns on edge cities.
- Two changes lie between the two snapshots. tzf 2.2.0 and 2.3.0 and tzf-rs
  2.2.0 and 2.3.0 replaced the map probe per zoom level in the FUZZY lookup of
  these finders with a flat tile grid, and tzf 2.3.1, tzf-rs 2.3.1 and tzfpy
  2.2.0 moved to the rebuilt data. The snapshot does not separate their
  effects.
- The Go `NewEmbeddedFinder` medians went from 333 ns to 292 ns on world cities
  and from 1,042 ns to 1,000 ns on edge cities. The Rust `EmbeddedFinder`
  random-city mean went from 350.34 ns to 280.10 ns; its standard deviation
  was 110.85 ns in the 2026-11-01 run and 12.29 ns in this one.
- Init peak is lower for every tzf candidate: Go `NewDefaultFinder` 44.5 MiB to
  41.5 MiB, Go `NewFullFinder` 266.7 MiB to 254.4 MiB, Rust `DefaultFinder`
  44.5 MiB to 40.1 MiB, tzfpy lite 61.3 MiB to 56.2 MiB. The files are smaller
  in `v0.0.2026-f-fix1`, where a border that three or more rings follow is
  simplified and stored once: `lite.tzb` went from 4,103,666 to 3,539,705
  bytes, `lite.tzm` from 10,296,372 to 8,975,956 and `full.tzb` from
  15,409,489 to 14,174,065.
- The accuracy counts of every tzf candidate equal those of the 2026-11-01
  snapshot on all three datasets.
- Six other libraries in the harness have the same version in both snapshots
  (latlong, timezonemapper, rtz, tz-search, zone-detect and timezonefinder).
  Their mean latencies are 1.8% to 10.6% lower in this snapshot, which gives
  the size of the difference between the two runs that is unrelated to tzf.
  The machine was not idle during this run: CPU was 82% to 90% idle when it
  started.
- The tzfpy `+full` wheel answers edge cities at a 1,083 ns median against
  625 ns for the lite wheel, at 37.3 MiB init peak against 56.2 MiB.
- The full-precision dataset costs memory rather than latency. Go init peak rises
  from 41.5 MiB to 254.4 MiB, while the world-cities median is 83 ns against
  84 ns.
- Init peak overstates the steady-state cost. Go's default finder peaks at
  41.5 MiB while retaining 11.2 MiB; the full finder peaks at 254.4 MiB while
  retaining 147.8 MiB. Size a container for the peak and budget long-running cost
  from the retained figure.
- Language runtime floors differ (Go 5.5 MiB, Rust 5.8 MiB, Python 22.4 MiB), so
  cross-language totals are only comparable after subtracting them.
- The lite dataset disagrees with full-precision ground truth on 2 of 170,540
  world cities; the harness counts one of the two as resolving to the same UTC
  offset.
