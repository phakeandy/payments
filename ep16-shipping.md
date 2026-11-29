# EP16 讲义：Shipping It（从"我的笔记本上能跑"到镜像）

- **视频** `12:13:44 – 13:00:54`（47 分）｜分支 `ep16` ｜ diff：`+713 / -71`（24 个文件）
- **转录** `media/ep16.txt`（170 句，5,064 词）
- 时间戳是视频绝对时间

一句话：**这一集一行业务逻辑都没写，却决定了前 15 集的代码能不能离开你的笔记本——探针、迁移、镜像、CI、compose，五件"不是功能的功能"。**

> 区间说明：本集起止以 `tools/episodes.tsv` 与 `map.zh.md` 为准（`12:13:44 – 13:00:54`）。转录首句 `[12:13:45]`、末句 `[13:00:40]`，对得上。任务里给的 `11:54:04 – 12:46:28` 是错的（那一段落在 EP15 的后半），本文所有时间戳均照抄 `media/ep16.txt`。

> 这也是全课程唯一一集**代码几乎全在平台层和仓库根目录**的：`internal/platform/health`、`internal/platform/postgres/migrate.go`、`db/migrations.go`、`Dockerfile`、`.dockerignore`、`staticcheck.conf`、`.github/workflows/ci.yml`、`docker-compose.yml`。**没有一个文件在钱那条线上。**

```
git diff --stat origin/ep15 origin/ep16 | tail -1
 24 files changed, 713 insertions(+), 71 deletions(-)
```

💡 那 `-71` 里的大头是**五份手写的 `/healthz` + `/readyz`**（wallet、auth、transfer、notification、gateway 各一遍，共约 45 行），加上 gateway 里那句多余的路由。**这一集的主要动作不是"加"，而是"把五份几乎一样的代码收成一份"。**

---

## 0. 这一集为什么存在

上一集（EP15）的收尾是：测试自带基础设施、表驱动测试补了一个洞、抓到一个数据竞争、给游标做了 fuzz、用 k6 把转账压过整个系统。**全部通过，全部在作者的笔记本上。**

> `[12:14:05]` **Everything works on my laptop, today we ship it.**

**译文**：**一切在我的笔记本上都能跑，今天我们把它发出去。**

💡 "**works on my laptop**" 是这一集全部动机。注意他用的词是 **ship** 而不是 deploy——**ship 更重，它包含可重复构建、可被编排器管理、能在别人的机器上跑起来三件事。**

按 `[12:14:09]` 起的计划，这一集四个交付物：

| 问题 | 交付物 | 谁在问 |
|---|---|---|
| 你活着吗 / 你能接流量吗 | `internal/platform/health` | 编排器（Docker、K8s） |
| 谁迁移你的数据库 | `-migrate` flag + `db/migrations.go` | 部署流程 |
| 镜像里有什么 | `Dockerfile` + `.dockerignore` | registry、攻击者 |
| 谁来构建它 | `ci.yml` | 团队约定 |

---

## 1. "shipping" 的定义：同样的字节去到每一个地方

`[12:14:45]` 那句把起点讲得很清楚：shipping **从一个 commit 开始**——代码、`go.sum`、一个 Dockerfile。然后是这一集的价值主张：

> `[12:15:07]` **The point of an image is that the same bytes go everywhere.**

**译文**：**镜像的意义在于：同样的字节去到每一个地方。**

他的展开是：**CI 测过的那个镜像，就是跑在 staging 的那个，也是被提升到生产的那个。** 这就是"镜像"和"部署包"的根本区别：

```
没有镜像：  源码 ──构建①──> staging 的产物
            源码 ──构建②──> 生产的产物      ← 两次构建，可能不同
有镜像：    源码 ──构建一次──> image@sha256 ──> staging
                                          └──> production   ← 同一份字节
```

配套的三条可重复性要求：**钉住的 Go 工具链、钉住的 base image、`go.sum`**，这样"下个月构建出来的东西是一样的"；而且 **没人在服务器上跑 `go build`**——服务器上只有运行时，没有编译器。

### 服务必须配合

> `[12:15:35]` **Are you alive? Can you take traffic? And who migrates your database?** Let's answer those first.

**译文**：**你活着吗？你能接流量吗？还有，谁迁移你的数据库？** 我们先回答这些。

💡 **第三个问题在大多数教程里是被完全忽略的**，而它恰恰是"上线"和"能跑"之间最常见的那道坎。

---

## 2. 两个探针：liveness 与 readiness

> `[12:15:41]` **Two probes which sound alike and aren't.** Liveness asks, **is this process stuck or broken beyond repair?**

**译文**：**两个听起来很像、其实完全不同的探针。** Liveness 问的是：**这个进程是不是卡死了、或者坏到修不好了？**

> `[12:15:49]` Readiness asks, **can it do its job right now?** And what happens when the affair is completely different? **A failing liveness probe gets the container restarted.**

**译文**：Readiness 问的是：**它现在能干它的活吗？** 而两者失败时的后果完全不同：**liveness 探针失败会让容器被重启。**

💡 `when the affair is completely different` 是转录的糊句，实际说的是 **"when either fails"**（两者失败时）——`the affair` 是 `either` 的误听。意思没丢：**失败的后果不同，所以检查的东西必须不同。**

他把 readiness 的失败后果说完：**它只意味着不再有新流量，直到它重新通过。** 而 Kubernetes 还加了第三种 **startup probe**，给那些要几分钟才启动的服务；我们的服务启动是毫秒级，所以**两个探针就够了**。

### 一张表定死两者

| | liveness (`/healthz`) | readiness (`/readyz`) |
|---|---|---|
| 问的问题 | 进程还活着吗 | 现在能干活吗 |
| 失败后发生什么 | **容器被重启** | **只是不再给流量** |
| 检查什么 | **什么都不查** | 只查"没有它就没法干活"的东西 |
| 该不该查数据库 | ❌ **绝不** | ✅ 可以 |
| 该不该查下游服务 | ❌ | ⚠️ 极少（见 §2.2） |
| 该不该在关闭时失败 | — | ✅ **这就是 drain 的机制** |

### 2.1 经典错误一：把数据库放进 liveness

> `[12:16:25]` **Put the database in liveness, and the database outage restarts every instance of every service, which fixes nothing, and turns a blip into a stampede.**

**译文**：**把数据库放进 liveness，那么一次数据库故障会重启每个服务的每个实例——这什么也没修好，还把一次抖动变成一场踩踏。**

```
数据库抖了 5 秒
   │
   ├─ liveness 查库 → 全集群 50 个实例同时 503
   ├─ 编排器全部重启
   ├─ 重启中的服务连不上库（库还在恢复）
   ├─ 重启又失败 → 再重启        ← 正反馈，指数级放大
   └─ 数据库恢复后，还要等 50 个实例冷启动
```

💡 关键词是 **stampede（踩踏）**，一个**正反馈回路**：故障导致重启，重启导致更多连接尝试，更多连接尝试让故障更久。**liveness 必须是"自证"的，不能依赖任何外部。**

### 2.2 经典错误二：把下游服务放进 readiness

> `[12:16:35]` **Put other services in readiness, and when one of them is down, every caller goes unready too, and the whole system disappears.** **Restart what's broken, root around what's busy.**

**译文**：**把别的服务放进 readiness，那么当其中一个挂了，每个调用方也跟着 unready，整个系统就消失了。** **重启坏掉的东西，绕过忙的东西。**

💡 `root around` 是 **`route around`** 的误听——**"重启坏掉的，路由绕过忙的"**，分布式系统的两个基本动作。

**"整个系统消失"** 是真实事故的形态：A 的 readiness 查 B，B 的 readiness 查 C，C 挂了 → A 和 B 全部 unready → **负载均衡器眼里整个集群是空的，而每个进程都好好活着**。**这叫级联 unready，比级联失败更隐蔽：日志里什么都没有。**

### 2.3 readiness 的第三个工作：发布时让路

> `[12:17:05]` So on seek term, **readiness starts failing first, while we keep serving, we wait a few seconds, while load balancers notice and stop routing to us**, then the graceful shutdown we've had since episode 1,

**译文**：所以在收到 SIGTERM 时，**readiness 先开始失败，而我们继续服务；我们等几秒，让负载均衡器发现并停止把请求路由给我们**；然后才是从第一集就有了的优雅关闭。

他描述的问题是这样的：滚动发布会给旧实例发一个 SIGTERM，**今天代码立刻就关了，但负载均衡器还不知道**，于是有那么一瞬间它还在往一个已经消失的端口发请求——connection refused。

> `[12:17:17]` **a few seconds of patience, and a deploy drops zero requests.**

**译文**：**几秒钟的耐心，一次发布就丢掉零个请求。**

### 完整时序图（本集最该背下来的图）

```
                  ┌── 照常服务 ──────────────────┐
SIGTERM ──┬───────┴──────────────────────────────┴──────┬──────────►
          │                                             │
          │ ① draining = true                           │
          │    /readyz → 503 {"status":"draining"}      │
          │    gRPC health → NOT_SERVING                │
          │                                             │
          │ ② sleep(DrainDelay)   ← 负载均衡器在这段时间发现  │
          │                                             │
          │                          ③ srv.Shutdown(10s) ← 排空在途请求
          ▼                                             ▼
       开始失败                                        连接关闭
```

💡 **顺序不能错，而且"错"的方式很有欺骗性**：先 `Shutdown` 再让 readiness 失败，在途请求会被切断（丢请求），而负载均衡器还在往这个实例发新请求（更糟）。**必须先"告诉世界别来了"，再"关门"。**

---

## 3. `health` 包：把五份手写副本收成一份

> `[12:17:22]` **Every service already has a health and a ready endpoint, written by hand five times slightly differently.** Let's make them one small platform package, `internal slash platform slash health`,

**译文**：**每个服务都已经有一个 health 和一个 ready 端点，手写了五遍，每遍都略有不同。** 我们把它们做成一小小的平台包：`internal/platform/health`。

💡 "**written by hand five times slightly differently**" 精准地刻画了**复制粘贴造成的漂移**：五份代码里 `httpx.WriteJSON` 的调用、超时时间、日志字段名都可能不同，而**没有任何测试会发现它们不同**。

`health` 包的设计只有三个概念：**一个函数类型、一个按名字持有函数的结构、一个原子布尔**。

> `[12:17:35]` **a check is a function that reports whether something we need is reachable**, probes holds the checks by name, and a draining flag, **an atomic bool**, because the signal handler notice that probes knows nothing about postgres or NATS,

**译文**：**一个 check 就是一个函数，报告某个我们需要的东西是否可达**。`Probes` 按名字持有这些 check，还有一个 draining 标志，**一个 atomic bool**——因为信号处理器要翻转它，而 `Probes` 对 postgres 和 NATS 一无所知。

```go
// internal/platform/health/health.go
type Check func(ctx context.Context) error

type Probes struct {
	logger   *slog.Logger
	checks   map[string]Check
	draining atomic.Bool
}

func New(logger *slog.Logger, checks map[string]Check) *Probes {
	return &Probes{logger: logger, checks: checks}
}

func (p *Probes) Register(mux *http.ServeMux) {
	mux.HandleFunc("GET /healthz", p.live)
	mux.HandleFunc("GET /readyz", p.ready)
}
```

💡 **这是 Go 里最便宜的依赖倒置**：`health` 不 import `pgx`，也不 import `nats.go`，它只知道"有个 `func(context.Context) error`"。所以 wallet 交 `pool.Ping`，notification 交 `pool.Ping` 加 `natsx.Connected(nc)`，gateway 交 **`nil`**。**一个包，三种用法，零个条件分支。**

### 3.1 liveness：一行，加一句"为什么只有一行"

> `[12:18:12]` Liveness, **it answers okay, and checks nothing on purpose, with a comment saying why, because someday someone will want to add the database here.**

**译文**：liveness——**它回答 ok，并且故意什么都不检查，还配一句注释说明为什么，因为总有一天会有人想在这里加上数据库。**

```go
// live checks nothing else, on purpose. If it checked the database, an outage
// would get every instance restarted, which fixes nothing, and makes it worse.
func (p *Probes) live(w http.ResponseWriter, r *http.Request) {
	httpx.WriteJSON(w, r, http.StatusOK, map[string]string{"status": "ok"})
}
```

💡 "**because someday someone will want to add the database here**" 是**写注释的最高级理由**：不是为了解释代码在做什么（代码自己会说），而是**为了拦住一个未来一定会发生的、看起来很合理的错误改动**。

**一个删掉数据库检查的 PR，评审者会在 diff 里看到这行注释，然后就不删了。** 注释在这里是一种防御性基础设施。

### 3.2 readiness：一个 deadline、稳定顺序、只报名字

> `[12:18:22]` Readiness, **while draining, it's a five-oh-three straight away**, otherwise every check runs in a **stable order**, with **one deadline of two seconds for all of them**, **a probe that hangs is worse than one that fails**,

**译文**：readiness——**如果正在 draining，直接 503**；否则每个 check 按**稳定的顺序**跑，**所有 check 共用一个 2 秒的 deadline**——**一个挂住的探针比一个失败的探针更糟**。

```go
func (p *Probes) ready(w http.ResponseWriter, r *http.Request) {
	if p.draining.Load() {
		httpx.WriteJSON(w, r, http.StatusServiceUnavailable, map[string]string{"status": "draining"})
		return
	}
	ctx, cancel := context.WithTimeout(r.Context(), 2*time.Second)   // ← 一个 deadline 管全部
	defer cancel()
	var failed []string
	for _, name := range slices.Sorted(maps.Keys(p.checks)) {         // ← 稳定顺序
		if err := p.checks[name](ctx); err != nil {
			p.logger.WarnContext(ctx, "not ready", "check", name, "err", err)
			failed = append(failed, name)                            // ← 只收名字，不收 error
		}
	}
	if len(failed) > 0 {
		body := map[string]any{"status": "unavailable", "failed": failed}
		httpx.WriteJSON(w, r, http.StatusServiceUnavailable, body)
		return
	}
	httpx.WriteJSON(w, r, http.StatusOK, map[string]string{"status": "ready"})
}
```

> `[12:18:46]` **The details stay in our logs, not in a response anyone can read**, the failed list is sorted, so it reads the same every time, **an orchestrator only looks at the status code**,

**译文**：**细节留在我们的日志里，不放进任何能读到这个响应的人都能看的响应里**。失败列表是排过序的，所以每次读起来都一样。**编排器只看状态码**，

> `[12:18:56]` **the body is for you, at three in the morning.**

**译文**：**body 是给你看的，在凌晨三点。**

三个细节，逐个说反例：

| 细节 | 做法 | 如果反过来 |
|---|---|---|
| **deadline** | 所有 check 共享 2 秒 | 每个 check 2 秒 → N 个 check 最坏 N×2 秒 |
| **顺序** | `slices.Sorted(maps.Keys(...))` | map 遍历随机 → `failed` 的顺序每次都变 |
| **错误细节** | 只进日志，响应只给名字 | **数据库 DSN、内网地址、库名泄露给任何能访问 `/readyz` 的人** |

💡 "**at three in the morning**" 定义了探针响应体的真正用户：**不是编排器，是半夜被叫起来的你**。所以你不需要在 body 里放错误详情（日志里更全），但你需要它**稳定、可读、一眼看出是哪一项挂了**。

### 3.3 `Drain`：长度是调用方的决定

> `[12:19:00]` **Drain flips the flag, and then waits, how long is the caller's decision**, zero on a laptop, a few seconds behind a load balancer, the client side, we'll need it soon,

**译文**：**Drain 翻转标志，然后等待——等多久是调用方的决定**：笔记本上是 0，负载均衡器后面是几秒。至于客户端那一侧，我们很快就需要它了。

```go
func (p *Probes) Drain(delay time.Duration) {
	p.draining.Store(true)
	if delay > 0 {
		p.logger.Info("draining: readiness fails from now on", "delay", delay)
		time.Sleep(delay)
	}
}
```

💡 **`delay == 0` 时连日志都不打**——笔记本上每次 Ctrl-C 都会走这条路，一条"我在 drain，但等 0 秒"的日志纯属噪音。**"顺手把噪音也处理掉"是平台层代码和业务代码的区别。**

---

## 4. 镜像里没有 `curl`：让二进制自己检查自己

> `[12:19:25]` **distroless images have no call, so the binary has to check itself**, it takes the services listen address, **keeps only the port**, a table test, in `healthtest.go`, three rows,

**译文**：**distroless 镜像里没有 curl，所以二进制必须自己检查自己。** 它接收服务的监听地址，**只保留端口**。一个表驱动测试在 `health_test.go` 里，三行。

💡 `call` 是 **`curl`** 的系统性误听（这一集出现两次：`[12:19:25]` 和 `[12:59:09]`）。**读这一集时见到 `call` 就往 `curl` 上想。**

```go
// Probe asks the service listening on addr, like :8081, whether it's ready.
// It's a container's health check: our images have no curl, and no shell to
// run one, so the binary checks itself.
func Probe(addr string) error {
	_, port, err := net.SplitHostPort(addr)   // ← ":8081" → "8081"
	if err != nil {
		return fmt.Errorf("healthcheck: %w", err)
	}
	client := &http.Client{Timeout: 2 * time.Second}
	resp, err := client.Get("http://127.0.0.1:" + port + "/readyz")
	if err != nil {
		return fmt.Errorf("healthcheck: %w", err)
	}
	resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		return fmt.Errorf("healthcheck: %s", resp.Status)
	}
	return nil
}
```

三个设计点：

1. **`SplitHostPort` 只取端口**。容器里监听的是 `0.0.0.0:8081`，但自检必须走回环——走 `0.0.0.0` 在某些网络栈上是未定义的，走容器 hostname 又要 DNS。
2. **`127.0.0.1` 硬编码**，不是 `localhost`——避免 IPv6/IPv4 的顺序问题。
3. **查 `/readyz` 而不是 `/healthz`**。`HEALTHCHECK` 问的是"这个容器能不能接活"，那就是 readiness 的语义。**`/healthz` 永远 200，拿它当 healthcheck 等于没有 healthcheck。**

### 表驱动测试：三行覆盖全集

> `[12:20:12]` **whatever happens, healthz stays 200, only readiness changes**, each row builds probes with one fake check card handler keeps the warnings out of the test output, the inner loop goes over a map from perf to the status we want,

**译文**：**无论发生什么，healthz 都保持 200，只有 readiness 会变。** 每一行用**一个假 check** 建出 probes，再用一个 handler 把警告挡在测试输出外面。内层循环遍历一个从 path 到期望状态码的 map。

```go
tests := []struct {
	name  string
	err   error // what the database check returns
	drain bool
	ready int   // /readyz's status: /healthz must always be 200
}{
	{"ready", nil, false, http.StatusOK},
	{"database down", errors.New("connection refused"), false, http.StatusServiceUnavailable},
	{"draining", nil, true, http.StatusServiceUnavailable},
}
for _, tt := range tests {
	t.Run(tt.name, func(t *testing.T) {
		p := health.New(slog.New(slog.DiscardHandler), map[string]health.Check{
			"postgres": func(context.Context) error { return tt.err },
		})
		if tt.drain {
			p.Drain(0)
		}
		mux := http.NewServeMux()
		p.Register(mux)
		for path, want := range map[string]int{"/healthz": http.StatusOK, "/readyz": tt.ready} {
			rr := httptest.NewRecorder()
			mux.ServeHTTP(rr, httptest.NewRequest("GET", path, nil))
			if rr.Code != want {
				t.Errorf("%s: status %d, want %d", path, rr.Code, want)
			}
		}
	})
}
```

💡 **`ready int` 那条注释才是测试的核心**：`/healthz must always be 200`。**它把"liveness 永远不依赖任何东西"从口头约定变成了断言**——三行输入里，`/healthz` 的期望值三次都是 `http.StatusOK`，而且是**字面量**，不是 `tt.ready`。**哪天有人往 `live` 里加了数据库检查，这三行会同时红。**

💡 `slog.DiscardHandler` 是 Go 1.24 的标准库 handler。它比"不传 logger"更好——不传就得处理 `nil` 分支，那会在生产代码里留下一行永远不执行的判断。

---

## 5. 谁迁移数据库

> `[12:20:56]` Next question, **who migrates the database**, today **somebody runs make migrate up by hand before starting a service**, forget it once, and **new code meets an old schema in production**,

**译文**：下一个问题：**谁迁移数据库？** 今天的情况是**有人在启动服务之前手动跑 `make migrate up`**。忘一次，**新代码就在生产里碰上了旧 schema**。

### 三种方案

| 方案 | 做法 | 问题 |
|---|---|---|
| ① 手动 `make migrate-up` | 值班的人记得 | **忘一次就炸**，而且事后分不清是"忘了"还是"失败了" |
| ② 每个实例启动时迁移 | 代码里 `if err := Migrate(); ...` | **10 个副本 = 10 个迁移赛跑** |
| ③ **`-migrate` flag，独立跑一次** | 同一个镜像，`command: ["-migrate"]` | 需要编排器支持一次性任务（compose 有，K8s 有 Job） |

> `[12:21:14]` a popular shortcut, **every instance migrates at startup, with 10 replicas, that's 10 migrations racing, and the slow migration keeps every instance from ever passing once**, wait for them to finish,

**译文**：一个流行的小聪明是**每个实例在启动时迁移。10 个副本就有 10 个迁移在赛跑，而那个慢迁移会让每个实例都无法启动**——（readiness）一直等到它们跑完。

💡 为什么"赛跑"是问题？因为 **readiness 的门被迁移堵住了**：

```
10 个实例同时启动
  ├─ 每个都跑 Migrate()
  ├─ 第一个拿到 advisory lock，跑 40 秒
  ├─ 另外 9 个阻塞等锁
  └─ 40 秒内没有任何实例 ready → 负载均衡器眼里服务挂了 40 秒
```

**advisory lock 保证了正确性，但没有保证可用性。** 这是从 EP06/EP07 一脉相承的：**锁解决并发，不解决等待。**

### 5.1 `go:embed`：schema 跟着代码走

> `[12:21:50]` with **go embed**, **an image then always carries exactly the schema its code was written for, they can never drift apart**, and you in a terminal, we've used the Golang migrate command line tool since episode two,

**译文**：用 **`go:embed`**，**一个镜像就总是恰好带着它那份代码所对应的 schema——两者永远不可能漂移**。至于你在终端里，我们从第二集起就用 golang-migrate 的命令行工具。

```go
// Package db compiles every service's migrations into its binary, so an image
// always carries exactly the schema its code was written for.
package db

import (
	"embed"
	"io/fs"
	"path"
)

//go:embed */migrations/*.sql
var files embed.FS

// Migrations returns one service's migrations, from db/<service>/migrations.
func Migrations(service string) fs.FS {
	sub, err := fs.Sub(files, path.Join(service, "migrations"))
	if err != nil {
		panic(err) // only for a name that isn't a valid path
	}
	return sub
}
```

💡 `go:embed` 指令**只能碰到它自己包下面的文件**，所以 `db/migrations.go` 才能用一条指令把 `db/{wallet,auth,transfer,notification}/migrations/*.sql` 全收进来；`fs.Sub` 再把其中一个服务的子目录切出来，作为一个以它为根的 `fs.FS` 交给迁移库。

### 为什么 `panic` 在这里是诚实的

> `[12:22:49]` **fs.sub only fails for a path that isn't valid, and our service names are constants, so our panic is honest here**, save, then migrate in our podgrace package,

**译文**：**`fs.Sub` 只会在路径本身不合法时失败，而我们的服务名是常量，所以这里的 panic 是诚实的。** 保存。然后迁移逻辑放进 postgres 包。

💡 这是 Go 里 `panic` 的正确用法判据：**"只可能因为程序员写错了字而触发"**。调用方永远传四个常量之一；如果哪天有人传了 `"walet"`，那是一个**编译期发现不了的错字**——`panic` 在启动第一秒就把它炸出来。

**反例**：如果 `Migrations` 接受用户输入（比如 `--service=wallet`），这个 `panic` 就是 bug，得返回 error。**"能不能 panic"取决于"这个值从哪来"，不取决于"这个函数重要不重要"。**

### 5.2 `pgx5://`：一个 scheme 决定驱动

> `[12:23:06]` migrate.go, Golang migrate has a our embedded one included, the driver is **the pgx version five one, which Golang migrate finds by the URL scheme**, so we take our usual URL and **swap podgrace for pgx five**,

**译文**：`migrate.go`。golang-migrate 自带一个 iofs 的 source。驱动是 **pgx v5 那个，而 golang-migrate 是靠 URL 的 scheme 来选驱动的**。所以我们拿平常那个 URL，**把 `postgres://` 换成 `pgx5://`**。

为什么不干脆把命令行工具放进镜像？他的答案是：**那是第二个二进制，有它自己的版本**，而我们要发布的只有一样东西。

```go
import (
	"github.com/golang-migrate/migrate/v4"
	_ "github.com/golang-migrate/migrate/v4/database/pgx/v5" // the pgx5:// driver
	"github.com/golang-migrate/migrate/v4/source/iofs"
)

// Migrate applies the migrations that the database at dsn doesn't have yet,
// and returns its version. Many instances can run it at once: golang-migrate
// holds a Postgres advisory lock while it works, so only one of them does.
func Migrate(dsn string, migrations fs.FS) (uint, error) {
	src, err := iofs.New(migrations, ".")
	if err != nil {
		return 0, fmt.Errorf("migrate: read migrations: %w", err)
	}
	u, err := url.Parse(dsn)
	if err != nil {
		return 0, fmt.Errorf("migrate: parse dsn: %w", err)
	}
	u.Scheme = "pgx5" // golang-migrate picks its driver by the URL's scheme
	m, err := migrate.NewWithSourceInstance("iofs", src, u.String())
	if err != nil {
		return 0, fmt.Errorf("migrate: %w", err)
	}
	defer m.Close()

	// Up is a no-op when there's nothing new: running it twice is safe.
	if err := m.Up(); err != nil && !errors.Is(err, migrate.ErrNoChange) {
		return 0, fmt.Errorf("migrate: %w", err)
	}
	version, _, err := m.Version()
	return version, err
}
```

**"一个镜像只有一个二进制"是这一集反复出现的约束**，理由三个：

| 理由 | 说明 |
|---|---|
| **版本一致** | CLI 的版本和库的版本可能不同，两个二进制的行为可能不同 |
| **攻击面** | 每多一个二进制就多一份 CVE |
| **体积** | 一个几十 MB 的 CLI 进 distroless，比服务本体还大 |

### 5.3 `ErrNoChange` 是成功

> `[12:23:45]` **app applies whatever the database doesn't have yet, when there's nothing new, it says so with error no change, which for us is success, running it twice is safe**,

**译文**：`Up` 应用数据库还没有的那些东西。当没有新东西时，它用一个 `ErrNoChange` 错误来告诉你——**而对我们来说那是成功。跑两次是安全的。**

💡 **`ErrNoChange` 是"信息"伪装成"错误"**：golang-migrate 用 error 表达"没有要做的事"，这在 Go 里是常见的建模失误。调用方必须显式翻译。**如果不翻译，一个幂等的迁移就会在第二次运行时让容器退出码非零，而 compose 的 `service_completed_successfully` 会因此永远等下去。**

### 5.4 advisory lock 保证什么、不保证什么

> `[12:24:02]` and **we return the version for the logs**, save, while it works, **Golang migrate holds a postgres advisory lock**, so even if check for whether a NATS connection is up right now,

**译文**：然后**我们把版本号返回出来给日志用**。保存。在它干活期间，**golang-migrate 持有一个 postgres advisory lock**，所以即使……（转录在这里切坏了，下一句跳到了别的地方）

💡 补全的意思：**即使 10 个实例同时跑 `-migrate`，advisory lock 也保证只有一个在真正迁移，其余的在等。** 结果仍然正确，只是慢。

**注意这和 §5 表格第 ② 行是同一个机制、不同用法**：把迁移挂到每个实例的启动路径上是错的（**可用性**），做成一次性容器是允许重复的（**幂等性**）。**同一个 advisory lock，一个用错了一个用对了。**

### 5.5 从 CLI 切到库，为什么"已有的库不用管"

> `[12:22:12]` **it's also a library with the same migration files, the same version table, and the same locking, so nothing changes for the databases we already have**, go get it embedding first,

**译文**：它同时也是一个库，**用同样的迁移文件、同样的版本表、同样的锁，所以对我们已有的那些数据库来说什么都没变**。

💡 这是**从 CLI 切到库的关键论证**：`schema_migrations` 表里存的版本号是同一个格式。**这不是巧合——迁移工具把状态存进数据库，正是为了让"谁来执行"变成可替换的：状态在库里，工具在库外。**

---

## 6. 五个服务，五种"ready"的含义

这一节是全集**最需要业务判断**的部分。readiness 查什么，取决于**没有什么是真的干不了活**。

> `[12:25:33]` and the probes come in, **the wallet is ready when postgres is, not NATS**, and that's deliberate, **when NATS is down, the wallet's events down**, both health services fail first,

**译文**：然后探针进来了。**wallet 在 postgres 可用时就是 ready 的，不是 NATS**，这是故意的：**当 NATS 挂了，wallet 的事件会积压**（在 outbox 里）；（关闭时）两个健康服务先失败。

> `[12:27:23]` **its work arrives through NATS, if it can't reach NATS, it can't do anything at all, so here NATS is part of being ready**, it already has a flag for replaying dead letters,

**译文**：**它的活是从 NATS 进来的。如果它连不上 NATS，它什么也干不了，所以在这里 NATS 是 ready 的一部分。** 它已经有一个重放死信的 flag 了。

### 全集最重要的一张判断表

| 服务 | readiness 查什么 | 为什么 |
|---|---|---|
| `wallet` | `postgres` | 事件走 outbox，**NATS 挂了钱照收** |
| `auth` | `postgres` | 只碰自己的库，不碰 NATS |
| `transfer` | `postgres` | 同上，转账照收，事件进 outbox |
| `notification` | `postgres` + **`nats`** | **它的输入就是 NATS**，连不上等于没活干 |
| `gateway` | **什么都不查**（`nil`） | 只做代理和限流，**下游挂了不该整个网关消失** |

💡 判据只有一句话：**这个服务的"输入"是否经过它。**

- 钱从 **HTTP** 进来（wallet、transfer）→ NATS 只是**输出**，用 outbox 兜住，不需要 ready
- 活从 **NATS** 进来（notification）→ NATS 是**输入**，必须是 ready 的一部分
- 什么都没有（gateway）→ **不查**

### gateway：探针搬到内部端口，而且什么都不查

> `[12:28:19]` **one of them down would take every gateway out with it, and turn a partial network**, and it's on ops, serves the matrix and both probes, hold health endpoint,

**译文**：**其中一个挂了就会把所有网关一起带走，把一次局部故障（放大成全网故障）**。所以它放在 ops 那个 mux 上，同时服务 metrics 和两个探针，旧的 health 端点从公开端口上拿掉。

💡 `matrix` = **metrics**，`on ops` = "on the ops mux"，`hold health endpoint` = "the old health endpoint"。

他的原话里还有一层：**探针搬到 9080，因为 8080 是面向互联网的**。`/healthz` 和 `/metrics` 一样，属于**运维面**，不该出现在公网端口上。

**"gateway 什么都不查"是这一集最反直觉的决定**，但它和 §2.2 的"级联 unready"是同一个论证：网关是**唯一入口**，它 unready 等于**整个系统 unready**。**入口的健康必须只取决于自己。**

### 接线对比

```go
// wallet / auth / transfer —— 只有数据库
probes := health.New(logger, map[string]health.Check{"postgres": pool.Ping})

// notification —— 数据库 + NATS
probes := health.New(logger, map[string]health.Check{
	"postgres": pool.Ping,
	"nats":     natsx.Connected(nc),
})

// gateway —— 没有可查的
probes := health.New(logger, nil)
```

> `[12:24:21]` **it returns a plain function, so NATS 6 doesn't need to know about the health package**, save, now the services, the wallet first, and its config, a drain delay,

**译文**：**它返回一个普通函数，所以 `natsx` 不需要知道 health 包的存在**。保存。现在看服务——先看 wallet，和它的配置：一个 drain delay。

```go
// internal/platform/natsx/natsx.go
// Connected is a readiness check: is nc connected to NATS, right now?
func Connected(nc *nats.Conn) func(context.Context) error {
	return func(context.Context) error {
		if !nc.IsConnected() {
			return fmt.Errorf("nats: %s", nc.Status())
		}
		return nil
	}
}
```

💡 `NATS 6` 是 **`natsx`** 的误听。而这里的关键是**返回 `func(context.Context) error` 而不是 `health.Check`**——因为后者是命名类型，两个包就会互相 import。**结构类型在这里省掉了一个依赖。**

---

## 7. `DrainDelay`：位置比数值重要

> `[12:24:39]` **zero by default, because on a laptop, nobody routes to us**, in Kubernetes that one gets a name, `grp-shelf`, and ours comes in, then two flags, health check and migrate,

**译文**：**默认是 0，因为在笔记本上没人在路由给我们**。在 Kubernetes 里这个东西有个名字（他说的就是 `preStop` hook），而我们这个配置项就进来了。然后是两个 flag：healthcheck 和 migrate。

💡 `grp-shelf` 几乎是 **`preStop` hook** 的误听：`preStop` 的 /prɪˈstɒp/ 在 whisper 里经常糊成这种形状，而语义（"Kubernetes 里那个延迟有个名字"）只有 `preStop` 对得上。

### 关键：delay 不能吃掉 shutdown timeout

> `[12:25:51]` grpcs and ours, **then the drain delay, and only after it, the shutdown deadline starts, so the delay never eats into the time requests have to finish**, save,

**译文**：先是 gRPC 的健康和我们这个探针，**然后是 drain delay，只有在它之后，shutdown 的 deadline 才开始计时——所以这个延迟永远不会吃掉请求用来完成的时间。** 保存。

```go
<-ctx.Done()
logger.Info("shutting down gracefully")
// Readiness fails first, over HTTP and gRPC, so load balancers stop sending
// us new requests. Then both servers drain, within one deadline.
healthSrv.Shutdown()
probes.Drain(cfg.DrainDelay)

shutdownCtx, cancel := context.WithTimeout(context.Background(), cfg.ShutdownTimeout)
defer cancel()
// ... srv.Shutdown(shutdownCtx) 与 grpc 的 GracefulStop 并行，共用一个 deadline
```

```
正确：  Drain(5s) ──────────► | Shutdown，有完整 10s |
错误：  | Shutdown 10s 已开始计时，Drain 占 5s，只剩 5s 排空 |
```

💡 **两个超时是两件不同的事，必须串行而不是嵌套。** 这和 EP05 里"重试的 backoff 不算在 HTTP 超时里"是同一类错误。

| 环境 | `DRAIN_DELAY` | 理由 |
|---|---|---|
| 笔记本 / `make run-wallet` | `0` | 没有负载均衡器，等 5 秒只是让 Ctrl-C 变慢 |
| compose | `0`（默认） | 同上，容器之间没有 LB |
| Kubernetes | `5s` 左右 | kube-proxy / Ingress 需要时间摘掉 endpoint |

---

## 8. 两个 flag，都在最前面

> `[12:24:57]` **passed first thing, and right after the configuration loads**, the health check, **probe our own HTTP address, and exit, before any logger or connection starts**, Docker runs this every few seconds,

**译文**：**（flag）最前面就解析，紧接着配置加载完**——healthcheck：**探一下我们自己的 HTTP 地址，然后退出，在任何 logger 或连接启动之前**。Docker 每隔几秒就跑它一次。

> `[12:25:16]` **so it should be cheap** the wallet's migrations, **log the version, and exit, it never connects to NATS or Redis, and never serves a request**, the handwritten endpoints go,

**译文**：**所以它必须很便宜。** wallet 的迁移：**记下版本号，然后退出。它从不连 NATS 或 Redis，也从不服务任何请求。** 手写的端点删掉。

```go
func main() {
	healthcheck := flag.Bool("healthcheck", false, "exit 0 if the service is ready: for Docker")
	migrate := flag.Bool("migrate", false, "apply the database migrations, and exit")
	flag.Parse()
	cfg, err := loadConfig(config.New(os.LookupEnv))
	if err != nil {
		// There's no logger yet: its settings are part of the configuration.
		fmt.Fprintln(os.Stderr, "wallet:", err)
		os.Exit(2)
	}
	// Docker's health check: the binary checks itself, then exits.
	if *healthcheck {
		if err := health.Probe(cfg.HTTPAddr); err != nil {
			fmt.Fprintln(os.Stderr, err)
			os.Exit(1)
		}
		return
	}
	logger := logging.New(os.Stdout, logging.Options{Service: "wallet", Version: version})
	...
	// Apply the migrations, then exit: the one-shot step before a new version
	// starts, in Compose, and in Kubernetes.
	if *migrate {
		version, err := postgres.Migrate(cfg.DatabaseURL, db.Migrations("wallet"))
		if err != nil {
			logger.Error("migrate", "err", err)
			os.Exit(1)
		}
		logger.Info("database migrated", "schema_version", version)
		return
	}
```

💡 **两个 flag 的位置是同一套推理的两个结果**：

| flag | 放在哪 | 为什么 |
|---|---|---|
| `-healthcheck` | **logger 之前** | 每 10 秒跑一次，不能每次都建一个 OTLP exporter |
| `-migrate` | **logger 之后** | 迁移需要结构化日志（版本号要进日志），但**不能**建 NATS/Redis 连接 |

**"这个 flag 需要什么、不需要什么"决定了它在 `main` 里的行号。`main.go` 的行号顺序本身就是一份依赖说明。**

### 演示：同一份迁移跑两次

`make run-wallet ARGS=-migrate` 在空库上跑出 6 个迁移，**来自二进制自己**；再跑一次——**还是版本 6，没有事情要做，而且没有报错**。

```make
# Extra flags for a service go in ARGS: make run-wallet ARGS=-migrate
run-wallet:
	@go build -ldflags "-X main.version=$(VERSION)" -o bin/wallet ./cmd/wallet
	@WALLET_DATABASE_URL="$(DB_URL)" \
		WALLET_AUTH_PUBLIC_KEY_FILE=secrets/auth_ed25519.pub.pem ./bin/wallet $(ARGS)
```

💡 `$(ARGS)` 只改了 8 个字符，但它让"在本地复现生产里的那一次迁移"变成一条命令。**CI、生产、本地用同一个入口**——这是 §16 那条"CI 跑的是你能在本地跑的东西"的前置条件。

演示顺序也是精心设计的：**先证明"跑两次是安全的"，再演示 drain**。如果先演示 drain，观众会以为 `-migrate` 是一次性的魔法。

---

## 9. 现场演示：把数据库拔掉

> `[12:29:28]` both probes, **database away**, `docker compose top postgres`, and ask again, **liveness, still 200, and that's exactly right, the process is fine, and restarting it wouldn't bring postgrass back**,

**译文**：两个探针。**把数据库停掉**，`docker compose top postgres`，然后再问一次：**liveness 还是 200，而这完全正确——进程是好的，重启它也带不回 postgres。**

> `[12:29:46]` **readiness, 503, unavailable, and it names the check that failed**, an orchestrator would stop sending this instance traffic, and wait ready again, **that's the whole point of keeping the database out of liveness**,

**译文**：**readiness，503，unavailable，而且它点出了失败的那个 check 的名字。** 编排器会停止给这个实例发流量，等它重新 ready。**这就是把数据库挡在 liveness 外面的全部意义。**

```
$ curl -i localhost:8081/healthz
HTTP/1.1 200 OK
{"status":"ok"}                       ← 数据库挂了也是这个

$ curl -i localhost:8081/readyz
HTTP/1.1 503 Service Unavailable
{"failed":["postgres"],"status":"unavailable"}
```

💡 注意 `{"failed":["postgres"],...}` 里**只有名字**，没有 `connection refused to 172.18.0.3:5432`。这几十个字节的差别，就是 §3.2 那条 "details stay in our logs"。

### drain 的现场观察

发一个 SIGTERM（就是一次发布发的那个信号），一秒后问 readiness：**503，`draining`，而进程还在跑，还在服务任何到达它的请求**——然后连接才关闭。**正是我们想要的顺序。**

> `[12:30:41]` **not ready, check podgrace, with the real error, in our logs, where it belongs**, now images, **everything in an image ships, and everything in it can be attacked**,

**译文**：**not ready、check postgres，带着真正的错误，在我们日志里，那才是它该在的地方**。现在说镜像：**镜像里的每一样东西都会被发布出去，而里面的每一样东西都可以被攻击。**

💡 一个 30 秒的演示同时验证了三条设计：readiness 的 503、drain 的窗口、**错误详情只在日志里**。

---

## 10. naive Dockerfile：一个真实的密钥泄漏

先把对比讲清楚：**在 golang 镜像里构建、然后把那个镜像发布出去**，和**distroless 镜像里只有我们的二进制、CA 证书、时区数据、一个非 root 用户**，差的不是体积，是**被攻破之后能拿到什么**。

> `[12:31:18]` that lets them run a command, **in the first image, they get a shell, curl, root, and every tool they could want, in the second, or not, with almost nothing in it**,

**译文**：（假设有人在我们代码里发现一个漏洞）让他们能执行一条命令。**在第一个镜像里，他们拿到 shell、curl、root，以及他们想要的一切工具。在第二个里——什么也没有，因为里面几乎什么都没有。**

> `[12:31:37]` **there's almost nothing to report**, the rule, **build with everything, ship with nothing**, but let's see the naive version first, because **almost everyone writes it once**, dockerfile.naive, the Golang image,

**译文**：**几乎没有东西可以泄露。** 规则是：**用一切东西构建，发布什么也不带。** 但先看天真的那一版，因为**几乎每个人都写过一次**：`dockerfile.naive`，golang 镜像……

那一版只有 5 行：**把所有东西拷进去、`go build`、跑它。能工作。** 代价是：wallet 需要的每个 module 都要下载并编译，**花很久，而且没有一样东西被缓存到下次**。

### 更糟的是"发送的上下文里有什么"

> `[12:32:34]` which we'll see, **there it is, the private key that signs every access token, baked into an image that might get pushed to a registry, and pulled by anyone with access to it**,

**译文**：我们马上就会看到。**在这儿——那把给每个 access token 签名的私钥，被烤进一个可能被推到 registry、然后被任何有权限的人拉下来的镜像里。**

> `[12:32:54]` **delete the file later, and it's still in that layer forever**, this is a real common way keys leak, the fix for both is a multi-stage build builds,

**译文**：**事后再删掉那个文件，它还是永远留在那一层里。** 这是一个真实存在的、很常见的密钥泄漏方式。这两个问题的修法是同一个：多阶段构建。

```
层的不可变性
  layer 1: COPY . .        ← secrets/auth_ed25519.pem 在这一层
  layer 2: RUN rm secrets/auth_ed25519.pem
           ↑ 删掉了，但 layer 1 还在
  镜像 = layer 1 + layer 2  → docker save 出来还能解出私钥
```

💡 这是全集**唯一一个真正的安全事件**，而且是演示出来的，不是假设的。两个后果值得记住：

1. **`docker history` 只显示层，不显示层里删掉了什么。** 这是"镜像层 append-only"的直接后果，也是为什么 `.dockerignore` 比 `rm` 重要一万倍。
2. **`COPY . .` 还把 `.git` 拷了进去**，而 `.git` 里有完整提交历史，包括曾经提交过的密钥。**这就是"密钥一旦进过 git，就必须轮换"的原因。**

⚠️ 所以正确的补救动作**不是**删镜像，是**轮换那把私钥**，再清理 registry 里的所有 tag。他做的（`docker rmi` + 删 `dockerfile.naive`）只解决了"本地和将来"，**已经推上去的副本删不掉**。

---

## 11. `.dockerignore`：白名单，不是黑名单

> `[12:34:21]` **then let in exactly what our build needs**, go.mod, and go.sum, cmd, db for the migrations, gen for the protobuf code, and internal, **anything we add later, like rebuild (a secret), stays out until we let it in**,

**译文**：**然后恰好放进构建需要的东西**：`go.mod`、`go.sum`、`cmd`、给迁移用的 `db`、给 protobuf 代码用的 `gen`、以及 `internal`。**以后加的任何东西——比如另一个 secret——都会留在外面，直到我们放它进来。**

```dockerignore
# Docker only gets what a build needs. An allowlist: anything we add later,
# like another secret, stays out until we let it in.
*
!go.mod
!go.sum
!cmd/
!db/
!gen/
!internal/
# Tests never go into an image, and editing one shouldn't rebuild it.
**/*_test.go
**/testdata/
```

💡 **白名单 vs 黑名单，差别在失败模式**：

| | 黑名单（`secrets/`、`.git/`、`bin/`） | **白名单（`*` + `!`）** |
|---|---|---|
| 新增一个敏感目录 | **忘了加 → 泄漏** | **默认被排除** |
| 失败模式 | 开放（fail open） | 关闭（fail closed） |
| 谁需要主动做事 | 每次加敏感文件的人 | 每次加**需要进镜像**的文件的人 |

💡 最后两行还有一个**构建性能**的理由：**改一个测试不应该触发镜像重建。** 这不是洁癖——一个测试文件改 60 次，就有 60 次无谓的 40 秒构建。

---

## 12. Dockerfile 逐段读

最终版只有 35 行，而且**每一段都有注释说明"为什么"**，这在 Dockerfile 里很少见。

```dockerfile
# syntax=docker/dockerfile:1
# One Dockerfile for all five services: docker build --build-arg SERVICE=wallet .

# Stage 1 builds, with the whole Go toolchain. None of it ships.
FROM golang:1.26.5-alpine AS build
WORKDIR /src

# Modules first, in a step of their own: it runs again only when go.mod or
# go.sum change. The cache mount keeps modules between builds, so even then,
# only the new ones are downloaded.
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download

# Then our code. The build cache mount means a rebuild compiles only the
# packages that changed. Static, with no paths from this machine, stripped of
# debug symbols, and stamped with its version.
COPY . .
ARG SERVICE
ARG VERSION=dev
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 go build -trimpath -ldflags="-s -w -X main.version=${VERSION}" \
    -o /out/service ./cmd/${SERVICE}

# Stage 2 is what ships: our binary, CA certificates, time zones, and a user
# who isn't root. No shell, no package manager.
FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/service /service
USER nonroot:nonroot
ENTRYPOINT ["/service"]

# Docker asks the binary itself: there's no curl in here. Every second while
# the service starts up, then every ten.
HEALTHCHECK --interval=10s --timeout=3s --start-period=30s --start-interval=1s \
    CMD ["/service", "-healthcheck"]
```

### `ARG` 的位置是最精细的一个细节

> `[12:35:14]` **they come after the copy and the download, because changing a build argument invalidates every step after it**, go.build has **two cache mounts, modules, and goes build cache**,

**译文**：**（这两个 ARG）放在 copy 和 download 之后，因为改一个 build argument 会让它之后的每一步都失效。** `go build` 有**两个 cache mount：modules 和 Go 的 build cache**。

```dockerfile
COPY go.mod go.sum ./
RUN go mod download          ← 这一层要能被复用
ARG SERVICE                  ← 放这里！改了它不影响上面
ARG VERSION=dev
COPY . .
RUN go build ...             ← 改 ARG 只影响这里
```

💡 如果 `ARG SERVICE` 写在 `FROM` 之后第一行，**每次换一个服务（`--build-arg SERVICE=auth`）都会让 `go mod download` 重跑一遍**。放在这里之后，五个服务共享同一层 module 缓存。

**Docker 的 layer cache 是"任何输入变了就失效"的——包括 ARG。所以 ARG 的位置就是"它应该影响多少层"的声明。**

### 三个构建 flag

> `[12:35:31]` **cgo enabled zero makes the binary fully static, so it needs no c library**, **trimpath** and **panics still print as stack trace**, and **dash x times the version into main.version like make run does**,

**译文**：**`CGO_ENABLED=0` 让二进制完全静态，所以它不需要任何 C 库。** `-trimpath`（去掉本机路径），**而 panic 仍然会打出栈**；`-X` 把版本号打进 `main.version`，和 `make run` 做的一样。

| flag | 作用 | 为什么重要 |
|---|---|---|
| `CGO_ENABLED=0` | 完全静态链接 | distroless/static **没有 libc**，动态链接的二进制根本跑不起来 |
| `-trimpath` | 去掉 `/home/andy/repos/...` | 构建路径不进二进制——**既省字节，也不泄漏目录结构** |
| `-s -w` | 去掉符号表和 DWARF | 体积减 25–30%，**但 panic 的栈还在**（栈来自 runtime 的 pclntab） |

⚠️ `-s -w` 之后 `dlv` 和部分 profiler 会变难用。他明确说了 "**panics still print a stack trace**"——这正是选择 `-s -w` 而不是更激进 strip 的理由。

### 第二阶段的三个决定

- **`FROM gcr.io/distroless/static-debian12:nonroot`**：静态 + Debian 12 + 非 root。这个镜像里只有 CA 证书、时区数据、`/etc/passwd`。
- **`USER nonroot:nonroot`**：base image 已经是 nonroot，**但写出来是给扫描器看的**。Trivy、Grype 这类工具读的是 Dockerfile 的 `USER` 指令，不是 base image 的默认值。
- **`HEALTHCHECK ... --start-interval=1s`**：Docker 25+ 才有的选项，启动期每秒探一次，快速变 healthy；之后每 10 秒。

```
0s ─────────── 30s ──────────────────────────►
   每 1s 探一次        每 10s 探一次
   （快速变 healthy）   （稳定后降频）
```

💡 没有 `--start-interval` 的话，一个 2 秒启动的服务要等 10 秒才被标记 healthy，而 compose 的 `depends_on: condition: service_healthy` 会白等 8 秒——**五个服务串起来就是 40 秒的启动延迟。**

### 尺寸对比（他现场量的）

> `[12:37:06]` **the naive wallet image, almost one and a half gigabytes**, the toolchain, plus our source, plus the module **same program, a 30th of the size, which also means faster pulls**,

**译文**：**天真的 wallet 镜像，将近 1.5 GB**——工具链、我们的源码、module 缓存。**同一个程序，三十分之一的大小，这还意味着更快的拉取。**

| 镜像 | 大小 | 里面有什么 |
|---|---|---|
| `golang:1.26.5-alpine`（构建用） | **360 MB** | 工具链、编译器、标准库源码 |
| naive（`dockerfile.naive`） | **~1.5 GB** | 上面全部 + 源码 + module cache + **私钥** |
| `distroless/static-debian12:nonroot` + 我们的二进制 | **约 1/30（≈50 MB）** | 二进制、CA 证书、时区、`/etc/passwd` |

💡 1.5 GB ÷ 30 ≈ **50 MB**，其中**我们的二进制占绝大部分**。**"三十分之一"的真正含义是：构建环境和运行时之间没有重叠。**

`docker history` 能验证这一点：**最新的那一层是我们的二进制（唯一的大层），其他一切来自 distroless，只有几百 KB 的 CA 证书。**

---

## 13. 没有 shell 的镜像：怎么调试

镜像里没有 shell，这是设计不是意外。**但你不能因此失去调试能力。** 他说了两条路：`distroless` 有一个 `debug` 变体，里面带 busybox，"可以临时切过去用一阵"；而在 Kubernetes 里：

> `[12:38:19]` **with busy box in it, that you can switch to for a while**, and in Kubernetes, **ephemeral debug containers attach a toolbox next to a running container, without changing its image at all**,

**译文**：**里面带 busybox，你可以临时切过去用一阵**。而在 Kubernetes 里，**ephemeral debug container 会在一个运行中的容器旁边挂一个工具箱，完全不改它的镜像**。

调试 distroless 的手段，按侵入性排序：

| 手段 | 需要什么 | 侵入性 | 用在哪 |
|---|---|---|---|
| `-healthcheck` flag | 代码里有一个 flag | **零** | 一直都在 |
| 日志 + metrics | 平台层 | 零 | 一直都在 |
| `ephemeral debug container` | K8s 1.23+ | 零（进程旁边另一个容器） | **EP23** |
| 换 `debug` 变体 base image | 重建镜像 | 高（那就不再是生产镜像） | 真的走投无路时 |

⚠️ "**临时切一下**"必须真的是临时的：一旦在 debug 镜像上跑过生产，那个镜像就有了 shell，也就有了攻击面。

还有一段值得记的：他演示了**不给任何配置启动镜像**，它拒绝了，并列出每一个必需的变量——**"good, that's our config package from episode 4, running inside the image"**。**EP04 的严格配置校验，在镜像里自动变成了"启动自检"。**

---

## 14. `staticcheck`：一个被写下来的分歧

lint 的选择他说得很直接：**`go vet` 是内置的；再往上两个流行选择——`golangci-lint`（跑几十个 linter）和 `staticcheck`（最好的单体）**，而 `golangci-lint` 反正也包含 `staticcheck`。他选后者，**作为 go tool**（Go 1.24 起），在整个仓库上 `go run` 它。

```go
// go.mod
tool honnef.co/go/tools/cmd/staticcheck
```

💡 **`tool` 指令**把 linter 变成了一个"依赖"，于是它享受依赖的一切待遇：

| 方式 | 问题 |
|---|---|
| `go install ...@latest` | **版本不固定**，CI 和本地可能不同 |
| `go run ...@v0.8.2` | 版本固定了，但**每次都要从网上下载** |
| **`tool` 指令** | 版本进 `go.mod` + `go.sum`，`go tool staticcheck` 直接用，和依赖一起校验 |

### 一条被拒绝的检查

> `[12:40:25]` and **it finds two things, s10.16, in two places**, we build a response struct field by field, and static check suggests a **type conversion** instead, because the fields happen to match,

**译文**：它找到两件事：**S1016，在两个地方**——我们逐字段构造一个 response struct，而 staticcheck 建议改用**类型转换**，因为字段恰好匹配。

> `[12:40:43]` **I disagree, and this is the kind of decision a team should write down**, or the code stops compiling, **our mapping is deliberate**, so static check.conf, **inherit the defaults**,

**译文**：**我不同意，而这是那种团队应该写下来的决定**，否则以后代码就不编译了。**我们的映射是故意的。** 所以 `staticcheck.conf`：**继承默认值**，

> `[12:41:01]` minus that one check, **with the reason next to it**, again, clean, **linters are opinions, and that's fine, as long as every disabled check comes with a reason**,

**译文**：减去那一条检查，**并把它理由写在旁边**。又一次，干净了。**linter 是意见，这没问题——只要每一条被关掉的检查都带着一个理由。**

```conf
# staticcheck's checks, minus one: S1016 wants userResponse(u) instead of a
# struct literal. A conversion ties our API's JSON to the domain type: the
# day User gets a field, the API's response type has to change with it.
checks = ["inherit", "-S1016"]
```

💡 S1016 建议把 `userResponse{ID: u.ID, Email: u.Email}` 换成 `userResponse(u)`（字段名和类型都一样就能转）。**为什么拒绝？** 因为**类型转换把两个类型焊死了**：`userResponse` 不再是"API 的形状"，而变成"`User` 的影子"。**`User` 加一个字段，API 的响应就自动多一个字段**——而 API 响应是一个**契约**，加字段应该是**有意识的决定**，不是数据库迁移的副作用。

这正好回到 EP08 的一条结论：**`userResponse` 是独立类型，而不是给 `authdb.User` 加 `json:"-"`**。**两次拒绝，同一个理由：API 的形状不该由内部类型决定。**

💡 "**every disabled check comes with a reason**" 应该贴在每个仓库的 `.golangci.yml` 顶上。**一个没有理由的 `//nolint` 是定时炸弹**：它会在三年后挡住一个真实的警告。

---

## 15. CI：五个 job，一条原则

流水线从第一项开始：**lint（`go vet` + `staticcheck` + `buf` lint/breaking）、单元测试、race detector 下的全量测试（`make test-race`，跑在 testcontainers 上）**。三个都过了之后是**五个镜像并行构建**，缓存在 GitHub 的 cache 里，**只在 main 上推到 GitHub 的容器 registry**；最后是上一集那个负载测试。

```
lint ──────┐
test ──────┼──► images (matrix × 5)   ← 只在 main 上 push
integration┘

test ──────────► loadtest
```

| job | 跑什么 | 超时 | 为什么独立 |
|---|---|---|---|
| `lint` | `go vet`、`go tool staticcheck`、`buf` | — | 最快失败，几秒 |
| `test` | `make test`（`-short`，无 Docker） | — | 秒级 |
| `integration` | `make test-race`（testcontainers） | **15 分钟** | 分钟级，最贵 |
| `images` | matrix × 5，build-push | — | 只在 main push |
| `loadtest` | `docker compose --profile app up --wait` + `make loadtest` | **20 分钟** | 端到端 |

💡 **`-short` 和 `-race` 分成两个 job 是务实的选择**：单元测试 5 秒，集成测试 3 分钟。合成一个的话，每个 PR 都要等 3 分钟才看到 lint 的错误。

### 三条"默认值不安全"的修正

> `[12:41:18]` ...the workflow, `.github/workflows/ci.yml`... **a new push to a pull request cancels the run that's still testing the old commit, but not on main**,

**译文**：……那个 workflow。**对 PR 的一次新 push 会取消那个还在测旧 commit 的运行，但在 main 上不这样**：

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}
```

> `[12:41:36]` **where every commit should get its images**, and permissions, **read the code, nothing else**, the default token can do much more, and **a compromised step could use all of it**,

**译文**：**因为在 main 上每个 commit 都应该拿到它的镜像**。还有 `permissions`：**读代码，别的什么都不给**。默认 token 能做的事多得多，而**一个被攻破的 step 能用上它的全部权限**。

```yaml
permissions:
  contents: read          # 顶层：默认只读
...
  images:
    permissions:
      contents: read
      packages: write     # 只有这一个 job 能写
```

第三条是 action 的 pin：**按 commit SHA，注释里写 tag**——因为 **tag 可以被移动，commit 不能**。Dependabot 负责提 PR 更新这些 SHA。

```yaml
# Actions are pinned to a commit: a tag can be moved, a commit can't.
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
- uses: actions/setup-go@b7ad1dad31e06c5925ef5d2fc7ad053ef454303e # v7.0.0
  with:
    go-version-file: go.mod # the version in go.mod, nothing else
```

💡 三条都是"默认值对你不够安全"的实例：

| 默认行为 | 风险 | 修正 |
|---|---|---|
| PR 上的旧 run 继续跑 | 白烧 CI 分钟，且**旧 commit 的镜像可能先到** | `cancel-in-progress` on PR |
| `GITHUB_TOKEN` 权限很大 | 一个被投毒的依赖/action 能推任意镜像 | **顶层 `contents: read`，逐 job 加** |
| `uses: foo@v1` | tag 可被移动 → **同一个 workflow 跑出不同代码** | **按 commit SHA pin** |

⚠️ 最后一条尤其重要：`@v1` 是**可变引用**。攻击者拿到 action 仓库权限后把 `v1` 指向恶意 commit，你下一次 CI 就跑他的代码，**而且带着你的 token**。

### 镜像 job 的三个细节

> `[12:43:29]` **the image is tagged with the commit to never just latest**, so we always know exactly what's cache, **one scope per service, with mod max, so the intermediate layers are cached too**,

**译文**：**镜像用 commit 打 tag，永远不是光一个 `latest`**，这样我们永远确切知道在跑的是什么。缓存：**每个服务一个 scope，用 `mode=max`，这样中间层也被缓存**。

```yaml
  images:
    needs: [lint, test, integration]
    strategy:
      matrix:
        service: [wallet, auth, transfer, notification, gateway]
    steps:
      - if: github.ref == 'refs/heads/main'
        uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
      - uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc # v7.4.0
        with:
          build-args: |
            SERVICE=${{ matrix.service }}
            VERSION=${{ github.sha }}
          tags: ghcr.io/${{ github.repository }}/${{ matrix.service }}:${{ github.sha }}
          push: ${{ github.ref == 'refs/heads/main' }}
          cache-from: type=gha,scope=${{ matrix.service }}
          cache-to: type=gha,mode=max,scope=${{ matrix.service }}
```

| 细节 | 如果做错 |
|---|---|
| `tags: ...:${{ github.sha }}` | 用 `latest` → **不知道生产跑的哪个 commit**，回滚也无从下手 |
| `scope=${{ matrix.service }}` | 五个服务共用一个 scope → **缓存互相覆盖**，每个都变慢 |
| `mode=max` | 默认 `mode=min` 只缓存最终层，**中间层（含 module 下载）每次都重来** |

> `[12:43:48]` including the module download, **cache mounts don't make it into that cache**, by the way, in ci I changed go dot mod downloads from scratch, **which on github's network takes seconds**,

**译文**：包括 module 下载。**顺便说一句：cache mount 不会进到那个缓存里。** 在 CI 里我没让 `go mod download` 从头跑——**在 GitHub 的网络上那只要几秒**。

💡 **这是全集最细的一个知识点**：

```
cache mount（--mount=type=cache）  →  只存在于构建机本地
registry cache（type=gha）         →  跨机器传输
```

**`mode=max` 导出的是"层"，而 cache mount 不是层，是一个挂载点。** 所以 `RUN --mount=type=cache go mod download` 这一层的**内容**不会进 registry cache，只有**指令的结果**（一个空层）进了。自托管 runner 上无所谓（cache mount 留着），GitHub 的临时 runner 上**每次都是凉的**。

**他接受了这个现实，而不是去跟缓存机制较劲**——因为在 GitHub 的网络上，下载只要几秒。

### `buf`：管的是服务之间的契约

`buf` 的 action 做 lint，并且在 PR 上**对着 base 分支检查 breaking change**。它和 `staticcheck` 的分工很干净：`staticcheck` 管 **Go 代码内部**，`buf breaking` 管**服务之间**。wallet 和 transfer 通过 gRPC 通信，**改了 `.proto` 的字段编号就是一次线上事故**。

### CI 必须能在本地复现

> `[12:42:30]` a timeout, **so a stack container can't burn an hour of run at time**, **ci runs the same make targets we do**, if it ever does something you can't run locally,

**译文**：一个超时，**这样一个卡住的容器不会烧掉一小时的运行时间**。**CI 跑的是我们跑的那些 make target**——如果它哪天做了你在本地做不到的事，

他接下去说：**调试 CI 就变成了推 commit、然后等。**

💡 **"run what the jobs run" 成立的前提是：CI 调的是 `make` target，不是内联的 shell。** 反例：CI 写 `go test -race -count=1 -p 4 ./...`，本地写 `go test ./...`——两者从某天起就不是一回事了，而没人知道是哪天。

---

## 16. compose：启动顺序不是依赖

compose 文件从"只有基础设施"扩到"加上五个服务"，而**顺序是有讲究的**：

> `[12:46:13]` but **be clear about what this is, depends on is a startup order, for one machine, Kubernetes has nothing like it**, services there must cope with each other coming and going,

**译文**：但**要说清楚这是什么：`depends_on` 是一个启动顺序，为了一台机器。Kubernetes 里没有这种东西。** 那里的服务必须能应付彼此随时来去。

他紧接着补了半句：**"随时，而 readiness 负责流量。"**

💡 **这是全集最重要的一句"别误会"**：

```
compose 的 depends_on:   "B 启动前 A 必须启动"   ← 一次性，有向，静态
Kubernetes:              "A 可能在任何时刻消失"   ← 持续，无向，动态
```

**所以 `depends_on` 写得再好也不能替代 readiness；反过来，readiness 做对了，`depends_on` 就只是"让本地启动别报一堆错"的便利。**

⚠️ 而且 `depends_on` 有个著名陷阱：**它只保证"启动"，不保证"可用"**——除了 `condition: service_healthy` 和 `service_completed_successfully` 这两种形式。**裸的 `depends_on: [postgres]` 会在 postgres 还没接受连接时就启动你的服务。**

启动链条是这样：postgres 和 NATS 先健康 → 每个服务的迁移作为一次性容器、必须成功退出 → wallet、auth、transfer 各自健康 → notification 最后（它消费 wallet 和 transfer 启动时创建的 stream）→ gateway 什么都不等。

### 三个锚点

> `[12:46:52]` **the app profile, so playing docker compose app still starts only the infrastructure**, a restart policy, and some hardening, **a read-only file system, no Linux capabilities, and no way to gain privileges**,

**译文**：**`app` profile，这样 `docker compose up` 仍然只启动基础设施**；一个 restart policy；以及一些加固：**只读文件系统、没有 Linux capabilities、没有办法获得新权限**。

```yaml
x-service: &service
  profiles: [app]
  restart: unless-stopped
  # Our binaries write nothing to disk, and need no Linux capabilities.
  read_only: true
  cap_drop: [ALL]
  security_opt: [no-new-privileges:true]

x-migrate: &migrate
  profiles: [app]
  command: ["-migrate"]
  depends_on:
    postgres: {condition: service_healthy}

x-env: &env
  APP_ENV: development
  LOG_FORMAT: json
  OTEL_EXPORTER_OTLP_ENDPOINT: http://jaeger:4318
```

💡 **`read_only: true` 能成立，是因为平台层早就遵守了一条纪律**：

| 服务 | 会写磁盘吗 |
|---|---|
| wallet / auth / transfer / notification | 只写 Postgres 和 NATS |
| gateway | 什么都不写 |
| 日志 | **stdout**（EP04 的 slog） |

**"只读文件系统"不是容器配置的功劳，是应用设计的功劳。** 一个往 `/tmp` 写缓存的服务，`read_only: true` 会让它崩——而修法不是改成可写，是**别写**。

💡 他还点明了 compose 的边界：**compose 会重启一个退出的容器，但它对一个不健康的容器什么都不做**——那是编排器的工作，是 Kubernetes 的 liveness probe。

### 迁移容器：同一个镜像，同一份环境，跑一次

```yaml
  wallet:
    <<: *service
    build: {context: ., args: {SERVICE: wallet, VERSION: "${VERSION:-dev}"}}
    image: payments/wallet
    environment: &wallet-env
      <<: *env
      WALLET_DATABASE_URL: postgres://payments:payments@postgres:5432/wallet?sslmode=disable
      WALLET_REDIS_URL: redis://redis:6379/0
      WALLET_NATS_URL: nats://nats:4222
      WALLET_AUTH_PUBLIC_KEY_FILE: /run/secrets/auth_public_key
    secrets: [auth_public_key]
    ports: ["8081:8081"]
    depends_on:
      wallet-migrate: {condition: service_completed_successfully}
      nats: {condition: service_healthy}

  wallet-migrate:
    <<: *migrate
    image: payments/wallet
    environment: *wallet-env
```

💡 "**同一个镜像、同一份环境，跑一次**" 极其重要：

| 如果迁移用另一个镜像 | 后果 |
|---|---|
| 迁移镜像版本可能和服务镜像不同 | **迁移了 schema，但服务代码是另一个版本** → "迁移成功了，服务起不来" |
| 要多构建、多推送、多扫描一个镜像 | 五份工作量 |

### 密钥：数据不是代码

```yaml
secrets:
  auth_private_key:
    file: secrets/auth_ed25519.pem
  auth_public_key:
    file: secrets/auth_ed25519.pub.pem
```

挂载到 `/run/secrets/` 下，**从来不拷进任何镜像**。而且 **auth 是唯一拿到私钥的服务，其他服务只需要公钥**（用来验令牌）。

💡 这是 §10 那个私钥事故的正式答案：

```
镜像里：      私钥 ✗（永远不进）
compose 里：  /run/secrets/auth_ed25519.pem  ← 挂载，只读，只有 auth 有
K8s 里：      Secret volume，同样的路径
```

**"密钥是数据，不是代码"** —— 数据由运行时注入，代码由镜像承载。混在一起，就是我们刚才看到的那个 1.5 GB 的灾难。

### 服务名就是 DNS，但 `depends_on` 有两种

`TRANSFER_WALLET_ADDR: dns:///wallet:9081` —— 三个斜杠是 gRPC 的 URI 语法（`scheme://authority/endpoint`，authority 为空）。**没有 `dns:///`，gRPC 会把 `wallet:9081` 当静态地址解析一次，DNS 变了也不重解析。**

> `[12:50:40]` and for **healthy wallet and transfer services, because their streams have to exist before it can consume them, that's a real dependency, without it, the first start fails**,

**译文**：还有**等 wallet 和 transfer 变健康，因为它们创建的 stream 必须先存在，notification 才能消费。这是一个真正的依赖：没有它，第一次启动就会失败。**

💡 **"a real dependency"** 是一个精确的措辞，和"启动顺序"要分开：

| 依赖类型 | 例子 | 用什么表达 |
|---|---|---|
| **启动顺序** | gateway 要在 NATS 之后 | `depends_on`（可有可无） |
| **真实依赖** | notification 要消费 wallet 建的 stream | `depends_on: service_healthy`（必须） |
| **运行时依赖** | 任何服务随时可能消失 | **readiness**（唯一正确的手段） |

而 `?js-enabled-only=true` 这个 NATS healthcheck 参数也是同一个道理：NATS 的 `/healthz` 默认只报"进程活着"，加上它才报 **JetStream 已启用**——**而服务需要的是 JetStream，不是"进程活着"。**

### 限流与负载测试的联动

gateway 的 `GATEWAY_IP_LIMIT` **默认 20**，CI 用环境变量抬高到 1000：

```yaml
- run: docker compose --profile app up -d --build --wait
  env:
    GATEWAY_IP_LIMIT: 1000 # k6 signs up fifty users, from one address
```

**限流按 IP 算，而 k6 从同一个 IP 注册 50 个用户**——这不是 bug，是测试环境的必然。修法不是关掉限流，是**抬高阈值并写清楚为什么**。

---

## 17. 最终演示：从镜像跑起来的系统

一条命令：`docker compose --profile app up -d --build --wait`。它**先构建镜像**（五个并行，同一个 BuildKit 缓存，所以 wallet 和 auth 是瞬间的），**然后等到一切健康**。结果是：**四个迁移以 0 退出，五个服务起来而且健康，没有人手动跑迁移，也没有任何东西在它需要的东西之前启动。**

迁移做了什么？**wallet 的库已经在版本 6（从之前就是了），所以它的迁移无事可做；auth 的从空到版本 2。** 日志是 JSON，带**服务名、版本号、和 schema 版本**。

💡 **四个迁移、两个结果，退出码都是 0**——这就是 §5.3 那个 `ErrNoChange` 翻译的实际价值。而日志里那个 **`schema_version`** 字段是另一个便宜的好设计：**一个服务的日志同时告诉你"代码版本"和"schema 版本"**，出问题时第一眼就能判断是不是迁移没跑。

### 资源数字：小服务为什么便宜

> `[12:53:05]` and what do they cost, **memory for each container, around 10 megabytes each, for a whole service**, off uses more, around 70, **at startup it hashes a dummy password**,

**译文**：它们要花多少资源？**每个容器的内存：大约 10 MB 一个，一整个服务。** auth 用得更多，**大约 70 MB——它在启动时哈希一个假密码**。

他补了原因：**这样未知用户失败所花的时间和真实用户一样长，而 argon2id 每次哈希要 64 MB——这是故意的。** 然后一句总结：**这样的数字，才是"很多小服务"负担得起的原因。**

| 服务 | 常驻内存 | 为什么 |
|---|---|---|
| wallet / transfer / notification / gateway | **~10 MB** | Go runtime + 连接池 |
| auth | **~70 MB** | **启动时的 `dummyHash`：argon2id 一次 64 MB** |

💡 这组数字回答了微服务最常见的反对意见："拆成五个服务，内存不是要五倍吗？" **答案：10 MB × 5 = 50 MB，而一个单体可能本来就要 200 MB。** 真正的成本不在内存，在**运维复杂度**（五个部署、五份配置、五条监控）。**这一集做的所有事，正是在付那个复杂度。**

⚠️ auth 那 70 MB 是"**故意的慢**"的代价：argon2id 64 MB/次，为了让**离线爆破的成本高**。这不是浪费，是安全预算。副作用是**auth 的副本数不能随便加**——每个副本都在启动时烧 64 MB。

### 一次转账穿过整个系统

REST client 只知道 gateway 的 8080。Alice 注册、登录、开钱包、存 50；Bob 注册、登录、开钱包；**Alice 付给 Bob 15**。

响应是 **202 accepted**：网关检查了令牌和限流，transfer 服务存下了转账，**saga 在后台跑**。结果是：对 Alice 的钱一个 hold、一次 capture 进 Bob 的钱包、两笔账本分录、两个经过 outbox 和 NATS 的事件——**全部在容器之间用名字通信**。然后 Mailpit 里两封邮件（Alice 的收据、Bob 的到账通知），由 notification 服务从 auth 查地址后发出。

💡 这一段是**整门课的"合龙"**：EP05 的钱包、EP06 的转账、EP07 的幂等、EP08 的令牌、EP11 的 outbox、EP12 的 saga、EP13 的邮件、EP14 的 trace——**全都还在，只是换了一个运行环境，业务代码一行没改。**

### 面板不再告诉你哪台机器

Prometheus 通过 compose 发布的端口抓服务，**和它以前抓进程完全一样，所以仪表盘一个改动都不需要**。延迟面板里，慢的几条线是注册和登录（argon2 故意的慢），**转账贴着接近零**；saga 跟得上 API，每个都跨三个容器。

> `[12:57:18]` **which machine anything runs on**, the services are just images now, **started by name, and connected by name**, moving them to Kubernetes, **changes the runtime, not the services**,

**译文**：**任何东西跑在哪台机器上。** 服务现在只是镜像，**按名字启动、按名字连接。把它们搬到 Kubernetes，改变的是运行时，不是服务。**

```
EP01–EP15：  代码里到处是 localhost:5432、localhost:4222
EP16：       postgres:5432、nats:4222、dns:///wallet:9081
              ↑ 名字，不是地址
```

💡 **"名字而不是地址"是能在编排器里跑起来的前提。** 而这不是这一集新写的代码——**是配置从 EP04 起就走环境变量，才让这次替换成为可能。**

k6 的结果：**几千笔转账、零失败、所有阈值通过，退出码 0**，中位数几毫秒——**甚至比 EP15（宿主机进程）还稍微好一点。容器没有让我们付出任何可测量的代价。**

---

## 18. 收尾：五张答卷

`--profile app down`，每个容器优雅停止，**卷保留，数据活到下次**。`git status` 里的东西：health 包和它的测试、`db` 里的迁移、`internal/platform/postgres/migrate.go`、`natsx.Connected`、五个 `main.go` 和它们的 config、gateway、Dockerfile 和 `.dockerignore`、`staticcheck.conf`、workflow、compose 文件、Makefile、`go.mod`（golang-migrate + staticcheck tool）。

> `[13:00:03]` **migrations first, health gated for the final demo**, whatever runs these images next, **they already answer every question it will ask**, next time, our payment system starts talking to the outside world,

**译文**：**迁移在前，用健康检查把关，为最终演示。接下来无论什么来跑这些镜像，它们已经能回答它会问的每一个问题。** 下一集，我们的支付系统开始对外部世界说话……

💡 "**they already answer every question it will ask**" 是这一集存在的理由，也是 K8s 那一集（EP23）的伏笔：

| 编排器会问 | 谁回答 | 什么时候做的 |
|---|---|---|
| 你还活着吗 | `/healthz` | 这一集 |
| 你能接流量吗 | `/readyz` | 这一集 |
| 你要关了，能让开吗 | SIGTERM → drain | 这一集 |
| 你的 schema 对吗 | `-migrate` + `schema_version` 日志 | 这一集 |
| 你是什么版本 | `-X main.version` | 这一集 |

**五张答卷，一次交齐。**

下一集（EP17）是出站 webhook：商户注册端点，我们投事件过去，用 HMAC 签名，挂了有重试和退避，**再加投递日志、重放端点，以及接收方那边的正确验签**。注意这些概念全是**已经有的东西换了个方向**：outbox（EP11）→ 出站投递；重试+退避（EP06）→ 投递重试；幂等键（EP07）→ 重放端点；签名（EP08）→ HMAC。

---

## 19. 转录失真对照表

这一集专有名词密度高，而 whisper 在技术名词上的错误率几乎 100%。**语义信转录，名词查代码。**

| 转录里的样子 | 实际是 | 出现处 | 判断依据 |
|---|---|---|---|
| `seek term` | **SIGTERM** | `[12:16:48]`、`[12:17:05]`、`[12:30:06]` | "the signal a deploy sends" |
| `off` / `off service` / `offs` | **auth** / auth 服务 / auth 的 | 全集 | 和 EP08 同一个系统性误听 |
| `no call` | **no curl** | `[12:19:25]`、`[12:59:09]` | "so the binary has to check itself" |
| `podgrace` | **postgres** | `[12:22:49]`、`[12:23:06]`、`[12:30:41]` | "swap postgres for pgx5" |
| `postgrass` | **postgres** | `[12:29:28]` | `docker compose top postgres` |
| `matrix` | **metrics** | `[12:28:01]`、`[12:28:19]` | "next to the metrics"，端口 9080 |
| `grp-shelf` | **`preStop` hook** | `[12:24:39]` | "in Kubernetes that one gets a name" |
| `GolAng migrate` / `Golang migrate` | **golang-migrate** | `[12:21:50]`、`[12:23:06]` | 库名 |
| `s10.16` | **S1016** | `[12:40:25]` | staticcheck 的检查编号 |
| `goloncy lint` | **golangci-lint** | `[12:39:48]`、`[12:40:06]` | 和 staticcheck 并列的那个 |
| `static check` | **staticcheck** | 全集 | 同一工具，两种写法混播 |
| `buff` / `buffs action` | **buf** / `buf-action` | `[12:42:12]`、`[12:44:26]` | protobuf 的 lint 工具 |
| `dependerbot` | **Dependabot** | `[12:33:11]`、`[12:41:54]` | GitHub 的依赖机器人 |
| `digest2` | **digest**（`@sha256:...`） | `[12:33:11]` | "pin the base images by digest" |
| `stand with diversion` | **stamped with its version** | `[12:59:28]` | 对应 `-X main.version` |
| `mech file` | **Makefile** | `[12:28:37]`、`[12:58:47]` | 有 `run-wallet` 目标 |
| `ergias-migrate` | **`ARGS=-migrate`** | `[12:28:54]` | "hand a service a flag from Makefile" |
| `wgit` | **wget** | `[12:48:21]` | NATS healthcheck |
| `Melpit` / `mail pit` | **Mailpit** | `[12:53:42]`、`[12:54:35]` | 本地收邮件的容器 |
| `Yaga` | **Jaeger** | `[12:47:46]` | trace 后端 |
| `readys` | **Redis** | `[12:48:55]`、`[12:50:57]` | gateway 的限流 |
| `unrestopped` | **`unless-stopped`** | `[12:47:11]` | `restart:` 的策略名 |
| `five-oh-three` / `5 or 3` | **503** | `[12:18:22]`、`[12:30:06]` | HTTP 状态码 |
| `ahemsimx` | **HMAC-SHA256** | `[13:00:22]` | EP17 的签名算法 |
| `healthtest.go` | **`health_test.go`** | `[12:19:25]` | 下划线被吞 |
| `NATS 6` | **natsx** | `[12:24:21]` | "doesn't need to know about the health package" |
| `root around what's busy` | **`route around` what's busy** | `[12:16:35]` | 和 "restart what's broken" 对仗 |
| `when the affair is completely different` | **when either fails** | `[12:15:49]` | `either` → `the affair` |
| `text 64 megabytes per hash` | **takes 64 MB per hash** | `[12:53:22]` | argon2id 的内存参数 |
| `a little tilly better` | **a little bit better** | `[12:57:54]` | 比较级 |
| `blip`（`[12:16:25]`） | 原文如此，未失真 | — | 少数全对的名词 |

💡 **用法**：读到一个不通顺的地方，先查表；查不到，就**去看代码**——这一集每一句关于代码的话，都能在 `internal/platform/health`、`internal/platform/postgres/migrate.go`、`Dockerfile`、`ci.yml`、`docker-compose.yml` 里找到对应物。

### 三处被转录切坏的句子

| 时间 | 转录的断法 | 补全后 |
|---|---|---|
| `[12:24:02]` | `...holds a postgres advisory lock, so even if check for whether a NATS connection is up right now,` | `...so even if every instance runs -migrate at once, only one does the work.`（后半句其实是下一句的开头，被拼进来了） |
| `[12:27:06]` | `...with NATS down, a transfer is still accepted, its saga still is different,` | `...its saga still runs; the events just wait in the outbox.`（`is different` 疑为 `still proceeds`） |
| `[12:41:54]` | `a commit can't depend about can keep this up to date for you,` | `a commit can't move, but a tag can. Dependabot can keep this up to date for you.` |

---

## 20. 这一集**没**做什么

**"没做"和"做了"同样重要**：

| 没做的事 | 后果 | 谁补 |
|---|---|---|
| **没有 TLS** | 网关到客户端是明文 | Ingress / 负载均衡器（EP23） |
| **镜像没有签名**（cosign / SLSA） | 无法证明"这个镜像是我构建的" | 课程没覆盖 |
| **CI 里没有镜像扫描**（trivy / scout） | 镜像的 CVE 没人看 | 生产必备，课程省略 |
| **没有 SBOM** | 出事后无法追溯依赖 | 同上 |
| **`depends_on` 的顺序只在 compose 有效** | 到 K8s 要重写 | EP23 |
| **没有启动预热** | 冷启动的第一个请求会慢 | startup probe / warm-up |
| **`gcr.io/distroless` 依赖 Google 的 registry** | 一个外部依赖 | 可用 chainguard 或自建 |

💡 第三、四行值得单独说：**"减小攻击面"不等于"没有已知漏洞"**。这一集的答案是"镜像里什么都没有"，那是**减小攻击面**；**扫描 CVE 和生成 SBOM 是另一件事**，两者互补，谁也不能替代谁。真实的流水线两样都要。

---

## 21. 我的补注

### ① `Probe` 每 10 秒查一次 `/readyz`，意味着每 10 秒 ping 一次数据库

```go
resp, err := client.Get("http://127.0.0.1:" + port + "/readyz")
```

`/readyz` 会跑**全部** check。所以 `HEALTHCHECK` 不是免费的：五个服务 × 每 10 秒 = **每 10 秒 5 次 `Ping`**。

对这个系统完全无所谓（`Ping` 是一次 `SELECT 1`）。**但如果某个 check 很贵**（比如查一个十亿行的表），**`HEALTHCHECK` 就变成了持续的背景负载**——每 10 秒一次，全年 315 万次。

**判据：readiness 的 check 必须是"便宜且幂等"的。** 这一集的 `pool.Ping` 和 `nc.IsConnected()` 都满足。

### ② `atomic.Bool` 而不是 `sync.Mutex`——差别在意图

`Drain` 写一次（进程生命周期内），`ready` 每 10 秒读一次。这个访问模式用 `atomic.Bool` 是教科书级的正确。用 `RWMutex` 也能工作，但每次 `/readyz` 都要加锁。

💡 更重要的是**它表达了意图**：**"这是一个标志，不是一个被保护的数据结构"**。`atomic.Bool` 的 API 只有 `Load` / `Store` / `Swap` / `CompareAndSwap`——**没有"取出来改一下再放回去"这个选项**，而这正是这里需要的语义。

**如果哪天有人想给 `Probes` 加"暂停检查 10 秒"的功能，他会发现 `atomic.Bool` 不够用——那是需求变了的信号，该重新设计，而不是换成 mutex 硬塞。**

### ③ `slices.Sorted` + `maps.Keys` 是"用了新标准库但很克制"

```go
for _, name := range slices.Sorted(maps.Keys(p.checks)) {
```

两个 Go 1.23 的 `iter.Seq` 组合。**没有这一行，`failed` 的顺序每次都不同，而测试里的字符串比较会随机失败。**

💡 作者没有引入 `golang.org/x/exp/maps`，也没有手写 `sort.Strings`，而是用了两个刚好够用的新函数。**标准库在这几年补上了这个缺口，他用得毫不犹豫。**

### ④ `HEALTHCHECK --start-period=30s` 是给谁的

服务启动只要几毫秒，为什么给 30 秒？**不是给服务，是给 `-healthcheck` 这个子进程。** `HEALTHCHECK` 的命令是 `["/service", "-healthcheck"]`，它自己也是一个进程，也要启动、也要解析配置（`health.Probe(cfg.HTTPAddr)` 需要 `cfg`，而 `cfg` 来自环境变量）。

```
30s 内：  启动期的失败不计入 retries（连续 3 次才 unhealthy）
30s 后：  failure 累加，3 次就 unhealthy
```

💡 配合 `--start-interval=1s`，**启动期最多探 30 次**。这个组合的真正作用是：**让"服务还在启动"和"服务坏了"在 Docker 眼里可区分**——这正是 K8s 的 startup probe 在做的事，Docker 用两个参数拼出来了。

### ⑤ 迁移容器没有 `read_only: true`，是故意的吗

`x-migrate` 只继承自己的字段（`profiles`、`command`、`depends_on`），**所以迁移容器是可写的**，而服务容器是只读的。

**这是合理的**：迁移容器一次性的、跑完就退出，**攻击窗口只有几秒**，加固收益接近于零；而"迁移因为只读文件系统失败"的代价是**整次发布卡住**。

**但它没有被写下来。** 如果是我，会在 `x-migrate` 上加一句注释：

```yaml
x-migrate: &migrate
  # Deliberately not read_only: a migration that can't write a temp file
  # blocks the whole deploy, and this container lives for seconds.
```

💡 这正是 §14 那条"每条被关掉的东西都要带理由"的另一个应用场景——**它不只适用于 linter。**

### ⑥ `buf breaking` 对着 base 分支，不是对着"生产在跑的版本"

对着 base 分支检查，回答的是"**这个 PR 相对它要合进去的分支**有没有 breaking change"——这正好是评审时想知道的。但它**不保证**"生产上跑的那个版本和 main 兼容"。

在一个多服务系统里，**"生产上跑的是哪个 proto"** 是一个真实问题（EP09 的 proto 是共享的，但各服务的部署时间不同）。**要保证这个，得对着最近的 tag 检查。** 这一集没有做这一层。

---

## 22. 自测题

1. liveness 和 readiness 失败后的**后果**分别是什么？为什么"后果不同"决定了"检查什么不同"？
2. 把数据库放进 liveness，故障时的**正反馈回路**是怎么形成的？为什么它比"服务直接挂掉"更糟？
3. 为什么 gateway 的 readiness **什么都不查**？如果它查 wallet，会发生什么？
4. 为什么 notification 的 readiness 查 NATS，而 transfer 的不查？（提示：输入 vs 输出）
5. 画出 SIGTERM 之后到进程退出之间的完整时序，说明为什么 `Drain` 必须在 `Shutdown` **之前**。
6. `DrainDelay` 如果从 `ShutdownTimeout` 里扣，实际排空时间是多少？为什么会有人这么写？
7. `-healthcheck` 为什么放在 logger 初始化之前？`-migrate` 为什么放在之后？
8. `health.Probe` 为什么查 `/readyz` 而不是 `/healthz`？查 `/healthz` 会怎样？
9. `fs.Sub` 失败时为什么可以 `panic`？什么情况下这个 `panic` 会变成 bug？
10. `ErrNoChange` 如果不被显式翻译成成功，会在 compose 里造成什么现象？
11. golang-migrate 的 advisory lock 保证了什么、**没有**保证什么？这和"10 个副本各跑一次 `-migrate`"的选择有什么关系？
12. naive Dockerfile 里的私钥，为什么 `rm` 之后还在？如果镜像已经推到 registry，正确的补救动作是什么？
13. `.dockerignore` 用白名单而不是黑名单，失败模式有什么不同？举一个"黑名单会漏、白名单不会"的例子。
14. `ARG SERVICE` 为什么必须放在 `RUN go mod download` **之后**？放前面会多花多少时间？
15. `CGO_ENABLED=0` 是**为了** distroless，还是 distroless **要求**它？两者是什么关系？
16. `-s -w` 之后 panic 为什么还能打出栈？栈信息来自哪里？
17. `mode=max` 和 cache mount 的区别是什么？为什么 cache mount 的内容进不了 registry cache？
18. 为什么 actions 要按 commit SHA pin，而不是 `@v1`？Dependabot 在这个方案里扮演什么角色？
19. `depends_on` 和 readiness 分别解决什么问题？为什么前者不能替代后者？
20. `GATEWAY_IP_LIMIT=1000` 为什么必须出现在 loadtest job 里？不设会发生什么？
21. 为什么迁移容器和服务容器用**同一个镜像**？如果用两个镜像，最坏的情况是什么？
22. `S1016` 被关掉的理由是什么？如果接受那条建议，`User` 加一个字段会发生什么？
23. 五个服务的常驻内存都是 ~10 MB，auth 是 ~70 MB。这个差异是浪费吗？为什么？
24. "the containers cost us nothing measurable" 排除了哪一类"容器很慢"的说法？
