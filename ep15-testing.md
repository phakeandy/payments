# EP15 讲义：Testing Like a Pro（让测试自带一个世界）

- **视频** `11:25:37 – 12:13:44`（48 分）｜分支 `ep15` ｜ diff：`+868 / -73`（29 个文件）
- **转录** `media/ep15.txt`（183 句，5,607 词）
- 时间戳是视频绝对时间

> 任务单里写的区间是 `11:07:47 – 11:54:04`，但 `tools/episodes.tsv` 和转录实际覆盖的都是 `11:25:37 – 12:13:44`。本文按转录的实际时间戳写，英文一句未改。

一句话：**这一集不写业务功能，只回答一个问题——保护钱的规则住在数据库、锁、约束和并发里，测试要怎么住进去？答案是：让测试自己把世界起起来。**

> 这是"第二部分"的第一集。开场他花 90 秒把第一部分整个系统重放一遍，然后说：这么多活动部件，今天要让它们继续工作。

```
$ git diff --stat origin/ep14..origin/ep15 | tail -1
 29 files changed, 868 insertions(+), 73 deletions(-)
```

💡 29 个文件里，**没有一行是业务逻辑的新功能**。核心是一个新包 `internal/platform/testkit`（135 行）、每个有集成测试的包多一个 `main_test.go`、一个表驱动测试、一个账本不变量检查、一个会被 race detector 抓住的缓存、一个 fuzz 目标、一个 k6 脚本。**这一集的"功能"是测试基础设施本身。**

---

## 0. 全景与今天的菜单

> `[11:25:48]` I'll show you the whole system we built in part 1, so you know exactly where we are, then today's topic, **testing like a pro**. Throw away databases for every test run,

**译文**：我先展示第一部分建成的整个系统，让你知道我们在哪，然后进入今天的主题：**像专业人士一样测试**。每次测试都扔掉数据库，

> `[11:27:25]` metrics, and dashboards. **That's a lot of moving parts, and today we make sure they keep working.** First, a testing strategy for a system like this, and why we test against real databases instead of mocks,

**译文**：（上一集的）指标和仪表盘。**这里有很多活动部件，而今天我们要确保它们持续工作。** 先讲这种系统的测试策略，以及为什么我们对着真实数据库测，而不是 mock。

### 这一集要造的六样东西

| # | 产物 | 对应问题 |
|---|---|---|
| 1 | `testkit` + 每包 `TestMain` | 测试从哪拿 Postgres / NATS / Redis |
| 2 | 表驱动测试 | 校验规则漏了怎么办 |
| 3 | `books_test.go` | 并发之后账本还对不对 |
| 4 | race detector + 缓存 | 并发 bug 怎么现形 |
| 5 | fuzz 目标 | 没人想到的输入怎么办 |
| 6 | k6 + 阈值 | 整个系统在流量下什么样 |

💡 顺序是有讲究的：**先修"测试能不能信"，再谈"测试测什么"，最后才是"压多大"。** 如果第一层没修，后面所有绿色的 `ok` 都可能是 §2 里那种"看起来像成功"的失败。

---

## 1. 金字塔，但中间那层是故意胖的

先看形状。最底层是**单元测试**：纯 Go，不启动任何东西，每个几毫秒，测校验、转账状态机、gRPC 错误到 HTTP 的映射。中间是**集成测试**：约束、行锁、事务。最上面是**负载和端到端测试**：整个系统，从网关进，像客户端那样用，每次几分钟，所以只写几个。

注意这个形状和教科书不一样：**对账本系统来说，中间那层是故意胖的。**

> `[11:28:48]` minutes per run, so only a few, and notice the shape, **for a ledger, the middle layer is fat on purpose**, the rules that protect money live in the database,

**译文**：每次跑几分钟，所以只写几个。注意这个形状：**对一个账本来说，中间那层是故意胖的**——保护钱的规则住在数据库里。

> `[11:29:03]` a trigger that refuses unbalanced transactions, locks that serialize transfers, unique keys for idempotency, **a unit test can't see any of that**, which is why we don't mock database,

**译文**：拒绝不平衡事务的触发器、让转账串行的锁、做幂等的唯一键——**单元测试一样都看不见**。这就是我们不 mock 数据库的原因。

### mock 会骗你的几个现场

把一笔不平衡的事务发给 mock 的 store，它会高高兴兴地存下来；真 Postgres 会在 COMMIT 时用 EP2 的约束触发器拒绝它。mock 是一个说"见过这个 key"的 map，而 Postgres 的幂等是"和钱在同一个事务里的唯一键"。查询里的一个拼写错误，在 mock 上根本不会被执行——mock 只实现你想到的接口，不实现你没想到的规则。

锁这一层更直接：

> `[11:29:35]` **a mock has no locks, no waiting, no deadlocks**, Postgres has all free, and that's exactly the behavior we need to test, a retried request, a mock is a map that says seen it,

**译文**：**mock 没有锁、没有等待、没有死锁**，Postgres 三样全有——而那正是我们需要测的行为。一个重试请求，mock 只是一个说"见过了"的 map。

> `[11:30:07]` **fake what you can't run, run what you can**, we do have fakes, a wallet behind gRPC in the saga tests, and an SMTP server in the notification tests,

**译文**：**跑不起来的才造假，跑得起来的就跑真的。** 我们确实有 fake：saga 测试里 gRPC 背后的 wallet，以及 notification 测试里的 SMTP 服务器。

> `[11:30:22]` because those are other systems with contracts, **but our own database is part of our code**, testing against a fake of it only tests your assumptions about it,

**译文**：因为那些是**有契约的其他系统**；**但我们自己的数据库是我们代码的一部分**，对着它的 fake 测试，测的只是你对它的假设。

### 测试层次对照表

| 层 | 本集里跑什么 | 单次成本 | 能看见 | 看不见 |
|---|---|---|---|---|
| 单元 | 校验、状态机、错误映射 | 毫秒 | 纯逻辑分支 | 约束、锁、死锁、唯一键 |
| 集成 | 真 Postgres / NATS / Redis + 迁移 | 秒级（含容器启动） | 触发器、行锁、事务、真实 SQL | 跨服务编排、容量 |
| 负载 / E2E | k6 从网关打进来 | 分钟级 | 吞吐、延迟分位、错误率、outbox 延迟 | 单行逻辑的细节 |

💡 这张表解释了一个反直觉的结构：**账本系统的集成测试应该比一般 CRUD 系统多得多**。因为"钱不能凭空出现"这条规则不是 Go 函数实现的，是 `entries` 表的触发器、`holds` 表的约束、行锁和唯一索引共同实现的。**测试的位置应该跟着规则的位置走。**

💡 "fake what you can't run, run what you can" 是一句可执行的判据，不是口号。判据是：**它是不是你的代码？它有没有独立演进的契约？** SMTP 服务器是别人的，gRPC 的 wallet 在 saga 测试里是"另一个服务"的替身，这两者可以 fake；Postgres 是你 schema 和迁移的一部分，不能。

---

## 2. 两种"假绿"

> `[11:31:13]` the wallet package passes in a fraction of a second, too fast to be true, count the skipped tests, 14, **every single test in the package skipped itself**,

**译文**：wallet 包零点几秒就通过了，快得不像真的。数一下被跳过的测试：**14 个，包里每一个测试都把自己跳过了**。

> `[11:31:28]` and go test still printed okay, **green and nothing tested**, that's the worst kind of test failure, **the one that looks like success**, now with the URLs through make,

**译文**：而 `go test` 仍然打印 `ok`——**绿的，什么都没测**。这是最糟的一种测试失败：**看起来像成功的那种**。现在通过 `make` 把 URL 传进去，

> `[11:31:43]` this is a fresh checkout, with fresh docker volumes, and nobody has run the migrations yet, every test fails, **relation accounts does not exist**, nothing is wrong with our code,

**译文**：这是一个全新 checkout，全新的 docker volume，还没人跑过迁移。每个测试都失败：**relation accounts does not exist**。我们的代码没有任何问题，

> `[11:31:58]` **the tests just depend on the state of a database they don't control**, so the problems, silent skips, forget a variable, and tests vanish without a word, whatever state the database is in,

**译文**：**测试依赖的是一个它们控制不了的数据库的状态**。于是问题来了：静默跳过——忘一个变量，测试就无声消失；以及数据库处于什么状态——

### 失败模式清单

| 症状 | 触发条件 | 危险性 |
|---|---|---|
| 14 个 `--- SKIP` 混在 `ok` 里 | 忘了导出 `WALLET_TEST_DATABASE_URL` | ⚠️⚠️⚠️ **CI 全绿但零覆盖** |
| `relation accounts does not exist` | 新 checkout / 新 volume | ⚠️⚠️ 测试红，但代码没错 |
| 半迁移、上周的数据 | 共享开发库 | ⚠️⚠️ 随机失败，无法复现 |
| outbox relay 抓走测试事件 | 和运行中的服务共库 | ⚠️⚠️ 测试互相干扰 |
| CI 要手工重建整套环境 | 每个 pipeline | ⚠️ 维护成本转嫁给流水线 |

💡 这两种假绿的区别值得记：**第一种是"测试没跑"，第二种是"测试跑了但环境不对"。** 它们的共同点是——**测试的正确性依赖测试之外的东西**（环境变量、别人跑没跑迁移、库里的残留数据）。修法不是"记得设变量"，而是把这个依赖**移进代码**。

具体做法在下一节：**测试自带基础设施**——从代码里启动，每台机器上一样，结束就消失。

---

## 3. 修法：testcontainers、TestMain、ryuk

> `[11:32:49]` that's what testcontainers does, when go test runs a package, **it builds one test binary**, and before any test runs, **test main runs**, ours will call a small helper testkit,

**译文**：这就是 testcontainers 做的事。`go test` 跑一个包时，**它构建一个测试二进制**；在任何测试运行之前，**TestMain 运行**。我们的 TestMain 会调用一个小助手 `testkit`。

> `[11:33:20]` for Postgres, **ready means migrated to**, our migrations run as init scripts, in the safety net, test container starts a tiny container called reook, **the reaper**, if our test binary crashes,

**译文**：对 Postgres 来说，**"就绪"意味着迁移已经跑完**——我们的迁移作为 init script 执行。作为安全网，testcontainers 会启动一个叫 ryuk 的小容器，**收割者**。如果测试二进制崩了，

> `[11:33:36]` or you hit ctrl c, **reook notices the connection drop, and removes every container we started**, we'll use the exact images from docker compose, Postgres 17, NATS 2.11,

**译文**：或者你按了 Ctrl-C，**ryuk 会注意到连接断开，然后删掉我们启动的每一个容器**。我们用和 docker compose 完全相同的镜像：Postgres 17、NATS 2.11、

> `[11:33:50]` and Redis 8, **so tests run on what we run**, and every run starts from a brand new database, testcontainers exists for java, python, node, .net, and rust2,

**译文**：以及 Redis 8，**所以测试跑在我们实际运行的东西上**，而且每次运行都从一个全新的数据库开始。testcontainers 有 Java、Python、Node、.NET 和 Rust 版本，

### 为什么 "TestMain" 是这件事的关键时间点

```
go test ./internal/wallet
  └─ 编译 wallet.test
      └─ 进程启动
          └─ TestMain(m)          ← 只在这里能"测试前/测试后"
              ├─ testkit.Main: 起容器、跑迁移（一次）
              ├─ m.Run():     跑包里所有测试（可并行）
              └─ 终止容器、os.Exit
```

💡 **一个包一个测试二进制，所以 TestMain 天然是"每包一次"的钩子。** 这正好落在"每包一个容器"的粒度上——不是巧合，是这一集所有设计的地基。如果 Go 没有 `TestMain`，你就只能在每个测试里 `sync.Once` 起容器，或者退回共享开发库。

💡 ryuk 的价值不在"正常退出时清理"（那部分 `testkit.Main` 自己做了），而在**测试进程非正常死亡时**：panic、`kill -9`、Ctrl-C、CI 超时。**没有它，CI 机器上会慢慢堆满孤儿容器，直到磁盘和端口耗尽。** 这是"测试基础设施"必须自己解决的问题，不能指望用户记得 `docker rm`。

---

## 4. 粒度：为什么是一个包一个容器

> `[11:34:05]` so this idea carries over to any stack, **how much infrastructure per test**, a container per test is perfectly isolated, and a few seconds slower per test, which adds up to a suite nobody runs,

**译文**：这个思路适用于任何技术栈。**每个测试要多少基础设施？** 一个测试一个容器隔离得完美，但每个测试慢几秒——累积起来就是一个没人愿意跑的测试套件。

> `[11:34:38]` we'll do **one container per package**, started once, with packages starting in parallel, that works because **our tests were written to share a database**, every test creates its own users and wallets,

**译文**：我们选**一个包一个容器**，只启动一次，包与包之间并行。这能成立，是因为**我们的测试本来就是按"共享数据库"写的**：每个测试创建自己的用户和钱包，

> `[11:34:55]` with fresh ids, its own idempotency keys, its own temporary tables, and its own net streams with random names, **so the tests never step on each other**, and every one of them can call t.parallel,

**译文**：用全新的 id、自己的幂等键、自己的临时表、自己随机命名的 NATS stream，**所以测试永远不会踩到彼此**，而且每一个都能调用 `t.Parallel`。

> `[11:35:13]` **that design choice made episodes ago is what makes the suite fast today**, the modules, testcontainers go itself, and its Postgres module, like every module, it's a library,

**译文**：**几集之前做下的那个设计选择，正是今天这个套件能跑得快的原因。** 模块方面：testcontainers-go 本身，加上它的 Postgres 模块——和每个模块一样，它是个库。

### 四种粒度，四种代价

| 粒度 | 隔离性 | 速度 | 并行 | 适用 |
|---|---|---|---|---|
| 每测试一容器 | 完美 | 每个测试 +几秒 | ✅ | 慢、少、必须绝对干净的测试 |
| 每包一容器（本集） | 靠测试自己造独立数据 | 每包 +几秒 | ✅ 包内 `t.Parallel` + 包间 `-p` | **有共享 schema、测试能自造数据** |
| 共享库 + 每测试 truncate | 中 | 快 | ❌ truncate 会互相踩 | 顺序执行的小套件 |
| 每测试恢复 snapshot | 好 | 中 | 受限 | 需要空库起点的测试 |

💡 这张表里最容易被忽略的一行是"每包一容器"的**前提**：测试必须自己造隔离。`wallet` 的测试用 `uuid.NewString()` 造用户、`newWallet` 造钱包、幂等键每次新生成、outbox 测试用临时表、NATS 测试用随机 subject。**这不是为了这一集才补的，是 EP5–EP13 一路写下来的习惯。**

💡 反过来看，如果测试里写死了 `alice@example.com`，那么"每包一容器 + `t.Parallel`"会立刻变成一个**随机失败的套件**。**并行测试的第一个要求不是基础设施，是数据命名。**

---

## 5. 读 `testkit`：135 行的平台层

`testkit` 只有 135 行，但要处理三件事：什么时候启动、启动什么、以及怎么保证一定清理。先看生命周期。

> `[11:36:31]` **with dash short, nothing starts at all**, integration tests skip, and the unit tests run on their own, otherwise testcontainers if not, we run the tests, either way,

**译文**：**带 `-short` 时，什么都不启动**：集成测试自己跳过，单元测试单独跑；否则就上 testcontainers。无论哪种情况，我们都跑测试。

```go
// internal/platform/testkit/testkit.go
func Main(m *testing.M, start func(*Kit)) {
	flag.Parse() // for testing.Short
	if testing.Short() {
		os.Exit(m.Run())
	}
	if !testing.Verbose() {
		tclog.SetDefault(tclog.NewNoopLogger()) // only -v shows the containers
	}
	k := &Kit{ctx: context.Background()}
	start(k)
	code := 1
	if k.err != nil {
		fmt.Fprintln(os.Stderr, "testkit:", k.err)
	} else {
		code = m.Run()
	}
	for _, c := range k.containers {
		testcontainers.TerminateContainer(c)
	}
	os.Exit(code)
}
```

> `[11:37:18]` the basic weight strategy **waits for Postgres to say it's ready twice**, because it restarts once after running in its scripts, and then for the port, **the module even turns off fsync**,

**译文**：基础的等待策略会**等 Postgres 两次报告就绪**，因为它在跑完 init script 后会重启一次；然后等端口。**这个模块甚至把 fsync 关掉了**——

```go
// Postgres：镜像来自 docker-compose，迁移按文件名顺序作为 init script。
func (k *Kit) Postgres(service string) string {
	dir := filepath.Join(moduleRoot(), "db", service, "migrations")
	migrations, _ := filepath.Glob(filepath.Join(dir, "*.up.sql")) // sorted: oldest first
	c, err := postgres.Run(k.ctx, postgresImage,
		postgres.WithDatabase(service),
		postgres.WithUsername("payments"),
		postgres.WithPassword("payments"),
		postgres.WithOrderedInitScripts(migrations...),
		postgres.BasicWaitStrategies(),
	)
	if !k.keep(c, err) {
		return ""
	}
	url, err := c.ConnectionString(k.ctx, "sslmode=disable")
	k.err = err
	return url
}
```

💡 三个细节各自对应一个坑：

1. **`postgres.WithOrderedInitScripts`**：迁移不是测试代码手动跑的，而是 Postgres 容器**首次初始化时**按顺序执行的。这样"就绪"就等于"schema 已迁移"，不会出现测试跑到一半 schema 还没建好。
2. **等待两次**：Postgres 官方镜像的 entrypoint 在 init 脚本后会**重启一次**服务器。只等一次，你会在重启窗口里连上然后断掉。
3. **关 fsync**：每次 `COMMIT` 少一次 fsync，测试快一截。代价是容器崩了可能丢数据——但容器本来就是一次性的。

> `[11:38:10]` the wallet package first, a new file, main underscore test.go, a package variable for the URL of this package's Postgres and test main, **which hence testkit a function that starts what we need**,

**译文**：先看 wallet 包。新文件 `main_test.go`，一个包级变量存这个包自己的 Postgres URL，以及 `TestMain`——它调用 testkit，传入一个"启动我们需要的东西"的函数。

```go
// internal/wallet/main_test.go
var postgresURL string

func TestMain(m *testing.M) {
	testkit.Main(m, func(k *testkit.Kit) {
		postgresURL = k.Postgres("wallet")
	})
}
```

> `[11:39:27]` then a brand new Postgres, and running six migrations, **that's the price, paid once per package**, no matter how many tests the package has, now the other packages,

**译文**：然后是一个全新的 Postgres，跑六个迁移。**这就是代价，每个包付一次**，不管这个包有多少测试。接下来是其他包。

💡 注意 `-short` 的语义在这里被**重新定义**了。Go 标准库的约定是"`-short` 跳过慢测试"，但这里它实际表示的是"**跳过需要外部世界的测试**"。两者经常重合，但不完全一样：一个很慢的纯单元测试不该被 `-short` 跳过，一个很快但需要 Docker 的测试应该被跳过。**用 `testing.Short()` 表达"集成测试"，是社区惯例，也是这一集唯一没得选的约定。**

---

## 6. 接线：每个包只申请自己用的东西

`wallet` 接好之后，其余包照抄这个形状，只是各自申请不同的东西：idempotency 复用 wallet 的库，outbox 要 Postgres 加 NATS，notification 也是，gateway 只要 Redis。

> `[11:39:58]` **if Postgres fails, NATS never starts, and main reports the first error**, both helpers change, the pool, and the stream, the relay test keeps its temporary outbox table by the way,

**译文**：**如果 Postgres 启动失败，NATS 就不会启动，`Main` 报告第一个错误。** 两个 helper 都改了：pool 和 stream。顺便说，relay 测试保留了它的临时 outbox 表——

> `[11:40:43]` like the outbox, and **the gateway only needs Redis**, for its rate limiter, no database at all, save, **every package now asks for exactly what it uses**, the makefile,

**译文**：notification 和 outbox 一样；而**网关只需要 Redis**，给限流器用，完全不需要数据库。保存。**现在每个包只申请它实际用到的东西。** Makefile：

### 包 → 基础设施

| 包 | Postgres | NATS | Redis | 说明 |
|---|---|---|---|---|
| `wallet` | ✅ `wallet` | — | — | 账本本体，迁移最多 |
| `transfer` | ✅ `transfer` | — | — | saga 测试只碰库 |
| `notification` | ✅ `notification` | ✅ | — | 消费事件 + 查邮箱 |
| `platform/outbox` | ✅ `wallet` | ✅ | — | 复用 wallet 的 outbox 表 |
| `platform/idempotency` | ✅ `wallet` | — | — | 每个服务的库都有这张表 |
| `auth` | ✅ `auth` | — | — | |
| `gateway` | — | — | ✅ | 只有限流器要 Redis |

💡 "**每个包只申请它实际用到的东西**"有两个好处：一是启动快（网关不用等 Postgres），二是**依赖图变成可执行的文档**——看 `main_test.go` 就知道这个包真正依赖什么。这比 README 里画架构图可靠。

relay 测试还保留着它的临时 outbox 表：容器解决了"包和包不共库"，但没有解决"同一个包里两个并行测试不共表"。

💡 临时表为什么还在？因为"每包一个数据库"隔离的是**包与包**，不是**包内的测试**。outbox relay 会扫整张 `outbox` 表，如果两个并行测试都往真表里写事件，relay 会把 A 的事件发给 B。**临时表 + 随机 subject 解决的是包内隔离，容器解决的是包间隔离，两者不能互相替代。**

> `[11:40:58]` **the test urls go, nothing reads them anymore**, and instead of one test target maketest runs the unit tests only, with dash short seconds, no docker, for while you're typing,

**译文**：**那些 `*_TEST_*` URL 全部删掉，没人再读它们了。** 原来只有一个 test target，现在 `make test` 只跑单元测试——`-short`，几秒，不用 Docker，给你写代码时用。

> `[11:41:14]` maketest integration runs everything, on containers, and **maketest race runs everything, under the race detector, which is what CI should run**, we'll come back to that one, maketest,

**译文**：`make test-integration` 在容器上跑全部；**`make test-race` 在 race detector 下跑全部，这才是 CI 该跑的**。待会回来说这个。`make test`……

```make
# 单元测试：几秒，不需要 Docker。集成测试用 -short 跳过。
test:
	@go test -short -count=1 $(TESTFLAGS) $(PKGS)

# 全部测试，跑在一次性 Postgres / NATS / Redis 容器上。
# 一次四个包：每个包都起自己的容器，Docker 不该同时起十几个。
test-integration:
	@go test -count=1 -p 4 $(TESTFLAGS) $(PKGS)

# 全部测试，在 race detector 下。CI 跑这个。
test-race:
	@go test -race -count=1 -p 4 $(TESTFLAGS) $(PKGS)
```

💡 `-p 4` 是一个**容量决定**，不是正确性决定。`go test` 默认按 `GOMAXPROCS` 并行包；一台笔记本上 12 个包同时起容器，就是十几个 Postgres 抢内存和端口。**限制并行的目的不是省 CPU，是别让 Docker daemon 在同一秒被要求创建十个数据库。**

---

## 7. 表驱动：一行找到一个真 bug

> `[11:44:25]` each row is wrong in exactly one way, **so a failure points straight at the rule that's missing**, in CD1 about a million dollars, the wallet caps a single payment at a million,

**译文**：每一行只错一个地方，**所以失败会直接指向缺失的那条规则**。有一行是关于一百万美元的：钱包把单笔支付上限设在一百万。

```go
// internal/transfer/http_test.go
tests := []struct {
	name  string
	body  string
	field string // the one field that's wrong: none for a valid request
}{
	{"valid", body(from, to, 1500, "USD"), ""},
	{"from is not an ID", body("alice", to, 1500, "USD"), "from"},
	{"to is not an ID", body(from, "bob", 1500, "USD"), "to"},
	{"to is from", body(from, from, 1500, "USD"), "to"},
	{"zero amount", body(from, to, 0, "USD"), "amount"},
	{"negative amount", body(from, to, -1500, "USD"), "amount"},
	{"over a million dollars", body(from, to, 100_000_001, "USD"), "amount"},
	{"lowercase currency", body(from, to, 1500, "usd"), "currency"},
	{"no currency", body(from, to, 1500, ""), "currency"},
}
```

> `[11:45:29]` run the transfer package, **one row fails, over a million dollars**, the transfer service accepted it, with a 202, and stored it as pending, here's what happens in production,

**译文**：跑 transfer 包，**有一行失败了：超过一百万美元**。transfer 服务接受了它，返回 202，并存成 pending。生产环境里会发生什么：

> `[11:45:44]` **the saga runs, the wallet refuses the hold, and the transfer fails a moment later, asynchronously**, the client got a 202 for a request that could never work,

**译文**：**saga 跑起来，wallet 拒绝 hold，转账在片刻之后异步失败。** 客户端为一个根本不可能成功的请求拿到了 202。

> `[11:45:59]` **it should have been a 422 right away**, that's a real gap, found by writing one line in a table, the fix in http.go, a max amount constant,

**译文**：**它本该立刻拿到 422。** 这是一个真实的缺口，靠往表里写一行就找到了。修复在 `http.go`：一个最大金额常量，

```go
// MaxAmount is the most one transfer can move, in minor units: the wallet's
// limit, a million dollars. Checked here, such a transfer fails at once, with
// a 422, instead of later, in its saga.
const MaxAmount = 100_000_000

switch {
case req.Amount <= 0:
	v.Add("amount", "must be a positive number of minor units, like 1050 for 10.50")
case req.Amount > MaxAmount:
	v.Add("amount", fmt.Sprintf("must be at most %d", MaxAmount))
}
```

> `[11:46:13]` with a comment saying where the number comes from, **the wallet's limit, yes it's the same number in two services**, each service validates its own input, and the wallet still has the final say,

**译文**：注释写明了这个数字从哪来：**钱包的上限。对，同一个数字出现在两个服务里**——每个服务校验自己的输入，而钱包仍然有最终裁决权。

💡 这里有两个看似矛盾、其实一致的设计原则：

- **422 与 202 的语义差别是承诺。** `202 Accepted` 的意思是"我接下了，之后会处理"；如果这个请求注定失败，202 就是在撒谎。**能在同步阶段判断的错误，必须在同步阶段返回。**
- **同一个上限在两个服务里各写一遍，不是 DRY 违例。** 如果 transfer 去 import wallet 的常量，两个服务就在编译期焊死了；如果共享一个 `platform/limits` 包，改一处会同时改两个服务的部署。**每个服务独立校验自己的输入，是微服务边界的代价，也是它的意义。**

💡 表驱动还有一个调试上的好处：每一行都是独立命名的子测试。`go test -run 'TestCreateValidation/over_a_million_dollars'` 只重跑那一行，失败输出也只关于那一行——**空格换成下划线**。**表驱动测试的可维护性，一半在表的结构，一半在行的名字。**

---

## 8. 账本不变量：每个测试结束时审计整个账本

> `[11:47:19]` things that must be true after any mix of payments, however they interleave, **every currency balances, across the whole ledger, debits equal credits, no wallet goes below zero**,

**译文**：无论支付怎么混合、怎么交错，之后都必须成立的事：**每种货币在全账本范围内平衡，借方等于贷方，没有钱包低于零**。

> `[11:48:04]` **then try hard to break it**, and because every package now has a database of its own, **we can check the entire ledger**, not just the rows one test created,

**译文**：**然后拼命去破坏它。** 而且因为现在每个包有自己的数据库，**我们可以检查整个账本**，而不只是一个测试创建的那些行。

```sql
-- books_test.go：一条查询同时检查三种不变量
SELECT 'unbalanced: ' || currency FROM entries GROUP BY currency
HAVING sum(CASE direction WHEN 'debit' THEN amount ELSE -amount END) <> 0
UNION ALL
SELECT 'overdrawn: ' || b.name FROM account_balances b
JOIN accounts a ON a.id = b.account_id
WHERE a.kind = 'wallet' AND b.balance < 0
UNION ALL
SELECT 'holds account off: ' || b.currency FROM account_balances b
JOIN accounts a ON a.id = b.account_id
WHERE a.kind = 'system' AND a.name = 'holds' AND b.balance <> (
	SELECT coalesce(sum(amount), 0) FROM holds h
	WHERE h.currency = b.currency AND h.status = 'held')
```

> `[11:48:35]` wallets with a negative balance, and holds accounts whose balance isn't the sum of the open holds in their currency, **one query means one snapshot**, so the check is consistent even while other tests keep writing,

**译文**：余额为负的钱包，以及余额不等于该币种未结 hold 之和的 holds 账户。**一条查询意味着一个快照**，所以即使其他测试还在写，检查也自洽。

> `[11:48:54]` checkbooks runs it, and **fails the test once per problem**, it uses a background context, because we'll call it after a test has finished, **when the test end context is already cancelled**,

**译文**：`checkBooks` 跑它，**每个问题失败一次**。它用 `context.Background()`，因为我们会在测试结束之后调用它，**那时 `t.Context()` 已经被取消了**。

> `[11:49:10]` here's where, in new pool, a cleanup, **when any test that uses the database finishes, their books must balance**, cleanups run last in, first out, so this one runs before the pool closes,

**译文**：注册点在 `newPool`：一个 cleanup，**任何用到数据库的测试结束时，账本必须平衡**。cleanup 是后进先出，所以这个会在连接池关闭之前跑。

```go
t.Cleanup(pool.Close)
// Whatever a test did, the books must balance when it's over.
t.Cleanup(func() { checkBooks(t, pool) })
```

### 四种不变量，各自抓什么

| 不变量 | 抓的 bug |
|---|---|
| 每个币种借方 = 贷方 | 分录写了一半、方向写反、金额算错 |
| 没有钱包余额 < 0 | 锁失效、并发透支、hold 没算进可用余额 |
| holds 账户 = 未结 hold 之和 | capture 没把 hold 的钱转走、release 没退回、hold 状态和余额不同步 |
| 测试钱包总额不变 | **钱被凭空创造或销毁**——最严重的一类 |

真正压它的是一个测试：五个钱包，每个存入 $100；然后 **300 笔支付同时发生**——一半是普通转账，一半走 saga 的 hold→capture/release；金额随机到 $20；允许的错误只有 `insufficient funds`。最后断言五个钱包合计仍然是 $500。

```go
// 300 笔支付同时发生：一半是普通转账，一半走 saga 的 hold→capture/release。
errs := concurrently(300, func() error {
	i, j := rand.IntN(5), rand.IntN(4)
	if j >= i {
		j++ // any wallet but i
	}
	from, to, amount := wallets[i], wallets[j], usd(rand.Int64N(2000)+1)
	if rand.IntN(2) == 0 {
		_, err := svc.Transfer(t.Context(), from.String(), to.String(), amount)
		return err
	}
	hold := uuid.New()
	if _, err := svc.Hold(t.Context(), hold, from, amount); err != nil {
		return err
	}
	var err error
	if rand.IntN(2) == 0 {
		_, err = svc.Capture(t.Context(), hold, to)
	} else {
		_, err = svc.Release(t.Context(), hold)
	}
	return err
})
```

这段代码的价值在于：它不预设哪笔会成功。并发下成功/拒绝的比例每次不同，所以断言的是**守恒量**（总额、借贷平衡、holds 对账），不是"恰好 137 笔成功"。如果哪天有人把 capture 改成"标记 captured 但忘了搬钱"，下一个 wallet 测试结束时，cleanup 的 books 检查就会红。

💡 "一个查询 = 一个快照"值得展开。在 Read Committed 下，**单条 SQL 语句看到的是语句开始时的快照**；三条独立查询之间，别的测试可能已经写入，你会看到自相矛盾的状态。把三个不变量用 `UNION ALL` 塞进一条语句，就得到**一个一致的时间点**。

💡 这段最值钱的地方不是 SQL，是**检查点放的位置**：不是"某个专门的测试里检查一次"，而是"**每个用到数据库的测试结束时都检查**"。于是任何新写的钱包测试，**自动**获得账本审计，不需要作者记得调用。**把不变量挂到公共 helper 上，比写在文档里有效。**

---

## 9. race detector：它到底在找什么

> `[11:51:28]` instead of in one test, speaking of which, **a data race is two goroutines touching the same memory, at least one of them writing, with nothing to order them**,

**译文**：而不是只在一个测试里检查。说到这个——**数据竞争是两个 goroutine 碰同一块内存，至少一个在写，而且没有任何东西给它们定序**。

> `[11:52:00]` so it finds races that happen during the run, even when the two accesses were far apart in time, and the bug never actually showed, **it's expensive, two to twenty times the CPU**,

**译文**：所以它能找到**运行期间真的发生过**的竞争，即使两次访问在时间上相隔很远、bug 从未显现。**它很贵：2 到 20 倍的 CPU**，

💡 race detector 是**动态**工具，不是证明。它维护每个内存访问的 happens-before 关系，只报告**这次运行中实际发生**的竞争。所以：

- 跑一遍没报，不等于没有 race，只等于**这次调度没触发**；
- 想让它有用，测试必须真的并发（`t.Parallel`、`concurrently`、多个消费者）；
- 它不需要你写断言，**只要跑起来**——这是它和普通测试最大的区别。

💡 成本数字要记住：2–20× CPU、5–10× 内存。这就是为什么 `make test` 不带 `-race`（写代码时太慢），而 `make test-race` 是 CI 的 target（每次 PR 都跑）。

---

## 10. 现场制造一个 race：notification 的缓存

缓存是这一集故意引入的"无辜功能"：notification 每发一封邮件都要向 auth 查地址，一笔转账两封，活跃用户很多。于是加一个带 TTL 的 map 缓存。测试同时对两个用户发 100 次查询——就像并行消费者。

> `[11:53:54]` so we take its first 12 lines, **warning, data race**, one goroutine reads the map, inside email, another one writes to it, also inside email, at line 43,

**译文**：所以我们只取前 12 行：**WARNING: DATA RACE**。一个 goroutine 在 `Email` 里读这个 map，另一个也在 `Email` 里写它，在第 43 行，

> `[11:54:08]` where an address gets stored, **two goroutines one map, and nothing ordering them**, without cache race, this test passes about half the time, the other half, the gorantime notices two goroutines writing the map at once,

**译文**：也就是存地址的地方。**两个 goroutine、一个 map、没有任何定序。** 不带 race detector 时，这个测试大约一半次数会通过；另一半，Go runtime 会发现两个 goroutine 同时写 map，

更糟的是那一半：runtime 直接抛 `fatal error: concurrent map writes`，整个进程退出。在生产里，这就是 notification 服务在负载下随机死亡，而且日志里没有任何业务错误。

> `[11:54:43]` around the read, then **the call to off happens without the lock**, holding a mutex across a network call means one slow lookup stores every other message, then lock again for the write,

**译文**：加在读取周围；然后**对 auth 的调用在锁外进行**——跨网络调用时一直握着 mutex，意味着一次慢查询会卡住其他所有消息；最后为写入再锁一次。

```go
func (c *CachedUsers) Email(ctx context.Context, id uuid.UUID) (string, error) {
	c.mu.Lock()
	e, ok := c.entries[id]
	c.mu.Unlock()
	if ok && time.Now().Before(e.expires) {
		return e.email, nil
	}
	// Not while holding the lock: one slow call to auth would stall them all.
	email, err := c.users.Email(ctx, id)
	if err != nil {
		return "", err // never cached: the next try asks again
	}
	c.mu.Lock()
	defer c.mu.Unlock()
	if len(c.entries) >= maxCached {
		clear(c.entries)
	}
	c.entries[id] = cachedEmail{email: email, expires: time.Now().Add(c.ttl)}
	return email, nil
}
```

> `[11:55:00]` two goroutines may both miss, and both ask off for the same address, **that's fine, it costs one extra request**, if it ever mattered, single flight would merge them,

**译文**：两个 goroutine 可能都没命中，都去向 auth 问同一个地址。**没关系，代价是多一次请求**；如果这真的重要，`singleflight` 会把它们合并。

💡 这段是全集最好的"锁作用域"教材。三个决定：

| 决定 | 理由 |
|---|---|
| 读也加锁 | map 的读写都要保护，不能只锁写 |
| **网络调用在锁外** | 慢 I/O 不该串行化所有消费者 |
| 写回时再锁 | 临界区只覆盖 map 操作 |

💡 第三个决定带来一个"允许的不完美"：两个请求可能同时未命中、同时回源。**这不是 bug，是缓存击穿（cache stampede）的轻微版本**。作者明确说"多一次请求没关系"，而不是为了消除它去引入 `singleflight` 或"锁住整个回源过程"。**知道一个不完美为什么可以接受，比消灭它更重要。**

---

## 11. fuzzing：cursor 的契约

> `[11:56:17]` **fuzzing finds the ones we didn't**, goes fuzzer is built into go test, it takes some seed inputs, mutates them millions of times, and keeps the mutations that reach new code,

**译文**：**fuzzing 找到我们没想到的那些。** Go 的 fuzzer 内建在 `go test` 里：拿一些种子输入，变异几百万次，保留那些**到达新代码路径**的变异。

### 为什么目标是 cursor

`encodeCursor` 是 `base64.RawURLEncoding(strconv.FormatInt(id))`，对客户端不透明；但它**会被客户端原样传回来**，所以任何字节都可能到达。

fuzz 的性质只有两条：**任意字符串都不能让它 panic**；**如果它接受了，就必须是我们可能写出的那一个**——正整数 id，且编码回去恰好是原字符串。

> `[11:57:19]` **it must be one we could have written**, a positive id, whose casa is exactly this string, anything else, a client should hear is invalid, save, fuzz it for up to 30 seconds,

**译文**：**它必须是我们可能写出来的那一个**：一个正整数 id，而且它的 cursor 恰好就是这个字符串。其他任何情况，客户端都应该听到"invalid"。保存，fuzz 最多 30 秒。

```go
func FuzzDecodeCursor(f *testing.F) {
	f.Add("")
	f.Add(encodeCursor(1))
	f.Add(encodeCursor(1_234_567))
	f.Fuzz(func(t *testing.T, cursor string) {
		id, err := decodeCursor(cursor)
		if err != nil || cursor == "" {
			return // refused, or the first page
		}
		if id <= 0 || encodeCursor(id) != cursor {
			t.Errorf("decodeCursor(%q) = %d, but we'd write %d as %q", cursor, id, id, encodeCursor(id))
		}
	})
}
```

> `[11:57:50]` **it found something within a second** M0 decodes to free, but the casa with write for free is in w, **two different strings for the same casa**, why,

**译文**：**它在一秒内就找到了东西**：`M0` 解码成 `3`，但我们为 `3` 会写出的 cursor 是 `Mw`。**同一个 id 有两种不同的字符串写法**。为什么？

> `[11:58:05]` **base 64 without padding has leftover bits at the end, and the decoder ignores them**, goes fuzzer also minimizes, before it reports a failure, it shrinks the input to the smallest one that still fails,

**译文**：**无 padding 的 base64 在末尾有剩余位，而解码器忽略了它们。** Go 的 fuzzer 还会最小化：报告失败之前，它把输入缩到**仍然失败的最小那个**，

失败有两个根因，都是"宽松"：base64 无 padding 时末尾有剩余位，解码器忽略它们（`M0` 和 `Mw` 都解出 `3`）；`ParseInt` 又接受 `+3`、`003`、`-5`。修法是加一条往返检查：

```go
id, err := strconv.ParseInt(string(b), 10, 64)
// Only the one cursor we'd write for an ID: base64 has more than one
// spelling for the same bytes, and ParseInt takes a +, or leading zeros.
if err != nil || id <= 0 || encodeCursor(id) != cursor {
	return 0, errors.New("invalid cursor")
}
```

> `[11:59:09]` a positive id, which encodes back to exactly the same string, save, **that file in test data is now a regression test**, plain go test runs the seeds and every saved input,

**译文**：一个正整数 id，而且编码回去恰好是同一个字符串。保存。**`testdata` 里那个文件现在是一个回归测试**：普通的 `go test` 会跑种子和每一个保存下来的输入，

### 畸形输入对照表

| 输入 | 旧行为 | 新行为 | 问题 |
|---|---|---|---|
| `M0` | 接受，id=3 | **invalid** | base64 非规范写法 |
| `Mw` | 接受，id=3 | 接受 | 规范写法 |
| `+3` | 接受，id=3 | **invalid** | `ParseInt` 接受加号 |
| `003` | 接受，id=3 | **invalid** | 前导零 |
| `-5` | 接受，空页 | **invalid** | 负数 |
| `!!!` | 解码错误 | 解码错误 | 正常拒绝 |

💡 这个 fuzz 目标只有两个性质，却是 **cursor 契约的全部**：

1. **不 panic**：外部输入不能弄崩服务；
2. **往返一致**：接受的输入必须是我们可能写出的那一个。

**"往返一致"比"不 panic"强得多。** 很多 parser 只保证不崩，于是接受了一堆自己永远不会产生的输入；这些输入会变成隐式的 API 表面，客户端一旦依赖，你就再也改不了编码方式。**用 `encodeCursor(id) == cursor` 把"可接受的输入集合"钉死成"可输出的输入集合"。**

💡 fuzzer 的三个工程细节，缺一不可：

- **minimize**：自动把失败输入缩到最小（`M0` 而不是一页随机字节），让失败可读；
- **corpus 落盘**：失败的输入写进 `testdata/fuzz/FuzzDecodeCursor/`，普通 `go test` 会重放它；
- **长跑放 nightly**：30 秒适合本地/PR，几小时的 fuzz 属于定时任务。

---

## 12. 覆盖率：手电筒，不是靶子

> `[12:00:43]` completely different picture, **the wallet jumps from 2% to about three quarters**, the transfer service to two thirds, and the total from about 13% to about 60, that's the pyramid from the start,

**译文**：画面完全不同：**wallet 从 2% 跳到大约四分之三**，transfer 到三分之二，总体从大约 13% 到大约 60。**这就是开头那张金字塔，用数字表示。**

> `[12:01:00]` in numbers, the code that moves money is only reached by the integration tests, **coverage is a flashlight, not a target though**, 100% coverage with weak assertions proves nothing,

**译文**：用数字说：搬钱的代码只有集成测试能到达。**但覆盖率是手电筒，不是靶子**——100% 覆盖率配上弱断言，什么也证明不了。

```make
# 只统计有测试的包，避免生成代码把报告冲成一片 0。
TESTED = $(shell go list -f '{{if or .TestGoFiles .XTestGoFiles}}{{.ImportPath}}{{end}}' ./...)
cover:
	@go test -count=1 -p 4 -coverprofile=cover.out $(TESTFLAGS) $(TESTED)
	@go tool cover -func=cover.out | tail -1
```

💡 `cover` target 里有两个小决定值得学：

1. **`go list` 先筛出有测试的包**：否则 `db/` 下 sqlc 生成的代码会以 0% 淹没报告，让你误以为"覆盖率很低"。
2. **`cover.out` 进 `.gitignore`**：它是产物，不是源码。

💡 覆盖率数字真正说明的事：**wallet 的 2% → 75% 不是"测试变多了"，是"测试终于能碰到钱了"。** 之前那 2% 是纯 Go 的路径，钱的逻辑全在 SQL 里，单元测试根本到不了。**覆盖率在这里的用处不是打分，是定位"哪一层测试才能到达这段代码"。**

---

## 13. 负载测试：open model、阈值，以及这些数字不说明什么

> `[12:01:31]` and scripts are javascript, **the classic mistake is a closed model**, a number of virtual users, each in a loop, send a request, wait for the answer, send the next,

**译文**：脚本是 JavaScript。**经典错误是闭环模型**：固定数量的虚拟用户，每个在一个循环里——发请求、等回答、发下一个。

> `[12:01:46]` when the server slows down, the users wait, so fewer requests arrive, **and the test quietly backs off exactly when things get interesting**, **an open model sends requests at a set rate**,

**译文**：服务器一慢，用户就等，于是到达的请求变少，**测试正好在最有意思的时候悄悄退让了**。**开环模型按固定速率发请求**，

> `[12:02:34]` and the saga finishes later, **so k6 measures the api, and graphana shows us the sagas**, and **always percentiles never averages**, and average hides the slow requests, p99 is what your unluckiest users feel,

**译文**：而 saga 稍后才完成。**所以 k6 测的是 API，saga 由 Grafana 展示。** 而且**永远用分位数，不要用平均值**——平均值掩盖慢请求；p99 才是你最倒霉的用户感受到的。

### 开环 vs 闭环

```
闭环：VU1 ──请求──▶ 服务器 ──响应──▶ VU1 ──再请求──▶ ...
      服务器变慢 → 响应变慢 → 下一请求变慢 → 到达率下降 → "看起来还行"

开环：定时器每秒发 40 个 ──▶ 服务器（不管它多慢）
      服务器变慢 → 请求堆积 → 延迟上升 / 丢弃迭代 → 问题暴露
```

💡 这两个模型的名字来自排队论：**闭环系统的到达率是结果的函数，开环系统的到达率是输入的参数。** 负载测试要测的是"给定到达率，系统表现如何"，所以必须开环。用闭环测出来的吞吐，只是"服务器允许你发多快"。

> `[12:04:13]` to help us, perms builds our requests headers, json, the bearer token, **and a new idempotency key for every request**, from crypto random uuid, **a loadtest that reuses keys would only measure our replay path**,

**译文**：`params` 帮我们构造请求头：JSON、bearer token，**每个请求一个新的幂等键**，来自 `crypto.randomUUID()`。**复用键的负载测试只会测到我们的重放路径。**

`setup()` 在负载前跑一次：为 50 个用户注册（邮箱带本次运行的时间戳，保证唯一）、登录、开钱包、各存 $1000。`default` 每次迭代做一笔 $1 转账：随机发件人，以及一个不同的随机收件人。

```js
export const options = {
  setupTimeout: '2m',
  scenarios: {
    transfers: {
      executor: 'ramping-arrival-rate',
      startRate: 5,
      timeUnit: '1s',
      preAllocatedVUs: 20,
      maxVUs: 100,
      stages: [
        { duration: '30s', target: 40 }, // up to 40 transfers a second
        { duration: '45s', target: 40 }, // hold it there
        { duration: '15s', target: 0 },  // and back down
      ],
    },
  },
  thresholds: {
    'http_req_failed{name:transfer}': ['rate<0.01'],
    'http_req_duration{name:transfer}': ['p(95)<200', 'p(99)<500'],
    checks: ['rate>0.99'],
  },
};
```

💡 `50 users` 不是随便定的：网关对每个用户限流 120 请求/分钟，40 转账/秒 ≈ 2400/分钟，分给 50 个用户就是每人约 48 次/分钟。**再少就会先撞到自己的限流器，测出来的是网关的 429，不是系统的容量。** 这是"负载测试的第一个 bug 往往在测试脚本里"的典型例子。

💡 `setupTimeout: '2m'` 也有原因：50 个用户要注册、登录、开钱包、充值，每个注册都要一次 argon2 哈希——**故意慢**。setup 里任何一步不符合预期就 `fail()` 整个测试，**因为对着坏数据测量比不测量更糟**。

跑完的摘要：接近 3000 笔转账，0 失败，中位数约 10ms，p95/p99 远低于阈值。开环模型还要看一个数：`dropped iterations`——如果 k6 没有足够的 VU 按计划发请求，它会记下丢弃的迭代。这次是 0，说明**压测工具本身跟得上**。

Grafana 上，网关和 transfer 的 RPS 一起升到约 40 再回落；完成的转账数跟着同一条曲线，全部完成、没有失败、没有冲正；outbox lag 始终低于 0.1s，死信为 0。唯一容易误读的是平台期看起来像尖峰——**面板按一分钟平均，而平台只持续 45 秒**。

> `[12:09:49]` **honestly not a capacity**, k6, five services, postgres, NATS, prometheus, and graphana were all sharing one laptop's cores, what it does tell us, **no errors, no obvious BOT Linux at 40 transfers a second**,

**译文**：**老实说，这不算一个容量数字。** k6、五个服务、Postgres、NATS、Prometheus 和 Grafana 全都在共享一台笔记本的核。它告诉我们的是：**40 笔/秒时没有错误，没有明显的瓶颈**，

> `[12:10:23]` and with k6 on other machines, so the load generator doesn't steal CPU from the system, **you ramp until latency bends to find the knee**, and then you run a soak test for hours to find leaks and slow drifts,

**译文**：而且 k6 要跑在别的机器上，免得压测工具偷走被测系统的 CPU。**你一路加压到延迟开始弯，找到那个膝盖点**；然后跑几小时的浸泡测试，找内存泄漏和缓慢漂移。

### 这些数字能证明什么，不能证明什么

| 指标 | 能证明 | 不能证明 |
|---|---|---|
| 0 failed、阈值全过 | 这套配置在 40/s 下没有错误 | 生产容量 |
| p99 远低于阈值 | 延迟分布健康 | 数据量变大后仍然健康 |
| dropped iterations = 0 | 负载生成器跟得上目标速率 | 系统还有余量 |
| outbox lag < 0.1s | 事件链路跟得上 API | 下游消费者能长期跟上 |
| Grafana 曲线 | 服务之间大致同步 | 任何绝对值（面板做了平均） |

💡 "**这不是容量测试**"这句话，是整段最专业的部分。一台笔记本上同时跑被测系统和压测工具，测出来的数字只对这台笔记本成立。作者明确区分了三件事：

1. **冒烟/回归**（CI，几分钟，阈值）：抓"哪个 PR 让 p99 变差"；
2. **容量**（生产级硬件、独立压测机、真实数据量）：找 knee；
3. **浸泡**（几小时）：找泄漏和漂移。

**把 1 当成 2，是负载测试最常见的自欺。**

---

## 14. 收尾：这一集到底改了什么

> `[12:12:54]` while graphana showed us the rest, **the idea to keep from today, test the things that keep money safe where they actually live, and let the tests bring their own world**,

**译文**：Grafana 给我们看了其余部分。**今天要带走的一句话：在保护钱的东西真正所在的地方去测它们，并且让测试自带一个世界。**

> `[12:13:10]` next time shipping it, every service gets a multi-stage docker file, and a tiny distroless image, **github actions runs today's test race, and a short load test on every pull request**,

**译文**：下一集是发布：每个服务一个多阶段 Dockerfile、一个很小的 distroless 镜像；**GitHub Actions 跑今天的 test-race，并在每个 pull request 上跑一个短负载测试**。

### 文件清单（diff 里值得记的）

| 文件 | 作用 |
|---|---|
| `internal/platform/testkit/testkit.go` | 135 行：Postgres/NATS/Redis + 迁移 + 清理 |
| `internal/*/main_test.go`（7 个） | 每包声明自己需要什么 |
| `internal/wallet/books_test.go` | 全账本不变量 + 300 笔并发 |
| `internal/wallet/cursor_test.go` | fuzz 目标 + `testdata` 语料 |
| `internal/transfer/http_test.go` | 9 行表驱动，找出 MaxAmount 缺口 |
| `internal/notification/cache.go` + `cache_test.go` | 被 race detector 抓住的缓存 |
| `loadtest/transfers.js` | k6 开环负载 + 阈值 |
| `Makefile` | `test` / `test-integration` / `test-race` / `cover` / `loadtest` |
| `go.mod` | +40 行 testcontainers 直接依赖；`go.sum` 另有 +96 行 |

💡 结尾这句 "**let the tests bring their own world**" 是这一集的设计格言。它同时解决了三个问题：**可重复**（每次全新数据库）、**可移植**（任何有 Docker 的机器）、**可清理**（ryuk 兜底）。而它没有解决、也不该解决的问题是——**测试该断言什么**。那是前半集的事：不变量、表驱动、fuzz 性质。**基础设施让测试可信，断言让测试有用。**

---

## 15. 转录失真对照表

这一集的转录质量偏差，专有名词几乎全错。英文引用保留原样，读的时候按右列替换。

| 转录里的样子 | 实际是 | 出现处 |
|---|---|---|
| `reook` | **ryuk**（testcontainers 的 reaper 容器） | `[11:33:20]` |
| `weight strategy` | **wait strategy**（等待策略） | `[11:37:18]` |
| `in its scripts` | **init scripts**（容器初始化脚本） | `[11:37:18]` |
| `net streams` | **NATS streams** | `[11:34:55]` |
| `off` / `off users` | **auth** / auth 的用户查询 | `[11:52:33]` 起 |
| `graphana` | **Grafana** | `[12:01:15]` 起 |
| `casa` / `castles` | **cursor**（分页游标） | `[11:56:33]`、`[12:12:37]` |
| `code casa` / `decode casa` | **decodeCursor** | `[11:57:04]` 起 |
| `casa-test.co` | **cursor_test.go** | `[11:56:48]` |
| `pass int` | **ParseInt** | `[11:58:38]` |
| `M0 decodes to free` | `M0` 解码成 **3**（three） | `[11:57:50]` |
| `the casa with write for free is in w` | 我们会写出的 3 的 cursor 是 **`Mw`** | `[11:57:50]` |
| `in CD1 about a million dollars` | **a case** about a million dollars | `[11:44:25]` |
| `sense`（integer sense） | **cents**（整数分） | `[11:26:40]` |
| `50 are gone to hashes` | 50 次 **argon2** 哈希 | `[12:03:07]` |
| `BOT Linux` | **bottleneck** | `[12:09:49]` |
| `test NCI` / `nci` | **tests in CI** / in CI | `[11:52:18]`、`[12:05:33]` |
| `trace tools` | **thresholds**（k6 阈值） | `[12:02:03]` |
| `perms` | **params**（k6 的请求参数构造） | `[12:04:13]` |
| `MEC file` | **Makefile** | `[11:30:36]` |
| `attempt to leave` | **a TTL** | `[11:52:49]` |
| `gorantime` | **Go runtime** | `[11:54:08]` |
| `kids calls` | **kit calls** | `[11:39:42]` |
| `reduce the same shape` | **Redis**, the same shape | `[11:37:34]` |

💡 规律很清楚：**普通英文几乎全对，专有名词几乎全错。** 所以读转录的正确姿势还是那句：**语义信它，名词查代码。** 这一集的名词尤其重要——`ryuk`、`wait strategy`、`cursor`、`ParseInt` 都是查一下代码就能确认的。

---

## 16. 我的补注

### ① `TestMain` 里为什么手写清理，而不是 `defer`

`testkit.Main` 最后是 `os.Exit(code)`，而 **`os.Exit` 不执行 defer**。所以终止容器必须写成显式循环，放在 `os.Exit` 之前。同理，`m.Run()` 的返回值要先存进 `code`，再清理，再退出——**清理失败不能吞掉测试失败，测试失败也不能跳过清理。**

`keep` 这个 helper 也有个细节：它**无论成败都把容器记进列表**。启动到一半失败的容器也是容器，也得删；否则失败路径会漏容器。

### ② `-p 4` 约束的不是 CPU，是 Docker

`go test` 的 `-p` 是"同时跑几个包的测试二进制"。每个包会起 1–2 个容器。`-p 4` 意味着最多约 4–8 个容器同时初始化。**这个数字应该按"Docker daemon 和内存能承受多少"来定，不是按核数。** 在 CI 上可以调大，在 8GB 笔记本上可能还得调小。

### ③ `-short` 被借用了，代价要认

`make test` 现在跑 `-short`，意味着**默认的 `make test` 不再验证钱**。这没问题，但必须保证 CI 跑的是 `make test-race`，而不是 `make test`。**一个项目的"默认测试命令"和"CI 测试命令"不同，是一个需要写进 README 的事实**，否则下一个人会以为 `make test` 绿了就万事大吉——那正是 §2 的假绿。

### ④ 重复的 `MaxAmount` 是有意的

`100_000_000` 同时出现在 wallet 和 transfer。看起来该抽一个共享常量，但：

- 共享常量会让两个服务在**编译期**耦合；
- 如果抽到 `platform/limits`，一次修改会同时改变两个服务的部署行为，**而它们本该独立发布**；
- 钱包仍然是最终裁决者，transfer 的检查只是**提前失败**的优化。

**在服务边界上，重复一个数字往往比共享一个包更便宜。** 代价是要有测试保证两边一致——这一集的表驱动测试正好是那个保证。

### ⑤ `books` 检查的边界

SQL 检查三种不变量（总额守恒由测试里的 `total` 断言另外检查），但**不检查"钱去了正确的人"**。一笔转错收款人的转账，账本仍然平衡。它也不检查 hold 的**所有权**（hold 属于哪个钱包）。这些需要业务断言，不是账本不变量。

另外，"one query = one snapshot" 只在**单条语句**内成立。如果未来把三个检查拆成三条查询，就会重新引入不一致窗口。

### ⑥ fuzz 的 30 秒和 nightly

`go test -fuzz` 默认会在找到失败后停止并把输入写进 `testdata`；CI 里应该跑**不带 `-fuzz` 的普通测试**（重放语料），而不是每次 PR 都 fuzz 30 秒。长 fuzz 放 nightly，否则 PR 时长不可预测。

### ⑦ k6 的阈值是"契约"，不是"报告"

`thresholds` 不达标时 k6 以非零码退出——**这是它能进 CI 的唯一原因**。如果只打印数字不设阈值，负载测试就退化成"看一眼图表"，而没人会每天看。

---

## 17. 自测题

1. 为什么账本系统的测试金字塔"中间那层要胖"？用触发器、行锁、唯一键三个例子说明单元测试看不见什么。
2. "fake what you can't run, run what you can" 的判据是什么？为什么 SMTP 可以 fake，而 Postgres 不可以？
3. 两种"假绿"分别是什么？为什么 14 个 `--- SKIP` 比一个红色失败更危险？
4. `TestMain` 为什么天然适合"每包一次"的容器启动？它在测试生命周期的哪个位置？
5. ryuk 解决的是哪类问题？`testkit.Main` 自己不能解决吗？
6. 为什么"每包一容器 + `t.Parallel`"能成立？它对测试数据提出了什么要求？
7. `-short` 在 Go 里的原意是什么？这一集把它借用来表达什么？代价是什么？
8. 为什么 Postgres 的 wait strategy 要等"两次就绪"？只等一次会出什么问题？
9. `-p 4` 限制的是什么？为什么不是越大越好？
10. 表驱动测试里"每行只错一个字段"为什么重要？它如何改变失败信息的可读性？
11. 一个注定失败的转账请求返回 202 有什么问题？为什么修复要放在 transfer 的 handler，而不是只放在 wallet？
12. `MaxAmount` 为什么在两个服务里各写一遍？如果抽成共享常量，会引入什么耦合？
13. 账本不变量有哪四条？分别能抓住什么 bug？它抓不住什么？
14. 为什么 `checkBooks` 用 `context.Background()` 而不是 `t.Context()`？cleanup 的 LIFO 顺序在这里为什么重要？
15. "一条查询 = 一个快照"是什么意思？拆成三条查询会怎样？
16. race detector 是动态还是静态工具？"跑一遍没报"能证明没有 race 吗？
17. notification 缓存的锁为什么不能包住对 auth 的网络调用？包住会发生什么？
18. 两个 goroutine 同时未命中、同时回源，为什么可以接受？什么工具能消除它，为什么没引入？
19. fuzz 目标的两个性质分别是什么？"往返一致"比"不 panic"强在哪里？
20. fuzzer 的 minimize 和 corpus 落盘各解决什么问题？为什么长 fuzz 要放 nightly？
21. 覆盖率从 13% 到 60% 说明什么？为什么说"覆盖率是手电筒，不是靶子"？
22. 闭环负载模型为什么会在系统变慢时"悄悄退让"？开环模型如何避免？
23. k6 脚本里为什么每个请求都要新的幂等键？复用会测到什么？
24. 为什么 50 个用户、40 转账/秒？这个数字和网关限流有什么关系？
25. 为什么作者说这次负载测试"不算一个容量数字"？真正的容量测试要改哪三件事？
26. 如果让你给这一集再加一个不变量，你会加什么？它能抓住哪类当前检查抓不住的 bug？

---

## 18. 一句话总结

**测试的位置要跟着规则的位置走：钱的安全规则住在数据库、锁、约束和并发里，所以测试要跑在真实基础设施上；而测试要可信，就必须自带一个每次全新、用完即弃的世界。**
