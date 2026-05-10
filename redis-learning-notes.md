# Redis 从入门到核心原理：一份基于对话学习的完整笔记

> 本文整理自一次 Redis 快速学习对话。写作目标不是罗列命令手册，而是沿着真实提问逐步建立 Redis 的知识框架：它为什么诞生、能存什么、为什么快、如何持久化、如何管理内存、常见场景怎么用，以及生产架构如何演进。

## 目录

- [1. Redis 的诞生背景](#1-redis-的诞生背景)
- [2. Redis 到底是什么](#2-redis-到底是什么)
- [3. Redis 的核心数据结构](#3-redis-的核心数据结构)
- [4. 热搜榜案例：为什么是 ZSet + ZINCRBY](#4-热搜榜案例为什么是-zset--zincrby)
- [5. Redis 为什么这么快](#5-redis-为什么这么快)
- [6. 单线程、epoll 与 Redis 6.0 多线程 IO](#6-单线程epoll-与-redis-60-多线程-io)
- [7. Redis 持久化：RDB、AOF 与混合持久化](#7-redis-持久化rdbaof-与混合持久化)
- [8. dump.rdb 中 dump 的含义](#8-dumprdb-中-dump-的含义)
- [9. 过期策略与内存淘汰](#9-过期策略与内存淘汰)
- [10. Redis 常见使用场景](#10-redis-常见使用场景)
- [11. Redis 高可用架构：主从、哨兵、Cluster](#11-redis-高可用架构主从哨兵cluster)
- [12. Redis 进阶数据结构](#12-redis-进阶数据结构)
- [13. 学习路线总结](#13-学习路线总结)

---

## 1. Redis 的诞生背景

### 1.1 对话中的原始问题

学习一门技术，最好的入口通常不是语法，也不是命令，而是它为什么会出现。

当时提出的问题是：

> Redis 最开始是不是两个人的开源项目？他们是为了解决什么问题？

这个问题非常关键，因为 Redis 的设计不是凭空出现的，它来自一个很具体的业务痛点。

### 1.2 Redis 最初不是两个人，而是一个人

Redis 最初由意大利程序员 **Salvatore Sanfilippo** 创建，他的网名是 **antirez**。Redis 项目诞生于 **2009 年**。

后来 **Pieter Noordhuis** 加入并成为 Redis 早期核心维护者，所以很多人会记得 Redis 早期和“两个人”有关。更准确的说法是：

- Redis 最初是 antirez 一个人启动的项目。
- 早期核心维护力量逐渐变成 antirez 和 Pieter Noordhuis 等人。
- 后来 VMware、Pivotal、Redis Labs，也就是现在的 Redis Inc.，都曾参与或赞助 Redis 的发展。

这也是很多开源项目的典型演进路径：先由一个作者为了解决自己的问题写出来，随后因为问题具有普遍性，才逐渐发展成基础设施级项目。

### 1.3 antirez 当时遇到了什么问题

antirez 当时在做一个实时 Web 日志分析产品，叫 **LLOOGG.com**。

这个产品大致要做这些事情：

- 网站一有访问，就要记录下来。
- 页面需要实时展示最近的访问记录。
- 系统需要统计来源、访问量、排行榜等信息。
- 数据写入频率很高，查询也要求很快。

一开始他使用 MySQL，但很快遇到瓶颈：

| 痛点 | 具体表现 |
|---|---|
| 高频写入压力大 | 每次访问都要插入记录，磁盘 IO 和索引维护成本很高 |
| 实时排行榜难做 | `ORDER BY + LIMIT` 在数据量大、更新频繁时成本很高 |
| 最新 N 条记录不自然 | 关系型表可以实现，但表达“只保留最新 1000 条”并不轻巧 |
| 热点数据没有被直接表达 | 业务真正关心的是列表、计数器、集合、排行榜，而不是一张张表 |

这里的核心矛盾是：业务问题本质上是“数据结构问题”，但当时主要用关系型数据库来表达。

### 1.4 Redis 的核心洞察

Redis 的关键洞察可以概括成一句话：

> 这些数据本质上不是表，而是数据结构。既然内存足够快，为什么不做一个可以通过网络访问的内存数据结构服务器？

这也是 Redis 名字的来源：

```text
REmote DIctionary Server
远程字典服务器
```

所谓“字典服务器”，可以把它理解成：

```text
key -> value
```

但 Redis 的 value 不是单一字符串，而是可以是多种数据结构：

- String
- List
- Hash
- Set
- Sorted Set
- Bitmap
- HyperLogLog
- Stream

因此，Redis 从一开始就不仅仅是“缓存”。缓存只是 Redis 最常见、最容易被看见的使用方式。

### 1.5 对 Redis 的第一性理解

很多人第一次接触 Redis，会直接把它理解成缓存：

```text
Redis = 缓存
```

这个理解不算错，但非常不完整。更准确的理解是：

```text
Redis = 网络化的内存数据结构服务器
缓存 = Redis 的典型使用场景之一
```

理解这个差异之后，Redis 的很多设计就容易理解了：

- 为什么有 List？因为需要保存最近 N 条记录、队列、时间线。
- 为什么有 Set？因为需要去重、标签、共同好友。
- 为什么有 ZSet？因为需要排行榜、热搜榜、延时队列。
- 为什么有 INCR？因为高并发计数是非常常见的需求。
- 为什么有 Stream？因为很多系统需要轻量级消息流。

也就是说，Redis 的数据结构不是“附加功能”，而是它诞生的核心原因。

---

## 2. Redis 到底是什么

### 2.1 它是一个 key-value 数据库吗

Redis 常被说成 key-value 数据库。这个说法可以作为入门理解，但仍然不够精确。

传统 key-value 数据库通常是：

```text
key -> string/blob
```

Redis 更像是：

```text
key -> data structure
```

也就是说，Redis 的 key 是入口，value 才是重点。

### 2.2 Redis 的 key 和 value

在 Redis 里，可以先记住一个非常重要的规则：

> Redis 的 key 通常是字符串，真正丰富的是 value 的类型。

例如：

```text
user:1001:name        -> String
user:1001             -> Hash
user:1001:tags        -> Set
article:1001:comments -> List
hotsearch:board       -> ZSet
```

Redis 的 key 是二进制安全的，但在实际开发里通常会使用可读的字符串命名方式。

常见命名风格是：

```text
业务:对象:标识:字段
```

例如：

```text
user:1001
user:1001:profile
article:8848:views
lock:order:20260510001
session:token:abc123
```

这种命名风格的好处是：

- 可读性强。
- 方便按业务排查。
- 方便做运维统计。
- 可以避免不同业务 key 混乱。

### 2.3 Redis 不应该被当成什么

Redis 很快，但它不是万能数据库。

它不适合：

- 存超大 value。
- 存全量冷数据。
- 做复杂 SQL 查询。
- 替代严肃的关系型数据库事务系统。
- 在单条命令里做耗时计算。

它适合：

- 高频访问的热点数据。
- 低延迟读写。
- 计数器。
- 排行榜。
- 分布式锁。
- 会话存储。
- 限流。
- 轻量级消息队列。
- 一些特殊统计结构。

---

## 3. Redis 的核心数据结构

### 3.1 对话中的原始问题

在明确 Redis 是“网络化的字典服务器”之后，接下来的问题是：

> 既然这是一个网络化的字典服务器，那它这个字典支持存储什么东西？

这个问题本质上是在问：Redis 的 value 类型有哪些？

Redis 最常用的是 5 种基础数据结构：

| 类型 | 通俗理解 | 典型用途 |
|---|---|---|
| String | 一个 key 对应一个值 | 缓存、计数器、分布式锁 |
| List | 有序列表，像双向队列 | 消息队列、最新 N 条记录 |
| Hash | 字典里的小字典 | 用户信息、商品信息、购物车 |
| Set | 无序、不重复集合 | 去重、标签、共同好友 |
| ZSet | 带分数的有序集合 | 排行榜、热搜榜、延时队列 |

此外还有 3 类常见进阶结构：

| 类型 | 通俗理解 | 典型用途 |
|---|---|---|
| Bitmap | 一长串 0/1 位 | 签到、活跃状态 |
| HyperLogLog | 基数估算结构 | 大规模 UV 统计 |
| Stream | 消息流结构 | 消息队列、事件流 |

### 3.2 String：最简单，也最常用

String 是 Redis 中最基础的类型。它可以存普通字符串，也可以存数字、JSON、序列化对象，甚至二进制内容。

示例：

```text
user:1001:name   -> "张三"
page:home:views  -> "12345"
article:1001     -> "{\"title\":\"Redis 入门\",\"author\":\"Tom\"}"
```

常用命令：

```bash
SET user:1001:name "张三"
GET user:1001:name

SET page:home:views 100
INCR page:home:views
INCRBY page:home:views 10

SET user:1001:profile '{"name":"张三","age":18}' EX 3600
EXPIRE user:1001:name 3600
```

#### 为什么 INCR 很重要

`INCR` 是 Redis 非常重要的命令，因为它是原子操作。

如果有 1 万个请求同时给一个文章阅读量加 1：

```bash
INCR article:1001:views
```

Redis 会一条一条串行执行，最终计数不会丢。

在应用代码里如果自己这样做：

```text
1. GET 当前值
2. 应用层 +1
3. SET 回 Redis
```

就会有并发问题。多个请求可能读到同一个旧值，然后覆盖彼此结果。

`INCR` 把读取、加一、写回这三件事放进 Redis 内部一次性完成，所以它是高并发计数器的核心。

#### String 适合什么

String 常见用途包括：

- 缓存一个 JSON 字符串。
- 存用户 token。
- 存文章阅读数。
- 存点赞数。
- 做简单限流计数。
- 做分布式锁的锁值。

#### String 使用中的注意点

不要因为 String 什么都能存，就把所有东西都塞成 JSON。

如果对象字段经常单独修改，比如用户昵称、年龄、城市，那么 Hash 可能比 String 更合适。因为 String 存 JSON 时，修改单个字段通常需要：

```text
GET 整个 JSON -> 反序列化 -> 修改字段 -> 序列化 -> SET 整个 JSON
```

而 Hash 只需要：

```bash
HSET user:1001 age 19
```

### 3.3 List：双向队列

List 可以理解为一个有序列表，也可以理解为一个双向队列。

它的两端都可以插入和删除：

```text
左端                                  右端
LPUSH -> [msg3, msg2, msg1] <- RPUSH
LPOP  <- [msg3, msg2, msg1] -> RPOP
```

常用命令：

```bash
LPUSH msg_queue "msg1"
LPUSH msg_queue "msg2"
RPUSH msg_queue "msg3"

LPOP msg_queue
RPOP msg_queue

LRANGE msg_queue 0 -1
LLEN msg_queue

BRPOP msg_queue 10
```

List 的关键特性：

- 有序。
- 元素可以重复。
- 两端插入和删除很快。
- 可以用阻塞式弹出命令做简单队列。

#### 用 List 实现最新 N 条记录

这正好对应 Redis 当年诞生时的场景之一：保存最近的访问记录。

```bash
LPUSH latest_logs "log-001"
LTRIM latest_logs 0 999
```

这两条命令配合，就能做到：

- 最新日志从左边插入。
- 只保留最近 1000 条。

#### 用 List 实现轻量消息队列

生产者：

```bash
LPUSH task_queue '{"taskId":1,"type":"email"}'
```

消费者：

```bash
BRPOP task_queue 0
```

`BRPOP` 中的 `B` 是 blocking，表示阻塞式等待。如果队列里没有消息，消费者会等待，而不是一直空转轮询。

不过，List 队列适合轻量场景。如果业务需要严格的消息确认、失败重试、消费者组、消息回溯，就应该考虑 Redis Stream、Kafka、RocketMQ 等更专业的方案。

### 3.4 Hash：字典里的小字典

Hash 适合存对象。

比如：

```text
key: user:1001

field -> value
name  -> 张三
age   -> 18
city  -> 北京
```

常用命令：

```bash
HSET user:1001 name "张三"
HSET user:1001 age 18 city "北京"

HGET user:1001 name
HGETALL user:1001

HINCRBY user:1001 age 1
HDEL user:1001 city
```

Hash 和 String 存 JSON 的对比：

| 方案 | 优点 | 缺点 |
|---|---|---|
| String 存 JSON | 结构直观，应用层处理方便 | 修改单字段成本高，需要整体读写 |
| Hash 存字段 | 单字段读写方便，适合频繁更新 | 复杂嵌套对象表达不如 JSON 直接 |

#### Hash 的典型场景：购物车

购物车可以这样设计：

```text
key   = cart:userId
field = skuId
value = 商品数量
```

示例：

```bash
HINCRBY cart:1001 sku:888 1
HINCRBY cart:1001 sku:999 2
HGETALL cart:1001
```

这样某个商品数量加减都很自然。

### 3.5 Set：无序、不重复集合

Set 的核心特点是：

- 无序。
- 不重复。
- 支持集合运算。

示例：

```bash
SADD user:1001:tags "篮球" "音乐" "编程"
SADD user:1002:tags "音乐" "电影" "编程"

SMEMBERS user:1001:tags
SISMEMBER user:1001:tags "篮球"
SCARD user:1001:tags
```

集合运算：

```bash
SINTER user:1001:tags user:1002:tags
SUNION user:1001:tags user:1002:tags
SDIFF user:1001:tags user:1002:tags
```

#### Set 适合什么

Set 的典型场景包括：

- 标签系统。
- 黑名单、白名单。
- 抽奖去重。
- 点赞用户去重。
- 共同好友。
- 共同兴趣。

例如共同兴趣：

```bash
SINTER user:1001:tags user:1002:tags
```

一条命令就能得到两个用户的共同标签。

### 3.6 ZSet：带分数的有序集合

ZSet 全称是 Sorted Set，也叫有序集合。

它可以理解为：

```text
Set + score
```

每个 member 唯一，同时每个 member 都有一个 score。Redis 会按照 score 自动排序。

示例：

```text
key: leaderboard

member    score
Alice     99
Bob       87
Charlie   76
```

常用命令：

```bash
ZADD leaderboard 99 "Alice"
ZADD leaderboard 87 "Bob"

ZRANGE leaderboard 0 -1 WITHSCORES
ZREVRANGE leaderboard 0 9 WITHSCORES

ZRANK leaderboard "Bob"
ZREVRANK leaderboard "Bob"

ZSCORE leaderboard "Alice"
ZINCRBY leaderboard 1 "Alice"
ZRANGEBYSCORE leaderboard 80 90
```

ZSet 的典型场景：

- 游戏排行榜。
- 热搜榜。
- 销量榜。
- 积分榜。
- 延时队列。
- 带权重的排序。

#### 延时队列为什么可以用 ZSet

延时队列的核心是“到时间再执行”。

可以把执行时间戳作为 score：

```bash
ZADD delay_queue 1715200000 "task-001"
```

消费者不断取出 score 小于当前时间的任务：

```bash
ZRANGEBYSCORE delay_queue 0 1715200000 LIMIT 0 10
```

取到后再删除并执行。

这就是利用 ZSet 的“按 score 排序”和“按 score 范围查询”。

### 3.7 五种基础类型怎么选

可以按下面的思路判断：

| 问题 | 选择 |
|---|---|
| 只是一个简单值？ | String |
| 是一个对象，有多个字段？ | Hash |
| 要保留顺序，或者从两端进出？ | List |
| 要去重，或者要交并差集？ | Set |
| 要排序、排名、Top N？ | ZSet |

一个更直观的总结：

```text
String -> 一个值
List   -> 有序、可重复
Hash   -> 字段和值
Set    -> 无序、不重复
ZSet   -> 不重复 + 按分数排序
```

---

## 4. 热搜榜案例：为什么是 ZSet + ZINCRBY

### 4.1 对话中的原始回答

在学习完基础数据结构之后，提出了一个思考题：

> 如果设计一个“微博热搜榜 Top 50”，应该用什么数据结构？如果还要支持某个话题实时累加搜索次数呢？

当时给出的回答是：

> 热搜榜 Top 50 需要排序，那就 ZSet。某个话题实时累加，就用自增 INCR。

这个回答方向是对的，但有一个非常重要的修正点：

> 排行榜应该用 ZSet；但 ZSet 的自增不是 INCR，而是 ZINCRBY。

### 4.2 为什么不是 INCR

`INCR` 是 String 类型的命令。它只能对 String value 做整数自增。

如果这样设计热搜：

```bash
INCR hotsearch:count:王者荣耀
INCR hotsearch:count:原神
INCR hotsearch:count:Redis
```

那么会得到很多独立 key：

```text
hotsearch:count:王者荣耀 -> 12450
hotsearch:count:原神     -> 9870
hotsearch:count:Redis    -> 3000
```

问题是：

- 这些 key 之间没有排序关系。
- 要取 Top 50，需要先找出所有 hotsearch key。
- 再逐个 GET。
- 再在应用层排序。

这会把 Redis 的优势完全浪费掉。

尤其不能在生产环境里用：

```bash
KEYS hotsearch:count:*
```

因为 `KEYS` 会扫描整个 keyspace，数据量大时会阻塞 Redis。

### 4.3 正确方案：ZINCRBY

应该使用一个 ZSet 保存所有话题：

```text
key = hotsearch:board
member = 话题名称
score = 搜索次数或热度分
```

用户每搜索一次“王者荣耀”：

```bash
ZINCRBY hotsearch:board 1 "王者荣耀"
```

用户每搜索一次“原神”：

```bash
ZINCRBY hotsearch:board 1 "原神"
```

取热搜 Top 50：

```bash
ZREVRANGE hotsearch:board 0 49 WITHSCORES
```

查询某个话题的当前热度：

```bash
ZSCORE hotsearch:board "王者荣耀"
```

### 4.4 ZINCRBY 强在哪里

`ZINCRBY` 的价值在于它把三件事放在 Redis 内部原子完成：

```text
1. 找到 member 当前 score
2. score 增加指定值
3. 更新排序结构
```

如果应用层自己做：

```text
1. ZSCORE 读取当前分数
2. 应用层 +1
3. ZADD 写回新分数
```

在高并发下就可能丢更新。

比如两个请求同时读到 100：

```text
请求 A: 读到 100 -> +1 -> 写回 101
请求 B: 读到 100 -> +1 -> 写回 101
```

实际应该是 102，但最后可能变成 101。

`ZINCRBY` 由 Redis 单线程串行执行，所以不会出现这种竞态。

### 4.5 Redis 命令有类型边界

这次问答里很重要的一个知识点是：

> Redis 的命令是按数据类型分组的。同样是“自增”，不同类型有不同命令。

| 语义 | String | Hash | ZSet |
|---|---|---|---|
| 自增 | `INCR` / `INCRBY` | `HINCRBY` | `ZINCRBY` |
| 设置 | `SET` | `HSET` | `ZADD` |
| 读取 | `GET` | `HGET` | `ZSCORE` |

所以学习 Redis 命令时，不要只记“自增”两个字，而要记住它属于哪种数据结构。

### 4.6 真实热搜榜还会更复杂

真实热搜榜通常不是简单按搜索次数排序，还会考虑：

- 时间衰减。
- 突增速度。
- 内容质量。
- 人工干预。
- 风控过滤。
- 地域、圈层、个性化因素。

一个简单的热度公式可能是：

```text
hot_score = 搜索次数 * 时间衰减因子 + 评论权重 + 转发权重
```

Redis 仍然可以用 ZSet 保存最终的 hot_score，但分数的计算可能在应用层或后台任务中完成。

### 4.7 小结

热搜榜的核心 Redis 设计是：

```text
ZSet 保存榜单
member 保存话题
score 保存热度
ZINCRBY 做实时累加
ZREVRANGE 取 Top N
ZSCORE 查单个话题热度
```

这也是 Redis 学习中非常典型的一次认知升级：不是“用哪个命令”，而是“选对数据结构，再使用该结构对应的命令”。

---

## 5. Redis 为什么这么快

### 5.1 对话中的学习选择

在核心数据结构之后，下一个学习方向选择了：

> 先讲 Redis 为什么这么快，进阶数据结构稍晚些再做。

Redis 快不是一个单点原因，而是多个设计一起发挥作用。

可以先记住三句话：

```text
1. 数据在内存里，所以访问快。
2. 核心命令单线程执行，所以没有锁竞争。
3. 使用 IO 多路复用，所以一个线程也能管理大量连接。
```

### 5.2 纯内存操作

Redis 的数据主要在内存中，内存访问速度远快于磁盘。

粗略感受：

| 存储介质 | 访问延迟量级 | 直观理解 |
|---|---|---|
| CPU L1 缓存 | 纳秒级 | 极快 |
| 内存 RAM | 百纳秒级 | 很快 |
| SSD | 微秒到百微秒级 | 比内存慢很多 |
| 机械硬盘 | 毫秒级 | 更慢 |

MySQL 等关系型数据库虽然也有 Buffer Pool 等缓存机制，但它们的完整数据模型、索引维护、事务日志、磁盘持久化路径都更重。

Redis 的常见操作直接作用在内存数据结构上，所以延迟可以非常低。

### 5.3 内存带来的代价

Redis 快，是因为用内存换性能。这个选择也带来了代价：

| 优点 | 代价 |
|---|---|
| 速度快 | 内存价格高 |
| 延迟低 | 容量有限 |
| 数据结构操作直接 | 断电会丢，需要持久化兜底 |

因此 Redis 通常不存全量数据，而是存：

- 热点数据。
- 临时数据。
- 计数数据。
- 会话数据。
- 排行榜数据。
- 需要极低延迟访问的数据。

全量、长期、强一致的核心数据通常仍然放在 MySQL、PostgreSQL 等数据库里。

### 5.4 单线程模型

Redis 的核心命令执行长期采用单线程模型。

所谓单线程，重点不是说 Redis 进程里永远只有一个线程，而是说：

> Redis 核心命令的解析和执行是串行的，同一时刻只有一个命令在修改数据结构。

这带来几个好处：

- 不需要给每个数据结构加复杂的锁。
- 没有多线程之间的锁竞争。
- 不容易出现竞态条件。
- 单条命令天然具备原子性。
- 实现复杂度相对更低。

这也是为什么 `INCR`、`HINCRBY`、`ZINCRBY` 可以放心用于高并发计数。

### 5.5 多线程不一定更快

很多人会本能地认为：

```text
多线程 = 更快
```

但这只在某些场景成立。

多线程也有成本：

- 线程上下文切换。
- 锁竞争。
- CPU cache 失效。
- 并发 bug。
- 死锁风险。
- 调试复杂度提高。

Redis 的典型操作非常短，往往是内存级操作。如果给这些短操作都加锁，锁本身的成本可能接近甚至超过业务操作。

所以 Redis 采用了非常务实的设计：

```text
让核心数据结构的执行保持单线程，避免锁。
通过 IO 多路复用解决连接并发。
通过内存操作保证单条命令足够快。
```

### 5.6 单线程的边界

单线程也意味着：

> 一条慢命令会阻塞后面的所有命令。

因此 Redis 使用中要避免：

- 超大 value。
- 大 key。
- `KEYS *`。
- 对巨大集合执行 `SMEMBERS`。
- 在 Lua 脚本里做长时间循环。
- 一次返回超大结果集。

例如，一个 1GB 的 String，如果执行 `GET`，不仅 Redis 要读这个 value，还要把它通过网络发给客户端。在这个过程中，其他请求会排队。

实际使用中一般会建议：

- 单个 value 尽量小。
- 大对象拆分。
- 大集合分页或增量扫描。
- 避免全量扫描命令。

### 5.7 IO 多路复用

问题来了：

> 如果 Redis 核心是单线程，一个线程怎么同时处理成千上万个客户端连接？

答案是 IO 多路复用。

朴素模式是：

```text
一个连接一个线程
```

这会导致线程数量过多、内存占用高、上下文切换严重。

IO 多路复用的思路是：

```text
一个线程同时监听很多连接。
哪个连接有事件，就处理哪个连接。
没有事件就不浪费 CPU。
```

在 Linux 上，典型机制是 `epoll`。

可以把 epoll 理解为操作系统提供的事件通知机制：

```text
Redis: 帮我盯着这些连接。
OS: 好。
OS: 连接 37 有数据可读了，连接 89 可以写了。
Redis: 那我处理这些就绪连接。
```

这种方式让 Redis 不需要给每个连接配一个线程，也不需要不断轮询每个连接。

### 5.8 三个原因合起来

Redis 快的原因可以总结为：

```text
内存操作        -> 单条命令快
单线程执行      -> 避免锁竞争和并发复杂度
IO 多路复用     -> 一个线程管理大量连接
```

三者缺一不可：

- 如果没有内存，Redis 会慢很多。
- 如果没有单线程，锁竞争会吞掉很多收益。
- 如果没有 IO 多路复用，单线程无法支撑高并发连接。

---

## 6. 单线程、epoll 与 Redis 6.0 多线程 IO

### 6.1 对话中的深入问题

在讲到 Redis 单线程时，继续追问了几个很重要的问题：

> 单线程是不是每时每刻只有一个人在干活，所以天然避免并发问题？
>
> 这里的单线程是不是指 Redis 内部读取、写入是单线程？
>
> 多线程 IO 是不是指外部网络请求的读写？
>
> 如果 1、2、3 三个连接同时有数据进来，或者 1 没发完 2 进来了，2 没发完 3 又进来了，会发生什么？
>
> epoll 怎么决策把哪个请求推进 Redis 的单线程？
>
> Redis 6.0 之前大量请求同时进来会怎么样？

这些问题抓住了 Redis 网络模型的关键。

### 6.2 先明确“单线程”的范围

Redis 的“单线程”主要指：

```text
核心命令执行是单线程。
```

更具体一点：

- 命令解析。
- 数据结构读写。
- 命令执行。
- 返回结果的主流程。

这些核心步骤是串行的。

但是 Redis 并不是进程里绝对只有一个线程。它可能有后台线程或后台子进程处理：

- 持久化。
- 异步释放内存。
- 某些后台维护任务。
- Redis 6.0 后的网络 IO 线程。

学习时可以先抓主线：

```text
Redis 保证核心命令串行执行，所以单条命令天然原子。
```

### 6.3 Redis 6.0 之前的模型

Redis 6.0 之前，可以简化理解为：

```text
一个主线程负责：
接收网络事件 -> 读数据 -> 解析命令 -> 执行命令 -> 写回响应
```

流程大致是：

```text
Client A
Client B
Client C
   |
   v
Redis 主线程 + epoll
   |
   v
依次处理就绪连接上的命令
```

当大量请求同时进来时，不会乱，也不会多个命令同时修改同一份数据。

它们会排队。

### 6.4 epoll 到底做什么

epoll 不是 Redis 特有的东西，而是 Linux 操作系统提供的 IO 事件通知机制。

可以把 epoll 理解成一个“就绪名单”：

```text
Redis 把很多 socket 注册到 epoll。
操作系统负责观察这些 socket。
哪个 socket 有数据可读，或者可以写，操作系统就通知 Redis。
Redis 只处理这些已经就绪的 socket。
```

伪流程：

```text
1. Redis 创建 epoll 实例。
2. Redis 把客户端连接注册进去。
3. Redis 调用 epoll_wait()。
4. 操作系统返回一批就绪事件。
5. Redis 遍历这批事件，读请求、解析、执行、响应。
6. 回到 epoll_wait()，继续等待下一批事件。
```

关键点：

- epoll 返回的是“哪些连接有事件”，不是“哪个业务请求最重要”。
- Redis 仍然是按事件列表逐个处理。
- epoll 解决的是大量连接管理问题，不负责执行业务命令。

### 6.5 半包、粘包和“没发完”的情况

提出的场景非常真实：

```text
连接 1 先来了，但数据没发完。
连接 2 又来了，也没发完。
连接 3 也来了。
```

网络传输里确实可能出现：

- 一个命令分多次到达。
- 多个命令一次到达。
- 数据到达顺序和业务预期不完全一样。

准确地说，epoll 通知的是 socket “可读”，并不保证一个完整 Redis 命令已经全部到齐。Redis 会从 socket 读取当前可读的数据，放进客户端输入缓冲区，然后按 Redis 协议解析。

如果命令不完整：

```text
先存在缓冲区里，等下次数据继续到达。
```

如果命令完整：

```text
解析出命令，放入执行流程。
```

所以更准确的理解是：

```text
epoll 负责通知“这个连接有数据可读”。
Redis 负责读取数据、缓存半包、按协议解析完整命令。
完整命令才会进入命令执行阶段。
```

### 6.6 谁先执行

Redis 不会因为某个连接“先连上”就一定先执行它的命令。

执行顺序更接近：

```text
谁的数据先变成可读事件，谁先进入就绪列表。
Redis 按事件循环中的顺序处理。
命令完整后才会执行。
```

例如：

```text
时间线：
连接 1: 发了一半，还不完整
连接 2: 完整命令到达
连接 3: 发了一半

结果：
Redis 可能先执行连接 2 的命令。
连接 1 和连接 3 的数据先放在缓冲区，等后续补齐。
```

这不是乱序，而是事件驱动模型的自然结果。

### 6.7 Redis 6.0 为什么引入多线程 IO

随着网络流量增加，Redis 的瓶颈不一定总在命令执行上，也可能在网络 IO 上：

- 从 socket 读数据要拷贝。
- 解析协议要消耗 CPU。
- 把响应写回 socket 也要拷贝。

Redis 6.0 引入多线程 IO，主要是为了把网络读写并行化。

简化流程：

```text
主线程 epoll 收集就绪连接
        |
        v
分配给多个 IO 线程读数据、解析协议
        |
        v
主线程单线程执行命令
        |
        v
多个 IO 线程写回响应
```

### 6.8 多线程 IO 不等于多线程执行命令

Redis 6.0 之后仍然要记住：

```text
网络 IO 可以多线程。
命令执行仍然主要是单线程。
```

为什么不把命令执行也改成多线程？

因为一旦多个线程同时修改 Redis 内部数据结构，就需要：

- 给 key 加锁。
- 给对象加锁。
- 处理事务隔离。
- 处理死锁。
- 处理多线程可见性。
- 处理复杂竞态。

这些成本会破坏 Redis 原本简单、高效的执行模型。

### 6.9 本节总结

可以把 Redis 请求处理理解成：

```text
客户端连接很多
        |
        v
epoll 负责告诉 Redis 哪些连接有事件
        |
        v
Redis 读取数据并解析出完整命令
        |
        v
核心命令单线程串行执行
        |
        v
结果写回客户端
```

Redis 6.0 之后：

```text
网络读写可以交给多个 IO 线程加速。
命令执行仍然保持串行。
```

这也是 Redis 能兼顾高并发连接和命令原子性的关键。

---

## 7. Redis 持久化：RDB、AOF 与混合持久化

### 7.1 对话中的学习转向

在理解 Redis 为什么快之后，提出了新的学习方向：

> 单线程这部分我觉得 OK 了，还需要一些时间消化。现在请给我讲下面的部分，就是持久化。进阶数据结构最不急，可以放到最后。

这个顺序是合理的。

因为前面刚讲过：

```text
Redis 快，是因为数据在内存里。
```

那么马上就会出现一个问题：

```text
数据都在内存里，Redis 重启或机器断电后怎么办？
```

这就是 Redis 持久化要解决的问题。

### 7.2 Redis 持久化解决的核心矛盾

Redis 的核心矛盾是：

```text
内存很快
但内存断电会丢
```

所以 Redis 需要在“快”和“不丢”之间做平衡。

Redis 提供两套主要持久化机制：

| 机制 | 一句话理解 | 文件 |
|---|---|---|
| RDB | 定期给内存做快照 | `dump.rdb` |
| AOF | 记录每一条写命令 | `appendonly.aof` |

它们也可以组合使用。

### 7.3 RDB：快照持久化

RDB 全称可以理解为 Redis Database Snapshot。

它做的事情是：

```text
在某个时间点，把 Redis 内存中的数据整体保存成一个二进制文件。
```

可以类比为拍照：

```text
内存中的数据 -> 拍一张照片 -> 保存为 dump.rdb
```

RDB 文件通常叫：

```text
dump.rdb
```

### 7.4 RDB 如何触发

RDB 有几种常见触发方式。

#### 手动触发

```bash
SAVE
BGSAVE
```

区别：

| 命令 | 行为 | 是否阻塞 |
|---|---|---|
| `SAVE` | 主线程直接保存 RDB | 阻塞 |
| `BGSAVE` | fork 子进程后台保存 | 主流程基本不阻塞 |

生产环境通常不建议直接使用 `SAVE`，因为它会阻塞 Redis 服务。

#### 配置触发

在 `redis.conf` 中可以配置：

```bash
save 900 1
save 300 10
save 60 10000
```

含义：

| 配置 | 含义 |
|---|---|
| `save 900 1` | 900 秒内至少有 1 次写入，就触发快照 |
| `save 300 10` | 300 秒内至少有 10 次写入，就触发快照 |
| `save 60 10000` | 60 秒内至少有 10000 次写入，就触发快照 |

### 7.5 BGSAVE 为什么不会长时间阻塞

`BGSAVE` 的关键是：

```text
fork + Copy-On-Write
```

流程如下：

```text
1. Redis 主进程 fork 出一个子进程。
2. 子进程负责把内存数据写成 RDB 文件。
3. 主进程继续处理客户端请求。
4. 如果主进程修改了某些内存页，操作系统再复制对应页。
```

这里的 Copy-On-Write 叫“写时复制”。

fork 子进程时，并不会立刻把全部内存复制一份。父子进程先共享同一份物理内存页。只有当父进程要修改某个内存页时，操作系统才真正复制那一页。

这带来两个结果：

- 子进程看到的是 fork 那一刻的数据快照。
- 主进程可以继续处理后续请求。

### 7.6 RDB 的优点

RDB 的优点：

- 文件紧凑。
- 二进制格式加载快。
- 适合备份。
- 适合灾备。
- 对主线程持续影响较小。

如果你想每天把 Redis 数据备份到远程存储，RDB 很适合。

### 7.7 RDB 的缺点

RDB 最大的问题是：

```text
可能丢数据。
```

例如：

```text
12:00 做了一次 RDB
12:05 Redis 宕机
```

那么 12:00 到 12:05 之间写入的数据，如果没有其他持久化机制，就会丢失。

RDB 丢多少数据，取决于快照频率。

快照越频繁：

- 数据丢得越少。
- fork 和写磁盘的压力越大。

快照越少：

- 性能影响越小。
- 宕机时可能丢更多。

这就是持久化里的典型权衡。

### 7.8 AOF：追加日志持久化

AOF 全称是 Append Only File。

它的思路不是“拍照”，而是“记账”。

每当 Redis 执行一条写命令，就把这条写命令追加到 AOF 文件中。

例如执行：

```bash
SET name Tom
SET age 18
INCR views
```

AOF 会记录这些命令。Redis 重启时，再把 AOF 文件中的命令从头到尾重放一遍，数据就恢复出来了。

### 7.9 AOF 的刷盘策略

AOF 写入文件后，还涉及一个问题：

```text
什么时候真正刷到磁盘？
```

Redis 提供三种策略：

```bash
appendfsync always
appendfsync everysec
appendfsync no
```

对比：

| 策略 | 含义 | 性能 | 数据安全 |
|---|---|---|---|
| `always` | 每条写命令都刷盘 | 最慢 | 最安全 |
| `everysec` | 每秒刷盘一次 | 折中 | 最多丢约 1 秒 |
| `no` | 交给操作系统决定 | 最快 | 可能丢更多 |

生产环境最常见的是：

```bash
appendfsync everysec
```

它在性能和数据安全之间取得了比较好的平衡。

### 7.10 AOF 为什么会越来越大

AOF 记录的是写命令，所以同一个 key 被多次修改时，历史命令都会存在。

例如：

```bash
SET counter 1
INCR counter
INCR counter
INCR counter
```

最终结果只是：

```text
counter = 4
```

但 AOF 文件中可能记录了多条命令。

如果系统长期运行，AOF 文件就会越来越大：

- 占磁盘空间。
- 重启恢复变慢。
- 文件管理成本提高。

### 7.11 AOF 重写

为了解决 AOF 文件膨胀，Redis 提供 AOF rewrite。

命令是：

```bash
BGREWRITEAOF
```

它的思路是：

```text
不再保留所有历史命令，而是基于当前内存状态生成一份最精简的新 AOF。
```

例如：

```bash
SET counter 1
INCR counter
INCR counter
INCR counter
```

可以重写成：

```bash
SET counter 4
```

AOF 重写同样通常由后台子进程完成，避免长时间阻塞主线程。

### 7.12 AOF 的优缺点

AOF 的优点：

- 数据更安全。
- 配置 `everysec` 时通常最多丢 1 秒。
- 文件记录的是写操作，逻辑上容易理解。

AOF 的缺点：

- 文件通常比 RDB 大。
- 恢复时需要重放命令，可能比 RDB 慢。
- 写入频繁时有额外 IO 压力。
- 需要重写机制控制文件大小。

### 7.13 RDB 和 AOF 对比

| 维度 | RDB | AOF |
|---|---|---|
| 核心思想 | 定期快照 | 追加写命令 |
| 文件 | `dump.rdb` | `appendonly.aof` |
| 数据安全 | 可能丢几分钟 | 通常最多丢约 1 秒 |
| 文件大小 | 较小 | 较大 |
| 恢复速度 | 较快 | 需要重放命令，通常较慢 |
| 适合场景 | 备份、灾备 | 数据安全要求更高 |
| 性能影响 | fork 时有压力 | 持续追加写入 |

### 7.14 生产环境怎么选

常见建议是：

```text
RDB 和 AOF 都开。
```

示例配置：

```bash
save 900 1
save 300 10
save 60 10000

appendonly yes
appendfsync everysec
```

这样：

- RDB 用于快速恢复和备份。
- AOF 用于减少数据丢失。

Redis 重启恢复时，如果同时存在 AOF 和 RDB，通常优先使用 AOF，因为 AOF 数据更完整。

### 7.15 混合持久化

Redis 4.0 之后支持混合持久化：

```bash
aof-use-rdb-preamble yes
```

混合持久化的 AOF 文件结构可以理解为：

```text
[RDB 格式的全量快照] + [快照之后的 AOF 增量命令]
```

这样结合了两者优点：

- 前半部分用 RDB，加载快。
- 后半部分用 AOF，减少数据丢失。

可以理解为：

```text
RDB 负责恢复速度。
AOF 负责数据完整。
混合持久化兼顾两者。
```

### 7.16 本节总结

Redis 持久化可以这样记：

```text
RDB 像拍照：
恢复快，文件小，但可能丢最近一段时间的数据。

AOF 像记账：
数据更完整，但文件大，恢复要重放命令。

混合持久化：
先用 RDB 快速恢复大部分数据，再用 AOF 补齐增量。
```

---

## 8. dump.rdb 中 dump 的含义

### 8.1 对话中的问题

讲到 RDB 文件时，继续追问：

> `dump.rdb` 这里的 `dump` 是什么意思？你刚才说它是个二进制文件。

这是一个很好的词源问题。理解这些术语能帮助我们理解很多系统工具的命名。

### 8.2 dump 的本义

`dump` 在英文里有“倾倒、倒出来”的意思。

在计算机领域，它通常表示：

```text
把内存中或系统中的数据转储到某个文件里。
```

常见例子：

| 术语 | 含义 |
|---|---|
| memory dump | 把内存内容导出 |
| core dump | 程序崩溃时把进程状态转储出来 |
| heap dump | 把堆内存导出，用于分析 |
| mysqldump | 把 MySQL 数据导出成 SQL 文件 |
| dump.rdb | 把 Redis 内存数据导出成 RDB 文件 |

所以 `dump.rdb` 可以理解为：

```text
dump = 转储出来的数据
rdb  = Redis Database 格式
```

### 8.3 为什么 dump.rdb 是二进制文件

RDB 文件不是给人直接阅读的。

它的目标是：

- 尽量紧凑。
- 加载速度快。
- 保存 Redis 内部数据结构信息。

所以它使用 Redis 自己定义的二进制格式。

你用文本编辑器打开 `dump.rdb`，看到乱码是正常的。

如果想查看 RDB 内容，需要使用专门工具，而不是把它当普通文本文件看。

### 8.4 dump 的理解方式

可以这样记：

```text
Redis 内存里有一份活的数据。
RDB 持久化就是把这份活的数据“倒出来”，保存到磁盘。
这个倒出来的文件，就叫 dump.rdb。
```

---

## 9. 过期策略与内存淘汰

### 9.1 对话中的学习安排

在持久化之后，继续按照约定的 ABCD 顺序推进：

```text
A. 过期策略 + 内存淘汰
B. Redis 常见使用场景
C. 高可用架构
D. 进阶数据结构
```

这一章对应 A。

Redis 是内存数据库，内存有限，所以必须回答两个问题：

```text
1. key 设置过期时间后，到期了怎么删除？
2. 内存满了之后，新数据写不进去怎么办？
```

### 9.2 key 过期是不是到点立刻删除

不是。

如果执行：

```bash
SET session:abc user1001 EX 60
```

这表示 key 60 秒后过期。

但 Redis 不会在第 60 秒那一瞬间精准删除它。

原因很简单：

```text
如果每个 key 到点都要精准触发删除，Redis 要维护大量定时器。
key 很多时，管理定时器本身就是巨大成本。
```

Redis 使用的是两种策略配合：

- 惰性删除。
- 定期删除。

### 9.3 惰性删除

惰性删除的意思是：

```text
key 到期后不立即主动删除。
等下次访问这个 key 时，Redis 检查发现它过期了，再删除并返回空。
```

示例：

```text
1. session:abc 已经过期。
2. 客户端执行 GET session:abc。
3. Redis 检查过期时间。
4. 发现过期，删除 key。
5. 返回 nil。
```

优点：

- 对 CPU 友好。
- 不需要主动扫描大量 key。
- 只在访问时检查，成本低。

缺点：

- 如果一个过期 key 永远没人访问，它可能一直占着内存。

所以惰性删除不能单独解决问题。

### 9.4 定期删除

定期删除的意思是：

```text
Redis 周期性运行清理任务，随机抽取一批设置了过期时间的 key，检查并删除其中已经过期的 key。
```

对话里提到的简化逻辑是：

```text
每次清理任务：
1. 从设置了过期时间的 key 中随机抽一批。
2. 删除其中已经过期的 key。
3. 如果过期比例较高，说明过期 key 很多，就继续清理一轮。
4. 如果过期比例不高，或者清理时间达到限制，就停止。
```

这个机制的目标不是一次性清干净，而是：

```text
用可控成本逐步减少过期 key 堆积。
```

### 9.5 为什么不全量扫描

后来提出了一个非常关键的问题：

> 什么叫每秒跑 10 次任务，每次只随机抽？为什么不是全量？

根本原因是：

```text
Redis 核心命令执行是单线程。
全量扫描会阻塞其他请求。
```

假设 Redis 里有 1000 万个设置了过期时间的 key。

如果每次清理都全量扫描：

```text
遍历 1000 万个 key
检查每个 key 是否过期
删除过期 key
```

这个过程可能消耗几百毫秒甚至几秒。

在这段时间内：

```text
GET、SET、INCR 等正常请求都要排队等待。
```

这对于 Redis 这种低延迟系统是不可接受的。

### 9.6 随机抽样的设计思想

Redis 选择的是：

```text
少量多次 + 随机抽样 + 时间限制
```

这是一种用概率换性能的设计。

对比：

| 方式 | 优点 | 缺点 |
|---|---|---|
| 全量扫描 | 清理彻底 | 容易阻塞 Redis |
| 随机抽样 | 每次成本很低 | 不保证立刻清干净 |

Redis 更看重整体服务的低延迟，所以选择随机抽样。

过期 key 的删除由两部分共同保证：

```text
惰性删除：访问时一定能发现过期。
定期删除：没人访问的过期 key 也会逐步被清理。
```

### 9.7 内存满了怎么办

即使有过期删除，Redis 内存仍然可能满。

例如：

- 很多 key 没有设置过期时间。
- 业务写入速度太快。
- 缓存数据比预估大。
- 大 key 没有控制好。

这时 Redis 需要决定：

```text
要不要淘汰旧数据？
如果淘汰，淘汰谁？
如果不淘汰，怎么处理新写入？
```

这由 `maxmemory-policy` 配置决定。

示例：

```bash
maxmemory 4gb
maxmemory-policy allkeys-lru
```

### 9.8 Redis 的 8 种常见淘汰策略

| 策略 | 拆解 | 含义 | 适用场景 |
|---|---|---|---|
| `allkeys-lru` | all keys + LRU | 从所有 key 中淘汰最近最少使用的 | 缓存首选 |
| `volatile-lru` | volatile + LRU | 只从设置了过期时间的 key 中淘汰最近最少使用的 | 想保护永久 key |
| `allkeys-lfu` | all keys + LFU | 从所有 key 中淘汰使用频率最低的 | 比 LRU 更关注长期频率 |
| `volatile-lfu` | volatile + LFU | 只从设置了过期时间的 key 中淘汰使用频率最低的 | 混合缓存场景 |
| `allkeys-random` | all keys + random | 从所有 key 中随机淘汰 | 访问规律不明显 |
| `volatile-random` | volatile + random | 从设置了过期时间的 key 中随机淘汰 | 特殊场景 |
| `volatile-ttl` | volatile + TTL | 淘汰剩余存活时间最短的 key | 希望优先淘汰快过期数据 |
| `noeviction` | no eviction | 不淘汰，内存满时写入报错 | 不允许 Redis 自行丢数据 |

### 9.9 英文缩写完整解释

对话里还特别要求把英文缩写写全，这里整理如下：

| 缩写或词 | 全称 | 含义 |
|---|---|---|
| LRU | Least Recently Used | 最近最少使用，最久没被访问的先淘汰 |
| LFU | Least Frequently Used | 最不经常使用，访问频率最低的先淘汰 |
| TTL | Time To Live | 剩余存活时间 |
| volatile | volatile keys | 在 Redis 策略里指设置了过期时间的 key |
| allkeys | all keys | 所有 key，不管是否设置过期时间 |
| eviction | eviction | 驱逐、淘汰 |
| noeviction | no eviction | 不驱逐、不淘汰 |

### 9.10 LRU 和 LFU 的区别

LRU 看的是“最近有没有用过”：

```text
很久没访问 -> 淘汰
```

LFU 看的是“总体使用频率高不高”：

```text
访问次数少 -> 淘汰
```

例子：

```text
key A：历史上访问了 100000 次，但最近 10 分钟没访问。
key B：历史上只访问过 2 次，但刚刚被访问了一次。
```

LRU 可能更保护 key B，因为它刚被访问。

LFU 可能更保护 key A，因为它长期看更热门。

缓存系统里，如果热点比较稳定，LFU 往往更合理。如果热点变化很快，LRU 也可能更合适。

### 9.11 实际怎么选

常见选择：

```text
纯缓存场景：
优先 allkeys-lru 或 allkeys-lfu。

有些 key 不希望被淘汰：
可以考虑 volatile-lru 或 volatile-lfu，并只给可淘汰 key 设置过期时间。

不允许 Redis 自动丢数据：
使用 noeviction，让写入失败暴露问题。
```

很多业务里，如果 Redis 主要当缓存使用：

```bash
maxmemory-policy allkeys-lru
```

是非常常见的选择。

如果业务热点更稳定，并且 Redis 版本支持 LFU，可以考虑：

```bash
maxmemory-policy allkeys-lfu
```

### 9.12 过期删除和内存淘汰的关系

这两个机制经常被混淆。

它们解决的问题不同：

| 机制 | 解决什么 |
|---|---|
| 过期删除 | key 到期后如何清理 |
| 内存淘汰 | 内存满了之后如何腾空间 |

可以这样理解：

```text
过期删除是日常清理。
内存淘汰是内存压力下的应急选择。
```

完整流程：

```text
key 到期
  |
  +-- 惰性删除：访问时删
  |
  +-- 定期删除：后台抽样删

内存仍然满
  |
  +-- 根据 maxmemory-policy 淘汰 key 或拒绝写入
```

---

## 10. Redis 常见使用场景

### 10.1 为什么要学使用场景

前面学习了：

- Redis 的来源。
- Redis 的数据结构。
- Redis 为什么快。
- Redis 如何持久化。
- Redis 如何管理过期和内存。

但真正用 Redis 时，最常见的问题通常是：

```text
这个业务场景该用 Redis 吗？
如果用，应该用哪种数据结构？
要注意哪些坑？
```

这一章把前面学的内容放到实际场景里。

### 10.2 场景一：缓存

缓存是 Redis 最常见的用途。

典型流程：

```text
请求进来
  |
  v
先查 Redis
  |
  +-- 命中：直接返回
  |
  +-- 未命中：查数据库 -> 写入 Redis -> 返回
```

伪代码：

```text
value = redis.get(key)
if value != nil:
    return value

value = db.query(...)
redis.set(key, value, ex=3600)
return value
```

缓存的价值是：

- 降低数据库压力。
- 降低响应延迟。
- 把高频读请求挡在内存层。

#### 缓存穿透

缓存穿透指：

```text
请求查询一个数据库里也不存在的数据。
Redis 没有。
数据库也没有。
下一次请求还会继续打到数据库。
```

例如恶意请求大量不存在的用户 ID：

```text
user:-1
user:-2
user:999999999999
```

解决思路：

- 缓存空值。
- 使用布隆过滤器。
- 参数校验，拦截明显非法请求。

缓存空值示例：

```text
数据库查不到 user:1001
Redis 写入 user:1001 -> 空标记，过期时间设置短一些
```

#### 缓存击穿

缓存击穿指：

```text
某个热点 key 突然过期。
大量请求同时访问这个 key。
请求一起打到数据库。
```

解决思路：

- 热点 key 不设置过期时间，后台异步刷新。
- 使用互斥锁，只允许一个请求回源数据库。
- 提前续期。

#### 缓存雪崩

缓存雪崩指：

```text
大量 key 在同一时间过期。
数据库瞬间承受大量回源请求。
```

解决思路：

- 给过期时间加随机值。
- 热点数据分批过期。
- 多级缓存。
- 限流和降级。

例如：

```text
基础过期时间 3600 秒
实际过期时间 = 3600 + random(0, 600)
```

这样可以避免大量 key 同时失效。

### 10.3 场景二：分布式锁

分布式锁解决的问题是：

```text
多个服务实例同时操作同一个资源，如何保证互斥？
```

例如：

- 防止同一个订单被重复支付。
- 防止多个任务调度器重复执行同一个任务。
- 防止库存扣减并发冲突。

Redis 加锁常见写法：

```bash
SET lock:order:123 "uuid-xxx" NX EX 30
```

含义：

| 参数 | 含义 |
|---|---|
| `NX` | key 不存在时才设置，保证互斥 |
| `EX 30` | 30 秒后自动过期，防止死锁 |
| `uuid-xxx` | 锁持有者标识，用于安全解锁 |

为什么 value 要放 uuid？

因为释放锁时要确认：

```text
只有锁的持有者才能释放锁。
```

错误解锁场景：

```text
1. A 获取锁，业务执行太久，锁过期。
2. B 获取了同一把锁。
3. A 执行完，直接 DEL lock。
4. 结果 A 删除了 B 的锁。
```

所以解锁时要先判断 value：

```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
```

必须用 Lua 脚本，是因为：

```text
GET 判断和 DEL 删除要作为一个原子操作执行。
```

### 10.4 场景三：计数器

Redis 非常适合做高并发计数。

例如文章阅读量：

```bash
INCR article:1001:views
```

点赞数：

```bash
INCR article:1001:likes
```

下载量：

```bash
INCR file:888:downloads
```

计数器适合 Redis 的原因：

- 单条命令原子。
- 内存操作快。
- 写入频率高也能承受。

### 10.5 场景四：限流

简单限流可以用 Redis 计数器实现。

例如限制用户每秒最多请求 10 次：

```bash
INCR rate:user:1001
EXPIRE rate:user:1001 1
```

如果 `INCR` 返回值大于 10，就拒绝请求。

更严谨一点的逻辑是：

```text
count = INCR key
if count == 1:
    EXPIRE key 1
if count > 10:
    reject
else:
    allow
```

实际生产里要注意：

- `INCR` 和 `EXPIRE` 最好用 Lua 保证原子性。
- 简单计数器是固定窗口限流，边界处可能有突刺。
- 更精细的限流可以用滑动窗口、令牌桶、漏桶等算法。

### 10.6 场景五：排行榜

排行榜是 ZSet 的经典场景。

游戏积分榜：

```bash
ZINCRBY game:rank 10 "user:1001"
ZREVRANGE game:rank 0 99 WITHSCORES
ZREVRANK game:rank "user:1001"
```

热搜榜：

```bash
ZINCRBY hotsearch:board 1 "Redis"
ZREVRANGE hotsearch:board 0 49 WITHSCORES
```

销量榜：

```bash
ZINCRBY product:sales:rank 1 "sku:888"
```

ZSet 的优势是：

- 写入时自动维护 score。
- 查询 Top N 高效。
- 查询某个成员排名方便。
- 分数可以是业务热度、积分、时间戳等。

### 10.7 场景六：Session 存储

传统单机应用可以把 Session 放在本机内存。

但多实例部署时会有问题：

```text
用户第一次请求打到服务器 A。
Session 存在 A。
第二次请求打到服务器 B。
B 找不到 Session。
```

解决方案之一是把 Session 放到 Redis。

示例：

```bash
HSET session:token-abc userId 1001 role admin loginTime 1715200000
EXPIRE session:token-abc 3600
```

好处：

- 多台应用服务器共享 Session。
- 应用服务器可以无状态部署。
- Session 自然支持过期。

### 10.8 场景七：轻量级消息队列

简单队列可以用 List：

生产者：

```bash
LPUSH task_queue '{"taskId":1,"type":"email"}'
```

消费者：

```bash
BRPOP task_queue 0
```

这种方式简单好用，但能力有限：

- 缺少严格 ACK。
- 消费失败处理要自己实现。
- 消费者组能力弱。
- 消息回溯不方便。

如果要更可靠，可以使用 Redis Stream。

如果是重型消息系统，建议选择 Kafka、RocketMQ、RabbitMQ 等专业 MQ。

### 10.9 场景选择速查表

| 场景 | 推荐结构 | 核心命令 |
|---|---|---|
| 缓存对象 | String / Hash | `GET` / `SET` / `HGET` / `HSET` |
| 阅读量 | String | `INCR` |
| 用户信息 | Hash | `HSET` / `HGETALL` |
| 标签 | Set | `SADD` / `SMEMBERS` |
| 共同好友 | Set | `SINTER` |
| 排行榜 | ZSet | `ZINCRBY` / `ZREVRANGE` |
| 最新 N 条 | List | `LPUSH` / `LTRIM` |
| 简单队列 | List | `LPUSH` / `BRPOP` |
| Session | Hash / String | `HSET` / `EXPIRE` |
| 分布式锁 | String | `SET NX EX` |
| 签到 | Bitmap | `SETBIT` / `BITCOUNT` |
| UV 估算 | HyperLogLog | `PFADD` / `PFCOUNT` |
| 消费者组消息 | Stream | `XADD` / `XREADGROUP` |

---

## 11. Redis 高可用架构：主从、哨兵、Cluster

### 11.1 为什么需要高可用架构

单台 Redis 有两个明显问题：

```text
1. 如果这台 Redis 挂了，服务怎么办？
2. 如果一台机器内存不够，数据怎么放？
```

所以 Redis 的生产架构通常会从单机演进到：

```text
主从复制 -> 哨兵 -> Redis Cluster
```

### 11.2 主从复制

主从复制的结构：

```text
        Master
          |
    +-----+-----+
    |     |     |
  Slave Slave Slave
```

Master 负责写，Slave 从 Master 复制数据。

主从复制的作用：

- 数据冗余。
- 读写分离。
- 为故障切换提供基础。

常见模式：

```text
写请求 -> Master
读请求 -> Master 或 Slave
```

主从复制的问题：

```text
如果 Master 挂了，需要有人把某个 Slave 提升为新 Master。
```

如果人工操作，就不够高可用。

### 11.3 哨兵 Sentinel

Sentinel 解决的是自动故障转移。

结构：

```text
Sentinel 1   Sentinel 2   Sentinel 3
     \          |          /
      \         |         /
            Master
              |
          Slave 节点
```

Sentinel 做的事：

| 功能 | 说明 |
|---|---|
| 监控 | 定期检查 Master 和 Slave 是否存活 |
| 故障判断 | 多个 Sentinel 共同判断 Master 是否下线 |
| 自动切换 | 选择一个 Slave 提升为新 Master |
| 通知客户端 | 告诉客户端新的 Master 地址 |

Sentinel 的核心价值是：

```text
单机 Redis 挂了之后，不需要人工手动切换。
```

适合场景：

- 单机容量够用。
- 需要高可用。
- 不需要分片。

### 11.4 Redis Cluster

当一台机器放不下全部数据时，就需要分片。

Redis Cluster 的核心思想是：

```text
把所有 key 分散到多个节点。
```

Redis Cluster 使用 16384 个 slot。

流程：

```text
key -> hash -> slot -> 对应节点
```

示例：

```text
Node 1: slot 0 - 5460
Node 2: slot 5461 - 10922
Node 3: slot 10923 - 16383
```

某个 key 经过 hash 之后落到 slot 8000，就由负责 slot 8000 的节点处理。

### 11.5 Cluster 的能力

Redis Cluster 提供：

- 数据分片。
- 横向扩容。
- 自动故障转移。
- 多 Master 架构。
- 每个 Master 可以有 Slave。

示意：

```text
Master A -> Slave A1
Master B -> Slave B1
Master C -> Slave C1
```

当某个 Master 挂了，它的 Slave 可以被提升。

### 11.6 主从、哨兵、Cluster 的关系

可以这样记：

```text
主从复制：
解决数据冗余和读扩展。

哨兵：
在主从基础上解决自动故障转移。

Cluster：
解决数据分片和大规模容量问题，同时也支持高可用。
```

对比：

| 架构 | 解决什么 | 适合什么场景 |
|---|---|---|
| 主从复制 | 数据复制、读扩展 | 简单读写分离 |
| Sentinel | 自动故障转移 | 单机容量够，但要求高可用 |
| Cluster | 分片 + 高可用 | 数据量大、并发高、大规模生产 |

### 11.7 生产选型建议

简单理解：

```text
开发环境：
单机 Redis 即可。

中小型业务：
主从 + Sentinel。

大规模业务：
Redis Cluster。
```

但真正选型还要看：

- 数据量。
- QPS。
- 是否能接受短暂故障。
- 运维复杂度。
- 客户端是否支持 Cluster。
- 是否需要多 key 跨 slot 操作。

---

## 12. Redis 进阶数据结构

### 12.1 为什么进阶结构放到最后

进阶结构不是因为不重要，而是因为它们更偏专用场景。

先掌握：

- String
- List
- Hash
- Set
- ZSet
- 持久化
- 过期淘汰
- 使用场景
- 高可用

再学进阶结构，会更容易理解它们为什么存在。

### 12.2 Bitmap

Bitmap 本质上不是一种全新的独立类型，它通常基于 String 的位操作实现。

可以把它理解为：

```text
一长串 bit，每个位置只能是 0 或 1。
```

典型场景：签到。

假设用户 1001 在某月第 5 天签到：

```bash
SETBIT sign:1001:202605 4 1
```

查看第 5 天是否签到：

```bash
GETBIT sign:1001:202605 4
```

统计本月签到天数：

```bash
BITCOUNT sign:1001:202605
```

Bitmap 的优势是省内存。

一年 365 天签到，只需要：

```text
365 bit ≈ 46 bytes
```

这比用 Set 或 Hash 存每一天都更节省。

适合：

- 签到。
- 活跃天数。
- 用户在线状态。
- 布隆过滤器底层位数组。

### 12.3 HyperLogLog

HyperLogLog 用于基数估算。

基数指的是：

```text
去重后的元素数量。
```

典型问题：

```text
统计网站 UV，也就是独立访客数。
```

如果用 Set 存每个用户 ID：

```bash
SADD page:home:uv user1
SADD page:home:uv user2
SADD page:home:uv user3
```

数据量巨大时会占用很多内存。

HyperLogLog 的特点是：

```text
用很小的固定内存估算基数。
```

示例：

```bash
PFADD page:home:uv "user1" "user2" "user3"
PFADD page:home:uv "user1"
PFCOUNT page:home:uv
```

它适合：

- UV 统计。
- 大规模去重计数。
- 可以接受少量误差的统计场景。

不适合：

- 必须精确计数。
- 需要知道具体有哪些用户。

### 12.4 Stream

Stream 是 Redis 5.0 引入的消息流结构。

它比 List 更适合做可靠消息队列。

Stream 支持：

- 消息 ID。
- 消费者组。
- ACK 确认。
- 消息回溯。
- 多消费者协作。

生产消息：

```bash
XADD mystream * name "Tom" action "login"
```

创建消费者组：

```bash
XGROUP CREATE mystream g1 0 MKSTREAM
```

消费者组读取：

```bash
XREADGROUP GROUP g1 consumer1 COUNT 1 BLOCK 0 STREAMS mystream >
```

确认消息：

```bash
XACK mystream g1 1700000000000-0
```

Stream 适合：

- 轻量事件流。
- 需要消费者组的队列。
- 不想引入 Kafka 但又需要比 List 更强的消息能力。

但如果业务是高吞吐日志流、复杂消息治理、大规模消息堆积，Kafka、RocketMQ 等仍然更专业。

### 12.5 三个进阶结构对比

| 结构 | 解决什么问题 | 关键词 |
|---|---|---|
| Bitmap | 大规模布尔状态记录 | 省内存、0/1 |
| HyperLogLog | 大规模去重计数估算 | UV、基数、估算 |
| Stream | 消息流和消费者组 | ACK、回溯、消费者组 |

---

## 13. 学习路线总结

### 13.1 本次对话完整学习路径

这次 Redis 学习对话的路径非常清晰：

```text
1. Redis 为什么诞生
2. Redis 是什么
3. Redis 支持哪些核心数据结构
4. 热搜榜为什么用 ZSet + ZINCRBY
5. Redis 为什么快
6. 单线程和 IO 多路复用到底怎么协作
7. Redis 6.0 多线程 IO 的边界
8. Redis 怎么持久化
9. dump.rdb 的 dump 是什么意思
10. key 过期后怎么删除
11. 为什么定期删除不全量扫描
12. 内存满了怎么淘汰
13. 常见使用场景
14. 高可用架构
15. 进阶数据结构
```

这条路线的好处是：

```text
先理解 Redis 为什么出现。
再理解 Redis 能表达什么数据。
再理解 Redis 为什么快。
再理解 Redis 怎么保证可用、可靠和可管理。
最后再扩展到生产使用和进阶结构。
```

### 13.2 Redis 的核心认知

如果只记几句话，可以记下面这些：

```text
Redis 不是简单缓存，而是网络化的内存数据结构服务器。
```

```text
Redis 的 key 通常是字符串，value 可以是多种数据结构。
```

```text
String 做简单值和计数器，Hash 做对象，List 做队列，Set 做去重，ZSet 做排行榜。
```

```text
Redis 快，是因为内存、单线程命令执行、IO 多路复用共同作用。
```

```text
Redis 单线程主要指核心命令执行单线程，不等于整个进程永远只有一个线程。
```

```text
RDB 像拍照，AOF 像记账，混合持久化兼顾恢复速度和数据完整。
```

```text
过期删除解决 key 到期问题，内存淘汰解决内存满的问题。
```

```text
生产架构从主从复制，到 Sentinel，再到 Redis Cluster。
```

### 13.3 面试和开发中最容易被追问的问题

#### Redis 为什么快

答题要点：

- 基于内存。
- 单线程命令执行，避免锁竞争。
- IO 多路复用处理高并发连接。
- 数据结构设计高效。

补充边界：

- 单线程怕慢命令。
- 大 key、全量扫描会阻塞。
- Redis 6.0 后多线程主要用于网络 IO，不是多线程执行命令。

#### Redis 单线程为什么还能高并发

答题要点：

- 高并发连接不等于高并发执行命令。
- epoll 管理大量 socket。
- 哪些连接就绪，Redis 就处理哪些。
- 命令执行仍然串行，因此原子性好。

#### RDB 和 AOF 区别

答题要点：

- RDB 是快照，恢复快但可能丢数据。
- AOF 是追加日志，数据更完整但文件大、恢复可能慢。
- 生产常用 AOF everysec，并结合 RDB。
- Redis 4.0 后可用混合持久化。

#### Redis key 过期后怎么删

答题要点：

- 惰性删除：访问时发现过期再删。
- 定期删除：周期性随机抽样清理。
- 不全量扫描，因为 Redis 单线程，全量扫描会阻塞。

#### Redis 内存满了怎么办

答题要点：

- 设置 `maxmemory`。
- 设置 `maxmemory-policy`。
- 缓存场景常用 `allkeys-lru` 或 `allkeys-lfu`。
- 不允许丢数据时用 `noeviction`。

#### 分布式锁怎么做

答题要点：

- `SET key value NX EX seconds`。
- value 用唯一标识。
- 解锁时必须判断 value。
- 判断和删除要用 Lua 保证原子性。
- 要注意锁超时、业务执行过长、锁续期等问题。

### 13.4 最终全景图

```text
Redis
|
+-- 背景
|   +-- 为实时分析、高频写入、排行榜等场景而生
|
+-- 本质
|   +-- 网络化的内存数据结构服务器
|
+-- 核心数据结构
|   +-- String
|   +-- List
|   +-- Hash
|   +-- Set
|   +-- ZSet
|
+-- 性能原理
|   +-- 内存操作
|   +-- 单线程命令执行
|   +-- IO 多路复用
|   +-- Redis 6.0 多线程 IO
|
+-- 持久化
|   +-- RDB
|   +-- AOF
|   +-- 混合持久化
|
+-- 内存管理
|   +-- 惰性删除
|   +-- 定期删除
|   +-- LRU / LFU / TTL / noeviction
|
+-- 使用场景
|   +-- 缓存
|   +-- 分布式锁
|   +-- 计数器
|   +-- 限流
|   +-- 排行榜
|   +-- Session
|   +-- 消息队列
|
+-- 高可用
|   +-- 主从复制
|   +-- Sentinel
|   +-- Cluster
|
+-- 进阶结构
    +-- Bitmap
    +-- HyperLogLog
    +-- Stream
```

### 13.5 继续深入的方向

如果这篇作为 Redis 入门到核心原理的博客，后续可以继续拆成专题：

- Redis 缓存穿透、击穿、雪崩完整方案。
- Redis 分布式锁和 Redlock 争议。
- Redis Cluster slot 迁移原理。
- Redis 大 key、热 key 排查。
- Redis Lua 脚本实战。
- Redis Stream 消费者组可靠消费。
- Redis 与 MySQL 数据一致性。
- Redis 性能压测和慢查询分析。

这些属于进阶专题。当前这篇已经覆盖 Redis 日常开发、面试和入门架构理解的主干。

