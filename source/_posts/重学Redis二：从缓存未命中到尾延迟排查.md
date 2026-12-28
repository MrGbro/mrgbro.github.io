---
title: 重学Redis<二>：从缓存未命中到尾延迟排查
date: 2026-12-28 23:18:00
categories:
  - 分布式系统
tags:
  - 分布式缓存
  - Redis
cover: /images/api-integration-architecture-cover.webp
description: 以商品详情缓存为例，结合 Redis 的写入回执、PTTL 和实例计数区分过期、内存淘汰与写入拒绝，再用慢日志和单请求分段耗时排查小 GET 的尾延迟。
keywords: [Redis, 缓存未命中, 键过期, 内存淘汰, noeviction, 写入拒绝, 尾延迟, SLOWLOG]
toc: true
toc_number: true
comments: true
copyright: true
---
商品详情服务用 Redis 缓存热门商品。大多数值很小，少数商品的 Hash 却有上万条属性。持续写入期间，`item:42` 设置了 60 秒 TTL，20 秒后执行 `GET item:42` 就返回了 `nil`。同期，读取小值的 `GET` 请求 p99 也升高了。

我最初怀疑内存淘汰，同时把大响应、慢命令和网络重传列入延迟排查。查提前未命中时，我先确认 `item:42` 是否写入成功、原本何时到期。查小 `GET` 的 p99 时，我挑出慢请求，逐段核对时间花在哪里。

## 一、缓存提前未命中怎么查

我先核对应用实际收到的写命令返回值。对 `SET item:42 card EX 60`，收到 `OK` 表示这次写入成功。随后采一条带时间戳的 `PTTL item:42`。返回非负值时，单位是毫秒，可以用采样时间加剩余 TTL 估算当时的到期时间。`-1` 表示键存在且没有过期时间，`-2` 表示查询时键已不存在。

### 1.1 三轮对照推演

以下对照以 Redis OSS 7.4.x 的隔离实例为前提，表中均为预期结果。每轮从空实例起步，使用约 1 KiB 的 String 值，逐条记录写入回执。窗口开始时，在同一主实例上采集 `INFO stats` 和 `INFO memory`。写入后记录样本键的 `PTTL`，窗口末尾先采集实例指标，再执行 `GET` 和 `PTTL`。这两条命令都可能触发惰性过期，因此读完后我再执行一次 `INFO stats`，记录读前和读后的计数。

| 轮次 | 控制条件 | `expired_keys` 预期增量 | `evicted_keys` 预期增量 | 预期的写入与读取结果 |
| --- | --- | --- | --- | --- |
| 只过期 | `maxmemory 0`，写入 1,000 个 TTL 为 5 秒的键，暂停读写，待样本键到期后采样 | 增加 | 0 | `SET` 返回 `OK`，样本键到期后读取返回 `nil` |
| 内存淘汰 | 使用较小的 `maxmemory` 和 `allkeys-lru`，持续写入不同的键，且在最早写入的键达到 60 秒 TTL 之前结束采样 | 0 | 增加 | 淘汰腾出足够空间时，后续 `SET` 仍可成功。被淘汰的样本键提前返回 `nil` |
| 写入拒绝 | 沿用第二轮的内存上限、写入顺序和采样时点，将策略改为 `noeviction` | 0 | 0 | Redis 在执行前判定内存超限时，新键的 `SET` 返回 `OOM`。此前写入成功、仍在 TTL 内的对照键可读 |

后两轮先用 `INFO memory` 确认空实例的内存基线，再设置 `maxmemory`，使它能容纳对照键，并能在窗口内被持续写入触及。我用 `MEMORY USAGE item:42` 估算样本键的内存开销，用 `CONFIG GET maxmemory maxmemory-policy` 核对配置。判断是否触及上限时，要从 `used_memory` 中扣除 `mem_not_counted_for_evict` 所示的不计入淘汰判定的内存。`used_memory_rss` 反映操作系统看到的常驻内存，删除一批键后，分配器保留的内存页仍可能让 RSS 维持高位。

TTL 到点后，主实例可以在访问时惰性删除过期键，也会主动清理过期键。因此，键到期、对象释放和 RSS 下降可能发生在不同时间。`allkeys-lru` 则按近似 LRU 从所有键中选候选，带 TTL 的键也在其中，`item:42` 是否被选中取决于当时的访问和采样。第三轮如果确认 `item:new` 原先不存在，`SET item:new card EX 60` 返回 `OOM`，且随后没有成功写入，我就能把这次未命中追溯到该键的写入失败。

### 1.2 用实例计数缩小范围，再归因到单个键

我对同一实例、同一采样窗口的 `expired_keys` 和 `evicted_keys` 分别取增量，并确认期间没有重启、切换节点或重置计数。`expired_keys` 增加，说明有键在窗口内被作为过期键删除。`evicted_keys` 增加，说明有键在窗口内因内存压力被淘汰。这两个计数会汇总实例上其他键的活动，证据范围只到实例级。

要归因到 `item:42`，我会对齐节点、逻辑库和键名，查写入回执、带时间戳的 `PTTL`、首次未命中的时点，以及中间的覆盖写入、TTL 修改和 `DEL`、`UNLINK` 记录。若此前已启用并留存键空间通知，带库号和键名的 `expired` 或 `evicted` 事件可以补上键级证据。假如读取时尚未达到先前估算的到期时间，且窗口内 `evicted_keys` 增加，我会优先查淘汰。读到 `PTTL = -2` 只说明当时键已缺失，具体原因仍要沿该键的记录核实。

## 二、小 GET 的 p99 升高怎么查

Redis OSS 7.4.x 可配置 I/O 线程分担 socket 写回，启用 `io-threads-do-reads` 后也能分担读取和协议解析。普通命令仍在主线程上执行。一个 `HGETALL` 遍历大 Hash 并构造响应时，另一条连接上的小 `GET` 也可能等待主线程。

### 2.1 HGET 与 HGETALL 对照推演

我会在隔离实例中固定一个有 10,000 个字段的商品 Hash、字段值、并发和慢日志阈值。两组分别发送 `HGET product:1001 price` 和 `HGETALL product:1001`，同时用另一条独立连接维持相同的小 `GET` 探测负载。每组记录响应字节数、连接获取与命令往返耗时、小 `GET` 的 p99，以及该窗口内的慢日志样本。

按命令文档，`HGET` 的复杂度为 `O(1)`，返回一个字段值。`HGETALL` 的复杂度为 `O(N)`，其中 `N` 是字段数。预期 `HGETALL` 会构造更大的响应，增加服务端遍历、网络传输和客户端解析的工作量。小 `GET` 的 p99 是否随之升高，留给对照验证。接口只需要固定的几个字段时，可以用 `HMGET` 缩小读取范围和响应体积。

### 2.2 慢日志覆盖哪一段

`SLOWLOG` 的计时覆盖服务端命令执行，包括命令执行期间构造响应的工作。请求在主线程上等候执行、socket 收发、客户端借连接和响应解析都在这段计时之外。我会用 `CONFIG GET slowlog-log-slower-than slowlog-max-len` 核对微秒级阈值和保留条数，再用 `SLOWLOG GET 10` 查看近期样本。小 `GET` 即使等在大命令后面，仍可能因自身执行时间低于阈值而没有慢日志条目。

### 2.3 对同一条慢请求核对各段耗时

我用同一个请求 ID 和客户端的单调时钟记录以下时点。这里的端到端耗时从开始借连接算到客户端完成这次 Redis 调用，业务解析可在调用返回后另行计时。

| 阶段 | 起止时点 | 优先核对 |
| --- | --- | --- |
| 连接获取 | 开始借连接至拿到连接 | 池内等待、活跃连接数、建连耗时和连接持有时间 |
| 发送前准备 | 拿到连接至客户端开始发送命令 | 客户端调度与命令编码 |
| 命令往返 | 开始发送至客户端收完并解析 Redis 响应 | 网络、服务端排队与执行、回包和客户端 RESP 解析 |
| 客户端收尾 | 响应解析完毕至调用返回 | 调用范围内的连接归还等开销 |

假设两条调用都耗时 80 ms。第一条借连接用了 70 ms，我会先查连接池。第二条借连接只用了 1 ms，剩余 79 ms 就沿拿到连接后的三个阶段继续查。如果时间主要花在往返阶段，再结合同窗口的慢日志、响应字节数和 TCP 重传指标缩小范围。各阶段的 p99 可能落在不同请求上，我会直接对端到端最慢的请求查看各段耗时。

## 参考资料

- 《Redis 核心技术与实战》第 02、03、24 讲。[数据结构与操作复杂度](https://learn.lianglianglee.com/%E4%B8%93%E6%A0%8F/Redis%20%E6%A0%B8%E5%BF%83%E6%8A%80%E6%9C%AF%E4%B8%8E%E5%AE%9E%E6%88%98/02%20%20%E6%95%B0%E6%8D%AE%E7%BB%93%E6%9E%84%EF%BC%9A%E5%BF%AB%E9%80%9F%E7%9A%84Redis%E6%9C%89%E5%93%AA%E4%BA%9B%E6%85%A2%E6%93%8D%E4%BD%9C%EF%BC%9F.md) · [高性能 I/O 模型](https://learn.lianglianglee.com/%E4%B8%93%E6%A0%8F/Redis%20%E6%A0%B8%E5%BF%83%E6%8A%80%E6%9C%AF%E4%B8%8E%E5%AE%9E%E6%88%98/03%20%20%E9%AB%98%E6%80%A7%E8%83%BDIO%E6%A8%A1%E5%9E%8B%EF%BC%9A%E4%B8%BA%E4%BB%80%E4%B9%88%E5%8D%95%E7%BA%BF%E7%A8%8BRedis%E8%83%BD%E9%82%A3%E4%B9%88%E5%BF%AB%EF%BC%9F.md) · [缓存替换策略](https://learn.lianglianglee.com/%E4%B8%93%E6%A0%8F/Redis%20%E6%A0%B8%E5%BF%83%E6%8A%80%E6%9C%AF%E4%B8%8E%E5%AE%9E%E6%88%98/24%20%20%E6%9B%BF%E6%8D%A2%E7%AD%96%E7%95%A5%EF%BC%9A%E7%BC%93%E5%AD%98%E6%BB%A1%E4%BA%86%E6%80%8E%E4%B9%88%E5%8A%9E%EF%BC%9F.md)
- 《Redis 核心原理与实战》第 18 讲。[Redis 过期策略与源码分析](https://learn.lianglianglee.com/%E4%B8%93%E6%A0%8F/Redis%20%E6%A0%B8%E5%BF%83%E5%8E%9F%E7%90%86%E4%B8%8E%E5%AE%9E%E6%88%98/18%20Redis%20%E8%BF%87%E6%9C%9F%E7%AD%96%E7%95%A5%E4%B8%8E%E6%BA%90%E7%A0%81%E5%88%86%E6%9E%90.md)
- Redis 官方文档。[SET](https://redis.io/docs/latest/commands/set/) · [EXPIRE](https://redis.io/docs/latest/commands/expire/) · [PTTL](https://redis.io/docs/latest/commands/pttl/) · [Key eviction](https://redis.io/docs/latest/develop/reference/eviction/) · [INFO](https://redis.io/docs/latest/commands/info/) · [MEMORY USAGE](https://redis.io/docs/latest/commands/memory-usage/) · [Keyspace notifications](https://redis.io/docs/latest/develop/pubsub/keyspace-notifications/) · [HGET](https://redis.io/docs/latest/commands/hget/) · [HMGET](https://redis.io/docs/latest/commands/hmget/) · [HGETALL](https://redis.io/docs/latest/commands/hgetall/) · [SLOWLOG GET](https://redis.io/docs/latest/commands/slowlog-get/)
- Redis OSS 7.4.0 配置与源码。[redis.conf](https://github.com/redis/redis/blob/7.4.0/redis.conf) · [networking.c](https://github.com/redis/redis/blob/7.4.0/src/networking.c) · [expire.c](https://github.com/redis/redis/blob/7.4.0/src/expire.c) · [evict.c](https://github.com/redis/redis/blob/7.4.0/src/evict.c) · [server.c](https://github.com/redis/redis/blob/7.4.0/src/server.c)
