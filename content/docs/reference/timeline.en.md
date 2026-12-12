---
date: '2025-07-21T10:52:43+09:00'
description: Project tzf development history, from the initial Go implementation through the v2 release in 2026.
draft: false
lastmod: '2026-12-12T00:00:00+09:00'
seo:
  description: Development timeline for Project tzf, from the first Go release in 2022 through the protobuf-free v2 release in 2026.
  noindex: false
  title: Timeline — Project tzf
summary: Chronological history of key milestones in the tzf ecosystem.
title: Timeline
toc: true
weight: 6
---

## 2022

### 2022-05-29

Repo <https://github.com/ringsaturn/tzf> created.

### 2022-08-01

First version [`v0.6.0`](https://pypi.org/project/tzfpy/0.6.0/) of tzfpy
released, based on Go's CGO feature.

### 2022-11-06

Designed tile based index for tzf.

### 2022-11-20

Release first version of <https://github.com/ringsaturn/tzf-rs>.

### 2022-11-21

Replace Go binding with Rust binding via PyO3, released as
[`0.10.0`](https://pypi.org/project/tzfpy/0.10.0/) of tzfpy.

tzfpy moved to its own repo <https://github.com/ringsaturn/tzfpy>.

## 2024

### 2024-04-22

Created <https://github.com/ringsaturn/tzf-wasm>, which is a WebAssembly version
of tzf-rs.

## 2025

### 2025-02-21

Created <https://github.com/ringsaturn/tzf-swift>, which is a Swift version of
tzf.

### 2025-03-24

Release v1.0.0 for tzf, tzf-rs, tzfpy, tzf-wasm, tzf-swift.

tzf-repos' API is stable now.

### 2025-05-03

Created <https://github.com/ringsaturn/pg-tzf>, which is a PostgreSQL extension
of tzf-rs.

## 2026

### 2026 Spring

**Topology-aware simplification** implemented in tzf v1.1.0, resolving a long-standing
issue ([tzf#183](https://github.com/ringsaturn/tzf/issues/183)) where independent
per-polygon RDP simplification created gaps and overlaps at shared timezone borders.
The new approach detects shared edges first, simplifies them once, and substitutes
the simplified boundary back into both adjacent polygons.

**New data distribution repository** [`ringsaturn/tzf-dist`](https://github.com/ringsaturn/tzf-dist)
introduced, distributing data in the new `CompressedTopoTimezones` format:

| File | Size | Description |
| --- | --- | --- |
| `combined-with-oceans.compress.topo.bin` | ~17 MB | Full precision |
| `combined-with-oceans.topology.compress.topo.bin` | ~5.4 MB | Topology-simplified (lite) |
| `combined-with-oceans.topology.preindex.bin` | ~2 MB | Tile preindex |

The full-precision dataset shrank from ~90 MB to ~17 MB, making it viable to ship
as an optional Cargo feature in tzf-rs v1.3.0 (`DefaultFinder::new_full()`).

**YStripes spatial index** (ported from [`tidwall/tg`](https://github.com/tidwall/tg))
becomes the default polygon-level index in tzf v1.1.0 (Go) and tzf-rs v1.2.0 (Rust).
Single random-city lookup: ~1 µs on Apple M3 Max.

Releases in this wave: tzf v1.1.0, tzf-rs v1.2.0 / v1.3.0, tzfpy v1.2.0 / v1.3.0,
tzf-dist v0.0.2026-a, geometry-rs v0.4.1.

Check blog post [tzf Spring 2026 Update]({{< ref "/blog/2026-spring-news/index.md" >}}) for more details.

### 2026-07-19

The TZF embedded binary format specification is marked Final at version 1.0
(see the [format reference](/docs/reference/embedded-binary-format/)). It
defines the `TZFB` container: a 64-byte header, a section table, section types 1
to 9, and a CRC32 footer, with geometry stored as chunked zigzag-LEB128 varint
streams. The layout allows a reader to answer a query without decoding the whole
file.

### 2026-08-16

Format 1.1 adds the pieces the v2 runtime needs: the `profile` byte at header
offset 48, section type 10 (`FUZZY`, the tile preindex), and the M profile with
section types 12 (`FLATPOINTS`), 13 (`FLATRINGDIR`) and 14 (`YSTRIPES`, assigned
and not emitted). Mandatory sections become per-profile.

### 2026-08-18

The v2 API is specified: five constructors returning `F`, no options, no exported
finder types, and `x` for surface outside the semantic-versioning promise. The
FUZZY fast path lands in the in-place finder the same day, taking its median
query on the lite file from 4.7 µs to 542 ns.

### 2026-08-28

Protobuf is removed from the tzf tree. The pipeline moves to native Go structs
with `encoding/gob` intermediates, which are build-internal and never
distributed. The module becomes `github.com/ringsaturn/tzf/v2` in place, with no
`v2/` subdirectory. tzf-rs is ported to the `.tzb` runtime in the same window;
its `.tzm` loader is measured, found to save about 3 ms of open time at higher
memory, and removed, so tzf-rs consumes the E profile only.

tzf-dist stops publishing the protobuf artifact set and ships `lite.tzb`,
`lite.tzm` and `full.tzb`. The v1 data line is frozen at its last protobuf
release.

Measured against the protobuf path on an Apple M3 Max with the `2026c` dataset:

| Path | Open | Resident | Query |
| --- | ---: | ---: | ---: |
| Go, full protobuf (v1) | 288 ms | ~153 MB | ~290 ns |
| Go, full `.tzb` expanded | 78.5 ms | ~145 MB | ~300 ns |
| Go, lite `.tzm` memory image | 7.7 ms | ~12 MB heap + 10 MB read-only | 298 ns |
| Go, lite `.tzb` in place | 1.7 ms | ~3 MB | ~6 µs |
| Rust, lite protobuf (v1) | 71 ms | 77.8 MiB peak RSS | 316 ns |
| Rust, lite `.tzb` | 18 ms cold | 44.1 MiB peak RSS | 260 ns |

### 2026-09

v2 releases for tzf (Go), tzf-rs (Rust) and tzfpy (Python). tzf-dist tagged
the first `.tzb`/`.tzm` artifact set, `v0.0.2026-c-tzb1`, on 2026-09-10; tzf
v2.0.0 followed the same day, and tzf-rs 2.0.0 and tzfpy 2.0.0 on 2026-09-11.
The Go module path gains the `/v2` suffix, tzf-rs reaches 2.0.0, and tzfpy
binds tzf-rs 2.0. tzf-wasm 2.0.0 followed on 2026-09-11 on top of tzf-rs 2.0.0, and tzf-web
serves it. tzf-swift 2.0.0 followed on 2026-09-12 as a protobuf-free port that
reads `lite.tzb` directly, with `DefaultFinder` and a low-memory
`EmbeddedFinder`. The v1 lines (tzf v1.2.x, tzf-rs 1.3.x, tzfpy 1.3.x,
tzf-swift 1.2.x) remain available and frozen at their last protobuf data
release. The independently maintained tzf-rb builds on the v1 line at this
date.

### 2026-09-14

tzf-dist `v0.0.2026-c-tzb2`: the same `2026c` boundaries with the `.tzb`
artifacts encoded at 64-point chunks instead of 256 (`topo2embed -chunk 64`,
now the encoder default). The format is unchanged; `lite.tzb` is 4.18 MB and
`full.tzb` 15.26 MB. tzf v2.1.1 and tzf-rs 2.1.1 (each also tagged 2.1.0 with
the same content) require it and rewrite the in-place query walk: validation
moves to open time, chunk blocks and groups that cannot contain the point are
skipped on their bounding boxes and endpoints, and the preindex probe visits
only the zoom levels that carry keys; tzf-rs also builds per-group latitude
stripes at open. Results are unchanged. In the 2026-09-14 tz-benchmark snapshot
the Go `NewEmbeddedFinder` edge-city p50 went from 8,959 ns to 1,000 ns and the
Rust `EmbeddedFinder` edge-city mean from 4,779.81 ns to 666.11 ns; the in-place
finders now hold a small open-time index (about 30 KB in Go, 0.2 MiB live in
Rust) instead of under 1 KB. tzfpy 2.1.0b2 is a pre-release on tzf-rs 2.1.1:
lite wheels on TestPyPI and GitHub Releases, and the experimental `+full` wheels
(tzf-rs `EmbeddedFinder` over `full.tzb`) on tzfpy's own index; its edge-city
median went from 6,250 ns to 1,167 ns. PyPI stays at tzfpy 2.0.0; tzf-wasm and
tzf-swift stay at 2.0.0.

### 2026-09-17 to 2026-11-01

Three data releases follow upstream: tzf-dist `v0.0.2026-d` on 2026-09-17,
`v0.0.2026-e` on 2026-10-11 and `v0.0.2026-f` on 2026-11-01. tzf (v2.1.2,
v2.1.3, v2.1.4), tzf-rs (2.1.2, 2.1.3, 2.1.4) and tzfpy (2.1.0, 2.1.1, 2.1.2)
take each one up the same day. tzfpy 2.1.0 is the first stable 2.1 release on
PyPI. tzf-wasm 2.0.1 and 2.0.2 and tzf-swift 2.0.1 and 2.0.2 carry `2026e` and
`2026f`.

### 2026-11-02

tzf v2.2.0 (2026-11-01) and v2.3.0, with tzf-rs 2.2.0 and 2.3.0 on the same
dates, change the FUZZY lookup of every finder except the in-place one
(`NewEmbeddedFinder` in Go, `EmbeddedFinder` in Rust). 2.2.0 probes only the
zoom levels present in the point's 1° cell. 2.3.0 replaces the map probe per
zoom level with a flat tile grid: a dense root array and, every two zoom
levels below it, blocks of 4×4 child nodes, so a lookup is one root read plus
one read per block level. Answers are unchanged. tzf-rs 2.3.0 also adds
`DefaultFinder::get_tz_index`, which returns the position of the answer in
`timezonenames()`. tzf-swift 2.0.3 ports the grid on 2026-11-30.

### 2026-12-11

tzf [#230](https://github.com/ringsaturn/tzf/pull/230),
[#231](https://github.com/ringsaturn/tzf/pull/231) and
[#232](https://github.com/ringsaturn/tzf/pull/232) change the data pipeline;
the query code is unchanged. The simplifier tests each chord against the
vertices of the other boundaries, after Saalfeld (1999), so boundaries that
are close together without being shared stay apart. A border that three or
more rings follow, such as the border of Asia/Urumqi, is simplified and stored
once. The new `cmd/checkcoverage` reports the regions that no polygon covers
and the regions that several cover, as polygons, and the data build fails when
an uncovered region remains.

tzf-dist `v0.0.2026-f-fix1` is the `2026f` release built with that pipeline.
`v0.0.2026-f` left 63 regions of `lite.tzb` (308,604 m² in total) and 49 of
`full.tzb` (276,281 m²) outside every polygon, the largest 149,547 m² at 7.5°W
69.35°S; the new build has none. `lite.tzb` goes from 4,103,666 to 3,539,705
bytes, `lite.tzm` from 10,296,372 to 8,975,956 and `full.tzb` from 15,409,489
to 14,174,065. `data_version` stays `2026f`. On 2,000,000 points drawn
uniformly on the sphere, lookups return the same zone with both builds, for
the lite and the full data.

tzf v2.3.1, tzf-rs 2.3.1 and tzf-wasm 2.0.3 take up the data the same day.
tzf-rs 2.3.1 also exports GeoJSON coordinates without narrowing them through
`f32`. tzfpy 2.2.0, the first stable release on tzf-rs 2.3, adds
`get_tz_batch` and requires Python 3.11 or newer. tzf-swift stays at 2.0.3 on
`v0.0.2026-f`. In the 2026-12-12 tz-benchmark snapshot, against the 2026-11-01
snapshot of the 2.1.4 releases, the Go `NewDefaultFinder` world-cities p50
goes from 208 ns to 84 ns, the Rust `DefaultFinder` random-city mean from
225.62 ns to 124.60 ns and the tzfpy median from 666 ns to 500 ns. The
snapshot covers both the grid of 2.3.0 and the new data.
