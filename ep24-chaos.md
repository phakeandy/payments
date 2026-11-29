# EP24 讲义：Chaos & the Final Demo（把系统拆开，看钱还在不在）

- **视频** `18:59:46 – 19:42:46`（43 分）｜分支 `ep24` ｜ diff：`+906 / -2`（10 个文件）
- **转录** `media/ep24.txt`（182 句，5,063 词）
- 时间戳是视频绝对时间
- 这是全课程最后一集

一句话：**前 23 集在造防线，这一集把防线一条条拆开——用 3,599 笔真实转账穿过六种故障，然后只问一个问题：账本还平吗？**

> `[19:41:52]` **none of today's code changed a single service**, everything that held today was **built episodes ago**, transactions and row locks, idempotency keys, deadlines, sagas with leases, the outbox,

> **译文**：**今天写的代码没有改动任何一个服务**，今天守住的一切都是**好几集之前就建好的**——事务和行锁、幂等键、deadline、带租约的 saga、outbox。

💡 这就是最后一集该有的样子：**不再加功能，只加证据。** 906 行新增代码全部落在 `cmd/chaos/`、`chaos/`、`deploy/chaos/`、`docker-compose.yml` 和 `Makefile` 里——**没有一行进入六个服务的业务逻辑**。

---

## 0. 开场：防线没见过血，就是希望

到目前为止的每一集都在**增加防线**：事务、幂等键、saga、outbox、重试、deadline。而这一集要问的是：

> `[19:01:04]` But **a defense you've never seen work is a hope, not a defense**.

> **译文**：但是**一条你从没见过它生效的防线，只是一个希望，不是一条防线**。

💡 而混沌工程就是"把它试出来"的方法。这句话是整集的论证起点，也是整门课的方法论收口。把它和前面 23 集的说法并排放：

| 集 | 它证明了什么 | 它**没有**证明什么 |
|---|---|---|
| EP02 | 坏数据写不进账本 | 进程在写的中途死掉会怎样 |
| EP07 | 同一个请求发两次只扣一次 | 响应在网络上丢了会怎样 |
| EP12 | saga 能补偿 | 补偿到一半 orchestrator 死了会怎样 |
| EP15 | 几百个测试全绿 | 这些测试**没想到的**故障会怎样 |
| **EP24** | **上面每一条，在真故障下都成立** | 生产规模下的所有故障（见 §24） |

**"hope, not a defense" 是这一集唯一一次的价值判断，之后全是实验。** 这也决定了它的结构：先定义"什么叫没丢钱"（§3），再定义"怎么把它测出来"（§5–§10），最后一条一条打（§11–§20）。

---

## 1. 混沌工程的四个前提

作者先给定义，而且定义得很工程化——**没有一句是"我们要勇敢地破坏生产"**。

### 前提一：先有 steady state，而且必须是数字

> `[19:01:10]` It starts with **a steady state, what normal looks like in numbers**, for us.

> **译文**：它从**一个稳态开始——正常在我们这里，用数字看是什么样子**。

在我们的场景里，稳态就是两句话：**转账能完成，账本平。**

💡 注意"**in numbers**"这个词。混沌工程最容易被做成"随机杀进程然后观察"，那不是实验，是折腾。**一个有资格叫实验的东西，必须能说出"正常是什么"，否则你无法判断故障之后是否恢复。**

在我们的 harness 里，这个"正常"被写成了 §3 的六条断言，以及 `status` 里那几个计数器（`in flight` / `completed` / `failed` / `reversed` / `outbox`）。

### 前提二：blast radius，从小到大

> `[19:01:31]` ...**with a small blast radius, a laptop first, then staging, then a slice of production, and always a way to stop at once.**

> **译文**：……**爆炸半径要小：先笔记本，再 staging，然后才是生产的一个切片，而且永远要有一个能立刻停下来的开关。**

💡 这台笔记本就是"最小爆炸半径"：`docker compose`、六个容器、一个 Toxiproxy、一个 Go 程序。**同一套实验，改一个地址就能往上搬。**

### 前提三：这些事本来就会发生

> `[19:01:44]` **The point isn't to break things**, everything we do today **will happen in production by itself, probably at 3 in the morning**.

> **译文**：**重点不是把东西弄坏**——我们今天做的每一件事，**都会在生产环境里自己发生，大概在凌晨三点**。

> `[19:01:52]` **Netflix's Chaos Monkey kills servers in production during working hours**, precisely so that **people are around to see what breaks, and fix it**.

> **译文**：**Netflix 的 Chaos Monkey 在工作时间杀掉生产环境的服务器**，正是为了**有人在场，能看到什么坏了，然后修它**。

💡 "**probably at 3 in the morning**" 这句话解释了混沌工程的全部经济学：

```
故障一定会发生                    成本 = 宕机时长 × 影响面
─────────────────────────────────────────────────────
凌晨三点自己发生                  没人看着，发现晚，恢复慢
工作时间被我们主动注入            有人看着，有 runbook，有回滚
```

**你不是在增加故障，你是在挑故障发生的时间。** 而"挑时间"这件事，只有在你能证明"故障不会丢钱"之后才有意义——否则你只是把事故提前了。

### 前提四：每次实验都要有 hypothesis

这条作者没单独点名，但后面三个实验全都是"hypothesis → 注入 → 观察 → 记分牌"的格式（§11、§16、§17）。**没有假设的破坏只是破坏。**

| 前提 | 我们今天的实现 | 在哪一节 |
|---|---|---|
| steady state | 六条断言 + 进度行计数器 | §3、§14 |
| 小 blast radius | 一台笔记本上的 compose | §10 |
| 随时能停 | `Ctrl-C`、`exec.CommandContext`、`stop after N seconds` | §18 |
| 有假设 | 每个实验先写"应该发生什么" | §11、§16、§17 |

---

## 2. 回头看书第 1 集的五条规则

作者没有重新讲一遍五条规则，而是直接点了一遍名：**钱是整数；并发不能透支**。这两条从第 5、6 集起就一直在测，今天以 20 笔/秒的速度跑。

> `[19:02:09]` Those have been tested since episodes 5 and 6, and **today they run at 20 transfers a second**, but **the other 3 only show their worth when things go wrong**.

> **译文**：这两条从第 5、6 集起就被测试了，**今天它们以每秒 20 笔转账的速度运行**，但**另外三条只有在事情出错时才体现出价值**。

作者把 EP01 的五条规则拆成了 **2 + 3**：

| # | 规则 | 什么时候有用 | 今天怎么被压 |
|---|---|---|---|
| 1 | 钱是整数（最小单位） | 一直 | 每笔 100–500 分 |
| 2 | 并发不能透支 | 一直 | 20 笔/秒，21 个钱包互转 |
| 3 | **钱不凭空产生、不凭空消失** | 出事时 | 逐钱包对账（§14 `money`） |
| 4 | **每个请求可能到达两次** | 出事时 | 丢答案 + 同 key 重试（§17） |
| 5 | **崩溃可能发生在任意两行代码之间** | 出事时 | 转账中途 SIGKILL（§11、§12） |

> `[19:02:20]` **Money is never created or destroyed**, we'll check every balance, to decent, **every request can arrive twice**, we'll lose answers on purpose, and retry, and **a crash can happen between any two lines of code**,

> **译文**：**钱永远不会被创造或销毁**，我们会检查每一个余额，精确到分；**每个请求都可能到达两次**，我们会故意丢掉答案然后重试；而且**崩溃可能发生在任意两行代码之间**，

而验证最后这条的方式很直接：**在一笔转账进行到一半的时候杀掉服务。**

💡 这一段是整集的"考纲"。第 3、4、5 条恰好对应本集的三个实验，也恰好是**单元测试最难覆盖**的三件事：

```
规则 3（守恒）    → 需要"全局视角"：单个测试只看见一个钱包
规则 4（重复）    → 需要"网络故障"：测试里的 client 从不超时
规则 5（任意崩溃）→ 需要"外部杀死"：测试不会 kill -9 自己
```

**所以这一集不是"再测一遍"，而是补上测试原理上覆盖不到的那三格。**

---

## 3. 把"没丢钱"变成六条可执行的断言

这是全课程最重要的一个动作：**把一句业务承诺，翻译成六个程序能检查的命题。**

> `[19:02:37]` So **what does no money lost mean exactly?**

> **译文**：那么，**"没丢钱"到底是什么意思？**

> `[19:02:40]` Having a program can check, **6 promises**, **every request made exactly one transfer**, however many times a client sent it, **it got the same transfer back, never a copy**.

> **译文**：要有一个程序能检查的**六条承诺**。**每个请求恰好产生一笔转账**——不管客户端发了多少次，**它拿回来的是同一笔转账，绝不是副本**。

> `[19:02:51]` **No transfer is stuck**, every saga ended, **completed, failed, or reversed**.

> **译文**：**没有转账卡住**，每个 saga 都结束了——**completed、failed 或 reversed**。

> `[19:02:57]` **The ledger agrees with every saga**, a completed transfer's hold was **captured into the receiver's wallet**, a reversed one **went back to the sender**, and a failed one **never held anything**.

> **译文**：**账本和每个 saga 一致**：完成的转账，它的 hold 被 **capture 进收款人钱包**；被反转的，**退回给付款人**；失败的，**从来没有 hold 过任何钱**。

> `[19:03:09]` **Every wallet's balance is exactly its deposit, minus what it sent, plus what it received**, not roughly, **to decent**, **every event was delivered**, both outboxes empty, and every consumer caught up,

> **译文**：**每个钱包的余额精确等于：它的存款 − 它转出的 + 它收到的**，不是大概，**是精确到分**；**每个事件都投递了**，两个 outbox 都空，每个 consumer 都追上了，

> `[19:03:22]` and **episode 20's reconciliation**, which checks the ledger from the inside, **finds nothing**, debits equal credits, the holds account matches the open holds, and nobody is overdrawn, **if all seeks hold after an experiment**,

> **译文**：还有**第 20 集的对账**——它从账本内部检查——**什么也没发现**：借贷相等、holds 账户等于未结的 hold、没有人透支。**如果一个实验之后这六条全部成立**，

> `[19:03:36]` **the money is fine**, **if one doesn't, we found a bug before a customer did**.

> **译文**：**钱就是好的**；**如果有一条不成立，我们在客户之前发现了一个 bug**。

### 六条承诺，六个检查，三个数据库

| # | 承诺 | 代码里的检查 | 读什么 | 失败的典型原因 |
|---|---|---|---|---|
| 1 | 每个请求恰好一笔转账 | `requests()` | transfer 库 + 客户端自己的记录 | 幂等键坏了 / 请求从未成功 |
| 2 | 没有转账卡住 | `sagas()` | `transfers.state` | saga 的 lease 没被接管 |
| 3 | 账本与 saga 一致 | `ledger()` | `holds` | hold 金额错 / capture 错人 |
| 4 | 每个余额都精确 | `money()` | `account_balances` 视图 | 双花 / 丢分录 / 记错账户 |
| 5 | 每个事件都投递了 | `delivered()` | 两个 outbox + JetStream | 中继没恢复 / 消费者卡住 |
| 6 | 对账什么也没发现 | `reconciled()` | `job_runs` | 账本本身坏了 |

💡 **这张表就是本集的全部骨架。** 值得注意三件事：

1. **六条全部是"事后读数据库"，不是"运行时观察"。** 观察只能告诉你"系统在干什么"，读库才能告诉你"系统留下了什么"。
2. **六条互相独立，但只有合起来才叫"没丢钱"。** 少任何一条，都有一种丢钱方式能溜过去。
3. **第 6 条用的是别人写的程序**（EP20 的对账 job），不是自己重写一遍——**独立实现互验**，见 §14。

> ⚠️ 关于 "to decent"：转录在这里把 **"to the cent"**（精确到分）听成了 "to decent"。全集出现三次（`[19:02:20]`、`[19:03:09]`、`[19:41:37]`），见 §23。

---

## 4. 有几百个测试，为什么还要 chaos

> `[19:03:43]` **Why do this when we already have hundreds of tests?**

> **译文**：**我们已经有几百个测试了，为什么还要做这个？**

> `[19:03:46]` Because **tests check one piece at a time, against the failures we thought of**.

> **译文**：因为**测试一次只检查一个部件，而且是对着我们想到的故障去检查的**。

> `[19:03:51]` **Our integration tests never kill a process halfway through a step**, and **the race detector can't see across two surfaces.**

> **译文**：**我们的集成测试从不在一个步骤进行到一半时杀掉进程**，而**race detector 看不见跨两个界面的问题**。

> `[19:03:59]` **A chaos experiment runs the real system, as deployed with real timing, and asks only about outcomes.**

> **译文**：**一个混沌实验运行的是真实系统、按真实部署、真实时序，而且只问结果。**

> `[19:04:06]` **It doesn't care how the code works, only whether the money adds up**, that's why **it finds the bugs nobody's thought to test for**.

> **译文**：**它不关心代码怎么工作，只关心钱加不加得起来**——这就是为什么**它能找到没人想到要去测的 bug**。

💡 这四句是一张**测试的能力边界表**，值得单独记：

| 手段 | 能发现 | 结构性盲区 |
|---|---|---|
| 单元测试 | 一个函数的所有分支 | 进程死掉、网络断掉 |
| 集成测试 | 服务与真数据库的交互 | **步骤中途被杀**（测试不会杀自己） |
| race detector | 内存竞争 | **跨进程的两个界面**（HTTP 和 gRPC 之间） |
| 混沌实验 | **结果层面的任何不一致** | 需要能定义"结果"（所以 §3 必须先做） |

**关键在最后半句："asks only about outcomes"。** 这是 chaos 和"更复杂的集成测试"的根本区别：

```
集成测试：我调用 A，然后断言 B 被写入        ← 面向路径
混沌实验：我不管发生过什么，只问钱对不对      ← 面向结果
```

**面向路径的测试，只能证明"走过的路是对的"。面向结果的检查，能证明"没走过的路也没留下坏账"。**

💡 而"only whether the money adds up"也解释了为什么这个 harness 可以写在 `cmd/chaos` 而不是塞进任何一个服务：**它对系统一无所知，只认识 gateway 的 HTTP API 和三个数据库的表。**

---

## 5. harness 的形状：站在外面打，站在里面查

> `[19:04:14]` The harness is **a Go program in our module, CMDs slash chaos**, it talks to the system **from the outside, through the gateway, like any client**, and **reads the databases only to check**.

> **译文**：这个 harness 是**我们 module 里的一个 Go 程序，`cmd/chaos`**，它**从外面、通过 gateway、像一个普通客户端那样**和系统说话，而**读数据库只为了检查**。

💡 一句话定义了 harness 的双重身份，而这两个身份都有讲究：

| 身份 | 怎么做 | 为什么必须这样 |
|---|---|---|
| **客户端** | 只走 gateway，只用公开 API | 它压的是**用户能走的那条路**，不是内部捷径 |
| **检查者** | 直连 wallet / transfer 库，直连 NATS | 它要看到**系统的全部事实**，而不是 API 愿意告诉它的 |

**这两件事在同一个程序里，是刻意的。** 如果它只当客户端，它就只能检查"API 说了什么"——而 §14 会告诉你，**API 说的不算证据**。如果它只当检查者，它就没有负载，什么都不会发生。

> `[19:25:54]` ...**reading it all after the fact is the point, the client only knows what it was told, the databases know what happened**,

> **译文**：……**在事后读取这一切，才是重点：客户端只知道它被告知了什么，数据库知道发生了什么。**

### 一个诚实的例外

从 EP01 起就有一条规则：**每个数据库只属于它的服务**。EP20 甚至为了不破坏它，把对账放进了 wallet 进程里。而 `cmd/chaos` **直接读两个库、直接读 NATS**。

作者的处理方式是把身份说清楚：

harness 用 Compose 里的开发超级用户连接——**它是一个测试工具**。

> `[19:11:35]` reading two databases to check them, no service ever reads another stables, and this program isn't a service.

> **译文**：读两个数据库来检查它们；**没有任何服务读别人的表，而这个程序不是服务**（转录把 "another's tables" 听成了 "another stables"）。

💡 这是本集最值得学的一种工程态度：**承认例外，并给例外一个边界。**

```
服务      ：长期运行、有 SLA、库私有、最小权限
测试工具  ：短命、跑完就退、只读、开发超级用户
```

**判据不是"它是不是 Go 程序"，而是"它有没有生产流量"。** `cmd/chaos` 永远不会部署到生产——它连生产库的密码都不该有（见 §24）。

---

## 6. `client.go`：什么答案值得再问一次

harness 的第一个部件是一个**挑剔的 HTTP 客户端**，因为要制造"答案丢失"，客户端必须先有"耐心"这个概念。

> `[19:04:25]` First, client.go, our client keeps **the gateway's address, an HTTP client with a 5-second timeout, and a count of every retry**.

> **译文**：首先是 `client.go`。我们的客户端记着**gateway 的地址、一个 5 秒超时的 HTTP client、以及每一次重试的计数**。

> `[19:04:35]` **A request with no answer after 5 seconds is lost**, it may or may not have happened, and **only a retry with the same key can find out**.

> **译文**：**一个 5 秒后还没有答案的请求，就是"丢了"**——它可能发生了，也可能没发生，而**只有用同一个 key 重试才能知道**。

💡 这句话是 EP07 §2 的**运行版本**。EP07 讲的是"为什么要幂等键"，这里讲的是"一个真实客户端在不知道答案时该做什么"。而"5 秒"这个数字不是随便选的：

```
客户端超时  5s
网关超时    3s     ← 所以大多数情况下，客户端拿到的是网关的 504，而不是自己的超时
```

**客户端比网关更有耐心**，于是它几乎总能拿到一个**明确的错误**（504），而不是一个**模糊的空白**。而这两者对客户端来说含义是一样的："我不知道"。

### `final()`：把错误分成"会变"和"不会变"

> `[19:04:55]` **Which answers are final**, an API error keeps **the HTTP status, and our error code from the JSON error body every service has sent since episode 4**.

> **译文**：**哪些答案是最终的**——一个 API 错误保留着 **HTTP 状态码，以及从 JSON 错误体里取出的、我们每个服务从第 4 集起就在发的错误码**。

> `[19:05:16]` **A conflict with request in progress means the first try is still running, try again**, anything else, a 422 for instance, **won't change however often we ask**,

> **译文**：**一个 `request_in_progress` 的冲突，意味着第一次尝试还在跑，再试**；别的错误——比如 422——**你问多少次它都不会变**。

```go
// final reports whether err is an answer that asking again won't change.
func final(err error) bool {
	e, ok := errors.AsType[*apiError](err)
	if !ok {
		return err == nil // no answer at all: try again
	}
	switch {
	case e.Status >= 500, e.Status == http.StatusTooManyRequests:
		return false // our fault, or slow down: try again
	case e.Code == "request_in_progress":
		return false // the first try is still running
	}
	return true
}
```

💡 这段代码是 **EP07 那张六行决策表的客户端镜像**。把两者叠起来看，刚好互补：

| 客户端收到 | `final()` | 它在等什么 |
|---|---|---|
| 网络错误 / 超时 | `false`（不是 apiError） | **可能已经发生了，重试去找** |
| `5xx` | `false` | 服务端的锅，重试合理 |
| `429` | `false` | 被限流，退避后重试 |
| `409 request_in_progress` | `false` | **第一个还在跑，等它结束** |
| `422 reused` | `true` | **再问一百次也是 422** |
| `201` | `true`（err == nil） | 拿到了 |

> ⚠️ 注意 `final()` 的**第一个分支**：`return err == nil`。意思是——**如果错误不是 `apiError`（网络层错误），就"不是最终答案"**，要重试。**这一个字符决定了整个实验三有没有意义。**

### 一个细节：错误体可能根本没有

💡 `apiError.Code` 允许为空，因为**代理产生的错误没有我们的 JSON 错误体**：一个 `502` 或 `504` 来自网关或 Toxiproxy，**不是我们的服务产生的**，所以没有 `error.code`。`apiError{Status: 504, Code: ""}` 是一个合法的值，而 `final()` 只看 status。

**先写客户端的人会漏掉这一点**——他们会假设"所有错误都有 JSON body"，然后在实验三的第一个 504 上 panic。

---

## 7. 退避：full jitter 与"一千个客户端同时回来"

> `[19:06:46]` that's **the client's half of exactly once**, the server's half is the key, between tries, **a random wait, up to a limit that doubles from a quarter of a second to five**,

> **译文**：这是**"恰好一次"里客户端的那一半**——服务端那一半是幂等键。在两次尝试之间，**一个随机等待，上限从四分之一秒翻倍到五秒**。

> `[19:07:05]` **the randomness matters**, a thousand clients that failed at the same moment, **must not all come back at the same moment**, or **they knock the service over again as it starts**,

> **译文**：**随机性很重要**——一千个在同一时刻失败的客户端，**不能全都在同一时刻回来**，否则**它们会在服务刚站起来的时候把它再次打倒**。

```go
func (c *client) send(ctx context.Context, r request, out any) (replayed bool, err error) {
	wait := 250 * time.Millisecond
	for {
		replayed, err = c.post(ctx, r, out)
		if final(err) || ctx.Err() != nil {
			return replayed, err
		}
		c.retries.Add(1)
		// A random wait, up to a limit that doubles: clients that failed
		// together don't all come back at the same moment.
		select {
		case <-ctx.Done():
			return false, err
		case <-time.After(rand.N(wait)):
		}
		wait = min(2*wait, 5*time.Second)
	}
}
```

💡 `rand.N(wait)` 是 **full jitter**（等概率取 `[0, wait)`），不是 `wait ± 抖动`。这个区别在 EP06 讲重试时讲过，这里是它在**客户端侧**的复现：

| 第 n 次重试 | 上限 | 实际等待 |
|---|---|---|
| 1 | 250ms | `[0, 250ms)` |
| 2 | 500ms | `[0, 500ms)` |
| 3 | 1s | `[0, 1s)` |
| 4 | 2s | `[0, 2s)` |
| 5 | 4s | `[0, 4s)` |
| 6+ | 5s（封顶） | `[0, 5s)` |

**期望等待是上限的一半，而"所有客户端同时回来"的概率被摊平到整个区间上。** 这就是为什么它是"一千个客户端"的问题，不是"一个客户端"的问题。

💡 而 `wait = min(2*wait, 5s)` 里的 **5 秒**和 HTTP 超时同样是 5 秒，不是巧合：

```
单次请求最坏 5s 超时 + 退避最多 5s = 最坏 10s 一次循环
转账的 2 分钟重试窗口 ≈ 12~20 次尝试
```

**参数之间是互相约束的。** 如果超时是 30 秒，2 分钟窗口只够 4 次尝试，实验三就会因为"重试次数不够"而假阴性。

---

## 8. `load.go`：open model，和那个欧元钱包

> `[19:09:06]` ...**transfers keep arriving whatever state the system is in**, which is **exactly what real clients do during an outage**,

> **译文**：……像第 22 集的压测那样，**不管系统处于什么状态，转账都持续到来**——这正是**真实客户端在故障期间的行为**。

> `[19:09:25]` and **keeps trying for up two minutes, longer support will inject**. **Run returns once every transfer has its answer.**

> **译文**：而且**每笔转账会持续重试最多两分钟——比我们要注入的任何故障都长**。**`run` 在每一笔转账都拿到答案之后才返回。**

💡 这两句各定义了一件重要的事：

**① open model（开环模型）**

| 模型 | 行为 | 测出来的是什么 |
|---|---|---|
| closed（闭环） | 上一个完成才发下一个 | **系统的处理能力**（被客户端限速了） |
| **open（开环）** | 按 ticker 固定速率发，不等 | **系统在压力下的行为**（真实用户不会等你） |

"不管系统什么状态都继续发"是**开环**的核心。它带来一个直接后果：**故障期间 `in flight` 会涨**，因为请求进得去、出不来。而这个上涨本身就是 §9 的进度行要显示的东西。

**② 客户端的耐心必须长于故障**

```
故障持续时间：15s / 10s / 30s / 20s / 15s   （gameday.sh）
客户端重试窗口：2 分钟
```

**如果窗口比故障短，你测到的不是"系统能不能恢复"，而是"客户端什么时候放弃"。** 这两件事完全不同，而后者会伪装成"丢钱"。

### "once in 50 to the wallet in euros"

> `[19:09:42]` **never to themselves, for between 1 and 5 dollars, and once in 50 to the wallet in euros. Our risk checks allow it, and the hold is placed**,

> **译文**：一笔转账从一个随机客户到另一个随机客户，绝不转给自己，金额 1 到 5 美元，而且**每 50 笔里有 1 笔转给那个欧元钱包**。**我们的风控允许它，hold 成功建立**，

> `[19:09:58]` **but the wallet refuses the capture, the currencies don't match**. So **the saga has to compensate and give the money back**. **Under chaos, we want every path exercised**,

> **译文**：**但钱包拒绝 capture——币种不匹配**。于是**saga 必须补偿，把钱还回去**。**在混沌之下，我们想走遍每一条路径**，

> `[19:10:14]` **not just the happy one**, completed, failed for lack of funds, and **reversed**. **Send it with a new key, then record what happened**,

> **译文**：**不只是 happy path**——completed、因余额不足 failed、以及 **reversed**。**用一个新的 key 发出去，然后记录发生了什么。**

💡 这个"欧元钱包"是本集设计里最聪明的一个小道具。它同时解决三件事：

| 目的 | 怎么做到 |
|---|---|
| 让 `reversed` 状态**必然出现** | 币种不匹配，hold 一定成功、capture 一定失败 |
| 让 `failed` 状态**必然出现** | 每个客户只有 \$50，20 笔/秒互转，一定有人余额不足 |
| 让补偿路径**经常被走到** | 每 50 笔就有 1 笔要退钱 |

**没有它，你跑一小时也见不到一次 `reversed`。** 而 `reversed` 恰恰是最容易写错的那条路径（钱退给谁？hold 的 `settled_to` 指向谁？）。

> 那个钱包**没有人给它充值**，`signUp(..., "EUR", 0)`——"它只收钱"。所以它永远有钱可收，永远在拒绝 capture。**一个永远失败的收款人，是一个永不枯竭的测试夹具。**

---

## 9. 从"看"到"证明"：`run` 里那行 `return true`

harness 的第三块是 `status.go`，它每隔几秒读一次两个库，打印一行进度。

> `[19:10:46]` A status is **where things tend right now**, our transfers by state, and **the events still waiting in the outboxes**. **In flight means a saga hasn't ended yet**,

> **译文**：status 是**此刻事情处在什么位置**：我们的转账按状态分布，以及**还在 outbox 里等着的那些事件**。**in flight 意味着一个 saga 还没有结束。**

```go
// inFlight is how many of our transfers are still in their saga.
func (s status) inFlight() int {
	return s.states["pending"] + s.states["in_review"] + s.states["funds_held"] + s.states["compensating"]
}
```

💡 这个函数的定义值得记住：**"in flight"不是"正在被处理"，而是"orchestrator 还欠它一步"。**

```
pending      → 还没开始
in_review    → 风控在看
funds_held   → hold 了，还没 capture
compensating → 正在退钱
```

**四个状态，一个共同点：钱还没有到达最终位置。** 所以 `inFlight() == 0` 是"系统已经安顿下来"的必要条件——§15 的 `waitToSettle` 就是等的这个。

### 然后作者埋了一个钩子

> `[19:12:37]` ...**if it couldn't tell, exit code 2, if something didn't hold, exit code 1, like a test, so ci could run it before every release**,

> **译文**：……**如果它无法判断，退出码 2；如果有东西没成立，退出码 1——像一个测试那样，所以 CI 可以在每次发布前跑它**。

> `[19:13:24]` ...**for now, run returns true, for now we only watch**, **hold on to that line**,

> **译文**：……**目前 `run` 返回 true，目前我们只是观察**。**记住这一行。**

> `[19:13:40]` **watching is exactly how a bug that loses money gets missed**,

> **译文**：**"只是观察"正是一个丢钱的 bug 被漏掉的方式**。

💡 这是全集的叙事结构，值得单独指出：

```
19:13  run() → return true            ← "我们先只观察"
        ↓   （中间 8 分钟：所有实验看起来都很正常）
19:29  run() → 等 settle → 返回六条 verdict  ← 回马枪
```

**作者故意先给你看一个"看起来很健康"的仪表盘，然后在 §13 说破：`status` 那几行会非常舒服、非常有说服力——而"看起来正常"正是一笔双重付款的样子，直到客户打来电话。**

---

## 10. 故障工具箱：SIGKILL、stop、Toxiproxy

> `[19:15:32]` a crash is **docker compose kill, which sends sick kill, no sick term**,

> **译文**：一次崩溃是 **`docker compose kill`——它发的是 SIGKILL，不是 SIGTERM**，

> `[19:15:47]` **no draining, no goodbye, like a kernel killing a process that ran out of memory, or a machine losing power**, a dependency that's gone, **docker compose stop on nets**,

> **译文**：**没有 drain，没有告别，就像一个内核杀掉一个内存耗尽（OOM）的进程，或者一台机器断电**；一个依赖没了是 **`docker compose stop nats`**，

💡 这两种"死法"的区别，正是本集最重要的一个区分：

| 命令 | 信号 | 进程有机会做什么 | 模拟的是 |
|---|---|---|---|
| `docker compose kill` | **SIGKILL** | **什么都做不了** | OOM、断电、节点消失 |
| `docker compose stop` | **SIGTERM** | 优雅关闭：drain、关连接、退出 | 一次正常发布、一次缩容 |

**今天两种都要用，而且用在对的地方：**

```
wallet / transfer  → kill    因为要证明"来不及告别也不会丢钱"
NATS               → stop    因为它要把 JetStream 的文件刷回磁盘（实验二的前提）
postgres           → restart 因为数据库重启本来就是一次干净的关机 + 启动
```

而且 `docker compose kill` 之后，**docker 不会自动重启它——它会一直死着，直到我们发话**。

💡 这个细节让实验变得**可控**：`kill` 之后系统不会自己"糊弄过去"，`in flight` 会一直涨，直到你亲手 `start`。**如果 compose 有 `restart: always`，故障会变成一次短暂抖动，实验就失去了"持续压力"这一维。**

### Toxiproxy：把网络变成可调参数

> `[19:16:54]` it's **a TCP proxy that we put in the path, with faults we switch on and off**, we put one between **the gateway and the transfer service on port 18 or 83**,

> **译文**：它是**一个我们放进链路里的 TCP 代理，故障可以随时开关**。我们放了一个在 **gateway 和 transfer 之间，端口 18083**，

> `[19:17:11]` and one between **the transfer service and the wallet's gRPC port on 19 or 81**, its faults are called **toxics, latency with jitter, timeout, where data simply stops and connections hang**,

> **译文**：另一个在 **transfer 和 wallet 的 gRPC 端口之间，19081**。它的故障叫 **toxic**：带抖动的延迟、超时——数据干脆停住，连接一直挂着，

它还有别的 toxic：像网络分区一样的静默切断、**带宽限制和连接重置**；以及**一个 8474 端口上的 API**，一个请求加上一个 toxic，另一个把它删掉。

> `[19:17:41]` **Toxiproxy only removes bytes, which it can't read**, **the transfer service still checks for the name wallet in the certificate, which it chose itself, whatever address it dialed**,

> **译文**：**Toxiproxy 只是搬运字节，它读不了这些字节**。**transfer 仍然会检查证书里那个 `wallet` 的名字——那个名字是它自己选的，不管它拨的是哪个地址**。

💡 这一段解决了一个**很实际的疑虑**：EP21 上了 mTLS，中间插一个代理会不会把安全模型破坏掉？

```
TLS 是端到端的：transfer ←──TLS──→ wallet
Toxiproxy 在中间只是 TCP 转发，看不到明文，也改不了证书
所以：地址变了（toxiproxy:19081），身份没变（证书里的 wallet）
```

**这是"传输层安全"和"网络路径"彼此正交的一个漂亮例证。** 也是本集没有为了 chaos 去关掉 mTLS 的原因——**关了，实验就不像生产了。**

### 两个地址变量，默认值不变

> `[19:17:56]` in docker-compose.eml, **the transfer service's address for the wallet becomes a variable, with today's address as the default**, so does the gateway's address for the transfer service, **without the variables nothing changes**,

> **译文**：在 `docker-compose.yml` 里，**transfer 访问 wallet 的地址变成了一个变量，默认值就是今天的地址**；gateway 访问 transfer 的地址也一样。**不设这些变量，什么都不会变**。

```yaml
# docker-compose.yml（EP24 的唯一改动）
-      TRANSFER_WALLET_ADDR: dns:///wallet:9081
+      TRANSFER_WALLET_ADDR: ${TRANSFER_WALLET_ADDR:-dns:///wallet:9081} # make chaos-up: through Toxiproxy
...
-      GATEWAY_TRANSFER_URL: http://transfer:8083
+      GATEWAY_TRANSFER_URL: ${GATEWAY_TRANSFER_URL:-http://transfer:8083} # make chaos-up: through Toxiproxy
```

💡 **"默认值不变"是这个改动能被接受的全部理由。** 对比两种做法：

| 做法 | 后果 |
|---|---|
| 直接把地址改成 toxiproxy | **所有开发者、所有 CI 都必须起 toxiproxy** |
| **加变量 + 默认原值**（他选的） | 普通 `docker compose up` 完全不受影响 |

而 `make chaos-up` 负责把变量和非默认的限额一起设上：

```make
# Chaos experiments: the whole system, set up for a load test, with Toxiproxy
# in two places: between the gateway and the transfer service, and between
# the transfer service and the wallet. Then: go run ./cmd/chaos
.PHONY: chaos-up
chaos-up:
	@GATEWAY_IP_LIMIT=1000 TRANSFER_RISK_MAX_COUNT=1000 \
		GATEWAY_TRANSFER_URL=http://toxiproxy:18083 TRANSFER_WALLET_ADDR=dns:///toxiproxy:19081 \
		docker compose --profile app --profile chaos up -d --build --wait $(SERVICES) toxiproxy
```

💡 三个细节：

1. **`GATEWAY_IP_LIMIT=1000` / `TRANSFER_RISK_MAX_COUNT=1000`** —— 20 笔/秒会撞上 EP10/EP19 的限流和风控计数。**这是压测的常规操作：先把人为的上限抬高，才能测到真正的瓶颈。**
2. **`--profile chaos`** —— toxiproxy 只在这个 profile 里，普通启动不会拉起它。
3. **`$(SERVICES) toxiproxy`** —— 六个服务 + 一个代理，**没有第七个服务**。

```json
// deploy/chaos/toxiproxy.json
[
  {"name": "transfer", "listen": "0.0.0.0:18083", "upstream": "transfer:8083", "enabled": true},
  {"name": "wallet", "listen": "0.0.0.0:19081", "upstream": "wallet:9081", "enabled": true}
]
```

### 故障注入 / 预期表现对照表

这张表是全集的"考卷答案"。每一个实验，都应该落在这里的某一行：

| 故障 | 注入方式 | 进程看到什么 | **应该**发生什么 | 出现就是 bug 的危险信号 |
|---|---|---|---|---|
| wallet 崩溃 | `docker compose kill wallet`（SIGKILL） | 打开的 PG 事务回滚，进行中的 gRPC 调用全部失败 | transfer 继续收单（202），saga 退避重试；wallet 回来后全部完成 | 转账变 `failed`；`in flight` 永不下降 |
| transfer 崩溃 | `docker compose kill transfer` | gateway 对每笔新转账回 502；saga 停在数据库里 | 恢复后 lease 过期被接管，用**同一个 hold id** 继续 | 出现**两个** hold；saga 永远 `pending` |
| NATS 消失 | `docker compose stop nats` | 发布失败，outbox 行留在原地 | 转账完全不受影响；NATS 回来后按 100 条一批补发 | outbox 行被丢弃；事件永久丢失 |
| 网络变慢 | Toxiproxy `latency` toxic（2500ms） | gRPC 调用 2.5 秒；超过 3 秒 deadline 的失败 | saga 用同一 hold id 重试；客户端 504 后重试拿到 replay | 每次重试**新开**一个 hold |
| 网络静默切断 | Toxiproxy `timeout` toxic，`timeout: 0` | **没有错误**，连接挂着，直到 deadline | 每次调用在 deadline 处失败，重试；连回来就恢复 | 进程被挂死（某个调用**没有** deadline） |
| Postgres 重启 | `docker compose restart postgres` | 所有连接断，进行中的事务整体回滚 | 连接池重连；客户端重试；账本一致 | 事务"部分"提交 |
| 答案丢失（慢链路） | 在 transfer 代理上加 latency | 请求瞬间到达，响应 2.5 秒才回 | 网关 504 → 客户端同 key 重试 → **replay** | 客户端**换一个 key** 重试 |

💡 注意最后一行和第四行的区别：**同样的 toxic，加在不同位置，考的是不同的东西。**

```
加在 wallet 代理上  → 考 saga 的"步骤可重复"（hold id 稳定）
加在 transfer 代理上 → 考幂等键的"客户端一半"（同 key 重试）
```

**前者考服务端，后者考客户端。** 这也是为什么这套系统要两个代理，而不是一个。

---

## 11. 实验一：wallet 死掉

> `[19:19:17]` ...**experiment one, the hypothesis**, **if the wallet dies, the transfer service keeps accepting transfers, their sagas wait and retry**,

> **译文**：……**实验一，假设**：**如果 wallet 死了，transfer 会继续接受转账，它们的 saga 会等待并重试**，

> `[19:19:33]` and **when the wallet is back, every one of them completes, nothing moves twice, and nothing is lost**,

> **译文**：而当 **wallet 回来时，每一笔都会完成，没有一笔移动两次，也没有任何东西丢失**。

这是最基础的一个实验：**一个同步依赖消失了，上游还能不能吸收？**

> `[19:20:02]` **postgres rolls back its open transactions, and every gRPC call in flight fails**, and docker won't restart a container that was killed by hand, **it stays dead until we say so**,

> **译文**：**Postgres 回滚它打开的事务，每一个在途的 gRPC 调用都失败**；而 docker 不会重启一个被手动杀掉的容器，**它会一直死着，直到我们发话**。

> `[19:20:18]` back to the harness, **completed stopped climbing, and in flight is climbing instead, already passed 200**, **the transfer service still accepts every transfer with a 202**, each saga tries its first step,

> **译文**：回到 harness，**`completed` 停止上涨，`in flight` 开始上涨，已经超过 200**；**transfer 仍然用 202 接受每一笔转账**，每个 saga 尝试它的第一步，

> `[19:20:35]` **the hold, fails and schedules are retry, one second later, then two, then four**, **nothing has moved, so there's nothing to undo**,

> **译文**：**hold——失败，然后安排一次重试：一秒后、然后两秒、然后四秒**。**什么都没有移动，所以也没有什么需要撤销**。

💡 三件事在这三句里同时发生，每一件都是前面某一集的设计在兑现：

| 观察 | 为什么是对的 | 来自哪一集 |
|---|---|---|
| 仍然回 **202** | 受理和完成是两件事；saga 就是用来解耦的 | EP12 |
| `in flight` 涨到 200+ | 请求进来了、出不去，**这是债务，不是错误** | EP12 的 `pending/in_review/funds_held` |
| **"nothing has moved, so there's nothing to undo"** | hold 是 saga 的**第一步**，第一步失败不需要补偿 | EP12 的 saga 语义 |

**第三句是重点。** 很多人设计 saga 时会假设"失败总要补偿"，于是给第一步也写一个补偿动作。**而第一步失败意味着什么都没发生——补偿一个不存在的东西，才是真正的 bug 来源。**

```
saga:  hold → capture
       ↑
       如果这里失败，钱从没离开过 sender 的钱包
       → 正确动作：重试，而不是"退款"
```

💡 而 `in flight` 这个数字之所以能涨到 200，是因为 **load 是 open model**（§8）。如果客户端是闭环的，它会停下来等，你就看不到"系统在积压"。

---

## 12. 加码：transfer 也死，saga 在数据库里活着

实验一还不够狠——因为 wallet 死了，transfer 还在，总有人在推进 saga。作者接着把**推进者**也杀掉。

> `[19:20:52]` **the transfer service goes** to the API that accepted them, **and the orchestrator that drives them, gone in the middle of a step**, **the gateway answers 502 for every new transfer now**,

> **译文**：**transfer 服务也没了**——那个接受转账的 API，**和驱动它们的 orchestrator，在一个步骤进行到一半时消失了**。**gateway 现在对每一笔新转账回 502**。

而客户端这边，**它用同一个 key 重发每个请求，每次多等一会儿**；但 `in flight` **冻住了**——**没有人留下来推动那些 saga**。

> `[19:21:25]` **where are they, not in a process, in the transfer services database**, each one **with its state, its next attempt, and a list that ran out when its owner died**,

> **译文**：**它们在哪？不在某个进程里，而在 transfer 的数据库里**。每一个都带着**它的状态、它的下次尝试时间，以及一个在它的主人死掉时耗尽的列表**。

💡 "**not in a process, in the transfer services database**" 是本集最漂亮的一句技术表述。它一句话说清了**编排（orchestration）和进程内状态机的区别**：

```
进程内状态机：  saga 活在一个 goroutine 里
               进程死 → saga 死 → 转账永久卡住（除非有人扫库）

数据库编排：    saga 活在一行记录里
               进程死 → 行还在 → 新进程启动后接着跑
```

**EP12 里那个 `claim` + `lease` 的设计，在这一刻兑现了。** 而"a list that ran out when its owner died"说的是内存里的重试队列——它当然是空的，因为进程没了。

两个服务都拉起来之后：compose 先跑迁移（发现无事可做），然后**启动的 transfer 从数据库里认领这些 saga，跑每一个的下一步**。

> `[19:21:55]` **the hold, again with the same hold id**, and **the wallet places it, or finds it already placed**, then the capture, **load done, everything looks fine, and this is the dangerous moment in any incident**,

> **译文**：**hold，还是同一个 hold id**，于是**wallet 放下它，或者发现它已经放下了**；然后是 capture。**负载跑完了，一切看起来都很好——而这正是任何事故里最危险的时刻**，

💡 "**the same hold id**" 是整段的技术核心。`holds.id == transfers.id`（EP12 的设计），所以：

```
第一次尝试：hold(id=T) → wallet 收到，写入，返回……（响应丢了）
重试：      hold(id=T) → wallet 的 INSERT 撞上主键
                         → "已经放下了" → 返回成功
```

**如果 hold id 是每次随机生成的**，重试会创建**第二个 hold**，同一笔转账就锁住两份钱。**这就是"步骤必须可重复"的具体含义**——不是"重试不会报错"，而是"重试不会产生第二个副作用"。

而"**wallet places it, or finds it already placed**"这个说法，就是 §10 表里那一行的"危险信号"的反面：**如果代码里没有"或者发现它已经放下了"这个分支，这个实验就会抓到它。**

---

## 13. "看起来正常"是最危险的时刻

> `[19:22:13]` **the graphs recover, everyone relaxes, and nobody checks the money**, **looking fine is exactly what a double payment looks like, until a customer calls**, we'll come back to that,

> **译文**：**图表恢复了，所有人松了一口气，没有人去检查钱**。**"看起来正常"正是一笔双重付款的样子——直到客户打来电话。** 我们等会儿会回来说这个。

💡 这句话值得单独占一节，因为它是**整个混沌工程的存在理由**，也是很多真实事故的复盘结论：

```
事故的时间线通常是这样的：

T0     故障发生
T1     监控报警（或者没有）
T2     有人介入，重启，恢复
T3     图表变绿  ← 大部分人的"结案"时刻
T4     客户打电话："我付了一次，怎么扣了两次？"
```

**T3 到 T4 之间的时间，就是"没有检查结果"的代价。**

而这一集的结构正是为了填上这段：

```
§11–§13   看系统"恢复"（status 行变绿）
§14       定义"恢复"到底要检查什么（六条 verdict）
§19–§20   在最坏的时刻之后，重新算一遍账
```

💡 这句话还有一层更狠的含义：**双重付款在系统层面是完全"健康"的。** 账本平衡、约束通过、没有 5xx、延迟正常——**因为两笔转账各自都是合法的**。这正是 EP07 §1 那个"没人做错任何事"的场景，只不过这次是故障替你触发的。

**所以"钱对不对"这个问题，不能由任何监控指标回答，只能由账本自己回答。**

---

## 14. 六条承诺变成代码

> `[19:23:18]` **state in a database, and steps that are safe to repeat**, now **the six promises, as code**, after the load, **the harness waits for the system to set T**,

> **译文**：**状态在数据库里，步骤可以安全重复**。现在，**六条承诺变成代码**：负载结束后，**harness 等系统安顿下来**。

等的是什么？**每个 saga 结束，每个事件投递**。然后它**读两个数据库和 NATS，逐条检查每个承诺**，再等下一次对账。**每一条都可能失败——而如果有一条失败，我们想精确地看到是哪一条。**

💡 前半句 "state in a database, and steps that are safe to repeat" 是**EP12 的一句话总结**，而他把它放在"六条承诺"之前，是有意的：

```
"saga 能恢复" 不是一个独立的属性
             = 状态持久化（在数据库里）
             + 步骤幂等（可以安全重复）

缺任何一个，恢复都会变成"再执行一次"→ 双重副作用
```

### `verdict`：一条承诺的完整形状

> `[19:24:35]` **a NATS that's down must never look like an empty one**, **a verdict is one promise, whether it held, what it promises, and the numbers that say so**,

> **译文**：**一个挂掉的 NATS 绝不能看起来像一个空的 NATS**。**一条 verdict 就是一条承诺：它成立没有、它承诺什么、以及说明它的那些数字。**

```go
// A verdict is one invariant: what it promises, whether it held, and the
// numbers that say so.
type verdict struct {
	ok      bool
	promise string
	detail  string
}
```

💡 三个字段，每一个都有用：

| 字段 | 作用 | 如果缺了会怎样 |
|---|---|---|
| `ok` | 决定退出码、决定记分牌的红绿 | 你无法自动化 |
| `promise` | **人读的那句话**（"every request made one transfer"） | 失败时你只看到一个 `false` |
| `detail` | **数字**（"3,599 sent · 4,182 transfers · 55 replayed"） | 失败时你不知道差多少 |

**这不是日志，这是断言。** 区别在于：日志是给人读的，断言是给机器判的——而它**同时**给了人一句话和一个数字，所以两边都能用。

### `backlog()`：空和不知道，是两件事

`check.go` 的第一块是 `backlog()`：对每个 stream、每个 consumer，数两件事——**还没投递的，加上投递了但没 ack 的**。

```go
func (c *checker) backlog(ctx context.Context) (consumers, pending int, err error) {
	streams := c.js.StreamNames(ctx)
	for name := range streams.Name() {
		stream, err := c.js.Stream(ctx, name)
		...
		infos := stream.ListConsumers(ctx)
		for info := range infos.Info() {
			consumers++
			pending += int(info.NumPending) + info.NumAckPending
		}
		if err := infos.Err(); err != nil {     // ← 这一行是本段的重点
			return 0, 0, fmt.Errorf("consumers of %s: %w", name, err)
		}
	}
	return consumers, pending, streams.Err()
}
```

💡 `infos.Err()` 是 Go 迭代器模式的经典坑，而这个坑在这里是**安全性问题**：

```
NATS 挂了 → 迭代器立刻关闭 → 一行都没读到
          → 如果不查 Err()，你会得到 consumers=0, pending=0
          → verdict "every event delivered" 通过 ✅（假阴性）
```

**于是"事件全投递了"在 NATS 宕机时反而更容易通过。** 这就是 `[19:24:35]` 那句 "a NATS that's down must never look like an empty one" 的全部含义——**和 EP20 的 `NaN` 是同一个价值观：不知道 ≠ 零。**

### `requests()`：每个 key 恰好一笔

> `[19:26:11]` **requests**, for every key we sent, **the databases transfer with that key, must be the one the API told us about**, and **there must be exactly as many transfers as requests**,

> **译文**：**requests**：对我们发出的每一个 key，数据库里那个 key 对应的转账，**必须正是 API 告诉我们的那一笔**；而且**转账的条数必须恰好等于请求的条数**。

```go
func requests(sent []sent, records []record) verdict {
	byKey := map[string]uuid.UUID{}
	for _, r := range records {
		byKey[r.Key] = r.ID
	}
	var answered, replayed int
	for _, s := range sent {
		if s.id != uuid.Nil && byKey[s.key] == s.id {
			answered++
		}
		if s.replayed {
			replayed++
		}
	}
	return verdict{
		ok:      answered == len(sent) && len(records) == len(sent),
		promise: "every request made one transfer",
		detail: fmt.Sprintf("%s sent · %s transfers · %d replayed",
			thousands(len(sent)), thousands(len(records)), replayed),
	}
}
```

💡 这个检查有一个**极其重要的不对称**，值得慢慢看：

```
它比较的是：客户端记录的 key/id  ↔  数据库里的 key/id
它不比较的是：客户端"以为"发生了什么
```

**客户端只报"我发了什么 key、API 告诉我哪一笔"，数据库报"实际存在哪几笔"。** 两边的 ID 集合必须一一对应。所以：

- 客户端超时了、但转账其实成功了 → 数据库里多一笔，客户端没有 → **`len(records) > len(sent)`** ❌
- 客户端重试、服务端生成第二笔 → 同一个 key 两个 ID → **`byKey[key] != s.id`** ❌
- 客户端拿到了答案，但服务端其实回滚了 → 数据库里少一笔 → **`answered < len(sent)`** ❌

**三种失败模式，一条断言全覆盖。** 而这三种恰好就是"丢钱"的三种形态。

### `sagas()` / `ledger()`：两个数据库必须讲同一个故事

> `[19:26:44]` **sagas**, counter transfers by state, **completed failed and reversed must add up to all of them**, anything else is **a saga left half done, money held, and nobody coming back for it**,

> **译文**：**sagas**：按状态数转账，**completed + failed + reversed 必须等于全部**。否则就是**一个做到一半的 saga、一笔被 hold 住的钱、而没有人在回来处理它**。

> `[19:27:29]` ...**two databases written by two services, and they must tell the same story**,

> **译文**：……**两个数据库、由两个服务写入，而它们必须讲同一个故事。**

```go
// ledger: 对每一笔，钱包那一侧必须和 saga 说的一致
switch {
case !held:                                        // 钱包里没有这个 hold
	if r.State != "failed" { wrong++ }             // 只有 failed 才允许没有 hold
case h.amount != r.Amount:                         // 金额对不上
	wrong++
case r.State == "completed" && h.status == "captured" && *h.to == r.To:
	captured++
case r.State == "reversed" && h.status == "released" && *h.to == r.From:
	released++
default:
	wrong++
}
```

💡 这个 `switch` 是一张**状态 × 状态的合法性矩阵**：

| transfer 状态 | 允许的 hold 状态 | `settled_to` 必须指向 | 含义 |
|---|---|---|---|
| `completed` | `captured` | **收款人** | 钱到了 |
| `reversed` | `released` | **付款人** | 钱回家了 |
| `failed` | **没有 hold** | — | 什么都没发生 |
| 其它任何组合 | — | — | **`wrong++`** |

**注意 `completed` 但 hold 是 `released` 的情形**——那意味着"转账说成功了，钱却退回了付款人"。账本会平衡，余额会正确，**只有这张矩阵能抓住它。**

### `money()`：逐钱包，而不是只看总额

> `[19:27:44]` **what every wallet should hold, its deposit, minus every completed transfer its sent, plus every completed transfer it received**, then **compare with the ledger, wallet by wallet**, and **the total must be exactly what we put in**,

> **译文**：**每个钱包应该持有多少：它的存款，减去它发出的每一笔 completed 转账，加上它收到的每一笔 completed 转账**；然后**和账本逐个钱包比较**，而且**总额必须精确等于我们放进去的钱**。

```go
want := map[uuid.UUID]int64{}
for _, c := range l.customers {
	want[c.wallet] = deposit          // 每个客户初始 $50
}
for _, r := range records {
	if r.State == "completed" {
		want[r.From] -= r.Amount
		want[r.To] += r.Amount
	}
}
...
for _, w := range l.wallets() {
	now += balances[w]
	if balances[w] != want[w] {
		off++
	}
}
return verdict{
	ok:      off == 0 && now == in,
	promise: "every balance matches its transfers",
	detail:  fmt.Sprintf("%d wallets · %d off · %s in · %s now",
		len(l.wallets()), off, dollars(in), dollars(now)),
}
```

> `[19:28:03]` **if one transfer had been captured twice, two wallets would be off by its amount**, and **this would say so, to the sent, not just in total, wallet by wallet**,

> **译文**：**如果有一笔转账被 capture 了两次，就会有两个钱包各差它那个金额**，而**这条会说出来——精确到分，不是只看总额，而是逐个钱包**。

> `[19:28:19]` **because two mistakes can cancel out in a sum**, delivered turns what we saw when the system set T led into a verdict, nothing in the outboxes, nothing pending,

> **译文**：**因为两个错误可以在总和里互相抵消**。`delivered` 把"系统安顿时我们看到的东西"变成一条 verdict：outbox 里没有东西、没有 pending，

💡 **"two mistakes can cancel out in a sum"** 是这一节最值得记的一句。

```
A 少了 $10，B 多了 $10  → 总额完全正确 ✅
                        但每个客户都错了 ❌
```

**总额守恒只证明"钱没有凭空消失"，证明不了"钱在正确的人手里"。** 而后者才是客户在意的。所以这条检查必须**逐钱包**，`off` 是"错的钱包个数"，`now == in` 只是附加条件。

💡 而 "to the sent" 又是 "to the cent" 的误听（第三次），见 §23。

### `reconciled()`：等别人家的程序说"干净"

`reconciled()` 先向 wallet 库要一个 `now()`——**用那个库自己的钟，因为对账 job 也用它**——然后**等一次 `started_at` 晚于这一刻的、第 20 集那个对账 job 的运行**。

> `[19:29:09]` **every wallet there is, not just ours**, so **our checks and the jobs, written months apart, have to agree**, and **if no run comes within a minute, that's an error too**,

> **译文**：**每一个钱包都在里面，不只是我们的**。所以**我们的检查和对账 job——相隔几个月写的——必须一致**；而且**如果一分钟内没有一次运行，那也是错误**。

💡 三个设计决定，每个都能单独讲：

**① "by its own clock"**

```
现在 = SELECT now() 从 wallet 库取（Postgres 的时间）
等   = started_at > now 的那次 job run
```

**不用 harness 所在机器的 时间。** 因为 harness 可能跑在另一台机器上，而"哪次运行在之后"必须用**同一个时钟**来判断——这和 EP07 用 Postgres 算租约、EP20 用 `slot` 对齐是同一个原则。

**② "written months apart, have to agree"**

这是**独立实现互验**：harness 的六条检查是今天写的，EP20 的对账是几个月前写的，**它们对同一本账得出同一个结论**，才叫可信。

```
如果只有一套检查：它错了，你不知道
如果有两套独立检查：不一致 → 至少有一套错了 → 你会去看
```

**③ "if no run comes within a minute, that's an error too"**

这就是 EP20 那句 "a check that silently stops running looks exactly like a ledger that's fine" 的**执行版本**：**对账停摆不能算通过。**

### `waitToSettle()`：什么叫"安顿"

等待期间**每五秒打一行进度**，所以**一次长等待不会变成一次沉默**。而如果三分钟过去还没有安顿下来，

> `[19:30:49]` **that's an error, the system didn't recover by itself, which is the worst result of all**,

> **译文**：**那是一个错误——系统没有自己恢复，这是所有结果里最糟的一个**。

```go
deadline := time.Now().Add(g.settle)          // 默认 3 分钟
for i := 1; ; i++ {
	s, err := chk.status(ctx, l.wallets())
	consumers, pending := 0, 0
	if err == nil {
		consumers, pending, err = chk.backlog(ctx)
	}
	if err == nil && s.inFlight() == 0 && s.outbox == 0 && pending == 0 {
		g.print("settled")
		return delivered(s.outbox, consumers, pending), nil
	}
	if time.Now().After(deadline) {
		return verdict{}, fmt.Errorf("not settled after %s: ...", g.settle)
	}
	...
}
```

💡 "**the system didn't recover by itself, which is the worst result of all**" 值得单独想一下：

| 结果 | 含义 | 严重性 |
|---|---|---|
| 六条全绿 | 系统扛住了 | ✅ |
| 某条红了 | 系统有 bug，但**它自己停了** | ❌ 要修，但是已知状态 |
| **三分钟没安顿** | 系统**还在动**，或者**永远卡住** | ❌❌ **最糟** |

**为什么"卡住"比"错了"更糟？** 因为"错了"是一个**可以复现、可以定位**的状态；而"卡住"意味着**你连它现在处于什么状态都不知道**——`in flight` 里可能有一笔在重试，也可能有一笔永远不会有下一步。

> 这也是 `settle` 默认 **3 分钟**的原因：它比任何单个故障（最长 30 秒的 NATS）都长得多，**足够让系统把积压跑完**；但又不长到让"卡住"被误认为"慢"。

### 记分牌

> `[19:31:04]` **the promise padded into a column**, and its numbers, then **a last line that says whether the money adds up**, and **the result for the exit code**,

> **译文**：**承诺文本对齐成一列**，后面是它的数字；然后**最后一行说钱到底加不加得起来**，以及**给退出码用的结果**。

```go
func scoreboard(verdicts []verdict) bool {
	ok := true
	for _, v := range verdicts {
		mark := "\x1b[32m✓\x1b[0m"
		if !v.ok {
			mark, ok = "\x1b[31m✗\x1b[0m", false
		}
		fmt.Printf("  %s %-36s %s\n", mark, v.promise, v.detail)
	}
	if ok {
		fmt.Println("\n  \x1b[1;32mNo money lost, made up, or moved twice.\x1b[0m")
	} else {
		fmt.Println("\n  \x1b[1;31mSomething doesn't add up.\x1b[0m")
	}
	return ok
}
```

💡 这个函数的形状值得抄下来：**"所有断言都成立"和"具体哪条不成立"在同一个输出里。** 而最后那句英文 **"No money lost, made up, or moved twice."** 就是整集的标题句——它不是文案，它是六条断言的合取。

---

## 15. 实验零：baseline

> `[19:31:20]` **a baseline, 30 seconds, with nothing broken, if this fails, the bug is in our harness, or our system, not in the chaos**, and **every experiment after it would mean nothing**,

> **译文**：在更多的 chaos 之前，**先来一个基线：30 秒，什么都不破坏**。**如果这个失败，bug 在我们的 harness 或者我们的系统里，不在 chaos 里**；而且**之后每一个实验都会失去意义**。

baseline 的输出就是六条全部成立：**每个请求一笔转账、每个 saga 结束、账本一致、每个余额匹配、每个事件投递、对账什么也没发现**。注意还有 **reversed**：**那些转给欧元钱包的转账被 hold、被拒绝、然后钱被还回去了**。然后紧接着是**实验二：NATS 消失半分钟**。

💡 baseline 在方法论上的位置，比它看起来重要得多：

```
没有 baseline：
  实验失败 → 是 chaos 造成的？还是本来就有 bug？还是 harness 写错了？
  → 三种可能，无法区分

有 baseline：
  baseline 绿 → 仪器准，系统正常 → 之后的红一定是 chaos 引起的
  baseline 红 → 先修仪器，别做实验
```

**这就是实验科学里的"对照组"。** 而 `[19:31:20]` 那句"**every experiment after it would mean nothing**"说得很重——**因为一个坏的基线会让所有结论都不可信，包括那些"通过"的。**

> 注意 baseline 里 **reversed 也必须出现**：如果 30 秒里一笔欧元转账都没有，那"账本与 saga 一致"这条就没有被真正检验过。**随机负载需要足够长的时间才能覆盖所有路径**——这也是为什么 baseline 是 30 秒而不是 5 秒。

---

## 16. 实验二：NATS 消失 30 秒

> `[19:32:05]` **because no saga step needs NATS**, **the events about it wait in the outboxes, in the same transactions as the changes they describe, and go out once NATS is back**,

> **译文**：**因为没有哪个 saga 步骤需要 NATS**——**关于它的事件在 outbox 里等着，和它们所描述的那些变更写在同一个事务里，等 NATS 回来再发出去**。

💡 这是 EP11 那个"双写"决定的最终验收。三句话的因果链要看清：

```
saga 步骤（hold/capture）  →  只写 Postgres
事件（transfer.completed） →  同一个事务里写进 outbox
发布                        →  一个独立的中继去读 outbox

所以 NATS 挂了 = 发布暂停
             ≠ 转账暂停
             ≠ 事件丢失
```

**"no saga step needs NATS"是架构上的一个硬边界。** 如果某个 saga 步骤要等一个事件才能继续（比如"等通知发出去了再 capture"），NATS 就会变成转账的关键路径——而它只是一个消息代理。

### outbox 的两个失败模式，哪一个更糟

> `[19:32:51]` **or worse, published for transfers that rolled back**, **NATS comes back, it has no volume in compose, but stopping a container keeps its files, so its streams are still there**,

> **译文**：**或者更糟：为那些已经回滚的转账发出了事件**。**NATS 回来了——它在 compose 里没有 volume，但停掉一个容器会保留它的文件系统，所以它的 stream 还在**。

💡 "**or worse**" 值得展开。outbox 解决的是"数据库提交了但消息没发"，而它的**反面**是：

| 做法 | 故障时会发生什么 | 后果 |
|---|---|---|
| 先发消息、再提交事务 | 事务回滚了，消息已经发出 | **幽灵事件**：下游为一件没发生的事扣钱 |
| **outbox：先提交、再中继** | 消息晚发，但一定和事实一致 | 延迟，但**不会撒谎** |

**"published for transfers that rolled back" 是比"丢一条事件"更严重的问题**——因为丢失可以被对账发现，而一条幽灵事件会让下游**主动做错事**。

### 恢复：100 条一批，从最老的开始

NATS 回来之后，中继重新连接，**在几秒内按最老的优先、每批 100 条把积压推出去**，`outbox` 那一列掉到 0。JetStream 按 **message id** 去重，所以一个中继重复发两次也不会产生两个事件。

> ⚠️ "NATS 在 compose 里没有 volume"这一点，是**实验环境的一个巧合**，不是设计。它之所以没丢数据，是因为 `docker compose stop` 保留了容器的可写层。**换成 `kill`、或者换成 Kubernetes 的一个 Pod，这个假设就不成立了**（见 §24）。

---

## 17. 实验三：答案丢了（本集最重要的一段）

> `[19:33:56]` **the request arrives at once, but the answer takes two and a half seconds, give or take one**, **the gateway gives up after three, and answers five or four**,

> **译文**：**请求瞬间就到达了，但答案要花两秒半，上下浮动一秒**；**网关在 3 秒后放弃，回一个 504**。

**假设很明确：转账反正已经存在了，客户端的重试会以 replay 的形式把它拿回来，没有人付两次钱。**

💡 这个实验的构造值得拆开看，因为它是**唯一一个直接攻击"钱"的实验**：

```
Toxiproxy 加在 gateway → transfer 这条链路上
只延迟"回来的方向"（响应），不延迟"去的方向"（请求）

于是：
  请求   → 立刻到达 transfer，转账真的发生了
  响应   → 卡在代理里 2.5 秒
  网关   → 3 秒超时，回 504
  客户端 → 看到 504，用同一个 key 重试
  transfer → 找到已完成的 key，回放
```

**请求和响应被分开处理，是"丢答案"这个故障的精确定义。** 而它之所以能构造出来，是因为 Toxiproxy 是一个**流**代理，不是请求级代理。

> `[19:35:19]` and **55 of the answers were replays**, **each of those is a client that was told it failed, tried again, and got the transfer it had already made**,

> **译文**：**其中 55 个答案是 replay**。**每一个都对应一个被告知"失败了"、于是重试、然后拿回一笔它早就完成的转账的客户端。**

**如果没有那个 key，它们每一个都会变成第二笔付款。**

💡 **55 是一个非常有说服力的数字。** 45 秒的实验，55 次"差点双重付款"：

```
45 秒 × 20 笔/秒 ≈ 900 笔请求
其中 55 笔经历了"504 → 重试 → replay"
= 6% 的请求踩到了这个窗口
```

**如果是 6% 的转账被扣两次，这不是一个"边缘情况"，这是一场事故。** 而在这里，它只是记分牌上的一个数字。

### 为什么网关是 504 而不是 500

| 状态码 | 谁发的 | 含义 | 客户端该做什么 |
|---|---|---|---|
| `502` | 网关 | 上游连不上 / 连接被拒 | 可以重试 |
| **`504`** | **网关** | **上游在 deadline 内没有回答** | **可以重试，但不知道结果** |
| `500` | 服务 | 服务内部错误，通常已回滚 | 可以重试 |

💡 `504 Gateway Timeout` 的语义恰好是"**我不知道**"：**请求可能已经到达并处理了，也可能没有。** 而客户端对 504 唯一正确的反应，就是 §6 的 `final()` 返回 `false`——**用同一个 key 再问一次**。

### Jaeger 里的那三行

trace 把"答案丢了"变成了一个可以指着看的东西：

```
gateway span        504，整整 3 秒（它就在等）
  └─ transfer span  202，2 毫秒
       └─ saga 的数据库查询，几毫秒
```

**工作在 2 毫秒内就完成了，剩下的 2.998 秒全是在等一个已经被写好的响应穿过一条慢链路。** 这就是"钱已经动了，但没人知道"的可视化形态。

> `[19:36:07]` **the transfer worked, only the answer was lost on a slow network**, **a timeout tells you that you don't know, it never tells you that it didn't happen**,

> **译文**：**转账成功了，只是答案在一条慢网络上丢了**。**一个超时告诉你"你不知道"，它永远不会告诉你"它没有发生"。**

💡 这句话是 EP07 §2 三处失败的**一句话版本**，也是整个幂等键机制的存在理由：

```
超时 = 语义上的"未知"
     └─ 不能当作"失败"处理（可能已经扣款）
     └─ 不能当作"成功"处理（可能没扣款）
     └─ 只能：用同一个 key 再问一次
```

**任何把超时当"失败"的系统，都在赌一个它不知道的答案。** 而这个实验用 55 次 replay 告诉你：这个赌局 6% 的时候会输。

---

## 18. 把所有故障串起来：game day

单个故障证明不了什么——真实事故从来不是一个。所以最后一幕是一份 **game day 脚本**：一个接一个，中间只隔 10 秒。

**3 分钟、每秒 20 笔转账，脚本在旁边跑。** 第 10 秒 wallet 崩溃，`in flight` 开始上涨——和实验一一模一样，**因为 transfer 不知道 wallet 是永久没了**。

```sh
# chaos/gameday.sh（节选，逐字来自 diff）
set -eu
wallet=http://localhost:8474/proxies/wallet/toxics

sleep 10
echo "the wallet crashes"
docker compose kill wallet
sleep 15
docker compose start wallet
echo "the wallet is back"

sleep 10
echo "the transfer service crashes"
docker compose kill transfer
sleep 10
docker compose start transfer
...
sleep 10
echo "NATS goes down"
docker compose stop nats
sleep 30
docker compose start nats
...
```

然后是到 wallet 的网络：先是一个**持续 20 秒的 latency toxic**，接着是一个 **`timeout: 0` 的 timeout toxic——数据停止流动，而连接保持打开**。

> `[19:37:41]` **silent, that's the nastiest kind of partition, no error, just nothing**, and to finish, Postgres restarts, every service loses every connection at once,

> **译文**：**静默——那是最恶劣的一种分区：没有错误，只有什么都没有**。最后，Postgres 重启，每个服务同时失去所有连接。

💡 `timeout: 0` 值得单独说：**它不是"立刻断开"，而是"永远不回"**。

| 故障 | 客户端看到 | 什么时候发现 |
|---|---|---|
| 连接被拒（进程死了） | 立刻 `connection refused` | 微秒级 |
| 网络分区（timeout 0） | **什么都没有，调用一直挂着** | **等到 deadline 才知道** |

**"no error, just nothing" 是最难处理的一类故障**，因为没有任何东西会触发你的错误处理路径。它只能被 **deadline** 抓住——这也是为什么每个 gRPC 调用都必须带 `context.WithTimeout`，而不是指望 TCP 给你一个 RST。

### 脚本怎么接进 harness

> `[19:38:12]` and **break things runs the script with ash under our context, so Ctrl C stops it too**, **it reads the script's output line by line**,

> **译文**：而 `breakThings` **在我们的 context 下用 `sh` 跑这个脚本，所以 Ctrl-C 也能停掉它**；**它逐行读脚本的输出**，

```go
func (g *gameDay) breakThings(ctx context.Context) {
	cmd := exec.CommandContext(ctx, "sh", g.faults)   // ← context 管住子进程
	out, err := cmd.StdoutPipe()
	...
	lines := bufio.NewScanner(out)
	for lines.Scan() {
		g.print("\x1b[33m%s\x1b[0m", lines.Text())    // ← 黄色，带着 harness 的时间轴
	}
	...
}
```

💡 一个细节定义了整个设计：**故障脚本的每一行输出，都打在 harness 的时间轴上**（统一前缀 `%4.0fs`）。

```
  10s  the wallet crashes
  25s  the wallet is back
  35s  the transfer service crashes
```

**这样"我们做了什么"和"系统怎么反应"就在同一个时间轴上，可以逐秒对照。** 如果脚本自己打时间戳，你就会有两套时钟——而两套时钟意味着你永远在对齐上浪费半天。

**控制面（脚本）和数据面（转账）在输出上分开，但在时间上对齐。** 脚本自己的错误不进时间轴，**但如果脚本失败，harness 会用红色说出来**。这是一个很小的设计，但它决定了这份日志事后能不能当证据用。

### 脚本里的时间表

| t+ | 故障 | 持续 | 注入方式 |
|---|---|---|---|
| 10s | wallet 崩溃 | 15s | `kill`（SIGKILL） |
| 35s | transfer 崩溃 | 10s | `kill`（SIGKILL） |
| 55s | NATS 消失 | 30s | `stop`（SIGTERM，保留 stream 文件） |
| 95s | 到 wallet 的网络变慢 | 20s | `latency` toxic 2500ms |
| 125s | 到 wallet 的网络静默切断 | 15s | `timeout` toxic，`timeout: 0` |
| 150s | Postgres 重启 | — | `restart` |

💡 注意 `set -eu`：**任何一条命令失败，整个脚本立刻停。** 在一场"故意搞破坏"的脚本里，这条反而最重要——**因为如果 `docker compose kill wallet` 因为拼写错误失败了，后面 30 秒的实验就全是在测空气。**

---

## 19. 一次 game day 的完整时间线

这一节看这三分钟里 harness 观察到的每一个现象，以及它为什么是**对的**。

| t+ | 我们做了什么 | harness 看到 | 为什么正确 |
|---|---|---|---|
| 10s | 杀掉 wallet | `completed` 停住，`in flight` 涨过 200 | 受理（202）还在，saga 只是推不动 |
| 35s | 杀掉 transfer | 网关 502，`retried` 上涨，`in flight` 冻住 | 客户端同 key 重试；没有进程能推 saga |
| 45s | transfer 回来 | saga 被认领，继续跑同一个 hold id | 状态在数据库里，步骤可重复 |
| 55s | 停掉 NATS | `outbox` 上涨，`completed` 继续涨 | 没有 saga 步骤依赖消息代理 |
| 85s | NATS 回来 | `outbox` 归零，消费者追上 | 中继补发 + JetStream 去重 |
| 95s | 网络变慢 2.5s | 部分步骤超过 3s deadline，重试 | 用同一个 hold id 再问一次 |
| 125s | 网络静默切断 | **没有错误**，每个调用都等满 deadline | deadline 是唯一能发现它的东西 |
| 150s | Postgres 重启 | 连接断，事务整体回滚，客户端重试 | 事务的原子性由数据库保证 |

> `[19:39:47]` and **10 transfers waiting, can't cover them all, insufficient funds**, does **the wallet refusing to overdraw anybody, under pressure, exactly right**, NATS is back, and the outbox empties,

> **译文**：而**有 10 笔转账在等着，它付不起全部——余额不足**。**钱包在压力之下拒绝让任何人透支——完全正确**。NATS 回来了，outbox 排空。

💡 `failed` 在 game day 中段**跳升**，这是最容易被误判为 bug 的一个现象。它不是 bug，它是两个正确行为叠加的结果：

```
① 几百个 saga 同时恢复
② 每个 saga 的第一步都是 hold（从付款人钱包扣钱）
③ 而 capture（给收款人加钱）要等 hold 成功之后

于是一个只剩几美元的客户，同时有 10 笔 hold 在排队
→ 前面的成功，后面的余额不足
→ 这些转账 failed
```

**这正是 `money()` 那条断言存在的意义**：如果这些 `failed` 是 bug 造成的（比如 hold 了钱却没释放），`money()` 会立刻发现某个钱包的余额对不上。**它没有。**

> `[19:40:02]` now the network to the wallet slows down, **calls take 2.5 seconds, and some steps go past their 3 second deadline**, **the wallet may well have done the work**,

> **译文**：现在到 wallet 的网络变慢，**调用要 2.5 秒，有些步骤超过了它们 3 秒的 deadline**。**wallet 很可能已经把活干完了**。

> `[19:40:17]` **the saga can't know, so it asks again, with the same hold id**, then the cut, **no errors, just silence, every call waits out its deadline**, and in-flight climbs again,

> **译文**：**saga 不可能知道，所以它用同一个 hold id 再问一次**。然后是切断：**没有错误，只有沉默，每个调用都把自己的 deadline 等完**，`in flight` 又涨起来。

💡 这两句和 §17 是**同一个原理在两个层面的应用**：

| 层面 | 谁在"不知道" | 靠什么安全重试 |
|---|---|---|
| HTTP（客户端 ↔ 网关） | 客户端 | **幂等键** |
| gRPC（saga ↔ wallet） | saga | **hold id** |

**两个层面都需要一个"稳定的名字"，才能让重试变成查询而不是重复执行。** 一个用 `Idempotency-Key`，一个用 `holds.id = transfers.id`。

最后是 Postgres 在脚下重启：**连接池重连，进行中的事务整体回滚**，那些看到错误的客户端再试一次——然后系统慢慢安顿下来。

### Prometheus：每个故障是一个坑，每次恢复是一个尖峰

> `[19:41:04]` **the gaps are where a service was dead, with nothing to scrape**, **the area under the line is every transfer, finished late, but finished**, and **the scoreboard, 3599 transfers sent through 6 kinds of failure**,

> **译文**：**那些空隙是某个服务死了、没有东西可以被抓取的地方**。**曲线下的面积就是每一笔转账——完成得晚，但完成了**。而**记分牌：3,599 笔转账，穿过了 6 种故障**。

💡 这张吞吐图值得会读，因为它是**唯一一张能同时看见"故障"和"恢复"的图**：

```
        ╱╲          ╱╲
   ────╯  ╰────────╯  ╰────      ← 稳态 20/s
      ↑      ↑
     坑      尖峰
   服务死了   积压在追赶
```

| 形状 | 含义 |
|---|---|
| **坑（dip）** | 一个服务死了，没有指标可抓；或者吞吐真的掉了 |
| **尖峰（spike）** | 恢复后**积压被追上**，瞬时速率高于稳态 |
| **面积** | **所有转账的总和**——晚完成，但没有一笔丢下 |

**"the area under the line is every transfer" 是一个漂亮的说法：** 你不需要逐笔追踪，**面积守恒本身就说明没有转账被永久丢弃**。当然，面积只能说明"数量对"，不能说明"钱对"——那还是得靠 §14 的六条断言。

---

## 20. 记分牌：3,599 笔，六种故障，零丢失

> `[19:41:22]` **every request made exactly one transfer, no saga stuck, 514 failed for lack of funds, and 69 reversed, each with its money back, the ledger agrees with every saga**,

> **译文**：**每个请求恰好产生一笔转账；没有 saga 卡住；514 笔因余额不足而 failed；69 笔 reversed，每一笔的钱都回家了；账本与每个 saga 一致**。

> `[19:41:37]` **every balance matches its transfers, to descent, every event was delivered, and the reconciliation found nothing**, **no money lost, made up, or moved twice, take a moment with that**,

> **译文**：**每个余额都和它的转账匹配，精确到分；每个事件都投递了；对账什么也没发现**。**没有钱丢失、没有钱凭空产生、没有钱被移动两次。在这里停一下。**

### 这一场的数字

| 指标 | 值 | 说明 |
|---|---|---|
| 发出的转账 | **3,599** | 3 分钟 × 20 笔/秒，全部拿到最终答案 |
| 数据库里的转账 | **3,599** | **一笔不少、一笔不多**（`requests`） |
| `completed` | 3,016 | 3,599 − 514 − 69（由前两项推出） |
| `failed` | **514** | 余额不足——**正确行为** |
| `reversed` | **69** | 欧元钱包，钱已退回 |
| `replay` | **55** | 只统计实验三的 45 秒 |
| 钱包数 | 21 | 20 个客户 + 1 个欧元钱包 |
| 总投入 / 总余额 | **\$1,000.00 / \$1,000.00** | 逐钱包核对，`off = 0` |

💡 "**take a moment with that**" 是作者在这一集里唯一一次让你停下来。**这不是修辞**——它要求你意识到：这三分钟里发生了 6 种故障、几千次重试、55 次"差点双重付款"，而账本**一分不差**。

> `[19:41:52]` **none of today's code changed a single service**, everything that held today was **built episodes ago**, transactions and row locks, idempotency keys, deadlines, sagas with leases, the outbox,

> **译文**：**今天写的代码没有改动任何一个服务**。今天守住的一切，都是**好几集之前建好的**：事务和行锁、幂等键、deadline、带租约的 saga、outbox。

### 906 行，一行都不在服务里

这就是本集最重要的架构结论。把它列清楚：

| 文件 | 行数 | 是什么 |
|---|---|---|
| `cmd/chaos/main.go` | 269 | game day 的骨架：flags、signUp、load、settle、scoreboard |
| `cmd/chaos/check.go` | 243 | 六条断言 + NATS backlog |
| `cmd/chaos/client.go` | 165 | 挑剔的客户端 |
| `cmd/chaos/load.go` | 94 | open model 负载 |
| `cmd/chaos/status.go` | 55 | 进度行 |
| `chaos/gameday.sh` | 44 | 故障剧本 |
| `chaos/saga.sql` | 9 | 一条排查用的查询 |
| `deploy/chaos/toxiproxy.json` | 4 | 两个代理 |
| `docker-compose.yml` | +16/−2 | 两个地址变量 + toxiproxy |
| `Makefile` | +9 | `make chaos-up` |

**业务代码的 diff 是零。** 这有两种读法，两种都对：

1. **好消息**：可证明性可以外挂。你不需要为了"可测试"去改架构。
2. **更重要的消息**：**如果今天的实验发现了一个 bug，它也会是一个"服务里的 bug"——而今天的实验一条都没发现。** 这说明前面 23 集的设计是站得住的，不是运气。

> `[19:42:37]` and **the last commit of the series, and one last command, docker compose down**, **every service gets 6 time, drains, finishes what it was doing, and stops**, **the way episode 1 taught them too**.

> **译文**：以及**这个系列的最后一个 commit**；然后是**最后一条命令：`docker compose down`**。**每个服务收到 SIGTERM，drain，把手上的活干完，然后停下——就像第 1 集教它们的那样。**

💡 **"the way episode 1 taught them to"** —— 全课程的首尾在这里扣上了：

```
EP01  第一段生产代码：优雅关闭（SIGTERM → drain → 停）
EP24  最后一条命令：docker compose down，验证它还在工作
```

**24 集之后，唯一还在"运行"的东西，是第 1 集写的那段关闭逻辑。** 这就是收尾。

---

## 21. 24 集演进图

把 24 集摊开看，它其实是四次"呼吸"：

```
EP01–07   写对一条路径          账本 → SQL → 平台 → 钱包 → 转账 → 幂等
EP08–13   让六个服务协作        身份 → gRPC → 网关 → 事件 → saga → 通知
EP14–20   让系统可以被怀疑      观测 → 测试 → 上线 → webhook → FX → 风控 → 对账
EP21–24   上生产，然后亲手拆掉   安全 → 性能 → K8s → chaos
```

| 集 | 主题 | 留下的东西 | 在 EP24 的哪里被证明 |
|---|---|---|---|
| 01 | Blueprint | 五条规则、优雅关闭、中间件顺序 | §2 的考纲；§20 `docker compose down` |
| 02 | Double-entry ledger | 触发器、只追加、派生余额 | §14 `money` 读 `account_balances` |
| 03 | sqlc + pgx | 事务、连接池、集成测试 | 所有 store；§19 的"pool 重连" |
| 04 | Config / logging / errors | JSON 错误体、request id | §6 `final()` 从 body 取 `code` |
| 05 | Wallet API | 最小单位、settlement、keyset | 存 \$50、读流水 |
| 06 | Transfers | 行锁、锁顺序、full jitter | 20 笔/秒互转；§7 的客户端退避 |
| 07 | Idempotency keys | key、claim=lease、重放 | §17 的 55 次 replay；§14 `requests` |
| 08 | Auth | 慢哈希、token、caller | §8 "21 次注册要几秒" |
| 09 | gRPC | hold/capture 的调用 | Toxiproxy 卡在 19081 |
| 10 | Gateway | 单一入口、超时 | §17 的 504；harness 只认识网关 |
| 11 | Outbox / JetStream | 双写、中继、去重 | §16 整个实验 |
| 12 | Saga | hold/capture、lease、版本 | §12 `in flight`；§12 同一个 hold id |
| 13 | Notification | 至少一次、死信、consumer | §14 `backlog` 的 consumer 计数 |
| 14 | Observability | outbox lag、指标、告警 | §19 的吞吐图 |
| 15 | Testing | 并发测试、`-race` | §15 baseline 的"仪器" |
| 16 | Shipping | compose、镜像、配置 | 整套系统跑在一个 compose 里 |
| 17 | Webhooks | fan-out、重试 | §16 里也是"消费者"之一 |
| 18 | FX | exponent、四笔分录 | §8 的欧元钱包 → `reversed` |
| 19 | Fraud & risk | 风控计数、rule | §8 "our risk checks allow it" |
| 20 | Reconciliation | `job_runs`、选主、快照 | §14 第 6 条 verdict |
| 21 | Security | mTLS、最小权限 | §10 Toxiproxy 读不了字节 |
| 22 | Performance | 压测模型、容量 | §8 的 open model |
| 23 | Kubernetes | 滚动更新、Pod 回来 | §10 的"更狠的 compose 版" |
| 24 | **Chaos** | **六条断言、harness、scoreboard** | **今天** |

💡 这张表最值得看的是**最后一列**：**24 集里几乎没有哪一集是"白写的"**。

而更值得注意的是：**有两集的产出在这个实验里是"背景"，而不是被检验的对象**——EP16（shipping）和 EP23（Kubernetes）。它们不是不重要，而是**被换成了更基础的形态**：今天跑的是 compose 而不是集群，所以"集群里滚动更新不丢请求"那套保证，今天没有被压到。**这正是 §24 第 ② 条要做的事。**

---

## 22. 三句值得背下来的，和几道自测题

### 三句

1. **`[19:01:04]` "a defense you've never seen work is a hope, not a defense."**
   一条你从没见过它生效的防线，只是一个希望。

2. **`[19:22:13]` "looking fine is exactly what a double payment looks like, until a customer calls."**
   "看起来正常"正是一笔双重付款的样子，直到客户打来电话。

3. **`[19:36:07]` "a timeout tells you that you don't know, it never tells you that it didn't happen."**
   超时告诉你"你不知道"，它永远不会告诉你"它没有发生"。

### 自测题

1. 为什么混沌实验必须**先**有六条可检查的断言，而不能"先杀进程再看"？
2. `final()` 里 `return err == nil` 这一行，如果写成 `return false`，实验三会发生什么？
3. 为什么 `in flight` 在故障期间上涨是**正确**的？它和"系统卡住"怎么区分？
4. 同一个 `latency` toxic，加在 wallet 代理和 transfer 代理上，分别考的是哪一半的设计？
5. 为什么 `money()` 必须**逐钱包**比较，而不能只比总额？举一个"两个错误互相抵消"的例子。
6. `backlog()` 为什么要检查 `infos.Err()`？不检查会在什么情况下**假通过**？
7. 为什么 baseline 失败时，"之后每一个实验都会失去意义"？
8. game day 里 `failed` 从几十跳到几百，为什么这不是 bug？用什么断言能证明它不是？
9. 为什么 Toxiproxy 插在中间不会破坏 EP21 的 mTLS？
10. 这套 906 行代码为什么可以不在任何一个服务里？它的边界条件是什么？

---

## 23. 转录失真对照表

这一集的转录质量一般——专有名词、数字和设备名错得比较多。下表只列**影响理解**的那些，右边的"应为"都能从代码、命令或上下文确认。

| 时间 | 转录 | 应为 | 依据 |
|---|---|---|---|
| `[19:01:31]` | As gone, a slow network, a cut one, ... | **A service gone**, a slow network, a cut one, ... | 故障清单的第一项是"一个服务没了" |
| `[19:02:20]` | ...to decent... | ...**to the cent**... | "精确到分"；同句后面在讲余额 |
| `[19:03:09]` | ...not roughly, to decent... | ...not roughly, **to the cent**... | 同上 |
| `[19:03:36]` | if all **seeks** hold | if all **six** hold | 前面刚列的六条承诺 |
| `[19:15:32]` | sends **sick kill**, no **sick term** | sends **SIGKILL**, no **SIGTERM** | `docker compose kill` 的语义 |
| `[19:15:47]` | `docker compose stop on nets` | `docker compose stop nats` | 服务名是 `nats` |
| `[19:16:02]` | **cube control** delete pod | **kubectl** delete pod | Kubernetes 命令 |
| `[19:16:54]` | port **18 or 83** | port **18083** | `toxiproxy.json` 的 listen |
| `[19:17:11]` | port **19 or 81** | port **19081** | 同上 |
| `[19:17:56]` | in **docker-compose.eml** | in **`docker-compose.yml`** | 文件名 |
| `[19:18:28]` | the file **deploys large-chaos-toxiproxy.json** | the file **`deploy/chaos/toxiproxy.json`** | diff 里的挂载路径 |
| `[19:23:18]` | the system to **set T** / **set tili** / **set tling** | the system to **settle** / **settled** | `-settle` flag、`waitToSettle` |
| `[19:33:37]` | **experiment free** | **experiment three** | 前面是实验二，这里是第三个 |
| `[19:33:56]` | answers **five or four** | answers **504** | 网关超时的状态码 |
| `[19:39:01]` | hit **R502** | hit **a 502** | 网关在上游不可达时的响应 |
| `[19:40:49]` | **pulls** reconnect | **pools** reconnect | pgx 连接池；同段还有 "connect opens the two pulls" |
| `[19:41:37]` | to **descent** | to **the cent** | 同上 |
| `[19:42:07]` | the **important** consumers | the **idempotent** consumers | 呼应 EP07/EP11 的消费者语义 |
| `[19:42:37]` | every service gets **6 time** | every service gets **SIGTERM** | 优雅关闭 |
| `[19:11:35]` | no service ever reads another **stables** | another **tables**（another's tables） | 上下文：服务之间不读别人的表 |

⚠️ 还有一类不是"听错"，而是**断句造成的语义漂移**：`[19:20:02]` 的 "postgres rolls back its open transactions" 和 "docker won't restart a container that was killed by hand" 在转录里是同一句的两个半句，实际上是**两个不同的事实**（数据库的行为 vs docker 的行为）。引用时我按意思拆开了。

---

## 24. 如果继续做下去

这一集把"可证明"做到了笔记本的尺度。**它明确留下的缺口，就是继续做下去的地图。**

### ① 把 game day 变成发布门禁

`main` 已经为这件事准备好了退出码：**1 = 有断言不成立，2 = 无法判断**。差的是把它接进 CI：

```yaml
# 想象中，但是完全可行
chaos-smoke:
  script: make chaos-up && go run ./cmd/chaos -duration 60s -faults chaos/gameday.sh
  # exit 1 → 阻断发布；exit 2 → 阻断发布（"无法判断"不是通过）
```

**关键在 exit 2 也必须阻断。** "测不出来"和"测出来是坏的"在发布门禁里应该同等对待——这正是 EP20 的 `NaN` 和 §14 的 `infos.Err()` 的同一条原则。

### ② 去真集群里做，并且**定期**做

今天是在笔记本上手工打一场。生产版本是：

```
chaos-mesh / litmus  →  按 cron 在 staging 周期性注入
                     →  每次都跑同一套六条断言
                     →  结果进一个长期的历史表（像 EP20 的 job_runs）
```

**"每周一次、自动跑、有历史"比"每季度一次、手工跑、没有记录"强得多。** 后者会退化成"我们做过 chaos engineering"这句话，而不是一个持续的性质。

### ③ 补上 NATS 的持久化假设

§16 里那个"没丢数据"依赖一个**实验环境的巧合**：`docker compose stop` 保留了容器的可写层，所以 JetStream 的 stream 还在。

生产里这个假设不成立。要做的是：

- JetStream 用 **file store + 3 副本**；
- outbox 中继保证 **at-least-once**（今天已经是）；
- 消费者端按 message id **幂等**（今天靠 JetStream 去重，换成集群要重新验证）。

### ④ 从"整台机器死"到"半死不活"

今天的六种故障都很"干净"：进程死了、网络断了、数据库重启了。**生产里更常见的是脏的故障**：

| 今天 | 生产里更常见 |
|---|---|
| SIGKILL | **进程活着但 GC 停顿 30 秒** |
| 网络切断 | **丢 20% 的包，但不重置连接** |
| 磁盘正常 | **fsync 变慢 100 倍** |
| Postgres 重启 | **复制延迟 5 分钟，读到旧数据** |

**"慢"比"死"难测**，因为它不会触发任何错误路径——它只会让你的 deadline 一个个超时。而 §17 已经证明：**deadline 超时是最容易丢钱的形态。**

### ⑤ 外部对账，从"形状"变成"实现"

EP20 §18 讲了和银行对账的**形状**（四种组合的矩阵），但代码里只有内部对账。下一步是：

- 解析银行的对账单文件（每家格式都不一样）；
- 按 reference + amount 匹配，允许几天的窗口；
- 差异进 `job_runs`，指标进 Grafana，**并且加进今天的六条断言**。

**做完这件事，`cmd/chaos` 才有资格说"钱没丢"——因为今天它只能证明"我们的账本自洽"，证明不了"银行那边也对"。**

### ⑥ 规模

今天：20 笔/秒、21 个钱包、3 分钟、\$1,000。

这些数字不是随便选的——它们小到**你能在一个屏幕上读完记分牌**，也大到**足以触发余额不足、saga 补偿、连接池耗尽**。往上走的下一步不是"调到 2000 笔/秒"（笔记本先炸），而是：

```
多机负载（k6 / 多个 harness 实例）
  + 更长的窗口（小时级，让 TTL、lease、重试上限真正被跨过）
  + 更大的数据集（让对账的全表扫描开始变慢）
```

**"让某个假设先失效"，是压测唯一有价值的用法。**

### ⑦ 让 chaos 自己也守规矩

今天 `cmd/chaos` 用 **compose 的开发超级用户**直连两个数据库。这在笔记本上没问题，但它是一个**真实的边界漏洞**：

```
它读两个库    → 生产里应该用只读账号
它读 NATS     → 生产里应该用只读的 JetStream 权限
它连生产库    → 永远不应该
```

**EP21 的最小权限，应该也适用于这个"不是服务"的测试工具。** 否则它会成为整个系统里权限最大的那个程序——而它恰好是最容易被随手跑起来的那个。

### 最后

回到这一集的最后一条命令。

24 集之前，第一段生产代码是**优雅关闭**：收到 SIGTERM，停止接受新请求，把手上的活干完，然后退出。24 集之后，最后一件事是**验证它还在工作**——`docker compose down`，六个服务各自 drain，然后安静地停下。

**中间那 906 行 chaos 代码，没有改变任何一个服务。** 它只是把 23 集里写下的每一个承诺，放在真实故障下重新问了一遍：

```
每笔转账恰好一次
账本与 saga 一致
每个余额精确到分
每个事件都送达
对账什么也没发现
```

**然后得到了同一个答案。**

这就是"production-grade"最后缺的那一块：不是更多的功能，而是**一个能在凌晨三点替你回答"钱对不对"的程序**。

> 如果只带走一句话：**先把"对"写成可检查的命题，再去破坏它。** 没有前者，chaos 只是制造事故；没有后者，前者只是良好的愿望。

