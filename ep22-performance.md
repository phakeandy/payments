# EP22 讲义：Performance（先测量，再动手）

- **视频** `17:24:50 – 18:13:52`（49 分）｜分支 `ep22` ｜ diff：`+345 / -27`（28 个文件）
- **转录** `media/ep22.txt`（184 句，5,695 词）
- 时间戳是视频绝对时间（起点正好是 EP21 的终点 `17:24:50`）
- 转录首行 `[17:24:51]`，末行 `[18:13:54]`——那最后一句是结尾口播，比 `tools/episodes.tsv` 的收尾晚 2 秒，本文一律不引用它。**引用的每一条都落在 `17:24:50 – 18:13:52` 之内。**

一句话：**这一集没有一行"优化"，只有一条纪律——同一个脚本、同一份数据、一次只改一个地方，然后把数字（包括没动的那些）写下来。**

> 全集最反直觉的一句出现在最后：**"a system that's fast enough, is a result, not a failure to find something"**。性能工作做对了，最常见的结局是"大部分数字没变"。

---

## 0. 读转录前先看这张表

这一集的 whisper 失真集中在**工具名**和**端口号**上。**引用一律逐字保留原样，译文按真实含义写。**

| 转录里的样子 | 实际是 | 出现处 |
|---|---|---|
| `on-life services` | on **live** services | `[17:25:14]` |
| `the Alox profile` | the **allocs** profile | `[17:35:14]` |
| `i slash all bound` | **I/O bound** | `[17:39:29]` |
| `bench start` | `benchstat` | `[17:25:14]`、`[17:46:47]` |
| `oven check` | `govulncheck` | `[17:46:47]` |
| `pg start statements` | `pg_stat_statements` | `[17:48:05]` 起 |
| `mac` / `marks` / `dot macs` | **mux** / `DefaultServeMux` | `[17:36:06]` 起 |
| `Andrea serves the profiler` | **and it serves** the profiler | `[17:36:06]` |
| `upstools` / `opstools` | **ops** tools | `[17:36:06]`、`[17:40:29]` |
| `the set element account` | the **settlement** account | `[17:57:04]` |
| `lit t-rays law` | **Little's law** | `[18:00:13]` |
| `puller` / `pull`（讲连接时） | **pooler** / pool | `[18:00:45]`、`[18:05:48]` |
| `max cons` | `max_conns` | `[18:00:13]` |
| `a choir returns` | **acquire** returns | `[18:02:30]` |
| `debuffer` | **the buffer** | `[17:44:53]` |
| `49 kilobytes are located` | 49 kilobytes **allocated** | `[17:44:53]` |
| `benchname for allocations` | `-benchmem` | `[17:44:21]` |
| `dash count six` / `dash run` / `dash short` | `-count 6` / `go test -run` / `-short` | `[17:44:36]` 起 |
| `dash cp profile` | `-cpuprofile` | `[17:45:26]` |
| `created ad` | `created_at` | `[17:54:06]` |
| `diversion dirty` | 迁移的 **version** dirty | `[17:55:46]` |
| `golang migrate` | **golang-migrate** | `[17:55:28]` |
| `pyroscope or parka` | Pyroscope or **Parca** | `[17:40:29]` |
| `gross garbage collector` | **Go's** garbage collector | `[17:42:42]` |
| `on 1991` / `1988` | **9091**（wallet 内网） / **9088**（gateway 内网） | `[17:37:03]`、`[17:37:34]` |

⚠️ 还有一处**整句串行**，比术语错更误导：

> `[17:26:08]` p95, p99, and the throughput, **a hypothesis, written down** in one way more than any other, changing things because they look slow, code before any code changes, this is slow,

**译文**：p95、p99 和吞吐量。**一个假设，必须在改任何代码之前写下来**："这里慢，是因为那个。"（转录把上一句的"changing things because they look slow"重复灌进来了。）

💡 照字面读这句话完全不通，但**"hypothesis before code"这个顺序**被后面每一次实验反复执行了：写假设 → 改一处 → 跑同一份脚本。**这一集的方法论只有这一条，其余都是它的应用。**

---

## 1. 方法：五个词

> `[17:25:01]` Today, we make it faster, and we do it the only way that works, by **measuring first, and measuring again after**. Performance.

**译文**：今天我们让它变快，**用唯一行得通的办法：先测量，改完再测一次**。性能。

> `[17:25:40]` Performance work goes wrong in one way more than any other, **changing things because they look slow**, code that looks slow usually isn't where the time goes,

**译文**：性能工作出错的方式里，**最常见的一种是"因为它看起来慢就去改它"**。看起来慢的代码，通常不是时间花掉的地方。

> `[17:25:56]` and **the real culprit is somewhere nobody looked**. So, a method, a baseline, the same script, the same rates, the same data, every time, and we write down the median,

**译文**：**真正的凶手在没人看的地方。** 所以要有方法：基线、**同一个脚本、同样的速率、同样的数据，每次都是**。然后记下中位数……

| 步骤 | 具体做什么 | 这一集对应的操作 |
|---|---|---|
| 1. 基线 | 同一脚本、同速率、同数据，记 p50/p95/p99/吞吐 | k6 + 两年历史数据 |
| 2. 假设 | **改代码之前**写下来："这里慢，因为那个" | "32 KB 每请求"、"ORDER BY id 骗了 planner" |
| 3. 一次一处 | 改两处，你永远不知道哪处有效、哪处悄悄变坏 | BufferPool 单独改；索引单独加 |
| 4. 再跑同一跑 | 数字不理想也照记 | 最后那一段"p99 反而变差" |

> `[17:26:21]` because of that, it keeps us honest, when the numbers come back, **one change at a time**, make two, and you'll never know which one helped, or which one quietly hurt. Then the same run again,

**译文**：它让我们保持诚实：数字回来的时候，**一次只改一处。改两处，你就永远不知道哪一处帮了忙、哪一处悄悄伤了。** 然后再跑同一份负载。

> `[17:26:36]` and **we keep the numbers**, even when they say it didn't help.

**译文**：而且**我们把数字留着，即使它说"没帮上忙"。**

💡 "keep the numbers even when they say it didn't help" 是这一集和绝大多数性能教程的分水岭。**教程只展示成功的优化；工程要记录失败的优化**——因为"这里试过了，没用"本身是一条结论，能阻止下一个人重试。

### 1.1 这台笔记本上的数字，只能和它自己比

> `[17:26:41]` The same data, and an editor, next to them, **a few milliseconds, at p99, between two runs, is weder**. Our numbers are for comparing runs on this laptop with each other,

**译文**：同一份数据，旁边放个编辑器（记笔记）。**两次 run 之间 p99 差几毫秒，那是天气。** 我们的数字**只用于这台笔记本上 run 与 run 之间的互相比**……

💡 这一段给了两个"不许"：**不许跨机器比**、**不许外推容量**。第一条是统计学问题（不同 CPU、不同后台进程），第二条是系统问题（数据量、并发、网络拓扑全都不同）。**唯一合法的比较是"同一台机器、同一份数据、同一个脚本，改前 vs 改后"。**

### 1.2 p99 是"某个人"，平均值不是

> `[17:27:11]` **a p99 is somebody every few seconds, an average brings them all into a number nobody actually experienced**, entails add-up, one payment crosses the gateway, the transfer service and the wallet,

**译文**：**p99 是"每隔几秒就有一个人"的真实体验；平均值把所有人揉进一个谁都没真正经历过的数字。** 而一笔支付要穿过网关、transfer 服务和 wallet……

💡 这是"为什么 tail latency 要按服务拆开看"的最好说法：支付是**串行**的（网关 → transfer → wallet → Postgres），**三个服务各自的 p99 不会平均掉，只会叠加**。一次转账的延迟是这条链的和，而 p99 的那次转账，很可能三段都慢。

---

## 2. 先让负载测试说真话

### 2.1 open model 与 coordinated omission

> `[17:27:32]` Our K6 test uses an open model, **transfers arrive at a set rate**, however slowly we answer, the alternative, a fixed number of users in a loop, sends fewer requests exactly when we get slow,

**译文**：我们的 k6 测试用**开放模型**：转账以固定速率到达，**不管我们答得多慢**。另一种做法是固定数量的用户在循环里发——**它恰好在我们变慢的时候发得更少**……

```
closed model（固定 VU 循环）：
  变慢 → 每个 VU 的下一轮被推迟 → 发送速率下降 → 压力自动减小
  ⇒ 系统越糟，测出来的延迟越好看

open model（固定到达率）：
  变慢 → 请求照常到达 → 排队变长 → p99 如实上升
  ⇒ 系统越糟，数字越难看 ← 这才是你要的
```

💡 这一条比它看起来重要：**coordinated omission 会让一次"压力测试"变成一次"自我安慰"**。而它极难在结果里看出来——因为**测试没报错，只是压力悄悄少了**。判断方法只有一个：看**实际发出的请求数 / 计划发出的请求数**，而不是看 VU 数。

### 2.2 第一次跑：2774 笔里 2524 笔根本没动钱

> `[17:28:38]` or if p95 goes over 200 milliseconds, done 2774 transfers, none failed, a median of 4 milliseconds, p957, p9915, every threshold passed, that's fast, **suspiciously fast**, for a payment that crosses free services,

**译文**：……或者 p95 超过 200 毫秒。**跑完 2774 笔转账，零失败，中位数 4 毫秒，p95 是 7，p99 是 15。** 所有阈值通过。**这很快——快得可疑**，对一笔要穿过三个服务的支付来说。

> `[17:28:55]` **before trusting a number, check what the test actually did**, the transfer services database, transfers by state, 250 completed, and 2524 failed, the risk engine's decisions say why,

**译文**：**在相信一个数字之前，先看这个测试实际做了什么。** transfer 服务的数据库里按状态数：**250 笔完成，2524 笔失败**。风控引擎的决策记录说明了原因。

> `[17:29:26]` a cheap insert, and no money moving at all, and CI stayed green because **a denied transfer still gets its 202**, that's the most common way a load test lies,

**译文**：**一次廉价的插入，钱根本没动。** 而 **CI 一直是绿的，因为被拒绝的转账照样返回 202**。**这就是负载测试撒谎最常见的方式**……

```yaml
# docker-compose.yml
TRANSFER_RISK_MAX_COUNT: ${TRANSFER_RISK_MAX_COUNT:-5} # load tests need more: make loadtest-up
```

```make
# Makefile
loadtest-up:
	@GATEWAY_IP_LIMIT=1000 TRANSFER_RISK_MAX_COUNT=1000 docker compose --profile app up -d --build --wait
```

💡 两个数字，两条教训：

| 现象 | 原因 | 修法 |
|---|---|---|
| 负载测试的延迟"好得可疑" | 大部分请求在**风控就被拒**（一次廉价插入） | `TRANSFER_RISK_MAX_COUNT` 升到 1000 |
| k6 一开始注册就 429 | 50 个用户来自**同一个 IP** | `GATEWAY_IP_LIMIT` 升到 1000 |

**两个都是"测试环境的生产保护"**。而两条都是**通过配置解决**，不是通过删除保护解决——生产里的默认值一个字没动。**"测试专用配置"和"为了测试关掉保护"是两件完全不同的事。**

💡 注意 `make loadtest-up` 不是"跑测试"，是"**把系统调成可以跑测试的样子**"。**这是一个独立的、可复现的步骤**——因为它改的是环境，不是代码。

### 2.3 202 只是收据

> `[17:30:16]` and make sagas, because **a 202 is only a receipt**, what people feel is how long their money takes to arrive,

**译文**：然后是 `make sagas`，**因为 202 只是一张收据。人真正感觉到的是"钱多久到账"。**

```sql
-- loadtest/sagas.sql
SELECT state, count(*),
       round(percentile_cont(0.5) WITHIN GROUP (ORDER BY ms)) AS p50,
       round(percentile_cont(0.95) WITHIN GROUP (ORDER BY ms)) AS p95,
       round(percentile_cont(0.99) WITHIN GROUP (ORDER BY ms)) AS p99
FROM (SELECT state, 1000 * extract(epoch FROM updated_at - created_at) AS ms
      FROM transfers WHERE created_at > now() - interval '2 minutes') AS t
GROUP BY state;
```

💡 三个"负载测试会骗你"的层次，这一集逐个拆掉：

| 谎言 | 表现 | 拆法 |
|---|---|---|
| 测的是拒绝 | 4 ms、零失败 | 把风控/限流调成测试值 |
| 只测了 202 | API 很快，钱很慢 | `make sagas`，从 202 到 completed |
| 空数据库 | planner 选出小表专有的计划 | 两年历史，1M entries |

**"202 只是收据"这句话值得记在任何异步 API 的监控面板上。** 用户不读你的状态码，用户等的是到账。

---

## 3. 给数据库两年历史

> `[17:31:24]` and on a tiny table, **the planner picks plans it would never pick on a big one**, so let's give ours 2 years, first a busy shop, a user who signs up,

**译文**：而在小表上，**planner 会选择它在大表上永远不会选的计划**。所以给它两年——**生产有多年历史，每个读历史的查询都会随数据增长变慢**。

> `[17:31:41]` logs in, and opens a wallet, we keep its token and its wallet's id in variables, then load test slash history dot SQL, **a million rows checked by our balance triggers** one at a time at commit,

**译文**：然后跑 `loadtest/history.sql`。**一百万行如果由余额触发器在 COMMIT 时一行一行检查，要花好几分钟。**

```sql
-- loadtest/history.sql（节选）
BEGIN;
-- Our balance triggers would check a million rows one at a time, at COMMIT.
SET LOCAL session_replication_role = replica;

INSERT INTO accounts (kind, owner_id, name, currency, normal_balance)
SELECT 'wallet', gen_random_uuid(), 'USD wallet', 'USD', 'credit' FROM generate_series(1, 1000);

CREATE TEMP TABLE history ON COMMIT DROP AS
SELECT gen_random_uuid() AS tx, now() - n * interval '2 minutes' AS at, 100 + n % 9900 AS amount,
       CASE WHEN n % 5 = 0 THEN :'wallet'::uuid ELSE ids[1 + n % cardinality(ids)] END AS wallet
FROM generate_series(525600, 1, -1) AS n, ...
```

> `[17:32:46]` then vacuum analyze, **fresh statistics for the planner**, and a visibility map which index only scans will need,

**译文**：然后 `VACUUM ANALYZE`——**给 planner 新鲜统计信息**，还有**index-only scan 需要的 visibility map**。

💡 三个细节，每个都对应一个真实的坑：

| 细节 | 不这么做的后果 |
|---|---|
| `session_replication_role = replica` | 触发器逐行校验，**导入从秒变成几分钟** |
| 数据**按时间递增插入**（`generate_series` 倒序） | id 与时间的相关性消失，测出来的计划不真实 |
| `VACUUM ANALYZE` | 统计信息是旧的；**没有 visibility map，index-only scan 会去读堆** |

**第三条尤其隐蔽**：`CREATE INDEX` 之后如果不 vacuum，index-only scan 仍然要回表——**于是你可能得出"覆盖索引没用"的错误结论**。

> `[17:33:38]` and **every plan looks fast**, with history some reads go to disk, and a bad plan suddenly costs real time, production's ratio of data to memory is what you want to copy,

**译文**：**每个计划看起来都很快。有了历史数据，一些读会落到磁盘上，一个坏计划突然就要花真实的时间。** 你要复制的是生产的**数据/内存比例**。

💡 **"copy the ratio, not the size"** 是这一节最实用的一句。你没法在笔记本上放 10 TB，但你完全可以让"数据量 / shared_buffers"这个比值接近生产——**因为决定"读到磁盘还是内存"的正是这个比值**。

---

## 4. 基线：两组数字

**第一次（空库 + 大量被拒）**：4 / 7 / 15 ms，零失败。"快得可疑"。

**第二次（两年数据 + 真实支付路径）**：

> `[17:34:24]` events of 6 milliseconds, p9510, p9920, slower than the first run, and **now it's measuring the right thing**, and the sagas from the 202 to completed, a median of 44 milliseconds,

**译文**：事件的 6 毫秒、p95 10、p99 20——**比第一次慢，而现在它测的是对的东西**。而从 202 到 completed 的 saga，**中位数 44 毫秒**……

> `[17:34:40]` p9566, p9999, everyone completed, **these two sets of numbers are what everything today gets compared against**, where does the time go, go shifts the answer, pprof, a CPU profile interrupts the program a hundred times a second,

**译文**：p95 66、p99 99，**全部完成**。**这两组数字就是今天所有改动的比较基准。** 时间花在哪了？`go` 的一个命令给答案：pprof。

```
基线（本集全部比较的锚点）
API（202）      p50  6 ms   p95 10 ms   p99 20 ms   2774 笔 / 0 失败
Saga（到完成）  p50 44 ms   p95 66 ms   p99 99 ms   全部 completed
```

| | 第一次 run | 第二次 run（基线） |
|---|---|---|
| 数据 | 空库 | 两年 / 1M entries |
| 真实支付 | ❌ 96% 被风控拒 | ✅ risk → hold → capture → 2 postings |
| API p50/p95/p99 | 4 / 7 / 15 | 6 / 10 / 20 |
| Saga | 不可见 | 44 / 66 / 99 |
| 结论 | **测的是拒绝** | **测的是钱** |

💡 注意第二次的 API 数字**只慢了一点**（6/10/20）。这是因为**队列还没堆起来**——负载是 40 笔/秒，系统扛得住。**性能问题不会在"扛得住"的时候显形**，所以下一节要靠 profile 找"下次扛不住时会先断的地方"。

---

## 5. pprof：在活着的服务上测量

### 5.1 四种 profile，四种问题

> `[17:35:14]` the Alox profile is **a sample of every allocation since this start**, and heap is what's alive right now, a goroutine profile shows what every goroutine is waiting on,

**译文**：allocs profile 是**自启动以来每一次分配的样本**；heap 是**此刻还活着的东西**；goroutine profile 显示**每个 goroutine 在等什么**。

| profile | 回答的问题 | 这一集用它看了什么 |
|---|---|---|
| `cpu` | 时间花在哪些函数上 | syscall6 + futex = 33% + 30% |
| `allocs` | 分配发生在哪里、分配率多高 | 37% 在 `copyBuffer` |
| `heap` | 现在活着什么（找泄漏） | 未展开（有泄漏才看） |
| `goroutine` | 谁在等谁（找阻塞） | 未展开（等锁/等 IO 才看） |

💡 **采样 vs 计数**是理解 profile 的第一件事：100 Hz 的 CPU profile 在 30 秒里只有 3000 个样本，**单个函数的百分比有 ±几个点的抖动**。"33%"和"35%"没有区别；"33%"和"3%"才有。**这也是后面 `benchstat` 存在的理由——人眼不擅长区分噪声。**

### 5.2 它绝对不能出现在公网端口上

> `[17:35:29]` all of it comes from NATS slash HTTP slash pprof, and **it never belongs on a public port**, a profile shows how our code works, a goroutine dump shows what it's doing right now,

**译文**：这些东西都来自 `net/http/pprof`，而**它永远不该出现在公网端口上**。**profile 展示了我们的代码怎么工作**，goroutine dump 展示了它此刻在做什么……

> `[17:35:47]` and a 30 second CPU profile is 30 seconds of extra work anyone could make us do over and over, it's **a classic finding in security reviews**, a debug endpoint left open on a public port,

**译文**：而且**一个 30 秒的 CPU profile，就是任何人都能反复逼我们做的 30 秒额外工作**。这是**安全评审里的经典发现：一个调试端点暴露在公网端口上**。

💡 三句话，三个不同性质的风险：

| 泄露 | 攻击者得到什么 |
|---|---|
| 函数名、调用图 | **内部结构**（哪些服务、哪些库、甚至业务逻辑的形状） |
| goroutine dump | 此刻的**请求、等待、可能的 SQL/参数** |
| 30 秒 CPU profile | 一个**免费的 DoS 放大器**：一个 GET 换 30 秒满载 |

**"便宜到可以在生产跑"和"可以放在公网"是两件相反的事。** 前者说的是开销，后者说的是权限。

### 5.3 `debug` 包：默认 mux 的那个坑

```go
// Package debug serves Go's profiler, net/http/pprof, to our ops tools: CPU
// and allocation profiles, goroutine dumps and execution traces, from a
// running service. Only ever behind mTLS, on an internal port.
package debug

// Handler serves the profiler under /internal/debug/pprof/. Importing
// net/http/pprof also registers it on http.DefaultServeMux: none of our
// servers use that mux, and none ever should.
func Handler() http.Handler {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /internal/debug/pprof/profile", pprof.Profile)
	mux.HandleFunc("GET /internal/debug/pprof/trace", pprof.Trace)
	mux.Handle("GET /internal/debug/pprof/", http.StripPrefix("/internal", http.HandlerFunc(pprof.Index)))
	return mux
}
```

> `[17:36:06]` so the internal port **behind mTLS for our upstools only**, a small package, internal slash platform slash debug, Andrea serves the profiler under slash internal mac serves every other profile by name,

**译文**：所以放在内网端口、走 mTLS、只给我们的运维工具。一个小包 `internal/platform/debug`。**它在 `/internal` 下提供 profiler**，**mux 按名字提供其余每一种 profile**……

> `[17:36:44]` **none of our servers use dot macs**, and none ever should, in the wallets main, the import, typed since debug is also a standard library package name, the profiler goes on the main macs behind allow ops,

**译文**：**我们的服务器没有一个用 `DefaultServeMux`，也永远不该用。** 在 wallet 的 `main` 里，这个 import **起了别名，因为 `debug` 也是一个标准库包名**；profiler 挂在主 mux 上、在 `mtls.Allow("ops")` 后面。

💡 **`import _ "net/http/pprof"` 的副作用是这门课里最"阴"的一个**：它不返回任何值，只在 `init()` 里往 `http.DefaultServeMux` 注册一堆 handler。**如果你的服务恰好用了 `http.ListenAndServe(addr, nil)`，你现在就有了一个公网的 profiler，而且代码里一个字都看不出来。**

这里的解法有两层：

```
① 自己建 mux，显式注册想暴露的那几个 → 不依赖 DefaultServeMux
② 整个挂在 mtls.Allow("ops") 后面    → 即使路径泄露，没有 ops 证书也进不去
```

💡 `[17:37:03]` 讲的是 Go 1.22 `ServeMux` 的**优先级规则**：`/internal/debug/` 比 `/internal/` 更长、更具体，所以 debug 请求会走 debug 那条（**只要求证书，不要求 reviewer 角色**），而 `/internal/` 那条要求 ops 证书 + `verifier.Require` + `reviewer` 角色。**同一个前缀下，两条路由的安全要求不同，靠 pattern 长度区分。** 这是一个很锋利的细节：**注册顺序无关，pattern 具体度有关。**

### 5.4 演示：先关的门，再开的门

演示的顺序值得记：先试网关的普通端口——**403 forbidden，没有证书就没有 profile**；然后带上 ops 证书，在负载跑起来之后取 20 秒 CPU profile，同时取网关从启动至今的 allocs。

💡 **"profiling an idle service tells you about idling"** 是这一集最容易被跳过、又最要命的一句。空闲服务的 profile 里，**99% 的样本在 `epoll_wait` / `futex`**——你会得出"我们的服务什么也没干"这个正确但无用的结论。

**profile 必须和负载同时进行。** 演示的顺序是：起负载 → 取 20 秒 CPU profile → 同时取网关的 allocs。

---

## 6. 第一次读 profile：I/O bound

> `[17:39:10]` includes everything it called, at the top, by flat time, **syscall6, 33% of the samples, and futex30**, that's the wallet writing to postgres's socket, and the go runtime waking go routines up when the answers arrive,

**译文**：（cum）包括它调用的一切。按 flat 时间排，顶部是 **`syscall6`，33% 的样本，和 `futex` 30%**。那是 wallet 在往 Postgres 的 socket 写，以及答案回来时 Go runtime 唤醒 goroutine。

> `[17:39:29]` **our own code barely shows**, that's what an i slash all bound service looks like, it spends its cpu talking, a profile like this one, has a second use,

**译文**：**我们自己的代码几乎不出现。这就是一个 I/O bound 服务的样子：它的 CPU 都花在"说话"上。**

💡 这张 top 表是一张**结论**，不是一张"待优化清单"：

```
syscall6 33%   → 系统调用：read/write/sendmsg/recvfrom（网络、Postgres）
futex    30%   → goroutine 阻塞/唤醒（等 Postgres 回答）
我们自己的函数  → 几乎看不到
```

**两条推论：**

1. **在 wallet 上做 CPU 优化是白费力气**——它 60% 以上的 CPU 在等 I/O，你把它自己的代码优化到 0，总时间也只降不到 40%（实际更少）。
2. **要降 wallet 的延迟，得减少 round trip 或让 Postgres 更快**——这正好是 §8 和 §12 的主题。

### 6.1 PGO：把 profile 变成编译器输入

> `[17:39:44]` save it as default dot pgo, next to a command's main package, and **since go 1.21, the compiler uses it for profile guided optimization**, it inlines more aggressively,

**译文**：把它存成 `default.pgo`，放在某个 command 的 main 包旁边。**从 Go 1.21 起，编译器会用它做 PGO**，**它会更激进地内联**。

💡 **"not today"是这一集最该学的动作。** 他知道 PGO 有用、知道怎么用，**但他有 profile 证明这个服务不是 CPU bound，所以他不做**。

| 情况 | PGO 的价值 |
|---|---|
| CPU bound | 免费 2–14%，一个文件 |
| I/O bound（wallet） | 优化的是那 30% 里的 2–14% ⇒ **不到 1%** |
| 还没测过 | **不做任何决定** |

### 6.2 持续 profiling：事后比较，而不是猜

持续 profiling 的做法是：每分钟从每个实例取一小段 profile，大约 1% CPU，然后**存起来**。事故来了不是开始采集，而是**拿昨天当对照**。

💡 这是"基线"思想在**时间维度**上的推广：本集的基线是"改前 vs 改后"，持续 profiling 的基线是"昨天 vs 今天"。**两者都要求你先有数字，再有问题。** 事故发生时才开始采集，你手里只有一个"现在很慢"的样本，没有对照。

### 6.3 CPU profile 看不见等待

> `[17:41:03]` and one thing a cpu profile can show, is waiting, **the wallet sleeping while postgres works**,

**译文**：还有一件事 CPU profile 能看到：**等待**。**wallet 在 Postgres 干活时睡觉**，不花 CPU，所以它不会作为 CPU 时间出现在这里。

💡 这解释了 §6 开头那个 33% + 30% 的**另一半**：它们在 profile 里，但**profile 只能告诉你"在系统调用/等锁里"，不能告诉你"在等哪条 SQL"**。

```
CPU profile 能回答：我们的代码在算什么
CPU profile 不能回答：我们在等谁
   → 等 Postgres 的查询：pg_stat_statements / EXPLAIN
   → 等连接池：pool metrics
   → 等下游服务：trace
```

**"no surprises, and that's an answer too"**（`[17:41:03]`）这句话值得单独抄下来：**一次测量确认了你的预期，它同样是有效结果**——它把"我以为"变成了"我知道"，而后者才允许你做下一个决定。

---

## 7. 网关的 32 KB：一个假设

> `[17:41:20]` the gateways allocations are another story, **37% of everything it allocated, 24 megabytes, in one function**,

**译文**：网关的分配是另一回事：**它分配的总量里 37%、24 MB，集中在一个函数**——标准库里的反向代理 copy buffer。

> `[17:42:25]` when a reverse proxy has no buffer pool, it **makes a new 32 kilobyte buffer, for every response it copies**, and drops it right after, our responses are a few hundred bytes,

**译文**：**当一个反向代理没有 buffer pool 时，它为每一个它复制的响应新建一个 32 KB 的 buffer，然后立刻丢掉。** 而我们的响应只有几百字节。

💡 这是一个**比例失调**的经典形状：

```
响应体          ~300 B
复制的 buffer   32,768 B      ← 是响应体的一百倍
每个请求一次分配 + 一次 GC 回收
```

**为什么响应几百字节还要 32 KB？** 因为 `io.CopyBuffer` 的 buffer 大小是**上界**，不是"按需"——它不知道响应有多大，只能给一个够用的常量。**这是标准库的合理默认，也是它的盲点：默认值不为"小响应、高 QPS"设计。**

### 7.1 分配率是付两次的钱

> `[17:42:42]` why do allocations matter, if memory is cheap, because gross garbage collector **does work in proportion to what we allocate**, the more garbage per request, the more often it runs,

**译文**：**内存便宜，为什么分配还在乎？** 因为 Go 的垃圾回收器**做的工作量正比于我们分配的量**。每个请求的垃圾越多，**它跑得越频繁**……

💡 一张表把四个概念分清：

| 指标 | 高说明什么 | 该看哪个 profile |
|---|---|---|
| heap 大小 | **泄漏**（活着的对象在涨） | `heap` |
| 分配率（B/op） | **GC 压力**，从请求偷 CPU | `allocs` |
| 分配次数（allocs/op） | 每次分配都有固定开销 | `allocs` |
| GC 时间占比 | 已经拖慢了 | `GODEBUG=gctrace=1` |

**"付两次"是理解 Go 性能的核心直觉**：一个 `make([]byte, 32<<10)` 不只是 32 KB 内存，它是"分配的成本 + 未来某次 GC 的成本 + 那次 GC 停在某个请求上的 p99"。

### 7.2 假设，写下来

> `[17:43:14]` so here's **a hypothesis we can write down**, the gateway allocates 32 kilobytes per proxy request, and a pool of buffers removes them,

**译文**：所以这是一个**可以写下来的假设：网关每个代理请求分配 32 KB，一个 buffer 池能去掉它们。**

💡 **选测量工具的判据**在这里说得极准：

| 工具 | 能看见什么 | 看不见什么 |
|---|---|---|
| 负载测试（k6） | 端到端延迟、吞吐 | **30 KB/请求**这种量级——被网络和调度噪声淹没 |
| benchmark | 单请求的 ns/op、B/op、allocs/op | 真实并发下的排队与争用 |
| profile | 时间/分配在哪个函数 | 绝对值、可重复的对比（噪声大） |

**"看你要测的量级选工具"**——这是性能工作的基本功，比会用 pprof 更重要。

### 7.3 基准测试：`b.Loop` 解决的两个老问题

```go
// BenchmarkProxy sends requests through a proxy to a service that answers
// with a small JSON body, like most of ours do.
func BenchmarkProxy(b *testing.B) {
	svc := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "application/json")
		io.WriteString(w, `{"id":"0b5c7a8e-4f5e-4d6c-9a62-2f7a1c3e9d10","state":"pending"}`)
	}))
	b.Cleanup(svc.Close)
	target, _ := url.Parse(svc.URL)
	proxy := newProxy(target)
	for b.Loop() {
		proxy.ServeHTTP(httptest.NewRecorder(), httptest.NewRequest("GET", "/v1/transfers/42", nil))
	}
}
```

```
旧写法（容易错）：
  setup...
  b.ResetTimer()          ← 忘了它，setup 被算进 ns/op
  for i := 0; i < b.N; i++ { ... }
  ↑ b.N 由框架决定；循环体如果无副作用，可能被整个优化掉

b.Loop（Go 1.24）：
  setup...
  for b.Loop() { ... }    ← 计时自动只覆盖循环体
                          ← 框架保证循环体的结果被"用掉"，不会被删
```

💡 `b.Loop` 是 Go 1.24 新增的，**它不是语法糖，是"框架替你守住两个不变量"**。`b.N` 的老写法里，那两个不变量**靠人记住**——而基准测试恰恰是"写错了也照样输出一个漂亮数字"的地方。

> `[17:44:53]` and **49 kilobytes are located in 130 allocations**, 32 of those kilobytes are debuffer, notice the times jumping around between runs, that's why we take six,

**译文**：**49 KB 分配在 130 次分配里，其中 32 KB 是那个 buffer。** 注意 run 与 run 之间时间在跳——**这就是我们取 6 次的原因。**

**基准结果（改前）**：

```
~190 µs/op    49 KB/op    130 allocs/op
其中 32 KB/op 是 ReverseProxy 的 copy buffer
```

### 7.4 修法：`sync.Pool` + `httputil.BufferPool`

```go
// buffers lends every proxy a 32 KB buffer to copy a response with, and takes
// it back afterwards. Without one, each response gets a buffer of its own.
var buffers = &bufferPool{sync.Pool{New: func() any { b := make([]byte, 32<<10); return &b }}}

// bufferPool is a sync.Pool, as an httputil.BufferPool. It keeps pointers to
// slices: putting a slice itself in a sync.Pool allocates, every time.
type bufferPool struct{ pool sync.Pool }

func (p *bufferPool) Get() []byte  { return *p.pool.Get().(*[]byte) }
func (p *bufferPool) Put(b []byte) { p.pool.Put(&b) }
```

```go
return &httputil.ReverseProxy{
	...
	ErrorHandler: proxyError,
	BufferPool:   buffers,
}
```

> `[17:45:43]` for when the numbers alone don't say why, the fix is **one field, buffer pool**, and a pool to put in it, buffer's lens are 32 kilobyte buffer,

**译文**：修法是**一个字段 `BufferPool`，和一个放进它的池**。**`Get` 借出一个 32 KB 的 buffer**。`bufferPool` 包一个 `sync.Pool`……

> `[17:45:57]` and takes it back, buffer pool wraps a sync.pool, and **keeps pointers to slices**, putting a slice itself in a sync.pool, allocates its header on every put, and static check would rightly complain,

**译文**：`Put` 把它收回；**池里存的是指向 slice 的指针**。**把 slice 本身放进 `sync.Pool`，每次 Put 都会分配它的 header**——**staticcheck 会理直气壮地报怨**。

💡 那个 `*[]byte` 是全集最小的一个性能细节，也是最容易写错的：

```go
// ❌ 每次 Put 都把 slice header（ptr+len+cap，24 字节）装箱到 any 里 → 一次分配
pool.Put(b)

// ✅ 存指针：指针装进 any 不需要额外分配（指针本身就是 iface 的 data 字）
pool.Put(&b)
```

**你为了消除分配而引入的池，如果用错了，自己又制造一次分配。** 而 `staticcheck` 能抓住它——**这就是把 linter 放进 CI 的回报**：它替你记住了一个反直觉的装箱规则。

💡 三句话定义了 `sync.Pool` 的适用范围：

| 性质 | 含义 | 适合什么 |
|---|---|---|
| per-P | 每个 P 有自己的本地缓存，减少锁 | 高并发、短生命周期 |
| GC 可清空 | **不保证 Put 之后还能 Get 到** | 不能当缓存用 |
| 无上限增长 | 不会泄漏 | 不需要手动"清理池" |

**判据：丢掉了会不会有人受损？** buffer 丢了只是下次分配一个新的（正确性不变），所以可以池化；连接丢了意味着一个已建立的 TLS/会话丢失，所以必须用真正的连接池。

### 7.5 `benchstat`：把"看起来变快了"变成"确实变快了"

```go
tool (
	golang.org/x/perf/cmd/benchstat
	golang.org/x/vuln/cmd/govulncheck
	honnef.co/go/tools/cmd/staticcheck
)
```

> `[17:47:01]` to 17.40, **minus 64.45%, with a p-value of 0.002**, 6 runs each, and every new one below every old one,

**译文**：**每请求字节数降到 17.40 KB，减少 64.45%，p 值 0.002**，各 6 次，**而且每一个新值都低于每一个旧值**。

> `[17:47:01]` time per request, **a tilde, the p-value is 0.310**,

**译文**：每请求时间，**一个波浪号（~），p 值 0.310**——统计上无法区分。

💡 `benchstat` 的输出要会读，这是本集最实用的一张表：

| 输出 | 含义 | 能不能声称"变快了" |
|---|---|---|
| `-64.45% (p=0.002)` | 差异显著，且方向一致 | ✅ **字节数确实降了** |
| `~ (p=0.310)` | 统计上无法区分 | ❌ **时间没变** |
| 只有百分比，没有 p 值 | 你只跑了一次 | ❌ 那是噪声 |

**"every new one below every old one"** 比 p 值更直观：6 个新值全部低于 6 个旧值，这个概率在"没变化"的假设下是 1/924。**p 值只是把这个直觉算成了一个数。**

💡 **这是全集最诚实的一句，也是本集的方法论闭环**：改动**确实**减少了 64% 的分配（有 p 值支撑），但**这不等于端到端变快**（p=0.310，且系统不忙）。**"我改了一个真实存在的东西"和"系统因此变快了"是两个命题，只有一个能被这份数据支持。**

---

## 8. Postgres：先找慢查询

### 8.1 `pg_stat_statements`：按"查询形状"聚合

> `[17:48:05]` now the database, **while the waiting happens**, PostgreSQL can tell us which queries are slow, with pg start statements, an extension that keeps statistics on every query, how often it ran,

**译文**：现在看数据库——**在等待发生的地方**。PostgreSQL 能告诉我们**哪些查询慢**，用 `pg_stat_statements`：一个**对每条查询保留统计——跑了多少次、花了多久**的扩展。

```yaml
# docker-compose.yml
command: ["postgres", "-c", "shared_preload_libraries=pg_stat_statements"]
```

```sql
-- deploy/postgres/02-extensions.sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

> `[17:48:55]` make slow queries, the eight slowest on average in every database, with each query squeezed onto one line, **average is the right order for latency what one caller waits**,

**译文**：`make slow-queries`：**每个数据库里平均最慢的八条**，每条查询压成一行。**按平均值排序对"延迟"是对的——那是一个调用者等的时间**……

```make
slow-queries:
	@docker compose exec -T postgres psql -U payments -c "SELECT calls, round(mean_exec_time) AS mean_ms, \
		left(regexp_replace(query, '\s+', ' ', 'g'), 80) AS query FROM pg_stat_statements \
		ORDER BY mean_exec_time DESC LIMIT 8"
```

💡 **`mean_exec_time` vs `total_exec_time` 是两种完全不同的问题**：

| 排序 | 找到的是 | 优化方向 |
|---|---|---|
| `mean_exec_time` | **单个调用者等多久** | 让这条查询更快（索引、计划） |
| `total_exec_time` | **数据库的总负载** | 让它跑得更少（缓存、批处理、去掉 N+1） |

**同一个 `pg_stat_statements`，两种排序回答两个问题。** 这一集用的是第一个——因为要解决的是"店铺下载对账单要 0.15 秒"。

### 8.2 谁在榜上，以及"不该读全表"的两条

> `[17:50:03]` now the slowest queries, at the top are reconciliation checks, **full scans of a million entries**, every 15 seconds here,

**译文**：最慢的查询里，**榜首是对账检查——对一百万分录的全表扫描**，这里每 15 秒一次。

> `[17:50:18]` once a night in production, **they have to read every entry by design**, so no index can help them, and we leave them be, below them, two queries that shouldn't need to read everything,

**译文**：生产里每晚一次。**它们按设计就必须读每一条分录**，所以没有索引能帮上忙，我们不动它们。**在它们下面，有两条本不该读全部数据的查询。**

💡 这一段的判断力比技术更重要：**"慢"不等于"该优化"**。

| 查询 | 慢的原因 | 该做什么 |
|---|---|---|
| 对账（全表扫描） | **按设计**要读每一条 | **什么都不做** |
| 试算平衡 | 按设计汇总全部历史 | 降频 / 独立连接池（§13） |
| `BalanceBefore` | **读了不该读的行** | **加索引**（§9） |
| `StatementPage` | **plan 选错，读了整表** | **改查询 + 加索引**（§9） |

**前两行是"业务要求"，后两行是"实现缺陷"。** 分不清这两类，性能工作就会变成"给对账加索引"这种白费力气的事。

### 8.3 `EXPLAIN (ANALYZE, BUFFERS)`：看它实际怎么跑

`EXPLAIN` 的每一行是计划的一个节点：一次 scan 读表、顺着索引走、或者只靠索引回答。`bitmap scan` 先从索引收集匹配，再按顺序访问表的页；`actual time` 是到第一行和到最后一行的毫秒数；`rows removed by filter` 是被读出来又丢掉的行；`buffers` 数的是 8 KB 的页——在 Postgres 缓存里找到的（`shared hit`）和从操作系统读进来的（`read`）。

> `[17:51:39]` **pages are the real cost of a query**, and unlike time, they don't change with the weather,

**译文**：**页才是查询的真实成本。而且和时间不同，它们不随天气变化。**

💡 **"pages don't change with the weather"** 是这一集最好的一句工程建议。`actual time` 每次跑都不同（缓存、CPU 频率、邻居噪声），但 `buffers: shared hit=...` **在同一份数据上几乎是确定的**。

| 指标 | 稳定性 | 用途 |
|---|---|---|
| `actual time` | 抖动大 | 感受，不是证据 |
| `rows removed by filter` | **确定** | 判断索引有没有缩小范围 |
| `buffers`（hit/read） | **近乎确定** | 判断读了多少数据 |

**所以优化前后对比，应该比 `buffers` 和 `rows`，而不是比毫秒。** 毫秒是结果，页是原因。

> `[17:51:54]` one warning before we use it, **explain analyze really runs this statement**, on a select, that's harmless, on an update or a delete, the rows really change, so explain writes inside begin,

**译文**：用它之前有一个警告：**`EXPLAIN ANALYZE` 真的执行这条语句。在 SELECT 上无害；在 UPDATE 或 DELETE 上，行是真的会变。** 所以 **`EXPLAIN` 写在 `BEGIN` 里**。

💡 这是一个"看起来是只读、其实会写"的命令。**判据很简单：`ANALYZE` 意味着执行，执行意味着副作用。** 在只读副本上跑是安全的；在主库上跑 UPDATE 的 EXPLAIN ANALYZE，**你会真的删掉那些行**。

💡 `auto_explain` 填的是 `pg_stat_statements` 的洞：后者把参数**抽掉了**（所以能聚合），而"偶尔慢"往往正是**某个特定参数**造成的（比如一个特别大的账户）。**一个为了聚合而丢掉的信息，恰好是排查偶发慢查询最需要的信息。**

### 8.4 两条查询的计划

> `[17:53:14]` Postgres walks entries in id order, through the whole table, and **each worker throws away 332,347 rows**, before it finds October's, 103 milliseconds, for 500 rows,

**译文**：**Postgres 按 id 顺序走**，**穿过整张表**，**每个 worker 在找到十月的数据之前扔掉 332,347 行**。**103 毫秒，为了 500 行。**

💡 这是全集最漂亮的一个 bug 分析，值得画出来：

```
旧查询：WHERE created_at >= since AND created_at < until AND id > after_id
        ORDER BY id LIMIT 500

planner 的推理：
  "ORDER BY id + LIMIT → 顺着主键走，找到 500 行就停"
  "店铺的分录大概均匀分布在 id 上 → 很快就能找到 500 行"

现实：
  id 随时间增长；店铺两年的历史，十月在最末尾
  → 必须穿过整张表（332,347 行/worker 被扔掉）才凑够 500 行
```

**根因不是"索引不够"，是"查询的排序键和数据的物理顺序不对齐"。** planner 的估算本身没错——**错的是 id 与时间的相关性**。而 `VACUUM ANALYZE` 之后 planner 是知道这个相关性的，但 `ORDER BY id` 让它**不需要**用 `created_at` 的统计。

---

## 9. 索引设计：等值 → 范围 → 排序

> `[17:53:50]` the hypothesis, **an index in the order this query reads**, account, then time, and a query that asks in that order, how to design it, equality first, then the range,

**译文**：**假设：一个按这条查询的读取顺序建的索引——先是 account，然后 time**；以及**一条按这个顺序提问的查询**。**怎么设计：等值在前，然后范围。**

> `[17:54:06]` then the order, account id equals, created at between two dates, ordered by created ad, and id to break ties, **one index serves all three**,

**译文**：**`account_id` 等值、`created_at` 在两个日期之间、按 `created_at` 排序、用 `id` 打破平局**。**一个索引同时服务这三件事。**

```
B-tree 复合索引的列序规则（本集的核心技术点）：

  ① 等值条件     account_id = ?
  ② 范围条件     created_at > ? AND created_at < ?
  ③ 排序         ORDER BY created_at, id      ← 与 ②③ 重合
  ④ 平局         id                            ← 必须跟在排序键后面

  索引： (account_id, created_at, id)

  为什么 ①② 不能换？
    换成 (created_at, account_id)：范围扫描会扫到所有账户的那个时间段，
    再按 account 过滤 → 索引仍然要跳过大量行。
```

💡 **"equality first, then the range, then the order"** 这条规则有明确的理由：B-tree 在**第一个范围条件**之后就**不能再用于定位**（只能逐个扫叶子）。所以：

```
(account_id, created_at, id)
  ↑ 等值：直接定位到"这个账户"的那一段叶子
       ↑ 范围：在这一段里按 created_at 扫
            ↑ 排序：天然有序，不需要 Sort 节点
```

**如果 `created_at` 排在 `account_id` 前面**，索引就变成"全体账户按时间排"——查一个账户的一个月，要扫过**所有账户**的那一个月。**列序不是风格问题，是能不能用的问题。**

### 9.1 覆盖索引：让"求和"不碰表

> `[17:54:25]` direction and amount, though the balance can be summed from the index alone, **that's a covering index**, when only some rows matter, a partial index, like the outbox is 10th episode 11,

**译文**：`direction` 和 `amount`——**余额可以只靠索引求和，那就是覆盖索引**。

```sql
CREATE INDEX CONCURRENTLY entries_account_id_created_at_idx
    ON entries (account_id, created_at, id) INCLUDE (direction, amount);
```

| 技术 | 作用 | 这一集的用法 |
|---|---|---|
| 复合索引列序 | 等值 → 范围 → 排序 | `(account_id, created_at, id)` |
| `INCLUDE` | 把"只读不排"的列放进叶子 | `direction, amount` |
| 覆盖索引 | 查询**完全不回表** | 期初余额：`heap fetches: 0` |
| 部分索引 | 只索引关心的行，索引小且热 | EP11 的未发布 outbox |

💡 **`INCLUDE` 和"把列加进索引键"的区别**，值得说清：

```
(account_id, created_at, id, direction, amount)
  → direction/amount 参与排序，索引更大，且 WHERE 用不上它们
  → 但语义上"它们是键的一部分"

(account_id, created_at, id) INCLUDE (direction, amount)
  → 只出现在叶子（非键列），不参与排序与定位
  → 唯一目的：让 index-only scan 不用回表
```

**放在 `INCLUDE` 里 = 明确声明"我不是用来查找的，我是用来读取的"。** 这让索引的意图可读，也让 planner 的统计只针对真正的键列。

### 9.2 代价：每个索引都在每次写入上收税

> `[17:54:42]` and **every index has a price**, disk, memory, and a litity limo work on every insert, entries will have four,

**译文**：**每个索引都有代价：磁盘、内存，以及每次插入多一点点工作。entries 会有四个索引。**

> `[17:54:56]` on a big table, a plain create index blocks every insert until it's done, concurrently scans the table twice instead, while writes carry on, it's slower, and **it can't run inside a transaction**,

**译文**：**在大表上，普通的 `CREATE INDEX` 会阻塞每一次插入直到它完成。`CONCURRENTLY` 改成扫两遍表，写入照常进行；它更慢，而且不能在事务里跑。**

💡 这是一个三重取舍，值得列全：

| | `CREATE INDEX` | `CREATE INDEX CONCURRENTLY` |
|---|---|---|
| 写入 | **阻塞**（ShareLock） | 继续 |
| 速度 | 快（扫一遍） | **慢（扫两遍）** |
| 事务 | 可以 | **不可以** |
| 失败 | 回滚干净 | **留下一个 INVALID 索引** |

**"扫两遍"不是实现偷懒**：第一遍建索引并记录期间的写入，第二遍补上这些写入并等所有老事务结束。**你要在线建索引，就要付这份钱。**

### 9.3 迁移：一个只有一条语句的文件

```sql
-- 000010_entries_by_time.up.sql
-- A wallet's entries in time order: statements, and balances before a date.
-- The amounts are in the index too, so sums never visit the table at all.
-- CONCURRENTLY builds it while the wallet keeps writing, and can't run in a
-- transaction: this file must hold this one statement, and nothing else.
CREATE INDEX CONCURRENTLY entries_account_id_created_at_idx
    ON entries (account_id, created_at, id) INCLUDE (direction, amount);
```

> `[17:55:14]` migration 10 for the wallet, the index with the columns in that order, and include, unlike our other migrations, **there's no begin**, the file holds this one statement,

**译文**：wallet 的 migration 10：索引，列按那个顺序，还有 `INCLUDE`。**和别的迁移不同，这里没有 `BEGIN`**——文件里只有这一条语句，没有别的。

```sql
-- 000010_entries_by_time.down.sql
DROP INDEX CONCURRENTLY IF EXISTS entries_account_id_created_at_idx;
```

💡 这是"在线 DDL"的真实代价，很多人第一次遇到会慌：

```
CREATE INDEX CONCURRENTLY 失败（锁超时、连接断、OOM）
  → 索引存在，但 indisvalid = true：不参与查询，却仍然在每次写入时被维护
  → migration 的版本停在 dirty，后续迁移全部拒绝执行

恢复步骤（必须人工）：
  1. DROP INDEX CONCURRENTLY entries_...
  2. UPDATE schema_migrations SET version = <上一版>, dirty = false
  3. 重新跑迁移
```

**为什么 down 迁移也要 `CONCURRENTLY`？** 因为回滚也可能发生在**生产正在写**的时候。**"迁移可以回滚"不等于"回滚是安全的"——回滚用的 DDL 也得是在线 DDL。**

---

## 10. 把分页改成时间序

> `[17:56:01]` then the query, statement page pages through time now, after the entry at a moment, end in id, both, **so entries at the same moment are never skipped or repeated**,

**译文**：然后是查询：**`StatementPage` 现在按时间翻页——在某一个时刻之后，并且 id 也在其后，两者一起**。**这样同一时刻的多条分录永远不会被跳过或重复。**

> `[17:56:17]` **a row comparison which Postgres can use as an index condition**, ordered by created at end id, the index is on order, the first page starts after since,

**译文**：**一个 Postgres 可以用作索引条件的行比较**，按 `created_at` 和 `id` 排序——**索引正好是这个顺序**。第一页从 `since` 之后开始。

```sql
-- db/wallet/queries/ledger.sql
-- name: StatementPage :many
SELECT e.id, e.created_at, e.transaction_id, t.description, e.direction, e.amount
FROM entries e
JOIN transactions t ON t.id = e.transaction_id
WHERE e.account_id = @account_id
  AND (e.created_at, e.id) > (@after_at::timestamptz, @after_id::bigint)
  AND e.created_at < @until
ORDER BY e.created_at, e.id
LIMIT @page_size;
```

> `[17:56:46]` save, and sqlc generate, in the statements loop, **the first page starts after since**, and each next page after the last entry's moment and id, a change to how a page through someone's money,

**译文**：保存，`sqlc generate`。在 statement 的循环里，**第一页从 `since` 之后开始，之后每一页都从上一页最后一条分录的时刻和 id 之后开始**。

💡 这个改动的巧妙之处是**"顺手把语义修正了"**：

```
旧语义：ORDER BY id，按插入顺序
新语义：ORDER BY created_at, id，按发生顺序

客户读对账单时，期望的是"时间顺序"
而 id 顺序在导入历史数据（history.sql 就是倒序插入的！）之后
  ≠ 时间顺序
```

**新查询既更快，又更对。** 但注意：**这两个理由必须分开陈述**。如果新计划更快但语义变错，那就是一个 bug；如果他只是"想按时间排"而没测性能，那 103 ms 也不会自己消失。**两件事都对，才是这次改动值得做的原因。**

### 10.1 `(a, b) > (x, y)`：行比较与 keyset

```
keyset 分页的正确条件：
  下一行必须严格"在"游标之后

  用 created_at > last_at            → 同一时刻的多条被跳过 ❌
  用 created_at >= last_at AND id > last_id → 同一时刻但更早的 id 被重复 ❌
  用 (created_at, id) > (last_at, last_id)  → 字典序，正好是索引顺序 ✅
```

**为什么不能只用 `created_at >`？** 因为同一时刻可能有多条分录（`statement_test.go` 里 1001 笔共享同一个 `created_at` 就是这个极端情况）。**为什么不能只用 `id >`？** 因为那退回了旧语义，且索引用不上。

**行比较 `(a, b) > (x, y)` 恰好是 B-tree 复合索引的字典序**，所以 Postgres 能把它当作**索引条件**（Index Cond），而不是过滤条件（Filter）。**这是"查询写法"和"索引结构"对齐的最纯粹的例子。**

### 10.2 测试：1001 笔，同一时刻

```go
// TestStatementPages posts more deposits than fit on two pages of a statement,
// in one statement, so they all have the same created_at: keyset pagination's
// hardest case, where only the id tells them apart. Every one must come back,
// once, in order, with a balance that adds up.
func TestStatementPages(t *testing.T) {
	...
	// 1,001 deposits of a cent: two full pages, and one more line.
	_, err = pool.Exec(t.Context(), `WITH txs AS (
			INSERT INTO transactions (description)
			SELECT 'deposit' FROM generate_series(1, 1001) RETURNING id)
		INSERT INTO entries (transaction_id, account_id, direction, amount, currency)
		SELECT id, account, direction::entry_direction, 1, 'USD'
		FROM txs, (VALUES ($1::uuid, 'credit'), ($2::uuid, 'debit')) AS e (account, direction)`,
		w, settlement.ID)
	...
	for line, err := range lines {
		if n++; line.Balance != n {
			t.Fatalf("line %d: balance %d, want %d", n, line.Balance, n)
		}
	}
	if n != 1001 { ... }
}
```

> `[17:57:04]` deserves a test that crosses pages, **statementtest.go**, in the wallet, a wallet, and the set element account its deposits come from, then a thousand and one deposits of a cent,

**译文**：**值得一个跨页的测试**：`statement_test.go`，在 wallet 里。一个钱包，和它充值来源的 settlement 账户。然后**一千零一笔一分钱的充值**……

> `[17:57:20]` inserted by one sql statement, so they all share the same created at, **the hardest case, where only the id can tell them apart**, two full pages, and one more line,

**译文**：**用一条 SQL 插入，所以它们共享同一个 `created_at`——最难的情况，只有 id 能区分它们。** **两整页，再多一行。**

💡 这个测试的**参数选择**几乎每一个都在制造极端条件：

| 选择 | 为什么 |
|---|---|
| **1001** 笔 | `statementPage = 500`，正好**两整页 + 1 行**（边界：最后一页只有一行） |
| **一条 SQL** | 全部共享 `created_at`，**只有 id 能排序** |
| **一分钱** | 余额断言最简单：第 n 行 = n 分 |
| 断言**余额递增** | 同时验证"没有重复、没有跳过、顺序正确" |
| `race` | 分页循环里有状态（`page.AfterAt, page.AfterID`），并发读要干净 |

**"1001 而不是 1000"** 是最值得学的一笔：1000 笔正好两页，**最后一页是满的**，走不到"读到不足一页就停"的分支；**1001 笔才会走到那个 `len(entries) < statementPage` 的出口**。**测边界要越过它，不是踩在它上面。**

---

## 11. 效果：0.15 → 0.09，122 → 39，103 → 5

> `[17:58:06]` while the old version keeps serving before the new one starts, **the index is there and valid**, which is worth checking after a concurrent build, and it's about 70 megabytes,

**译文**：**索引在那里，而且是 valid 的——并发建完之后值得检查一下。它大约 70 MB。**

> `[17:58:22]` that's **the trade we made**, 70 megabytes of disk, and a little delay work on every insert, for statements that no longer read the whole table, first what the shop feels,

**译文**：**这就是我们做的交易：70 MB 磁盘，和每次插入多一点工作，换来对账单不再读整张表。**

> `[17:58:38]` the same five downloads, about 0.09 seconds each, down from 0.15, better and less than you might hope, because most of what's left is in the queries, **it's adding up the balance**,

**译文**：**同样的五次下载，每次约 0.09 秒，从 0.15 降下来——变好了，但没你希望的那么多。** **因为剩下的大部分时间在查询里：它在把余额加起来。**

> `[17:59:10]` and again, the balance, **an index only scan, heap fetch is zero**, never touching the table, 39 milliseconds, down from 122,

**译文**：再看余额——**index-only scan，heap fetch 是 0，完全不碰表。39 毫秒，从 122 降下来。**

| 查询 | 改前 | 改后 | 关键证据 |
|---|---|---|---|
| 期初余额（10 万条） | **122 ms**，bitmap scan + 12,980 页 | **39 ms**，index-only scan | `heap fetches: 0` |
| 第一页（500 行） | **103 ms**，并行扫主键，扔掉 332,347 行/worker | **5 ms**，索引扫到十月 | 不再读整表 |
| 端到端下载 | **0.15 s** | **0.09 s** | 剩下的时间在求和 + 写 CSV |

💡 **"39 仍然不是 0"** 这个诚实的边界很重要：index-only scan **省掉了读表的页**，但**没有省掉"加十万个数"**。所以：

```
余额查询的成本 = 读索引（随账户历史线性）+ 求和（随账户历史线性）
                ↑ 这次砍掉的是"读表"，不是"线性"
```

**这就是他说"下一步是月度余额快照"的原因**：快照把"线性"变成"一次查表 + 只加增量"。而那是一个**数据模型改动**，不是索引改动——**所以现在不做，等数字说需要。**

---

## 12. 连接池：看不见的等待

### 12.1 Little's law：先算需要几个连接

> `[18:00:13]` so let's size them properly, max cons is 10 per service, the connections busy at once, are queries a second, times the time each one takes, **that's lit t-rays law**,

**译文**：所以好好算一下它们的大小。**每个服务 `max_conns` 是 10。同时忙着的连接数 = 每秒查询数 × 每条查询的耗时——这就是 Little's law。**

> `[18:00:45]` **which is PostgreSQL's max connections by default**, as that you add a puller like pg bouncer, not bigger pulls, and in its transaction mode, session tricks like our leader's advisory lock need a direct connection,

**译文**：……**那正好是 PostgreSQL 默认的 `max_connections`。** 超过这个数，**你该加一个连接池器，比如 PgBouncer，而不是更大的池**。而且**在它的 transaction 模式下**，**像我们选主用的 advisory lock 这样的会话级技巧需要直连**。

💡 Little's law 在这里有一个必须记住的边界：**它算的是平均**。

```
L = λ × W
  L = 同时忙着的连接数
  λ = 每秒查询数（QPS）
  W = 每条查询耗时

wallet: 80 × 0.005 = 0.4 个连接

⇒ 10 个连接不是"差不多够"，是"25 倍余量"
```

**但 Little's law 算的是平均。** 10 个连接的真正作用是**吸收突发**——一个 40 笔/秒的负载在某个瞬间可能同时有 10 个查询在跑（比如所有连接都卡在同一张表的锁上）。**平均 0.4，峰值 10，两者不矛盾。**

| 层次 | 数字 | 谁定的 |
|---|---|---|
| 单服务连接数 | 10 | `WALLET_DB_MAX_CONNS` |
| 总预算 | 5 服务 × 10 × 2 副本 = **100** | Postgres `max_connections` 默认值 |
| 超出预算 | **加 PgBouncer** | **不是加大池子** |

> `[18:01:32]` Postgres runs a process per connection on the same cause, past a few per call, **requests just queue inside Postgres instead of in our pool**, where at least we could see them,

**译文**：**Postgres 每个连接一个进程，跑在同一个核上。** **超过每核几个之后，请求只是在 Postgres 内部排队，而不是在我们的池子里排队——至少在池子里我们还能看见它们。**

💡 这一句是**连接池大小的真正上界**：不是内存，不是 Postgres 的配置，是**上下文切换**。

```
Postgres 的模型：一个连接 = 一个操作系统进程
  10 个连接 → 10 个进程
  100 个连接 → 100 个进程在同一个核上抢 CPU
              → 上下文切换的成本 > 并行的收益
```

**"排队在 Postgres 里"比"排队在我们的池子里"更糟**，理由很实际：

| 排队位置 | 你能看到吗 | 能设超时吗 | 能按优先级吗 |
|---|---|---|---|
| 我们的池子 | ✅ 有 metrics | ✅ 有 ctx deadline | ✅ 可以分开池（§13） |
| Postgres 内部 | ❌ 只有 `pg_stat_activity` 里一堆 `active` | ❌ 你控制不了 | ❌ 所有查询平等 |

### 12.2 等待不免费，即使它结束了

> `[18:01:49]` except right now we can't see them at all, our query's own timing in a trace or in pg start statements starts when it reaches Postgres, **time spent waiting for a connection is invisible**,

**译文**：只不过**现在我们根本看不见它们**。**我们查询自己的计时——无论是在 trace 里还是在 `pg_stat_statements` 里——都从"到达 Postgres"才开始。等连接的时间是不可见的。**

> `[18:02:30]` and if the pool stays empty, a choir returns the context error, and the caller sees a timeout, not a slow query, **pool waits turn into errors**, and errors into retries which wait in the same queue,

**译文**：**如果池子一直是空的，一次 acquire 会返回 context 错误，调用者看到的是超时，不是慢查询。** **池等待变成错误，错误变成重试，而重试在同一个队列里等。**

💡 这里有一条完整的**正反馈回路**，是本集最该画出来的图：

```
池子耗尽
  → 请求等连接，耗尽自己的 deadline
    → acquire 返回 context.DeadlineExceeded
      → 调用者看到"超时"（不是"慢查询"）
        → 客户端/上游重试
          → 重试进入同一个池子的同一队列
            → 池子更空 ← 回到起点
```

**"重试在同一个队列里等"** 这句话解释了为什么**连接池耗尽会突然雪崩**：它不是线性变慢，是**指数自我加强**。而 `pool waits` 这个指标是**唯一能在雪崩前看见它的东西**——因为 trace 和 `pg_stat_statements` 都从"到达 Postgres"才开始计时。

### 12.3 `pgxpool` 的五个指标

```go
// RegisterMetrics reports pool's statistics to Prometheus, read at every
// scrape, with a pool label: name. Waits that climb mean requests queue for
// a connection, which no query's own timing ever shows.
func RegisterMetrics(name string, pool *pgxpool.Pool) {
	labels := prometheus.Labels{"pool": name}
	stat := func(f func(*pgxpool.Stat) float64) func() float64 {
		return func() float64 { return f(pool.Stat()) }
	}
	promauto.NewGaugeFunc(prometheus.GaugeOpts{
		Name: "db_pool_max_conns", Help: "The most connections the pool may open.", ConstLabels: labels,
	}, stat(func(s *pgxpool.Stat) float64 { return float64(s.MaxConns()) }))
	promauto.NewGaugeFunc(prometheus.GaugeOpts{
		Name: "db_pool_acquired_conns", Help: "Connections in use right now.", ConstLabels: labels,
	}, stat(func(s *pgxpool.Stat) float64 { return float64(s.AcquiredConns()) }))
	promauto.NewCounterFunc(prometheus.CounterOpts{
		Name: "db_pool_waits_total", Help: "Acquires that waited: every connection was busy.",
		ConstLabels: labels,
	}, stat(func(s *pgxpool.Stat) float64 { return float64(s.EmptyAcquireCount()) }))
}
```

| 指标 | 类型 | 它回答的问题 |
|---|---|---|
| `db_pool_max_conns` | gauge | 上限是多少（**配置对不对**） |
| `db_pool_acquired_conns` | gauge | 现在用了几个（**离满还有多远**） |
| `db_pool_acquires_total` | counter | 发出过多少连接（**流量**） |
| `db_pool_waits_total` | counter | **排队过多少次**（**有没有人在等**） |
| `db_pool_wait_seconds_total` | counter | **一共等了多久**（**等得有多狠**） |

💡 第三、四、五个的区别，是这一节的技术核心：

```
acquires  ↑  正常：每个请求都要一个连接
waits     ↑  异常：请求要了，但没有 → 说明"并发 > 池大小"
wait_secs ↑  异常加重：不仅等，而且等得久 → 说明"队列在变长"
```

**`acquires` 高不代表有问题**（高 QPS 自然高）；**`waits` 高才是问题**。**只监控池的"使用率"是没用的**——池 100% 使用可以完全健康（10 个连接刚好够），**只有"有人在等"才说明不够**。

---

## 13. 隔离舱：月结不再饿死支付

### 13.1 假设：报表和支付共用一个池

> `[18:03:39]` now a hypothesis to test, **the wallet's reports share its pool**,

**译文**：现在有一个待检验的假设：**wallet 的报表共用它的连接池**。

实验的做法：第三个终端里，**八个试算平衡并发跑一分钟**，每个都读每一条分录，大约一秒一个。

```sh
# loadtest/month-end.sh
ops="--cacert secrets/tls/ops/ca.pem --cert secrets/tls/ops/cert.pem --key secrets/tls/ops/key.pem"
url="https://wallet:9091/internal/trial-balance.csv?date=$(date -u +%F)"
end=$(($(date +%s) + 60))
for i in 1 2 3 4 5 6 7 8; do
	while [ "$(date +%s)" -lt "$end" ]; do
		curl -s $ops --connect-to ::localhost: -o /dev/null "$url"
	done &
done
wait
```

### 13.2 结果：没有一条查询变慢

月结进行时，同时跑基线负载。**API 还行，saga 塌了**——

> `[18:04:59]` a median of 161 milliseconds, p951914, p992178, and the wallet's pool says why, **9, 422 waits for a connection**, and 157 seconds spent waiting in total holds and captures queuing behind trial balances,

**译文**：**中位数 161 毫秒，p95 1914，p99 2178。** 而 **wallet 的连接池说明了原因：9422 次等待连接，总共等了 157 秒**。**hold 和 capture 排在试算平衡后面。**

> `[18:05:16]` hypothesis confirmed, notice that **no query got slower here**, and no trace would have shown a slow statement, the time went into a queue in front of the database,

**译文**：**假设确认。注意：这里没有任何一条查询变慢，也没有任何一个 trace 会显示一条慢语句。** **时间花在了数据库前面的一个队列里。**

> `[18:05:31]` which is exactly the kind of problem you **only find with the right metric**, the fix is a bulkhead named after the walls inside a ship,

**译文**：**这正是那种只有对的指标才能发现的问题。** 修法是**隔离舱（bulkhead）——名字来自船体内部的隔墙。**

| 指标 | 月结时 | 正常基线 | 说明 |
|---|---|---|---|
| API p50 / p95 / p99 | **9 / 21 / 49** | 6 / 10 / 20 | 中等恶化 |
| Saga p50 / p95 / p99 | **161 / 1914 / 2178** | 44 / 66 / 99 | **p99 涨了 22 倍** |
| 池等待次数 | **9422** | 0 | **原因在这** |
| 池等待总时长 | **157 s** | 0 | 队列在变长 |

💡 **"no query got slower, and no trace would have shown a slow statement"** 是全集最重要的一句诊断学。

```
trace 的视角：
  请求 → [等连接，2 秒] → 查询 5 ms → 响应
  如果 trace 只从"查询开始"记账，那 2 秒是空白
  如果 trace 覆盖整个请求，你会看到 2 秒，但不知道在等什么

pg_stat_statements 的视角：
  这条查询 mean_exec_time = 5 ms（它确实只跑了 5 ms）
  ⇒ 你会得出"数据库没问题"的错误结论
```

**只有 `db_pool_waits_total` 知道那 2 秒去了哪。** 这是"可观测性不是多打日志，而是在正确的层放对指标"的完美例证。

### 13.3 修法：一个池变两个

```go
type Store struct {
	pool    *pgxpool.Pool
	reports *pgxpool.Pool // long reads: statements, trial balances, reconciliations
	q       *walletdb.Queries
	tx      pgx.Tx // set by WithTx
}

// ReportsOn gives s's long reads a pool of their own: a bulkhead. However
// many of them run at once, payments never wait behind them for a connection.
func (s *Store) ReportsOn(pool *pgxpool.Pool) *Store {
	s.reports = pool
	return s
}

func (s *Store) WithTx(tx pgx.Tx) *Store {
	return &Store{pool: s.pool, reports: s.reports, q: s.q.WithTx(tx), tx: tx}
}
```

```go
// cmd/wallet/main.go
store := wallet.NewStore(pool).ReportsOn(reports)
```

> `[18:05:48]` reports get a pull of their own, so however many run, **they can't take payments connections**, the store gets a reports pool, the same as its main one unless reports on says otherwise,

**译文**：**报表得到一个自己的池，所以不管跑多少个，它们都拿不走支付的连接。** store 多一个 reports 池，**默认和主池一样，除非 `ReportsOn` 说了别的**。

```go
// cmd/wallet/config.go
DBReportConns: env.Int("WALLET_DB_REPORT_CONNS", 2),

if c.DBReportConns < 1 || c.DBReportConns > c.DBMaxConns {
	env.Invalid("WALLET_DB_REPORT_CONNS", "must be between 1 and WALLET_DB_MAX_CONNS")
}
```

💡 三个设计决定，每个都在防一类错误：

| 决定 | 防的是 |
|---|---|
| `NewStore` 默认 `reports = pool` | 忘了调 `ReportsOn` ⇒ **行为和以前一样**，不是 nil panic |
| `WithTx` 带上 `reports` | 在事务里读报表 ⇒ 仍然走对的池（**否则 bulkhead 在事务路径上漏掉**） |
| 启动时校验 `1 ≤ reports ≤ max` | 报表池大于主池 ⇒ **隔离舱比主舱还大，隔离失效** |

**第二个尤其容易漏**——EP10 里 `WithTx` 漏传 `user` 是一个**安全**漏洞，这里漏传 `reports` 是一个**性能**漏洞。**同一个模式（结构体副本必须继承所有字段），两种后果。**

💡 **这是本集唯一一条可以推广到所有资源的原则**：

```
共享资源：连接池、worker 池、线程池、数据库副本、CPU、内存、带宽
问：如果这一类工作把它全占了，还有什么会停？
答不上来 ⇒ 你有一个未知的耦合
答上来 ⇒ 那就是你要隔离的东西
```

**"which is exactly where they should"** 是 bulkhead 的本质：报表**没有变快**，它们仍然慢、仍然排队——**只是排队的位置从"支付前面"挪到了"彼此之间"。** 性能工作经常不是"让某件事变快"，而是**"让慢的那件事不拖累别人"**。

### 13.4 同样的实验，再跑一次

> `[18:07:31]` the load test, and months and once transfers are flowing, the api, 717 and 32 milliseconds, the sagas, a median of 45 milliseconds, p95 140, p99 234, and **the main pool waited 12 times in the whole run**,

**译文**：负载测试，转账流动起来后跑月结。**API：7、17、32 毫秒。** Saga：**中位数 45 毫秒，p95 140，p99 234**。**而主池在整个 run 里只等了 12 次。**

> `[18:07:51]` against 9422 before, the reports pool waited instead, the trial balances queued behind each other, 842 connections, and **nobody's payment queued behind them**,

**译文**：**对比之前的 9422 次。这次换成 reports 池在等，试算平衡在彼此后面排队。** 而**没有任何人的支付排在它们后面**。

| | 月结 + 共用池 | 月结 + 隔离舱 | 无月结基线 |
|---|---|---|---|
| API p50/p95/p99 | 9 / 21 / 49 | **7 / 17 / 32** | 6 / 10 / 20 |
| Saga p50/p95/p99 | 161 / 1914 / **2178** | **45 / 140 / 234** | 44 / 66 / 99 |
| 主池 waits | **9422** | **12** | 0 |
| 谁在排队 | **支付** | **报表之间** | 没人 |

💡 **这张表是全集的核心证据**。注意第三列：**加了隔离舱之后，API 仍然比"无月结"慢**（7/17/32 vs 6/10/20）——因为 PostgreSQL 的核还是被报表占着。**bulkhead 隔离的是"排队位置"，不是"CPU 竞争"。**

**“not quite the baseline”**（`[18:08:11]`）这五个字是整个 bulkhead 效果的精确边界。**要消掉剩下的差异，下一步是只读副本**（§16 的第 3 步）。

---

## 14. 最后：跑一次和基线一模一样的负载

> `[18:08:29]` where no payment had to stand behind them, everything's in, another run that answers whether any of it mattered for everyday traffic, **the same load test as the baseline**,

**译文**：**东西都进去了。再跑一次，回答"这些对日常流量到底有没有用"——和基线一模一样的负载测试。**

> `[18:09:02]` in the latency panel, transfers sit near the bottom, and completed transfers keep pace with the requests, the sagas keep up, **done 2774 transfers, a median of 6 milliseconds**,

**译文**：**跑完 2774 笔转账，中位数 6 毫秒。**

> `[18:09:33]` **that's this laptop's weather**, the run we profiled earlier with identical code, had a p99 of 128, nothing we changed today was on that path,

**译文**：**那是这台笔记本的天气。** **我们之前做 profile 的那次 run，代码完全一样，p99 是 128——今天改的东西没有一样在那条路径上。**

> `[18:09:51]` 113 and 201, against 66 and 99, **part of that is weather, and part may be real**, every ledger insert now updates a fourth index,

**译文**：**这次 run 里 saga 的尾部更慢了：113 和 201，对比 66 和 99。** **一部分是天气，一部分可能是真的：现在每一次记账插入都要更新第四个索引——就是我们说好要付的那个代价。**

💡 **这一段是整个方法的毕业考试**：改完之后，数字**变差了**。

| 指标 | 基线 | 最终 | 判断 |
|---|---|---|---|
| API p50 | 6 | 6 | 没变 |
| API p95 | 10 | **16** | 差了几毫秒（天气？） |
| API p99 | 20 | **33** | 差了几毫秒（天气？） |
| Saga p50 | 44 | **38** | 略好 |
| Saga p95 | 66 | **113** | **变差** |
| Saga p99 | 99 | **201** | **变差，且可能是真的** |

**他的处理方式是这一集最值得学的**：

```
不说"没有回归"          （不诚实）
不说"这就是索引的代价"  （没有证据）
说的是："一部分是天气，一部分可能是真的；一次 run 分不出来，
         需要另一次基线或一个插入的 benchmark"
```

**带 profiler 的那次 run p99 = 128，不带的是 33**——同一份代码，同一台机器，相差近 4 倍。**在这种噪声下声称"p99 从 99 变到 201 是索引造成的"，是不负责的**——即使它很可能是真的。

> `[18:10:22]` at month end, payments went from **9, 422 waits for a connection** to none, and the sagas p99 from 2178 milliseconds to 234, the shop statement from 0.15 seconds to 0.09,

**译文**：月末，支付从 **9422 次等待连接变成零**，saga 的 p99 **从 2178 毫秒变成 234**，店铺对账单**从 0.15 秒变成 0.09**。

> `[18:10:39]` and the gateway allocates two-thirds less per request, measured everyone, and the lesson in the first row, **a system that's fast enough, is a result, not a failure to find something**,

**译文**：**网关每请求少分配三分之二——每一个请求都测了。** 而**第一行里的教训是：一个"已经够快"的系统，是一个结果，不是"没找到东西"的失败。**

💡 **把这一集的三件事按"发现的难度"排一下，会看到一条清晰的梯度**：

```
第 1 件（负载测试说谎）  → 看数据，不看延迟    ← 最容易被忽略
第 2 件（planner 选错计划）→ 看 EXPLAIN，不看耗时  ← 需要会读计划
第 3 件（池等待）        → 看指标，trace 和 pg_stat 都没有  ← 需要预先埋指标
```

**三件事的共同点：都发生在"你看的地方之外"。** 延迟面板说一切正常，代码看起来也没问题——**问题在测试的数据里、在 planner 的假设里、在查询开始之前的队列里。**

---

## 15. 数字总表

| 测量 | 改前 | 改后 | 性质 |
|---|---|---|---|
| 网关分配/请求 | 48.95 KB | **17.40 KB（-64.45%，p=0.002）** | **真实改善** |
| 网关时间/请求 | ~190 µs | **统计上无变化（p=0.310）** | **没动** |
| 期初余额查询 | 122 ms | **39 ms** | **真实改善**（index-only） |
| 对账单第一页 | 103 ms | **5 ms** | **真实改善**（索引顺序） |
| 店铺对账单下载 | 0.15 s | **0.09 s** | **真实改善**（端到端） |
| 月末 API p99 | 49 ms | **32 ms** | **真实改善**（bulkhead） |
| 月末 saga p99 | 2178 ms | **234 ms** | **真实改善**（bulkhead） |
| 月末主池 waits | 9422 | **12** | **真实改善**（bulkhead） |
| 日常 API p50 | 6 ms | 6 ms | **没动** |
| 日常 saga p99 | 99 ms | 201 ms | **可能变差**（第 4 个索引） |
| 索引磁盘 | 0 | **~70 MB** | **代价** |
| 每次插入 | — | **多维护一个索引** | **代价** |

💡 **这张表的价值在于"没动"那一半。** 一个只展示前三行的报告会让人以为"优化很成功"；一个展示最后六行的报告才让人知道**成本在哪、收益在哪、下一次该测什么**。

---

## 16. 下一步的顺序：便宜的先来

> `[18:11:27]` **first fewer round trips and better plans** which is cheap, then caching what's read far more than it's written, then read replicas for reports,

**译文**：**先是更少的往返和更好的计划——这很便宜；然后缓存那些"读远多于写"的东西；然后给报表用只读副本**。

> `[18:11:46]` **every one of those steps starts the same way we started today**, with a baseline,

**译文**：**这些步骤每一个都以我们今天同样的方式开始：一个基线。**

| 顺序 | 手段 | 成本 | 什么时候用 |
|---|---|---|---|
| 1 | **减少往返 + 更好的计划** | 便宜（改查询/加索引） | **总是先做** |
| 2 | **缓存"读远多于写"的数据** | 中（失效逻辑） | 第 1 步之后仍不够 |
| 3 | **只读副本** | 高（基础设施、复制延迟） | 报表类负载 |
| 4 | **拆分数据**（分片） | 极高（改模型、跨片事务） | 前三条都用尽 |

💡 这个顺序不是"最佳实践"，是**成本排序**：

```
第 1 步：一次迁移，一个索引，几行 SQL          → 小时级
第 2 步：一个缓存层，加失效和击穿保护          → 天级
第 3 步：一套副本，加路由和"读己之写"的处理    → 周级
第 4 步：分片，跨片事务、再平衡、双写迁移      → 月级，且不可逆
```

**越往后越贵，而且越往后越难回退。** 所以"先做便宜的"不是懒，是**保留选择权**：如果第 1 步解决了 80% 的问题，你就不用做第 3、4 步，也就没有它们的复杂度。

**而 reports 池正是只读副本的自然前身**，这说明了好的设计该有的样子：**隔离舱先于副本**。等你真的加了副本，`ReportsOn` 只是把 `reports` 指向另一个 pool——**调用方一行都不用改。**

---

## 17. 我的补注

### ① `b.Loop` 的"结果不会被优化掉"是怎么做到的

`b.Loop` 把 `b.ResetTimer` 和 `b.N` 两个坑都收进了框架：**计时只覆盖循环体，而且框架会阻止编译器把循环体当成死代码删掉**。但它不改变一条更基本的原则：**你测的必须是真正执行的工作**。如果循环体是纯计算、结果又被丢掉，读代码的人无法判断它有没有被优化掉——把结果存到一个包级 `sink` 里，是最便宜的自证方式：

```go
// 反例：纯计算，结果被丢掉。读者无法判断它跑没跑：
for b.Loop() {
	_ = sha256.Sum256(data)
}

// 安全写法：把结果"用掉"
var sink [32]byte
for b.Loop() {
	sink = sha256.Sum256(data)
}
_ = sink
```

**基准测试的第一原则：确保你测的东西真的被执行了。** 用 `-gcflags=-m` 看内联/逃逸，或者干脆把结果存到一个包级变量里。

### ② `INCLUDE` 不是"索引里多放两列"那么简单

`INCLUDE` 的列**不参与 B-tree 的排序和定位**，只出现在叶子节点。这带来三个实际后果：

| | 键列 | `INCLUDE` 列 |
|---|---|---|
| 参与 `WHERE` 定位 | ✅ | ❌ |
| 参与 `ORDER BY` 免排序 | ✅ | ❌ |
| 占索引大小 | ✅ | ✅（叶子） |
| 能支持 index-only scan | ✅ | ✅ |

**所以"把 `amount` 放进 INCLUDE 而不是键里"是有意的**：如果放进键里，`(account_id, created_at, id, direction, amount)`，那索引会按 `direction, amount` 排序——**没用，还更大**（B-tree 内部节点也要存键）。`INCLUDE` 让它们只出现在叶子，**只为"读"服务，不为"找"服务**。

### ③ 为什么 down migration 也要 `CONCURRENTLY`

这一点很容易被忽略：`DROP INDEX CONCURRENTLY` 同样**不能在事务里跑**，同样**可能失败并留下一个 invalid 索引**（此时索引已经不能用于查询，但仍占空间）。

```sql
-- 000010_entries_by_time.down.sql
DROP INDEX CONCURRENTLY IF EXISTS entries_account_id_created_at_idx;
```

**回滚发生在什么时候？** 恰恰是最可能出问题的时候——生产正在写、迁移刚失败、你想赶紧退回去。**这时候用一个会锁表的 `DROP INDEX` 是最糟糕的选择。**

### ④ `statementPage = 500` 这个常量现在是"性能参数"

`statementPage` 决定一次读多少行。**它同时影响三件事**：

| 值 | 查询次数 | 每次内存 | 单页延迟 |
|---|---|---|---|
| 100 | 5× | 小 | 低 |
| **500（当前）** | **1×** | **中** | **中** |
| 5000 | 0.1× | 大 | 高 |

**没有"正确值"，只有"和你的响应时间预算匹配的值"。** 而它现在**硬编码在 Go 里**（`const statementPage = 500`），意味着改它要发版。**在性能调优的场景下，把它做成配置是合理的**——和 EP07 的"租约长度是契约、不做配置"相反：**分页大小是性能参数，不是协议的一部分。**

### ⑤ `sync.Pool` 在 GC 之后是空的

`sync.Pool` 的语义是"**可能在任意一次 GC 时被清空**"。这意味着：

```
高 QPS 期间：池里有 buffer，命中率高，几乎零分配
GC 之后：   池空了，接下来几个请求各分配一个新 buffer
低 QPS 期间：池可能一直是空的（对象在 GC 前没被复用）

⇒ 池的收益 ≈ min(分配率, 复用率)
⇒ 在"每秒几十个请求"的网关上是明显的
⇒ 在"每分钟一个请求"的服务上几乎为零
```

**这就是 `benchmark` 必须和真实 QPS 一起看的原因**：基准测试里 190 µs 一次的循环，池永远命中；真实网关每秒 40 个请求，GC 可能每几秒就清空一次。

### ⑥ `pg_stat_statements` 的"参数抽掉"是把双刃剑

它会"把值抽掉，所以一千个不同 id 的查询归并成一条"。**这既是它的力量，也是它的盲点**：

| 你想要的 | `pg_stat_statements` 给的 |
|---|---|
| "哪条 SQL 平均最慢" | ✅ 精确 |
| "哪个参数让它慢" | ❌ 被抽掉了 |
| "这条 SQL 跑了多少次" | ✅ 精确 |
| "不同参数的计划是否不同" | ❌ 看不到 |

**所以要和 `auto_explain` 配对用**：前者找"哪条 SQL"，后者抓"哪一次的哪个参数"。**只装一个，你只能解决一半的慢查询问题。**

### ⑦ 关于那个 `p99 = 128`

同一份代码、同一台机器，p99 从 33 到 128。**这不是"测量不准"，这是"这台笔记本不是生产"**。它同时说明两件事：

1. **单次 run 的数字只能和同一次 run 的其他数字比**（比如"改前 vs 改后"在同一时段内）；
2. **跨 run 的比较必须先看噪声底**——他做的是"跑 6 次取分布"，而不是"跑 3 次取最小值"。

**"跑三次取最小"是性能测试里最常见的自欺**：最小值是"最理想的那次调度"，不是"系统能保证的"。**p99 的目的恰恰是描述"最差的那 1% 会多差"，取最小正好把它扔掉。**

---

## 18. 自测题

1. 性能工作的四步是什么？为什么"一次只改一处"是纪律而不是偏好？
2. 为什么这台笔记本上的数字不能用来规划生产容量？"复制比例而不是大小"指的是什么比例？
3. 为什么 p99 比平均值更有用？一笔支付穿过三个服务时，延迟是怎么叠加的？
4. open model 和 closed model 的区别？coordinated omission 为什么会让测试结果"更好看"？
5. 第一次负载测试（4 ms、零失败）错在哪三处？`make sagas` 补的是哪一处？
6. 为什么导入历史数据要 `session_replication_role = replica`？为什么之后必须 `VACUUM ANALYZE`？
7. CPU profile 的 flat 和 cum 分别是什么？`syscall6` 33% + `futex` 30% 说明了什么？
8. 为什么 PGO 今天不做？什么情况下它"是最便宜的胜利"？
9. 为什么 `net/http/pprof` 的 import 是危险的？`debug` 包用哪两层解决它？
10. 反向代理没有 `BufferPool` 时每个响应分配多少？为什么这个值对小响应是浪费？
11. `sync.Pool` 里为什么存 `*[]byte` 而不是 `[]byte`？`staticcheck` 会报什么？
12. `b.Loop` 解决了旧写法的哪两个问题？为什么"测了 setup"和"测了空气"都很难自己发现？
13. `benchstat` 输出里的 `~` 是什么意思？p=0.310 时你能声称什么、不能声称什么？
14. `mean_exec_time` 和 `total_exec_time` 分别回答什么问题？这一集为什么用前者？
15. 为什么 `ORDER BY id LIMIT 500` 会选并行顺序扫描？planner 的哪个假设错了？
16. 复合索引的列序规则是什么？为什么 `created_at` 不能排在 `account_id` 前面？
17. `INCLUDE` 和"把列放进索引键"有什么区别？哪三个查询因此受益？
18. `CREATE INDEX CONCURRENTLY` 失败后会留下什么？恢复的三个步骤是什么？
19. keyset 分页为什么必须用 `(created_at, id) > (...)`？只用 `created_at >` 或只用 `id >` 各会错在哪？
20. 为什么测试用 1001 笔而不是 1000 笔？共享同一个 `created_at` 是为了制造什么极端情况？
21. Little's law 的三个量是什么？wallet 的 10 个连接对应多少余量？为什么"更多连接不会更快"？
22. 为什么 trace 和 `pg_stat_statements` 都看不见"等连接"的时间？哪个指标能看见？
23. 月末实验中，为什么"没有一条查询变慢"却是灾难？p99 从 99 涨到 2178 的原因是什么？
24. bulkhead 修好的是什么、没修好的是什么？为什么"not quite the baseline"是精确的描述？
25. 最终那次 run 里，哪些数字变差了？他为什么不下结论说"这是第四个索引的代价"？
26. "a system that's fast enough, is a result"这句话，对一次性能优化项目意味着什么？
