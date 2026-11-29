# EP19 讲义：Fraud & Risk Checks（让不该动的钱不动）

- **视频** `14:45:53 – 15:39:43`（53 分）｜分支 `ep19` ｜ diff：`+1270 / -89`（34 个文件）
- **转录** `media/ep19.txt`（191 句，5,723 词）
- 时间戳是视频绝对时间

一句话：**风控不是一个"拦不拦"的开关，而是 `allow / review / deny` 三态——每一次判断都要留下理由、落进只能追加的表，因为钱和人都要为它负责。**

> 这一集是整门课里**唯一一集在"钱的正确性"之外增加了一层"钱的意图判断"**。前 18 集都在回答"这笔钱怎么动才不出错"，这一集开始回答"这笔钱该不该动"。

> `[14:46:08]` Today, we make sure **money that shouldn't move doesn't.**

**译文**：今天我们要确保**不该动的钱不动。**

---

## 0. 起点：一个只会"动钱"的 saga

EP12 建立了 saga 的三步（hold → capture → release），EP18 给它加了多币种。到本集开始时，状态机是：

```
pending ──hold──▶ funds_held ──capture──▶ completed
   │                   │
   └──rejection──▶ failed ◀──release── compensating ◀──┘
```

> `[14:51:20]` now we're in the saga, here's the state machine from episode 12, **pending, the hold, funds held, the capture, completed**, and the way back,

**译文**：现在我们进 saga：这是第 12 集的状态机——**pending、hold、funds_held、capture、completed**，以及回来的路。

💡 注意这里**没有**任何"先问一句再动钱"的位置。EP12 的 saga 假设"只要请求合法就该执行"。本集要在这个假设上开一个口子，而开在哪，是全集第一场辩论。

### 三态决策：本集唯一需要先记住的表

| 决策 | 含义 | 钱怎么动 | 用户看到 |
|---|---|---|---|
| `allow` | 没问题 | **和以前一模一样**：hold → capture | `completed` |
| `review` | 拿不准 | **hold 照做**，但停在 `in_review` 等人 | `in_review`，然后 completed / reversed |
| `deny` | 不行 | **一分钱都不动**，连 hold 都不发 | `failed` + `risk_declined` |

> `[14:48:47]` so **the answer isn't just yes or no**, **allow, the saga runs exactly as before**, **review, we're not sure, so we hold the money, and ask a person**,

**译文**：所以答案不是简单的是或否：**allow，saga 照旧跑**；**review，我们不确定，所以把钱先扣住，去问一个人**。

（同一条还接着说了 deny：转账在任何东西动之前就失败。）

💡 **`review` 是这一集真正的发明。** 一个只有 yes/no 的风控系统必然在"误杀"和"漏放"之间二选一；`review` 把这两者都变成"花一点时间"。它的成本不是钱，是**延迟**和**人力**——而这两样恰好可以按金额阈值来买。

---

## 1. 风险的赌局：两种错误，两种发现时间

他先给了一个定性的框架：**每一笔被接受的转账都是一次下注**——赌发请求的人真的是客户，赌那笔钱是他能动的。输的方式有两种：太严（好客户被拦，`false positive`）、太松（诈骗通过，`false negative`）。

> `[14:47:04]` Risk checks are **how we place that bet**, and there are **two ways to lose it**, **too strict, and a good customer's payment is blocked, a false positive**,

> **译文**：风控检查就是**我们下这个赌注的方式**，而**赌输有两种方式**：**一种是太严，好客户的支付被拦下，也就是误报**。

（转录把 `Every transfer` 听成 `Free transfer`，见 §21。）

### 成本不对称，但方向和直觉相反

> `[14:47:37]` **a false negative costs us, stolen money is usually gone, and chargebacks and fines come on top**

**译文**：**漏报的代价由我们承担**：被偷的钱通常已经追不回来，**上面还要加退单和罚款**。

误报的代价则是"先由客户承担，然后是我们的客服团队；如果一直发生，代价就是永远失去这个客户"。**可度量、可挽回**，但会持续流失用户。

💡 合起来是一个**教训**：误报的代价是"流失一个客户"，漏报的代价是"钱 + 罚款 + 牌照风险"（不可挽回）。**所以默认阈值应该偏严，但不能严到把正常交易也拦下**——这解释了 §9 里"大多数规则给 review，只有两条给 deny"。

### 真正的问题是：两种错误**被发现的时间**差了三个数量级

> `[14:47:37]` **blocked customers complain today, fraud shows up weeks later in a loss report**,

**译文**：**被拦下的客户今天就投诉，欺诈则几周后才出现在亏损报告里**。

> `[14:47:57]` so **both kinds of error need numbers, or you'll only ever fix the loud one**

**译文**：所以**两种错误都需要有数字**，否则**你永远只会去修那个会喊的**。

| | 误报（false positive） | 漏报（false negative） |
|---|---|---|
| 谁受损 | 客户（然后是我们） | 我们 |
| 什么时候知道 | **立刻**（客户投诉） | **几周后**（亏损报告） |
| 有没有声音 | 有，很吵 | **没有** |
| 优化压力 | 天然存在 | **必须靠指标人为制造** |
| 对应的度量 | 各规则触发率、人工推翻率 | 亏损率、chargeback 率 |

💡 这张表是**全集的方法论**。任何"沉默的失败"都必须被主动变成数字，否则系统会朝着"减少投诉"演化，也就是朝着"什么都放行"演化。这就是为什么 §15 要给 `risk_decisions_total` 一个按 decision 分组的计数器，并且**每条序列从 0 开始**。

---

## 2. 五条硬约束

### ① 必须跑在钱动之前

> `[14:47:57]` **the checks have to run before the money moves, afterwards it's too late**

**译文**：**检查必须在钱动之前跑，之后再跑就晚了**。

你没法从一个已经把钱取走的人那里把钱拿回来——这就是全部理由。紧接着的一句界定了位置：它们就坐在转账路径上，**必须又快又可靠**。

### ② 快

💡 "在关键路径上"和"快"是一对**互相拉扯**的要求。本集的解法是：**规则本身零 IO**（§8），所有 IO 在采集信号时一次性做完（§14）。

### ③ 阈值是配置，不是代码

> `[14:48:29]` and they get tuned over time, **thresholds are settings, not code**

**译文**：而且它们会随时间被调优，**阈值是设置，不是代码**。

### ④ 每个决定都要能被计数、被推翻

同一句还说了：**每个决定都被记录，这样我们能数出每条规则触发了多少次，以及人推翻了它多少次。**

💡 第二半句最容易被漏掉。"人推翻规则的频率"就是**规则误报率**的代理指标。一条规则如果 90% 都被人工放行，它不是"保守"，它是**噪声**。

### ⑤ 可解释 + 可审计 + 对客户保密

> `[14:49:21]` **a decision nobody can explain, can't be defended to a customer, an auditor, or a regulator**

**译文**：**一个没人能解释的决定，无法向客户、审计师或监管者辩护**。

审计的要求被他说得很具体：引擎的和人工的决定都要记下**谁、决定了什么、为什么、什么时候**。

> `[14:49:38]` **the customer sees a state, declined, or in review, but never the rule that fired**

**译文**：**客户看到的只是一个状态：declined 或 in review，但永远看不到是哪条规则触发的**。

他的理由很直接：如果骗子知道 999 美元能过，**那个阈值就变成了他的操作说明**。

💡 最后这条是**安全边界**，不是产品体验问题。所以 `[15:31:26]` 演示里 Bob 看到的只有 `risk declined`：**不告诉他哪条规则、不告诉他上限**。这也解释了为什么 §16 的 review API 把 `reviewer` 和 `note` 做成必填——**能被审计的解释，必须由人写下**。

---

## 3. 决定一：risk 是 package，不是服务

> `[14:49:56]` **a risk service sounds natural, but then every decision is a network call inside every transfer**,

**译文**：**一个 risk 服务听起来很自然，但那样每个决定就变成每笔转账里的一个网络调用**——再多一个超时、多一次重试、多一个可能挂掉的东西。

放在 transfer 服务里则是"一次函数调用，它的记录就住在它所解释的那些转账旁边"。

### 反方论证（他自己给的，而且很诚实）

一个服务要靠**别的调用方**才能回本（deposits、conversions、signups），而今天只有转账一个。代价对比是：**一个包、一张表、一个状态** 对 **第 7 个服务**。

> `[14:51:04]` **it's the same call we made for FX last time, keep it in,**

**译文**：**这和上次 FX 是同一个决定：留在里面**。紧接着那半句是 **keep it separate**——留在里面，但保持独立。

于是包的边界很清楚：`internal/transfer/risk` **完全不知道转账是怎么存的**——信号进去，决定出来。

| | risk 服务 | risk 包（他选的） |
|---|---|---|
| 每次决策的成本 | 一次网络调用（超时 + 重试 + 熔断） | 一次函数调用 |
| 故障模式 | 风控挂了 → 转账怎么办（新问题） | 只有 Redis 一个外部依赖 |
| 数据一致性 | 决策记录和转账不在同一个库 | **同一个事务**（§13） |
| 什么时候该升级 | 有第二个调用方 | —— |

💡 三个词值得记：**in, separate, movable**。**"什么时候拆成服务"的正确答案不是"架构上更干净"，而是"有第二个调用方"。** 这条判据和 EP13 的"通知该独立"并不矛盾：通知**天然**有两个上游，而且**不在**关键路径上。

---

## 4. 决定二：screening 放在 saga 里，不放在 handler 里

> `[14:51:36]` **risk runs first, at the top of the pending step, before the hold**, **why not in the HTTP handler, before we answer 202, because then every request would wait on redis and the wallet**,

**译文**：**风控跑在最前面，在 pending 步的顶部，在 hold 之前**。**为什么不放在 HTTP handler 里、在返回 202 之前？因为那样每个请求都要等 Redis 和钱包**。

💡 这句话把 EP01 的"异步 202"重新解释了一遍：**转账接口的契约是"已受理"，不是"已通过风控"**。如果他真的在 handler 里同步等风控，那 202 就变成了一个假的异步——**客户端仍然要等整条链路的第一个外部依赖**。

screening 因此是**一个普通的 saga 步骤**：会重试、有 trace、被写进历史。而 `deny` 就是一个 `Rejection`，**和余额不足完全一样**：转账失败，而从来没有东西动过。

### 代码：`step` 只多了三行

```go
// saga.go
next, err := o.screen(ctx, t, s.next)
if err == nil {
    err = s.run(o.wallet, ctx, t)
}
...
t, err = o.store.Advance(ctx, t, next, Step{s.name, "succeeded", ""})
```

这段代码的结构值得看：**`screen` 返回的是"这一步成功之后该去哪"，而不是"要不要做这一步"**。所以 `allow` 时它原样返回 `s.next`，`review` 时返回 `InReview`，`deny` 时返回一个 `*Rejection`。

### `review` 仍然先 hold，然后停在 `in_review`

> `[14:52:15]` **our review still places the hold, but then the transfer goes to a new state, in review**, instead of funds heard,

**译文**：**review 也照样下 hold，但之后转账进入一个新状态 `in_review`**，而不是 `funds_held`。

之后的两个出口复用已有机制：**批准 → 前进到 `funds_held`，saga 照常 capture**；**被拒或超时 → 进 `compensating`，hold 被释放**——那套补偿一行不改。

### 为什么 review 也要 hold（这是全集最重要的一个"为什么"）

> `[14:52:47]` **why hold the money while it waits, because otherwise Alice could spend the same dollars twice**, **once in the transfer under review, and once somewhere else, while we think about it**,

**译文**：**为什么等待期间要扣住钱？因为否则 Alice 可以把同一笔美元花两次**：**一次花在那笔被审核的转账里，一次花在别处——就在我们思考的时候**。

💡 如果只是"标记为待审核"而不 hold，账户余额仍然可用，那么审核期间客户可以再转走同一笔钱，审核通过时已经没钱可扣。**hold 是"占位"，它把"审核中的钱"从可用余额里拿走**——这就是演示里 `[15:32:38]` 余额 3490 的来历（5000 − 15 + 5 − 1500 被 hold）。

```
                         ┌── screen: allow ──────────────▶ funds_held ──▶ completed
pending ── screen ───────┤
                         ├── screen: review ─▶ in_review ─┬─ approve ─▶ funds_held
                         │                               ├─ reject  ─▶ compensating ─▶ reversed
                         │                               └─ timeout ─▶ compensating ─▶ reversed
                         └── screen: deny ──────────────▶ failed (hold 从未发生)
```

---

## 5. 信号一：velocity（滑动窗口，不是计数器）

velocity 回答两个问题：**这个用户最近发了多少笔、一共多少钱**。他的直觉解释是：**突然的爆发就是脚本的样子**，或者是一个人**刚接管账户、正在把它清空**。

### 天真的实现有一个 race

> `[14:53:43]` **both read four, both check four against five, and allow, both write five, six transfers went through, and the counter says five**,

**译文**：**两个都读到 4，两个都拿 4 去和 5 比，都放行，两个都写 5——六笔转账过去了，而计数器说 5**。

💡 这是 EP6（行锁）和 EP7（幂等键）之后**同一个主题的第三次出现**：**读-改-写不是原子操作**。前两次用数据库解决（`SELECT FOR UPDATE`、主键冲突），这次轮到 Redis，解法是 **Lua 脚本**（§7）。

### 固定窗口会漏：边界处双倍

`INCR` + `EXPIRE` 已经是原子的，但它给的是**固定窗口**：第 9 分钟五笔，一分钟后窗口重置，再来五笔——**一分钟内十笔**。

> `[14:54:18]` that's **10 in a minute**, **a sorted set per user fixes that, one member per transfer scored by its time**, **drop the old ones, count the rest, and the window slides**

**译文**：那就是**一分钟十笔**。**每个用户一个 sorted set 就解决了：每笔转账一个成员，按时间打分，丢掉旧的、数剩下的，窗口就滑动了**。

| 方案 | 原子？ | 窗口精确？ | 问题 |
|---|---|---|---|
| `GET` → 检查 → `SET` | ❌ | ✅ | **竞态**：两个实例同时读到 4 |
| `INCR` + `EXPIRE` | ✅ | ❌ | 固定窗口边界处**双倍突发** |
| **sorted set + Lua** | ✅ | ✅ | 每用户一个 key，一次脚本调用 |

### 重试必须只算一次——靠 member 的身份

> `[14:54:52]` **the member is the transfers id, so when a saga step is retried, it adds the same member again, and counts once**,

**译文**：**成员就是转账 ID，所以当 saga 步骤重试时，它加进去的是同一个成员，只算一次**。

💡 这和 EP7 是**同一个思想换了存储**：**让"同一件事"在数据结构层面无法变成两件事**。幂等键在 Postgres 里靠主键，velocity 在 Redis 里靠 sorted set 的 member 唯一性（`ZADD ... NX`，§7）。

---

## 6. 决定三：Redis 挂了，`fail to review`

> `[14:55:08]` **fail open, and a fraudster gets no limits at all, for as long as the outage lasts**,

**译文**：**fail open，那么在故障持续期间，骗子完全不受限制**。

网关的限流器保护的是容量，在它那里 fail open 只花掉一些负载，从不花钱。他接着把三种选择摆在一起：**fail closed 会把所有人挡住**（连好客户一起）；**fail to review 也挡住，但钱被 hold 住**，好客户只是**等一个人**。

> `[14:56:01]` **never money, this one protects money, so it fails to review, never open for money, and never closed because of a cash**,

**译文**：**从来不是钱**。**这个东西保护的是钱，所以它 fail to review——对钱永不 open，也永不因为一次缓存故障而 closed**。

| 策略 | Redis 挂时 | 诈骗风险 | 好客户体验 | 适用对象 |
|---|---|---|---|---|
| **fail open** | 全部放行 | **暴增**（窗口内无人受限） | 无感 | 限流器（保护容量） |
| **fail closed** | 全部拒绝 | 无 | **所有支付失败** | 身份验证 |
| **fail to review** | 转人工 | 无（钱被 hold 住） | **等待**（有上限） | **钱的风控** |

> `[14:56:18]` **velocity unknown is just one more signal, and one more rule**

**译文**：**velocity unknown 只是又一个信号、又一条规则**——实现这条降级路径的全部代价，就是这十几行。

💡 这是全集最优雅的一处设计：`fail to review` **不是一条错误处理分支**，而是**一个信号 + 一条规则**（`velocity_unknown` → `review`）。架构上的"优雅"往往表现为：**降级路径复用主路径的机制，而不是另写一套**。

---

## 7. `velocity.lua`：一个脚本，四步，全原子

脚本放在 `internal/transfer/risk/velocity.lua`，**就放在嵌入它的那个 go 文件旁边**。sorted set 的内容在注释里写明了：**每个成员是一笔转账——ID 和金额——按我们第一次看到它的时间打分**。

```lua
-- velocity.lua
local t = redis.call('TIME')
local now = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)
local count_window = tonumber(ARGV[2])
local amount_window = tonumber(ARGV[3])

-- Forget what's older than the longer window. Then add this transfer. NX: a
-- retry of the same transfer keeps its first time, and counts once.
redis.call('ZREMRANGEBYSCORE', KEYS[1], '-inf', now - amount_window)
redis.call('ZADD', KEYS[1], 'NX', now, ARGV[1])
redis.call('PEXPIRE', KEYS[1], amount_window)

-- How many in the count window, and how much in the amount window.
local count = redis.call('ZCOUNT', KEYS[1], now - count_window, '+inf')
local amount = 0
for _, member in ipairs(redis.call('ZRANGE', KEYS[1], 0, -1)) do
  amount = amount + tonumber(string.match(member, ':(%d+)$'))
end
return {count, amount}
```

### 逐行

> `[14:56:54]` **then the time, from read this is on clock, so every instance agrees**,

**译文**：**然后取时间——用的是 Redis 自己的时钟，所以每个实例都一致**。

💡 和 EP7 的 "`expired` 由 Postgres 计算"是**同一条原则**：**多副本部署时，时间必须来自那个共享的东西**。五个 transfer 实例的 `time.Now()` 是五个不同的值，Redis 的 `TIME` 只有一个。

接下来是**从参数来的两个窗口**，以及**按较长窗口裁剪**——这样一个安静用户的 key 会自己消失。然后是 `ZCOUNT` 数出计数窗口内的笔数，再循环遍历成员把金额加起来。他补了一句：**网关对每用户的限流，封顶了它能有多长**。

> `[14:57:12]` **it's a log of one user's day, which is small**,

**译文**：**那是一个用户一天的日志，很小**。

💡 这三句是**复杂度分析**，不是实现细节：`ZRANGE 0 -1` 是 O(n)，理论上很糟，但 n 被"每用户每天的转账数"和"网关限流"双重封顶。**"这个循环会不会爆"的正确答案永远是"上限在哪"，而不是"能不能改成 O(log n)"**。

### 两个窗口，一个 key

`ZREMRANGEBYSCORE` 按**较长的**窗口裁剪（天），`ZCOUNT` 按**较短的**窗口计数（10 分钟），金额求和用整个集合（天）。所以**计数窗口必须 ⊆ 金额窗口**，否则脚本会把计数需要的记录提前删掉。§17 有一条启动时的显式校验。

### `go:embed` + `EVALSHA`

> `[14:57:47]` **go embed puts the script into the binary, and new script wraps it, after the first call, only its hash is sent, with evil sha**,

**译文**：**`go:embed` 把脚本放进二进制，`redis.NewScript` 包住它；第一次调用之后，只发它的哈希——用 EVALSHA**。

> `[14:58:23]` so **editors highlight it as lower, and a code review reads it as code, not as a string**,

**译文**：脚本住在自己的文件里，所以**编辑器把它当 Lua 高亮，code review 把它当代码读，而不是当字符串读**。

```go
//go:embed velocity.lua
var velocityLua string

var velocityScript = redis.NewScript(velocityLua)

func (v *Velocity) Record(ctx context.Context, user, id uuid.UUID, amount int64) (Recent, error) {
	key := "risk:velocity:" + user.String()
	member := fmt.Sprintf("%s:%d", id, amount)
	res, err := velocityScript.Run(ctx, v.rdb, []string{key}, member,
		v.countWindow.Milliseconds(), v.amountWindow.Milliseconds()).Int64Slice()
	...
	return Recent{Count: int(res[0]), Amount: res[1]}, nil
}
```

💡 三个好处叠在一起：**语法高亮**、**可 review**、**可测试**。反面做法是把 Lua 写成 Go 的原始字符串常量——那样它在 diff 里就是一团没有结构的文本。

**`Record` 既是"写入"又是"读取"**——因为它必须在同一个原子操作里完成"加入自己 + 数出结果"。这就是为什么它不叫 `Add` 也不叫 `Count`。

---

## 8. 规则引擎：`Decision` 是一个有序的 int

> `[15:00:09]` a decision **is an int, and the order is the point**, **allow, review, deny, from weakest to strongest**, **when two rules disagree,**

**译文**：一个 decision **就是一个 int，而顺序才是重点**：**allow、review、deny，从最弱到最强**。**当两条规则意见不同**，值大的赢——所以内置的 `max` 就够了。

```go
type Decision int

const (
	Allow  Decision = iota // go ahead
	Review                 // hold the money, and ask a person
	Deny                   // refuse, before any money moves
)
```

💡 **用 `iota` 的顺序承载语义**，是这一集最小的一个决定，也是收益最高的一个：合并逻辑变成一行 `a.Decision = max(a.Decision, d)`，没有 if/else 树，没有优先级表。代价是**顺序一旦发布就不能改**——所以它值得一句注释。

### Signals：先采集，规则不碰 IO

> `[15:01:03]` **they are gathered first, so the rules never do IO**, **a rule is a pure function of its signals**, **fast, deterministic, and trivial to test**,

**译文**：**信号先被采集好，所以规则永不做 IO**。**规则是信号的纯函数：快、确定、测试起来轻而易举**。

信号包括：金额（永远是美分）、发送方最近的转账、**它是否有答案**、收款钱包是否被冻结、钱包有多新、发送方以前是否付过它。真实系统还有几十个（设备、IP、国家），**每一个都只是这里多一个字段**。

```go
type Signals struct {
	Amount         int64         // in US cents, whatever the currency
	Recent         Recent        // the sender's recent transfers, this one included
	RecentUnknown  bool          // Redis didn't answer
	ReceiverFrozen bool          // the receiving wallet can't be paid
	ReceiverAge    time.Duration // since the receiving wallet was opened
	PaidBefore     bool          // the sender has paid this wallet before
}
```

💡 "信号是一个 struct，规则是它的纯函数"这个结构，**把"加一个信号"的成本降到了加一个字段**，同时把"加一个 IO"的成本抬高到了"必须改采集层"。这是**故意的摩擦**。

### Rule 接口 + Check：大多数规则只是一个条件

规则是一个只有一个方法的接口：**看信号，然后请求一个带理由的决定**。大多数规则只是条件，所以 `Check` 是常用的那种：

```go
type Check struct {
	Name     string // the reason it gives: stable, so we can count it
	Decision Decision
	Match    func(s Signals) bool
}

func (c Check) Evaluate(s Signals) (Decision, string) {
	if c.Match(s) {
		return c.Decision, c.Name
	}
	return Allow, ""
}
```

而**某天一个打分模型变成一条规则，也只是另一个实现了 `Rule` 的类型**。

💡 `Name` 的注释是 **"stable, so we can count it"**——**理由字符串同时是日志、是数据库里的数组元素、是 Prometheus 的维度**。所以它必须稳定：**改一个字，历史数据就对不上了**。

### Engine：**不早停**

> `[15:02:27]` **even after a deny, we could stop early, but a record that says the receiver was frozen, and the amount was large, tells a reviewer, and whoever tunes the rules,**

**译文**：**即使已经 deny，我们本可以提前停——但一条"收款方被冻结、而且金额很大"的记录，对审核员和调阈值的人价值大得多**。

```go
func (e *Engine) Evaluate(s Signals) Assessment {
	var a Assessment
	for _, r := range e.rules {
		if d, reason := r.Evaluate(s); d != Allow {
			a.Decision = max(a.Decision, d)
			a.Reasons = append(a.Reasons, reason)
		}
	}
	return a
}
```

💡 **"不早停"是这一集最反直觉的一行**。从性能看它是浪费（7 条规则 × 每笔转账），从**可解释性**看它是全部价值所在。测试 `[15:05:34]` 专门钉住了它：`deny` 的同时两个理由都保留。

---

## 9. 七条规则：阈值从配置来

> `[15:03:18]` **tuning them is the risk team's job, and it shouldn't need a release**,

**译文**：阈值来自配置：**调它们是风控团队的活，不该需要一次发布**。

```go
type Limits struct {
	MaxCount       int           // transfers per CountWindow: one more is denied
	CountWindow    time.Duration // like ten minutes
	MaxAmount      int64         // sent per AmountWindow: more needs a review
	AmountWindow   time.Duration // like a day: at least CountWindow
	ReviewAbove    int64         // one transfer this big needs a review
	FirstTimeAbove int64         // the most a new wallet, or a new recipient, gets without one
	NewWalletAge   time.Duration // a wallet younger than this is new
}
```

`Rules()` 返回规则，按顺序，**每条是一行一个 `Check`**——好读、好列、好测。

| # | 名字（= 写入数据库的理由） | 条件 | 决定 | 默认阈值 |
|---|---|---|---|---|
| 1 | `receiver_frozen` | 收款钱包被冻结 | **deny** | — |
| 2 | `velocity_count` | 计数窗口内笔数 > | **deny** | 5 笔 / 10 分钟 |
| 3 | `velocity_amount` | 金额窗口内总额 > | review | 200,000 分 / 天 |
| 4 | `velocity_unknown` | Redis 没回答 | review | — |
| 5 | `large_amount` | 单笔 ≥ | review | 100,000 分 |
| 6 | `new_wallet` | 钱包年龄 < 且金额 > | review | 24h / 25,000 分 |
| 7 | `new_recipient` | 从未付过且金额 > | review | 25,000 分 |

### 为什么只有两条 deny

> `[14:59:53]` **notice that most rules review, and only to deny, a deny is final,**

**译文**：**注意大多数规则都是 review，只有[两条]是 deny——deny 是终局**（他紧接着说，它还会惹恼好客户）。

他说 10 分钟内第 6 笔是 deny，而一天超过 2000 美元是 review，**因为"很多小额转账可以攒成一笔大的"**——那是一种可能，不是事实。

💡 这两个理由合起来是一条**风险哲学**：**只有"无歧义的事实"才 deny**（钱包被冻结、脚本式的笔数），**"可疑但可能是真的"一律 review**（大额、新钱包、新收款人）。这条分界线就是"可解释"和"可辩护"的分界线。

规则 6 和 7 对应两个经典骗局：**钱骡**（新账户收赃款再转出）和**账户接管**（第一笔付款打给新主人）。两者的阈值都从 250 美元起——低于这个数，第一笔正常付款不受打扰。

---

## 10. 测试：阈值写在测试里，Redis 必须是真的

> `[15:04:25]` **an engine with our rules, and limits written right here, so changing a default in the configuration can never break a test**,

**译文**：**一个装着我们规则的引擎，阈值直接写在这里**——**这样改配置里的默认值永远不会弄坏测试**。

每一行只改普通转账的一处，并写明期望：**决定，然后是理由，合并成一行文本**。

```go
{"ordinary", func(s *risk.Signals) {}, "allow"},
{"receiver frozen", func(s *risk.Signals) { s.ReceiverFrozen = true }, "deny receiver_frozen"},
{"sixth in ten minutes", func(s *risk.Signals) { s.Recent.Count = 6 }, "deny velocity_count"},
{"$999.99", func(s *risk.Signals) { s.Amount = 99_999 }, "allow"},
{"deny wins, reasons kept", func(s *risk.Signals) { s.ReceiverFrozen, s.Amount = true, 150_000 },
	"deny receiver_frozen large_amount"},
```

**`$999.99` / `$1,000`、窗口内第 5 笔 / 第 6 笔、`$250` / 第 6 笔**——每一位都是**边界的两侧**。他说这两行"钉住了边缘"。

💡 **阈值类代码的 bug 几乎全在 `>` 和 `>=` 上**，而这类 bug 只有成对的行才能发现。

### 两个测试：一个测顺序，一个测原子

```go
// velocity_test.go —— 重试只算一次
record(uuid.New(), 1500, risk.Recent{Count: 1, Amount: 1500})
record(retried, 2500, risk.Recent{Count: 2, Amount: 4000})
record(retried, 2500, risk.Recent{Count: 2, Amount: 4000}) // a retry counts once
```

```go
// velocity_test.go —— 50 个实例同时写，计数必须是 1..50 各一次
for i := range counts {
	wg.Go(func() {
		r, err := v.Record(t.Context(), user, uuid.New(), 100)
		...
		counts[i] = r.Count
	})
}
wg.Wait()
slices.Sort(counts)
for i, n := range counts {
	if n != i+1 {
		t.Fatalf("counts = %v, want 1 to 50, once each", counts)
	}
}
```

> `[15:07:02]` and the erase from the slide, so **every count from 1 to 50 must appear exactly once**,

**译文**：还有幻灯片上那个竞态测试：**从 1 到 50 的每个计数都必须恰好出现一次**。

💡 这个断言的**鉴别力**极高：任何 read-then-write 的实现都会产生**重复的计数**，而这个断言会立刻失败。**它不可能碰巧通过。**

### 为什么用真的 Redis

> `[15:04:08]` **because a fake would only test our fake, not the lure**,

**译文**：velocity limiter **需要真的 Redis**：**因为一个假的只会测试我们的假货，而不是 Lua 脚本本身**。

💡 这是**测试策略的分界线**：**被测对象是"脚本在 Redis 里的行为"时，不能 mock Redis**。而 `main_test.go` 用 EP15 的 `testkit` 起一个真容器，**整个包只起一次**。

---

## 11. 钱包侧：一个新的 RPC 和一个新字段

两个信号来自钱包：**收款钱包是否被冻结**，以及**它是什么时候开的**。两者都答不了现有的 RPC——`GetWallet` 只给用户看自己的钱包。

所以新 RPC 放进 `HoldService`（**"给我们自己服务用的 API"**）：`DescribeWallet`，注释直接写明它存在的理由——**转账在 hold 之前要查的东西**。

```proto
service HoldService {
  rpc Capture(CaptureRequest) returns (CaptureResponse);
  rpc Release(ReleaseRequest) returns (ReleaseResponse);
  // DescribeWallet returns anyone's wallet, and its status: what a transfer
  // checks before it holds money.
  rpc DescribeWallet(DescribeWalletRequest) returns (DescribeWalletResponse);
}

message Wallet {
  ...
  // A frozen wallet can't send or receive money.
  bool frozen = 5;
}
```

> `[15:08:30]` **a new field with a new number, is backwards compatible, old clients ignore it, and old servers never send it, which reads as false**,

**译文**：**新字段用新编号，就是向后兼容的：旧客户端忽略它，旧服务端从不发它——读出来就是 false**。

💡 这是 protobuf 兼容性的**教科书三句话**。`frozen = 5` 用**新编号**，绝不复用一个已删除的编号。另外 `buf lint` 要求**每个 RPC 都有自己的一对请求/响应消息**，即使看起来和别的一样；`buf breaking` 再对着上一集的分支检查**没弄坏任何一个客户端**。

### 早检查 vs 晚检查：两个都有，理由是"覆盖率"

> `[15:09:41]` **the capture still checks the receiver too, a wallet can be frozen between our check and the capture milliseconds later, or a day later**,

**译文**：**capture 仍然会检查收款方——钱包可能在我们检查之后、capture 之前被冻结，可能只差几毫秒，也可能差一天**。

> `[15:09:58]` **the early check is for the common case, and the late one is the guarantee**,

**译文**：**早的检查是为了常见情况，晚的检查才是保证**。

💡 这个区分适用于**所有"检查 + 使用"的竞态**：早检查**优化**（避免无谓的 hold + release，省两次 RPC），晚检查**保证正确性**。**两者都不能删**。演示里 `[15:35:39]` 直接验证了早检查的收益：钱包被冻结后，20 美元那笔"从 pending 直接 failed"，**连 hold 都没发生**——而 EP12 里同样的场景要经历 hold → capture 失败 → release。

---

## 12. 数据库：migration 4

### 状态是一个 CHECK，不是 enum

> `[15:10:16]` **in episode 12 we made state a check instead of an enum, with a comment, states come and go as the saga grows, this is that day**,

**译文**：**第 12 集我们把 state 做成 CHECK 而不是 enum，还写了注释：状态会随 saga 长大而增减——今天就是那一天**。

```sql
ALTER TABLE transfers DROP CONSTRAINT transfers_state_check;
ALTER TABLE transfers ADD CONSTRAINT transfers_state_check CHECK (state IN
    ('pending', 'in_review', 'funds_held', 'completed', 'compensating', 'failed', 'reversed'));

DROP INDEX transfers_due_idx;
CREATE INDEX transfers_due_idx ON transfers (next_attempt_at)
    WHERE state IN ('pending', 'in_review', 'funds_held', 'compensating');

-- Has this user paid this wallet before?
CREATE INDEX transfers_paid_idx ON transfers (user_id, to_wallet_id)
    WHERE state = 'completed';
```

`transfers_due_idx` 也加上 `in_review`，**因为一笔在审核中的转账在审核超时后就又到期了**。

💡 `transfers_due_idx` 的 `WHERE` 子句是**"哪些状态会被 worker 捡起来"的唯一真源**：它必须和 `ClaimTransfers` 的 `WHERE state IN (...)` **逐字一致**。不一致的后果是"某个状态的转账永远不被处理"——**而这正是最容易在加状态时漏掉的地方**。所以 `transfers.sql` 也同步改了同一行。

### `risk_decisions`：只能追加的审计表

> `[15:11:10]` **the reasons, as a text array who decided, and not, and when, rows are only ever added, nothing updates or deletes a decision**,

**译文**：**理由（text 数组）、谁决定的、备注、什么时候。行只会被追加——没有任何东西 update 或 delete 一个决定**。

```sql
CREATE TABLE risk_decisions (
    id          bigint      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    transfer_id uuid        NOT NULL REFERENCES transfers (id),
    decision    text        NOT NULL CHECK (decision IN
                    ('allow', 'review', 'deny', 'approve', 'reject')),
    reasons     text[]      NOT NULL DEFAULT '{}',
    decided_by  text        NOT NULL, -- the risk engine, or a reviewer
    note        text        NOT NULL DEFAULT '',
    created_at  timestamptz NOT NULL DEFAULT now()
);
```

`decision` 的 CHECK 把两个来源的词汇表钉在一起：**引擎给 `allow/review/deny`，人给 `approve/reject`**。

💡 这是 EP2 的"账本只追加"思想**第二次**出现在非账本的表上：**审计表不是状态，是历史**。所以它**没有 `updated_at`，没有唯一约束**——一笔转账可以有多条决定（引擎一条、人一条，甚至重试导致多条引擎决定）。

一条 `text[]` 让理由**可查询**：`unnest(reasons)` 之后就能按规则名分组计数。演示最后那条"风控团队会做的查询"就是这么来的——**阈值是靠数据调的，不是靠直觉**（`[15:35:39]`）。

### down migration 故意会失败

> `[15:11:44]` **it fails if a transfer is still in review, and that's right, a rollback mustn't quietly lose a state that holds someone's money**,

**译文**：**如果有转账还在 `in_review`，它会失败——这是对的：回滚绝不能悄悄丢掉一个扣着别人钱的状态**。

💡 这是**本集最值得抄走的一个实践**：**回滚脚本应该因为"数据不允许"而失败，而不是把数据迁就成旧 schema**。`ALTER TABLE ... ADD CONSTRAINT` 会在已有行不满足时直接报错，这正好是想要的行为。

---

## 13. `store.go`：`ReviewTimeout`、`advance(extra)`、`Review`

### 一个新设置：钱不能永远被扣着

`ReviewTimeout` 是"一笔转账可以在审核里等多久，然后被拒绝"，**默认一天**（写在 `NewStore` 里），而**测试可以把它变成一个很小的值**。

```go
type Store struct {
	pool *pgxpool.Pool
	q    *transferdb.Queries
	// ReviewTimeout is how long a transfer waits in review before it's
	// rejected: nobody's money stays held forever.
	ReviewTimeout time.Duration
}
```

### `advance` 多了一个 `extra` 参数

> `[15:14:02]` **extra, a function that runs in the same transaction**, **advance passes nil, a reviewer's decision will use it**, **though decision and the move it causes commit together, or not at all**,

**译文**：**`extra`：一个在同一个事务里运行的函数**。**`Advance` 传 nil，审核者的决定会用它**——**这样决定和它引起的状态变化一起提交，或者一起不提交**。

```go
func (s *Store) advance(
	ctx context.Context, t Transfer, next State, step Step, extra func(*transferdb.Queries) error,
) (Transfer, error) {
	...
	if extra != nil {
		if err := extra(q); err != nil {
			return err
		}
	}
	return enqueue(ctx, q, moved)
}
```

💡 这是**EP7 那条原则的第四次应用**：**需要同时成立的东西，必须在同一个事务里**。这里的同时成立是：**"审核者批准了"这条审计记录 ⟺ "转账从 `in_review` 前进到 `funds_held`"**。如果分两个事务，崩溃在中间就会产生"批准了但没生效"或"生效了但没有批准记录"——**后者不可审计，前者不可解释**。

### 等待：`next_attempt_at` 从"立刻"变成"现在 + 等待"

```sql
UPDATE transfers
SET state = @next_state, failure_reason = @failure_reason, attempts = 0,
    next_attempt_at = now() + make_interval(secs => @wait_seconds),
    version = version + 1, updated_at = now()
WHERE id = @id AND state = @state AND version = @version
RETURNING *;
```

事务之前先算出等待时间：**0，除非这笔转账正在进入 review**。

💡 **超时不是定时器，是数据**。没有 `time.AfterFunc`，没有延迟队列——**只是把 `next_attempt_at` 推到未来**。这让"审核超时"和 EP6 的"重试退避"共用同一套机制（`ClaimTransfers` 按 `next_attempt_at <= now()` 取活）。**一个新的时间语义，零个新的基础设施。**

### 事件：什么时候写 outbox

"只在 saga 结束时写事件"那一行没了。现在是 `enqueue` **按状态挑事件**：

```go
switch t.State {
case Completed:
	typ = transferevents.Completed
case Failed, Reversed:
	typ = transferevents.Failed
case InReview:
	typ = transferevents.ReviewRequired
default:
	return nil
}
```

> `[15:13:11]` **it's not about a finished transfer, so it's a new kind of event, a transfer is waiting for a person**, **consumers that only know completed and failed, simply skip it**,

**译文**：**它不是关于一笔已完成的转账，所以是一种新事件：一笔转账在等人**。**只知道 completed 和 failed 的消费者，直接跳过它**。

他说这**就是为什么事件类型是"带版本的名字"**。

💡 注意演示里：**通知服务只加了一个 `case`，webhook 只加了一个字符串进白名单**。已有消费者不认识的类型**自动跳过**——这正是 EP11 用 `transfer.completed.v1` 这种命名换来的**可扩展性**。

### `Review`：一个事务，两个结果

`Verdict` 是"一个人的决定：批不批、谁、一条备注"。批准 → `funds_held`；拒绝 → `compensating` + 理由 `review_rejected`。

```go
func (s *Store) Review(ctx context.Context, t Transfer, v Verdict) (Transfer, error) {
	if t.State != InReview {
		return Transfer{}, ErrNotInReview
	}
	next, outcome, decision := FundsHeld, "succeeded", "approve"
	if !v.Approve {
		next, outcome, decision = Compensating, "rejected", "reject"
		t.FailureReason = "review_rejected"
	}
	step := Step{"review", outcome, v.Note}
	moved, err := s.advance(ctx, t, next, step, func(q *transferdb.Queries) error { ... })
	if errors.Is(err, ErrStale) {
		return Transfer{}, ErrNotInReview
	}
	return moved, err
}
```

`ErrNotInReview` 是一个 **conflict（409）**，含义是：**这笔转账没在等决定——它从来没等过，或者别人、或者超时，先到了。**

💡 **两层防护**，和 EP12 的 `version` 是同一套：① `t.State != InReview` 挡掉"本来就不在审核"的请求；② 乐观锁（`WHERE version = @version`）挡掉"读完之后被别人改了"。**`ErrStale` 被翻译成 `ErrNotInReview`**，因为对调用方来说它们是同一件事：**你来晚了**。

---

## 14. `screen.go`：采集信号，不做判断

`Screener` 是"任何能评估一笔转账的东西"——一个接口，**这样 saga 测试可以用假货**。`RiskScreener` 是真的那个。

```go
type Screener interface {
	Screen(ctx context.Context, t Transfer) (risk.Assessment, error)
}

type RiskScreener struct {
	engine   *risk.Engine
	velocity *risk.Velocity
	wallets  walletv1.HoldServiceClient
	store    *Store
	rates    fx.Provider
	logger   *slog.Logger
}
```

构造函数**显式接收所有依赖，没有全局变量**——所以测试可以用一个假的钱包客户端造一个。

### 采集顺序是有讲究的

> `[15:17:45]` **then paid before, the signals, velocity goes last, so a transfer that couldn't gather the others, never adds to its user's count**,

**译文**：然后是 `PaidBefore`。**信号里 velocity 放最后，这样一笔连其他信号都采集不到的转账，永远不会被加进它用户的计数**。

前面还有一步：如果**收款钱包不存在**，那是一个 rejection——**走 saga 步骤用的同一个函数**，所以转账**在这里、在 hold 之前**就失败，而不是先被 hold、再被冲正。

💡 "velocity 放最后"是一个**副作用顺序**的设计：velocity 会**写** Redis。如果放在前面，一笔注定要被拒绝的转账（比如收款钱包不存在）也会污染该用户的 velocity 计数。**先只读、后写**，是一条通用规则。

### 金额换算：向上取整

> `[15:18:20]` **it only gathers facts, in dollars, our limits are in dollars**, so **a transfer in euros or yen is converted with last episodes FX package, rounding up, so no limit is ever dodged by a fraction of a cent**,

**译文**：**它只采集事实——以美元计，因为我们的限额是以美元计的**。所以**一笔欧元或日元的转账会用上一集的 FX 包换算，向上取整，这样任何限额都不会被一分钱的零头绕过**。

```go
func (s *RiskScreener) inDollars(ctx context.Context, t Transfer) (int64, error) {
	if t.Currency == "USD" {
		return t.Amount, nil
	}
	rate, err := s.rates.Rate(ctx, t.Currency, "USD")
	if err != nil {
		return 0, err
	}
	return fx.Convert(t.Amount, t.Currency, "USD", rate, fx.Up)
}
```

💡 **`fx.Up` 是安全方向的舍入**：向上取整意味着**换算后的金额只会更大**，阈值只会更早触发。如果向下取整，攻击者就能用"刚好差一点点"的外币金额反复绕过限额。EP18 讲了四种舍入方向，这里是**"舍入方向由使用场景决定"的第五个例子**。

最后一句自我限定很重要：**这个文件里一点规则逻辑都没有，它只采集事实**（`[15:18:02]`）。Redis 失败时它只记日志、标记 `RecentUnknown`，**决定权仍然在规则手里**。

---

## 15. 编排器：`screen` 与 `review` 两步

`saga` 那张表**多了一行**：

```go
var saga = map[State]struct {
	name     string
	run      func(Wallet, context.Context, Transfer) error
	next     State
	rejected State
}{
	Pending:      {"hold", Wallet.Hold, FundsHeld, Failed},
	InReview:     {"review", timedOut, "", Compensating},
	FundsHeld:    {"capture", Wallet.Capture, Completed, Compensating},
	Compensating: {"release", Wallet.Release, Reversed, ""},
}
```

> `[15:19:52]` **timed out is the review step, the orchestrator only claims a transfer in review once its deadline has passed**, or if this runs, **nobody decided in time,**

**译文**：**`timedOut` 就是 review 步：编排器只在截止时间过了之后才认领一笔 `in_review` 的转账**。如果跑到这一步，**说明没人及时决定**——于是它拒绝，理由 `review_timed_out`。

```go
func timedOut(Wallet, context.Context, Transfer) error {
	return &Rejection{Reason: "review_timed_out"}
}
```

💡 这个函数的**签名和 hold/capture/release 一样**，但它**不调用钱包**——它只是**返回一个 rejection**。`InReview` 这一行的 `next` 是空字符串（因为永远走 rejection 分支）。**状态机表里的"空"也是信息。**

### 重试会重复 screening，这没问题

> `[15:20:30]` **the pending step runs again, and screens again, that's fine, velocity counts each transfer once, the other signals are fresh**,

**译文**：hold 因为钱包挂了而失败时，**pending 步会再跑一次、再 screen 一次——没关系：velocity 对每笔转账只算一次，其他信号是新鲜的**。

而且**第二次决定也会被记录：引擎的每一次审视都在案**。如果服务在"做出决定"和"hold"之间崩了，租约到期，另一个实例再 screen 一次——**hold 仍然只发生一次，因为它的 ID 就是转账的 ID**。

💡 这三段合起来是**"至少一次 + 幂等"**的又一次胜利：screening 可以跑很多次，**因为它没有副作用**（写审计表是追加，velocity 靠 member 唯一）。**重试安全 ≠ 不重试，而是重试也不出错。**

### 指标

> `[15:21:09]` **in metrics.go, risk decisions total by decision, with every series starting at zero, a sudden jump in denies is either an attack, or a rule that's wrong,**

**译文**：**在 `metrics.go` 里，`risk_decisions_total` 按 decision 分组，每条序列从 0 开始**。**deny 突然跳升，要么是攻击，要么是规则错了**——不管哪种，"都该有人被叫醒"。

```go
riskDecisions = promauto.NewCounterVec(prometheus.CounterOpts{
	Name: "risk_decisions_total",
	Help: "Transfers the risk engine allowed, sent to review, or denied.",
}, []string{"decision"})

func init() {
	for _, d := range []risk.Decision{risk.Allow, risk.Review, risk.Deny} {
		riskDecisions.WithLabelValues(d.String())
	}
}
```

💡 "**每条序列从 0 开始**"是 EP06 就讲过的细节：`rate()` / `increase()` 在**第一次**出现时无法计算增量，除非序列已经存在。**先 `WithLabelValues` 一次**，就是让它在 0 时刻存在。

---

## 16. HTTP：review API 为什么在 `/internal/`

> `[15:21:41]` the API belongs to the transfer service, **under slash internal, and the gateway never routes it**,

**译文**：这个 API 属于 transfer 服务，**挂在 `/internal/` 下，而网关永不路由它**。

```go
// RegisterInternal adds the review API to mux, for our risk team's tools.
// The gateway never routes /internal/: only our own network can reach it.
func (h *Handler) RegisterInternal(mux *http.ServeMux) {
	mux.Handle("POST /internal/transfers/{id}/approve", httpx.HandlerFunc(h.review(true)))
	mux.Handle("POST /internal/transfers/{id}/reject", httpx.HandlerFunc(h.review(false)))
}
```

> `[15:22:53]` **it decodes a reviewer and a note, and both are required, a decision without a reason is exactly what an auditor asks about**,

**译文**：**它解码一个 `reviewer` 和一个 `note`，两个都必填——一个没有理由的决定，正是审计师会追问的东西**。

```go
var v apperr.ValidationError
if req.Reviewer == "" {
	v.Add("reviewer", "is required")
}
if req.Note == "" {
	v.Add("note", "is required: say why")
}
```

之后它**加载转账、应用判决、唤醒编排器**，所以 **capture 或 release 立刻就跑**。他还提了一句：在更大的团队里要"四眼原则"——大额转账不能一个人批。

### 同一个转账，两个视角

客户在这条链路的另一头：他拿到的只有一句 `risk declined`，**看不到哪条规则、也看不到限额**——这正是 §2 ⑤ 想要的分层。

而审核者看到的是 `reasons`、`note` 和 `decided_by`——**同一笔转账，两种可见度**。

演示里有一处很关键：**通过网关打 `/internal/...` 得到 404**。**这不是缺功能，这是安全属性**——"网关只路由它认识的东西，而 `/internal` 不在其中"。EP21 会在它前面加 mTLS，并从**登录身份**而不是请求体里取 `reviewer`。

---

## 17. 装配：配置、`main.go`、compose

```go
Risk: risk.Limits{
	MaxCount:       env.Int("TRANSFER_RISK_MAX_COUNT", 5),
	CountWindow:    env.Duration("TRANSFER_RISK_COUNT_WINDOW", 10*time.Minute),
	MaxAmount:      int64(env.Int("TRANSFER_RISK_MAX_AMOUNT", 200_000)),
	AmountWindow:   env.Duration("TRANSFER_RISK_AMOUNT_WINDOW", 24*time.Hour),
	ReviewAbove:    int64(env.Int("TRANSFER_RISK_REVIEW_ABOVE", 100_000)),
	FirstTimeAbove: int64(env.Int("TRANSFER_RISK_FIRST_TIME_ABOVE", 25_000)),
	NewWalletAge:   env.Duration("TRANSFER_RISK_NEW_WALLET_AGE", 24*time.Hour),
},
```

> `[15:23:48]` and **one check, the count window can't be longer than the amount window, because the script trims by the longer one**,

**译文**：还有**一条校验：计数窗口不能比金额窗口长，因为脚本是按较长的那个裁剪的**。

```go
if c.Risk.CountWindow > c.Risk.AmountWindow {
	env.Invalid("TRANSFER_RISK_COUNT_WINDOW", "must not be longer than TRANSFER_RISK_AMOUNT_WINDOW")
}
```

💡 这条校验的**价值在于它防的是一个沉默的错误**：如果 `CountWindow=1h` 而 `AmountWindow=10m`，脚本每 10 分钟就把 1 小时内的记录删了，**计数会莫名其妙偏小**。**跨字段的约束必须在启动时检查**——单个字段的默认值看不出这个问题。

生产上这些阈值常常放在配置服务里，**这样风控团队能在几分钟内改一个阈值，并带自己的 review 和变更历史**。

> `[15:24:38]` **Redis isn't a readiness check, without it, transfers still flow into review**,

**译文**：**Redis 不是 readiness 检查：没有它，转账照样流动，只是进了 review**。

```go
// Redis keeps the velocity counters. Like the gateway's limiter, it's never
// a reason to be unready: without it, transfers go to review.
rdb, err := redis.NewClient(cfg.RedisURL)
```

同样地，用户路由照旧注册在 token 检查之后，而 **internal 路由挂在最外层 mux 上、不要求用户 token**——因为用户永远到不了那里。

💡 **"不进 readiness"是一个架构声明**：它等价于"这个依赖失效不会让服务不可用"。这和 §6 的 `fail to review` 是**同一个决定的两种表达**——一个在代码里，一个在编排系统里。**如果 Redis 进了 readiness，K8s 会把所有 transfer 实例摘掉，那才是真正的支付中断。**

---

## 18. 为什么超时是"拒绝"，不是"批准"

> `[15:22:17]` **why reject when time runs out, instead of approving, or waiting forever, because held money is still the customer's money**,

**译文**：**为什么时间到了是拒绝，而不是批准，或者永远等下去？因为被扣住的钱仍然是客户的钱**。

如果一天里没人替这笔转账担保，它就退回去，客户可以再试，或者打电话。**24 小时是一个设置。**

| 超时策略 | 客户的钱 | 我们的风险 | 客户体验 |
|---|---|---|---|
| 批准 | 可能被骗子拿走 | **最大** | 无感（但可能是盗窃） |
| 永远等 | 被无限期扣住 | 中 | **最差**：钱消失了 |
| **拒绝 + 释放**（他选的） | **立刻回到手里** | 低（可疑交易不执行） | 要重试，但**钱在** |

💡 这个选择的**判据是"谁承担不确定性"**：审核没完成时，**不确定性应该由流程承担，而不是由客户的钱承担**。同时它给了一个**明确的上界**——"最多一天"是客户可以理解、客服可以承诺的话术。

---

## 19. 现场演示：六个转账，五种结局

`api/risk.http` 是可以直接跑的完整脚本（Alice 充值 5000，Bob 开户）。

| 步骤 | 金额 | 结果 | 触发的规则 |
|---|---|---|---|
| Alice → Bob | $15 | `completed` | 无（新钱包和新收款人的阈值都是 250） |
| Bob → Alice ×6 | $1 × 6 | **第 6 笔失败** `risk_declined` | `velocity_count` |
| Alice → Bob | $1500 | `in_review` → 批准 → `completed` | `large_amount` + `new_wallet` |
| Alice → Bob | $1200 | `in_review` → 拒绝 → `reversed` | `large_amount` + `new_wallet` + `velocity_amount` |
| Bob 钱包被冻结后 Alice → Bob | $20 | `failed`，**hold 未发生** | `receiver_frozen`（deny 胜出） |

> `[15:29:46]` **but it can't stop someone who means to pay 6 times, that's velocity's job**,

**译文**：幂等能拦住"一次重试付两次钱"，**但它阻止不了一个真心想付 6 次的人——那是 velocity 的活**。

演示里那个 REST client **每次都生成新的幂等键**，所以是 6 笔不同的转账，**就像一个拿着新鲜 key 的脚本**。

💡 **这句话是 EP07 和 EP19 的分界线**，也是很多人对幂等的误解：**幂等键保护"同一意图"，velocity 保护"多个意图"**。攻击者每次都用新 key，幂等完全不起作用——**只有速率和金额的统计能看见他**。

> `[15:32:38]` **where is it, in review, Alice sees a state not a reason, and her balance 3490 5000 minus 15 plus bob's five dollars minus 1500 held, she can't spend that money while it's in review**,

**译文**：**它在哪？`in_review`。Alice 看到的是状态，不是理由；她的余额 3490 = 5000 − 15 + Bob 那 5 美元 − 被扣住的 1500。审核期间她花不了那笔钱**。

接着是几个可查的证据：

- **Redis 里两个 key**，每个发过钱的用户一个；Bob 那个有 **6 个成员**，每个是"转账 ID:金额"，第 6 个让计数变成 6，超了 5，所以引擎拒绝。
- **审计表**：最新一条是 `deny velocity_count`，由风控引擎给出；**在它之前是一条不带任何理由的 `allow`**。
- **钱包库里**有一个以转账 ID 为键的 1500 美元 hold；**Mailpit 里有一封信**："您 1500 美元的转账正在审核中"——它是通过 outbox 和 NATS 到通知服务，通知服务查了 Alice 的地址再写的。

💡 注意"**不带任何理由的 `allow`**"——**allow 也写一行，`reasons` 是空数组**。这不是浪费：它让"每笔转账都被审视过"成为**可查询的事实**，而不是推断。

### 批准、拒绝、冻结

批准通过 `/internal` API 发出（**走网关是 404**），附审核者的备注："她给 Alice 打了电话，Alice 在买 Bob 的车"。返回 200 时转账**已经是 `funds_held`**，编排器正在 capture 它——最终 `completed`，决定记录里是"引擎：`review`（大额 + 新钱包）"然后"Dana：`approved`，带备注"。**任何人都能确切看到这笔钱为什么动了、是谁放行的。**

拒绝那笔 1200 美元有三个理由（大额、新钱包、今天已超 2000），Dana 拒绝后转账走 `compensating` 到 `reversed`，**Alice 的余额又回到 3490，一分钱没丢**。

最后把 Bob 的钱包冻结，Alice 再付 20 美元：

> `[15:35:20]` **and for velocity amount, since Alice is passed 2000 dollars today, Danae wins, and both reasons are on fire**,

**译文**：**还有 `velocity_amount`，因为 Alice 今天已经超过 2000 美元。deny 胜出，两个理由都被保留**。注意接下来没发生什么：第 12 集里，冻结的收款方意味着一次 hold、一次被拒的 capture、一次 release；而这里什么都没动。

💡 **这一句是整集的正收益**：同样是"拦住一笔不该走的钱"，EP12 的路径是 **3 次 RPC + 3 个状态**，本集是 **0 次 RPC + 1 个状态**。**在钱之前判断，比在钱之后补偿，便宜一个数量级。**

而"两个理由都被保留"正是 §8 那个不早停的 `Engine` 的回报。

---

## 20. 生产上还缺什么（他自己列的）

> `[15:35:55]` **shadow mode, a new rule first runs without deciding anything, it only records what it would have done, for a week,**

**译文**：**shadow mode：一条新规则先跑，但不做任何决定——它只是记录"如果是我会怎么做"，跑一周**。**这样在任何一个客户被误伤之前，你就知道了它的误报率**。

另外两条：**打分**（一个欺诈模型的概率只是又一个信号，由一条规则把它变成决定）；**案件管理**（带分派、截止时间和金额以上二审的审核队列，**这样没人能独自批准一笔大额转账**）。

> `[15:36:46]` **they are the explainable layer, whatever scores a transfer, it still ends in a decision, with reasons a person can read**,

**译文**：即使有了模型，规则仍然在——**它们是可解释的那一层。不管什么东西给转账打了分，最终仍然落在一个决定上，带着人能读懂的理由**。

💡 这三条是**同一个主题的三个变体**：**ML 不替代规则，ML 变成规则的一个信号**。原因在 §2 ⑤——**"向监管者解释一个梯度提升树"比"解释大额"难一个数量级**。

---

## 21. 转录失真对照表

本集 ASR 错得比较规律，几乎全是**技术名词被听成日常词**。逐条列出，读原文时替换即可。

| 时间戳 | 转录 | 应为 | 判断依据 |
|---|---|---|---|
| `14:46:48` | `Free transfer we accept` | `Every transfer we accept` | 句意 |
| `14:50:30` | `other call ashes` | `other callers` | 上下文"第二个调用方" |
| `14:54:36` | `one lower script` | `one Lua script` | Redis 脚本 |
| `14:55:45` / `14:56:01` | `a cash outage` / `because of a cash` | `a cache outage` / `because of a cache` | 通篇在讲 Redis 缓存 |
| `14:57:47` | `with evil sha` | `with EVALSHA` | Redis 脚本缓存 |
| `14:58:23` | `highlight it as lower` | `highlight it as Lua` | 同上 |
| `15:02:10` | `a rule that cause a scoring model` | `a rule that was a scoring model` | 句意 |
| `15:03:51` | `a real release` | `a real Redis` | 容器集成测试 |
| `15:04:08` | `not the lure` | `not the Lua` | 同上 |
| `15:05:00` | `read this down` | `Redis down` | fail to review 那段 |
| `15:07:18` | `the erase from the slide` | `the race from the slide` | 并发测试 |
| `15:07:18` | `wg.go from go 1.25` | `wg.Go from Go 1.25` | `sync.WaitGroup.Go` |
| `15:11:26` | `one a nest` | `unnest` | Postgres 数组展开 |
| `15:12:18` | `claim transfers also claims` | `ClaimTransfers also claims` | SQL 查询名 |
| `15:14:36` | `Q decides now, account queue picks` | `enqueue decides now: it picks` | 函数名 |
| `15:15:08` | `the side records` / `the side runs` | `Decide records` / `Decide runs` | 方法名 |
| `15:21:58` | `diversion check from episode 12` | `version check from episode 12` | 乐观锁 |
| `15:22:17` | `200 and the transfer` | `202 and the transfer` | 转账接口是 202 |
| `15:23:31` | `reduces URL` | `Redis URL` | 配置项 |
| `15:24:06` | `three imports, typed` | `three imports, aliased` | go-redis 与自家 redis 包同名 |
| `15:28:04` | `the lintas are clean` | `the linters are clean` | CI |
| `15:28:20` | `arrest client file` | `a REST client file` | `api/risk.http` |
| `15:30:21` | `20 dollars for letter` | `20 dollars later` | 演示顺序 |
| `15:35:20` | `Danae wins` | `deny wins` | 决策合并 |
| `15:15:48` | `not in review 2` | `ErrNotInReview` | 错误名 |
| `14:51:20` / `15:16:05` | `funds heard` | `funds_held` | 状态名 |

**规律**：`Redis` → `read this` / `release` / `readies`，`Lua` → `lower` / `lure`，`cache` → `cash`，`enqueue` → `account queue`，`Decide` → `the side`。**如果某句读不通，先按这张表替换一次。**

---

## 22. 一页总结

### 决策链

```
请求 → 202 pending
        │
        └─ saga 认领 → screen（pending 顶部）
                         │
                         ├─ 采集 Signals（IO 全在这里）
                         │   ├─ inDollars：非 USD 用 fx.Up 向上取整
                         │   ├─ DescribeWallet：frozen + create_time
                         │   ├─ PaidBefore：索引 transfers_paid_idx
                         │   └─ velocity.Record：Lua，最后做，因为它会写
                         │
                         ├─ Engine.Evaluate：7 条规则全跑，max 取胜，理由全留
                         │
                         ├─ allow  → hold → capture → completed
                         ├─ review → hold → in_review ─┬ approve → funds_held → completed
                         │                             ├ reject  → compensating → reversed
                         │                             └ timeout → compensating → reversed
                         └─ deny   → failed (risk_declined)，hold 从未调用
```

### 四条可以带走的规则

| # | 规则 | 出处 |
|---|---|---|
| 1 | **风控必须在钱之前**，之后追不回来 | `[14:48:13]` |
| 2 | **保护钱的东西 fail to review**；保护容量的才能 fail open | `[14:56:01]` |
| 3 | **规则不碰 IO**；信号先采集，规则是纯函数 | `[15:00:44]` |
| 4 | **决定和它引起的状态变化，同一个事务** | `[15:14:02]` |

> `[15:38:19]` **and when Redis is down, transfers go to review, a small rules engine, signals gathered first, rules as values, thresholds from the configuration, and every reason kept**,

**译文**：**而当 Redis 挂了，转账进 review**。**一个小规则引擎：信号先采集、规则是值、阈值来自配置、每条理由都保留**。

> `[15:38:42]` **with a deadline that says no when nobody does, every decision on the record, the engines and the reviewers, with reasons and notes**,

**译文**：**带一个"没人决定就说不"的截止时间。每个决定都在案：引擎的和人工的，带理由和备注**。

> `[15:38:59]` **money that shouldn't move now doesn't, and we can always say why**,

**译文**：**不该动的钱现在不动了，而我们总能说出为什么**。

---

## 23. 自测题

1. `false positive` 和 `false negative` 的成本各由谁承担？**为什么"两种都要有数字"是硬要求**？
2. 为什么风控放在 **saga 的 pending 步顶部**，而不是 HTTP handler 里、返回 202 之前？
3. `review` 为什么**仍然要 hold**？不 hold 会发生什么？
4. `INCR` + `EXPIRE` 已经是原子的，为什么还不够？给出具体的时间线。
5. 为什么 `velocity.lua` 用 **Redis 的 `TIME`**，而不是 Go 的 `time.Now()`？
6. `ZADD ... NX` 在这里承担了什么职责？和 EP07 的幂等键是什么关系？
7. Redis 挂掉时，`fail open` / `fail closed` / `fail to review` 各自的后果？为什么网关的限流器可以 fail open 而这里不行？
8. `Decision` 用 `iota` 的顺序承载语义，代价是什么？
9. `Engine.Evaluate` **不早停**，牺牲了什么、换来了什么？
10. 为什么只有 `receiver_frozen` 和 `velocity_count` 是 `deny`，其余都是 `review`？
11. `screen.go` 为什么把 `velocity.Record` 放在最后采集？
12. `inDollars` 为什么必须**向上取整**？向下取整会被怎么利用？
13. `advance` 的 `extra` 参数解决的是什么问题？分两个事务会出什么状态？
14. `transfers_due_idx` 的 `WHERE` 子句为什么必须和 `ClaimTransfers` 的 `WHERE` 逐字一致？
15. down migration 为什么**故意**在还有 `in_review` 转账时失败？
16. 审核超时为什么是**拒绝并释放**，而不是批准或无限等待？
17. `risk_decisions` 为什么没有 `updated_at`、没有唯一约束？
18. 为什么一笔转账会有**多条**引擎决定？（提示：重试）
19. 演示里 6 笔 1 美元为什么幂等没拦住？这说明了幂等和 velocity 的什么分工？
20. 加了风控之后，第 12 集那条"冻结收款方 → hold → capture 失败 → release"的路径为什么消失了？省下了什么？
