# Memland

[English](README.md)

**Memland** 是一个使用 Rust 编写的、基于对象存储（S3 / OSS / GCS）的通用向量、全文与混合检索引擎。

## 核心设计原则

- **对象存储为唯一持久化事实来源**：默认无需外部事务数据库或共识集群。通过 S3 原生条件写（`If-None-Match` / `If-Match`）实现单 Namespace 原子提交与冲突仲裁，配合 Copy-on-Write 不可变 Segment 与版本化 Manifest 提供无锁快照读，结合 S3 micro-batch WAL 与可丢弃的本地 NVMe/内存热缓存。
- **自研极简不可变 Segment 格式**：单段自包含紧凑标量列块、**IVF + RaBitQ**（约 25× 压缩）+ 原精度精排（小段直接走 SIMD 精确暴力扫）、**RoaringBitmap** 位图预过滤，以及内嵌 **Tantivy** BM25 全文索引（含中文分词）。
- **通用结构化 RPC / HTTP 接口**：提供 Namespace 级 `upsert`、`delete`（支持乐观并发条件）、`query`、同快照 1-RTT `multi_query` 与零停机追加属性列，不绑定任何上层业务模型。

## 许可证

Copyright 2026 Sanderhoff-alt.

本项目采用 **[PolyForm Noncommercial License 1.0.0](LICENSE)**（`PolyForm-Noncommercial-1.0.0`）协议发布。

- **非商业用途**（个人学习、科研实验、业余项目、教育/非营利/政府机构使用等）可在遵守 `LICENSE` 条款的前提下免费使用。
- **商业用途**须另行获取商业授权，请联系项目维护者洽谈商业许可。

> Required Notice: Copyright 2026 Sanderhoff-alt (https://github.com/Sanderhoff-alt/memland)
