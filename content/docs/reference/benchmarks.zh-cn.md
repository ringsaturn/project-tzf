---
date: '2025-07-19T13:58:16+09:00'
description: tzf v2 在 Go、Rust 和 Python 中的性能、精度与内存基准测试。
draft: false
lastmod: '2026-12-12T00:00:00+09:00'
seo:
  description: tzf v2 的基准测试结果：Go、Rust 和 Python 中默认、嵌入式和完整精度查找器的查询延迟、与完整精度基准的精度对比及内存占用。
  noindex: false
  title: '基准测试 - Project tzf'
summary: 来自 2026-12-12 tz-benchmark 快照的 tzf v2 查找器查询延迟、精度和内存数据。
title: 基准测试
toc: true
weight: 5
---

项目有两套用途不同的基准测试。

**持续基准测试**：源代码及结果位于 <https://github.com/ringsaturn/tz-benchmark>，可视化展示在 <https://ringsaturn.github.io/tz-benchmark/>。它在每次发布时于 GitHub Actions 中运行，用于跨包对比。运行器硬件与开发机不同，因此绝对数值与本地运行有差异，包之间的相对次序可以对比。持续基准测试自 2026-09-11 起覆盖 tzf v2。

**按日期归档的快照**：[`snapshot/`](https://github.com/ringsaturn/tz-benchmark/tree/main/snapshot) 下的目录在 Apple M3 Max 上本机取得。本页全部数据来自 `2026-12-12` 快照，针对已发布的 tzf v2.3.1、tzf-rs 2.3.1 和 tzfpy 2.2.0（lite 与 `+full` 两种 wheel）测得，三者均基于 tzf-dist `v0.0.2026-f-fix1`。该数据版本是用 tzf v2.3.1 的管线重新构建的 `2026f` 边界数据。

## 测试方法

每个查找器初始化一次并复用于所有查询，与文档中的生产环境用法一致。查询采样两个数据集：170,540 个世界城市（`gt_cities.csv`）和 23,408 个靠近边界的点（`gt_edges.csv`），均以完整精度的 `2026f` 数据作为基准。精度测试在 Go 中还运行了 1,000,000 个均匀随机点的数据集。

内存按候选项在独立的子进程中测量。下文出现四列，它们的口径互不相同：

| 列 | 含义 |
| --- | --- |
| 基线 | 构造候选项之前的 RSS |
| 初始化峰值 | 加载过程中达到的高水位（`ru_maxrss`）。容器内存限制必须能容纳该值，否则进程会在启动阶段被杀死，即便它稳定运行时的占用完全放得下 |
| 常驻 | 候选项准备好接受查询后实际持有的数据量，来自语言原生的内存统计：Go 为强制 GC 后的 `HeapAlloc`，Rust 为计数型全局分配器。Python 的数据保存在 Python 堆之外，因此为 `n/a` |
| 加载后 RSS | 进程准备好接受查询时操作系统报告的值。它更接近初始化峰值而非常驻值，因为释放内存并不会让 RSS 缩小，分配器会保留这些页面以便复用 |

每个候选项的 `常驻` 都是三个数值中最小的；`加载后 RSS` 比 `初始化峰值` 最多高 0.4 MiB。

## 查询延迟

Apple M3 Max，`2026f` 数据集，2026-12-12 快照。

### Go (tzf v2)

| 基准项 | ns/op | p50 (ns) | p99 (ns) | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `NewDefaultFinder`，世界城市 | 189.2 | 84.00 | 1000 | 0 | 0 |
| `NewDefaultFinder`，边界城市 | 308.1 | 250.0 | 791.0 | 0 | 0 |
| `NewEmbeddedFinder`，世界城市 | 519.3 | 292.0 | 2375 | 0 | 0 |
| `NewEmbeddedFinder`，边界城市 | 1161 | 1000 | 2625 | 0 | 0 |
| `NewFullFinder`，世界城市 | 200.8 | 83.00 | 1125 | 0 | 0 |
| `NewFullFinder`，边界城市 | 347.3 | 250.0 | 1083 | 0 | 0 |

三个查找器的查询过程都不分配内存。

### Rust (tzf-rs 2.3.1)

| 基准项 | ns/iter | 标准差 (ns) |
| --- | ---: | ---: |
| `DefaultFinder`，随机城市 | 124.60 | 8.72 |
| `DefaultFinder`，随机边界城市 | 345.08 | 32.00 |
| `EmbeddedFinder`，随机城市 | 280.10 | 12.29 |
| `EmbeddedFinder`，随机边界城市 | 665.09 | 8.70 |

### Python (tzfpy 2.2.0)

使用 `pytest-benchmark`，每轮调用一次 `get_tz()`。

| 基准项 | 中位数 (ns) | 平均 (ns) | OPS (Kops/s) |
| --- | ---: | ---: | ---: |
| 随机城市，lite | 499.9 | 586.2 | 1,705.9 |
| 随机边界城市，lite | 625.2 | 708.1 | 1,412.1 |
| 随机城市，`+full` | 667.1 | 797.2 | 1,254.4 |
| 随机边界城市，`+full` | 1,082.9 | 1,151.7 | 868.3 |

单次调用的开销与 Rust 的数值相当，差异来自通过 PyO3 从 Python 调用 Rust 的开销。`+full` 两行是 tzfpy 自有索引发布的实验性完整精度 wheel，它用 tzf-rs 的 `EmbeddedFinder` 原地查询 `full.tzb`。

## 精度

与完整精度 `2026f` 基准对比的错误率。「偏移量相同」统计的是对应 UTC 偏移量相同的错误结果。

| 数据集 | N | 候选项 | 错误数 | 错误率 % | 偏移量相同 |
| --- | ---: | --- | ---: | ---: | ---: |
| cities | 170,540 | Go `NewDefaultFinder`（lite `.tzm`） | 2 | 0.0012 | 1 |
| cities | 170,540 | Go `NewEmbeddedFinder`（lite `.tzb`） | 2 | 0.0012 | 1 |
| cities | 170,540 | Go `NewFullFinder`（full `.tzb`） | 0 | 0.0000 | 0 |
| cities | 170,540 | Rust `DefaultFinder` | 2 | 0.0012 | 1 |
| cities | 170,540 | Rust `EmbeddedFinder` | 2 | 0.0012 | 1 |
| cities | 170,540 | tzfpy | 2 | 0.0012 | 1 |
| cities | 170,540 | tzfpy `+full` | 0 | 0.0000 | 0 |
| edges | 23,408 | Go `NewDefaultFinder`（lite `.tzm`） | 1 | 0.0043 | 1 |
| edges | 23,408 | Go `NewFullFinder`（full `.tzb`） | 0 | 0.0000 | 0 |
| edges | 23,408 | Rust `DefaultFinder` | 1 | 0.0043 | 1 |
| edges | 23,408 | tzfpy | 1 | 0.0043 | 1 |
| edges | 23,408 | tzfpy `+full` | 0 | 0.0000 | 0 |
| uniform | 1,000,000 | Go `NewDefaultFinder`（lite `.tzm`） | 21 | 0.0021 | 14 |
| uniform | 1,000,000 | Go `NewFullFinder`（full `.tzb`） | 0 | 0.0000 | 0 |

lite 与完整精度查找器的差异只出现在边界附近。简化的位移上限为 111.2 m，完整的位移数据见[常见问题]({{< relref "../guides/faq#is-tzf-100-accurate" >}})。

## 内存

数值单位为 MiB。

### Go

| 候选项 | 基线 | 初始化峰值 | 常驻 | 加载后 RSS |
| --- | ---: | ---: | ---: | ---: |
| Go 运行时基线 | 5.5 | 5.5 | 0.3 | 5.8 |
| `NewDefaultFinder`（lite `.tzm`） | 6.0 | 41.5 | 11.2 | 41.5 |
| `NewEmbeddedFinder`（lite `.tzb` 原地查询） | 5.8 | 9.2 | 0.3 | 9.6 |
| `NewFullFinder`（full `.tzb`） | 6.2 | 254.4 | 147.8 | 254.4 |

### Rust

| 候选项 | 基线 | 初始化峰值 | 常驻 | 加载后 RSS |
| --- | ---: | ---: | ---: | ---: |
| Rust 运行时基线 | 5.8 | 5.8 | 0.0 | 5.8 |
| `DefaultFinder` | 5.8 | 40.1 | 17.3 | 40.1 |
| `EmbeddedFinder` | 5.8 | 9.5 | 0.1 | 9.6 |

`EmbeddedFinder` 的常驻值为 0.1 MiB：其数据是 `'static` 的嵌入切片，计数型分配器记录到的只有 tzf-rs 自 2.1 起在打开时构建的索引（chunk 跳过块和每个 group 的纬度条带）。

### Python

| 候选项 | 基线 | 初始化峰值 | 常驻 | 加载后 RSS |
| --- | ---: | ---: | ---: | ---: |
| Python 解释器基线 | 22.4 | 22.4 | n/a | 22.4 |
| tzfpy（lite） | 22.3 | 56.2 | n/a | 56.2 |
| tzfpy `+full` | 22.3 | 37.3 | n/a | 37.3 |

## 观察结果

- 原地机制以查询延迟换取内存。在 Go 中，初始化峰值从 41.5 MiB 降到 9.2 MiB，同时世界城市的中位延迟从 84 ns 升到 292 ns，边界城市的中位延迟从 250 ns 升到 1,000 ns。
- 与 2026-11-01 快照（tzf v2.1.4、tzf-rs 2.1.4、tzfpy 2.1.2、tzf-dist `v0.0.2026-f`）相比，Go `NewDefaultFinder` 世界城市的中位延迟从 208 ns 降到 84 ns，边界城市从 500 ns 降到 250 ns；`NewFullFinder` 从 208 ns 降到 83 ns、从 500 ns 降到 250 ns。Rust `DefaultFinder` 随机城市的平均值从 225.62 ns 降到 124.60 ns，随机边界城市从 489.33 ns 降到 345.08 ns。tzfpy lite 随机城市的中位延迟从 666 ns 降到 500 ns，边界城市从 875 ns 降到 625 ns。
- 两个快照之间有两项改动。tzf 2.2.0、2.3.0 和 tzf-rs 2.2.0、2.3.0 把这些查找器 FUZZY 查询中每个缩放级别一次的哈希表查找换成了扁平瓦片网格；tzf 2.3.1、tzf-rs 2.3.1 和 tzfpy 2.2.0 换用了重新构建的数据。快照无法区分两者各自的影响。
- Go `NewEmbeddedFinder` 世界城市的中位延迟从 333 ns 降到 292 ns，边界城市从 1,042 ns 降到 1,000 ns。Rust `EmbeddedFinder` 随机城市的平均值从 350.34 ns 降到 280.10 ns；其标准差在 2026-11-01 的运行中为 110.85 ns，本次为 12.29 ns。
- 所有 tzf 候选项的初始化峰值都降低了：Go `NewDefaultFinder` 从 44.5 MiB 到 41.5 MiB，Go `NewFullFinder` 从 266.7 MiB 到 254.4 MiB，Rust `DefaultFinder` 从 44.5 MiB 到 40.1 MiB，tzfpy lite 从 61.3 MiB 到 56.2 MiB。`v0.0.2026-f-fix1` 的文件更小，其中被三个或更多环共用的边界只简化一次、只存储一份：`lite.tzb` 从 4,103,666 字节减到 3,539,705 字节，`lite.tzm` 从 10,296,372 字节减到 8,975,956 字节，`full.tzb` 从 15,409,489 字节减到 14,174,065 字节。
- 所有 tzf 候选项在三个数据集上的精度计数与 2026-11-01 快照相同。
- 测试工具中另有六个库在两个快照中版本相同（latlong、timezonemapper、rtz、tz-search、zone-detect 和 timezonefinder）。它们在本次快照中的平均延迟低 1.8% 到 10.6%，这是两次运行之间与 tzf 无关的差异幅度。本次运行时机器并非空闲：开始时 CPU 空闲率为 82% 到 90%。
- tzfpy `+full` wheel 的边界城市中位延迟为 1,083 ns（lite wheel 为 625 ns），初始化峰值 37.3 MiB（lite wheel 为 56.2 MiB）。
- 完整精度数据集增加的是内存而非延迟。Go 的初始化峰值从 41.5 MiB 升到 254.4 MiB，世界城市的中位延迟为 83 ns，默认查找器为 84 ns。
- 初始化峰值高于稳定状态的开销。Go 默认查找器峰值 41.5 MiB，常驻 11.2 MiB；完整精度查找器峰值 254.4 MiB，常驻 147.8 MiB。容器内存按峰值规划，长期运行成本按常驻值估算。
- 各语言的运行时基线不同（Go 5.5 MiB、Rust 5.8 MiB、Python 22.4 MiB），跨语言比较总量前需要先减去这部分。
- lite 数据集在 170,540 个世界城市中与完整精度基准有 2 处不一致，测试工具将其中 1 处计为 UTC 偏移量相同。
