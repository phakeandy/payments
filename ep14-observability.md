# EP14 讲义：Observability（让系统解释自己）

- **视频** `10:31:32 – 11:25:37`（54 分，part 1 收官）｜分支 `ep14` ｜ diff：`+889 / -72`（50 个文件）
- **转录** `media/ep14.txt`（209 句，6,411 词）
- 时间戳是视频绝对时间。边界取自 `tools/episodes.tsv`（转录首句 `10:31:33`，末句 `11:25:28`）

一句话：**前 13 集都在让钱正确地流动，这一集让系统能解释它为什么这样流动——而真正的难点不在埋点，在于"请求已经结束之后，上下文怎么继续走"。**

> 这是全课程第一集**不改任何业务逻辑**。50 个文件、889 行新增里，钱那条线一行都没动：既没有新的表结构（只加了两列 trace_context），也没有新的状态机。**它加的是"看"的能力。**

```
git diff --stat origin/ep13..origin/ep14
 50 files changed, 889 insertions(+), 72 deletions(-)
```

💡 那 `-72` 里最大的一笔是 `internal/platform/outbox/relay.go` 的发布会话被重写（`Publish` → `PublishMsg`，见 §21），其余全是"原地加几行"。**这一集的风险不在写错，在漏掉**——漏掉一处 `InfoContext`、漏掉一个 header、漏掉一次 `Carry`，系统不会报错，只会**安静地少一段树**。

---

## 0. 一条转账，五个服务，五个时钟

这一集从一个客服工单开始，而不是从一个技术问题开始。

> `[10:33:48]` now a customer writes in, **my transfer took ages, where do you look**, five services, five logs, five clocks, and **the request id we've carried since episode four stops dead at two hops**,

**译文**：现在一个客户写信进来：**"我的转账花了很久。"你去哪里看？** 五个服务、五份日志、五个时钟——而且**我们从 EP04 起一路带着的 request id，在两个跳上就断死了。**

> `[10:34:05]` **the saga and the outbox**, nothing connects the email that went out to the request that caused it, **grabbing five services logs at three in the morning isn't a plan**,

**译文**：**saga 和 outbox。** 没有任何东西把"发出去的那封邮件"和"引发它的那个请求"连起来。**凌晨三点去捞五个服务的日志，不是方案。**

### 为什么恰好是这两个跳

EP04 的 request id 是**跟着 HTTP header 走**的：`RequestID` 中间件从入站请求里读、没有就生成、`PropagateRequestID` 再传给 gRPC。它一路好用到 EP13，然后撞上两堵墙：

| 断点 | 谁断的 | 为什么 header 传不过去 |
|---|---|---|
| `POST /v1/transfers` 返回 **202** | EP12 的 saga | 响应已经发出去了，**saga 是在另一个 goroutine 里、从数据库行里被唤醒的**，此刻根本不存在一个"请求" |
| wallet 写 outbox → relay → NATS | EP11 的 outbox | 发布者是 **relay**，一个后台循环。它没有请求，只有一个 `seq` |

💡 注意这两处**恰好都是前几集为了"正确性"做的设计**：202 是为了不让钱等 saga，outbox 是为了不做双写。**可观测性的债，往往是正确性的利息。** 你为了正确而引入的异步，正好是可观测性最难跟上的地方。

💡 还有那个容易被忽略的第三种断裂：**五个时钟**。五个进程、五个容器，`time.Now()` 各不相同。所以你**不能靠日志时间戳把两行拼起来**——即便你知道要找哪两行。后面 §7 会说，trace 的树是靠 `parent span id` 建的，**不是靠时间**；时间只是画在树上的装饰。这就是为什么这棵树在时钟漂移下依然正确。

**这一集给出的答案只有一句**（出现两次，`10:54:50` 和 `11:22:53`）：**context 必须跟着 work 走**。而"work"在这两个断点上分别是一**行记录**和**一条消息**——于是 trace context 就存进那一行、塞进那条消息。

---

## 1. 转录失真对照表

这一集的转录是**全课程失真最严重的一集**，因为它满篇是 `Jaeger`、`otelhttp`、`span`、`traceparent` 这类专有名词，而 whisper 一个都不认识。**先看这张表再读引用，能省掉一半的困惑。**

| 转录里的样子 | 实际是 | 出现处（举例） |
|---|---|---|
| `off` / `off-service` / `off side` / `off's` | **`auth`** / auth 服务 | 全集（与 EP08 同一个系统性误听） |
| `jega` / `yaga` / `yiga` / `Jager` / `EAGR` | **Jaeger** | `10:35:40`、`10:37:26`、`10:41:03`、`10:44:45`、`11:22:53` |
| `1990` | **9090**（Prometheus UI） | `10:35:55`、`10:37:43`、`10:40:13` |
| `hotel HTTP` / `hotel gRPC` | **otelhttp** / **otelgrpc** | `10:43:26`、`10:47:47` |
| `spend` / `chard` | **span** / **child** | 全集 |
| `no up` / `no app` | **no-op** | `10:44:45`、`11:20:18`、`11:21:22` |
| `flash` / `flashed` | **flush** / flushed | `11:06:08`、`11:22:07` |
| `matrix` / `matrix label` | **metrics** / metric label | `11:02:14`、`11:01:13` |
| `O2 accepted` | **202 Accepted** | `10:33:01` |
| `Elastixure` | **Elasticsearch** | `10:37:26` |
| `Merpit` | **Mailpit**（EP13 起的收信容器） | `10:39:57` |
| `script interval` / `script every five seconds` | **scrape interval** / scrape | `10:38:28`、`11:13:12` |
| `called read, rate, errors, duration` | **RED**（rate / errors / duration） | `11:02:30` |
| `Ross SQL` | **raw SQL** | `10:53:18` |
| `unhuckiest users` | **unluckiest users** | `11:14:46` |
| `dispense flashed` | （"tracer provider flushed"，指 span 被刷出） | `11:16:52` |

⚠️ 三条**不能照抄转录、要按代码理解**的地方，我单独标出来：

1. **`1990` 是 9090。** 作者说 "its UI is on 1990"，而 `deploy/prometheus/prometheus.yml` 与 compose 里都是 `9090:9090`。whisper 把 "ninety-ninety" 听成了 "one-nine-nine-oh"。
2. **`off` 是 `auth`。** 和 EP08 完全一样的误听，`scripts/traffic.sh` 里那句 `curl "$api/v1/auth/register"` 可以验证。
3. **"only traces lower than 250 milliseconds"**（`11:17:55`）语义是反的：他在演示时把 Jaeger 的**最短时长过滤**设在 250ms，也就是**只看长于 250ms 的 trace**。按 `11:18:11` 的 "every one just over 300 milliseconds" 就能确认。

💡 这张表本身就是一堂课：**技术转录的失真谱是高度可预测的**——普通英文（"nobody drew this diagram"）几乎全对，专有名词几乎全错。所以读转录的正确姿势是：**语义信它，名词查代码。**

---

## 2. 三根支柱：三个问题，三种成本

> `[10:34:20]` that's the problem observability solves, observability rests on **three kinds of data**, **logs are events, one line each**, **metrics are numbers over time**, **traces follow one request's journey as a tree of spans**,

**译文**：这就是可观测性要解决的问题。可观测性建立在**三类数据**上：**日志是事件，一行一个**；**指标是随时间变化的数字**；**追踪把一次请求的旅程跟成一棵 span 树**。

> `[10:34:37]` they answer different questions, logs **what exactly happened here**, metrics **is something wrong and how badly**, traces **where did the time go and which hop failed**, and **they cost differently**,

**译文**：它们回答不同的问题：日志回答**"这里到底发生了什么"**；指标回答**"是不是出问题了，多严重"**；追踪回答**"时间花在哪了，哪一跳失败了"**。而且**它们的成本不一样**。

> `[10:34:52]` **logs and traces grow with traffic** which is why **traces get sampled**, metrics **cost the same for 10 requests or 10 million**, **a fixed number of time series**,

**译文**：**日志和追踪随流量线性增长**——所以**追踪要采样**；而指标**在 10 个请求和 1000 万个请求下花一样的钱**：**固定数量的时间序列**。

### 三者的账本

| | 日志（slog） | 指标（Prometheus） | 追踪（Jaeger） |
|---|---|---|---|
| 单位 | 一行 | 一个 label 组合 = 一条 series | 一个 span |
| 回答 | **这里发生了什么** | **是不是坏了，多严重** | **时间去哪了，哪一跳** |
| 成本随流量 | **线性** | **常数** | **线性 → 所以采样** |
| 能带 id 吗 | ✅ 什么都能带 | ❌ **绝对不能**（见 §23） | ✅ 可以（有采样兜底） |
| 谁在看 | 排查的人 | **值班的人** | 排查的人 |

> `[10:35:06]` ours, slog which we have, **plus trace id's on every line**, Prometheus and Grafana for metrics, open telemetry and Jaeger for traces, **a good rule of thumb, metrics tell you that something's wrong**,
> **译文**：我们这套：已有的 slog，**外加每一行都带 trace id**；Prometheus + Grafana 管指标；OpenTelemetry + Jaeger 管追踪。**一条很好用的经验法则：指标告诉你"出事了"**——
>
> `[10:35:23]` **traces tell you where, and logs tell you why**, and **a shared trace id gets you from one to the next**, here's the stack, our five services produce telemetry with the open telemetry SDK,

**译文**：**追踪告诉你"在哪"，日志告诉你"为什么"**，而**一个共享的 trace id 把你从一个带到下一个**。这是这套栈：五个服务用 OpenTelemetry SDK 生产遥测数据。

💡 记住这三句的**顺序**，它就是这个工作流的顺序：

```
metrics  →  that    出事了（p99 跳了、500 变多了、lag 涨了）
traces   →  where   在哪个服务、哪个 span、哪一跳
logs     →  why     那一行说了什么（靠 trace id 找回来）
```

**而把三者缝在一起的，只有一样东西：trace id。** 这也是本集最"便宜"的一个决定——它不新增任何基础设施，只是在每条日志上加两个字段（§13）。

---

## 3. 技术栈：push 的 trace，pull 的 metric

> `[10:35:40]` serve metrics on **slash metrics**, and log with slog, **traces are pushed to Jaeger over OTLP**, the open telemetry protocol, Jaeger stores them with a UI on port **16686**,

**译文**：指标在 **`/metrics`** 上暴露，日志走 slog；**追踪通过 OTLP（OpenTelemetry 协议）推给 Jaeger**，Jaeger 存下来，UI 在 **16686** 端口。

> `[10:36:11]` why this split, **open telemetry is a vendor neutral standard with SDKs in every language**, our code **only speaks OTLP**, so **Jaeger could become tempo, honeycomb, or datadog by changing one environment variable**,

**译文**：为什么这么分？**OpenTelemetry 是一个厂商中立的标准，每种语言都有 SDK**。我们的代码**只说 OTLP**，所以**只要改一个环境变量，Jaeger 就能换成 Tempo、Honeycomb 或 Datadog**。

> `[10:36:43]` and **the service that's down shows up as down, not as silence**,

**译文**：而且**一个挂掉的服务会显示为 down，而不是显示为"沉默"**。

```
                    ┌──────────── pull ─────────────┐
  service ──/metrics──▶ Prometheus ──▶ Grafana :3000
     │  （Prometheus 决定什么时候来抓）
     │
     └──OTLP push──▶ Jaeger :4317/:4318 ──▶ UI :16686
        （服务决定什么时候发）
```

💡 **push 和 pull 的差别不是风格，是"失败长什么样"**：

| 模型 | 服务挂了，你看到什么 |
|---|---|
| push（trace） | **没有数据**——和"没有流量"无法区分 |
| pull（metrics） | **`up == 0`**——一个明确的、免费的告警信号 |

这一条就能解释为什么两个协议不一样：**trace 是"事件"，天然是 push（有一件事发生，就发一条）；metric 是"状态"，天然是 pull（我想知道你现在是多少）。** Prometheus 的设计者把这个选择叫 "pull 让失败可见"，§6 会看到它的直接产物。

💡 还有一个不那么显眼的好处：**pull 让"谁来决定采样率"变得清楚**。Prometheus 每 5 秒来抓一次，抓多细是**运维参数**，代码不用改。而 trace 的采样率是**代码里的决定**（§10 的 `ratio`），因为它必须在 trace 开始的那一刻就定下来。**两种数据、两种控制点。**

---

## 4. 三个容器，四份文件

> `[10:37:26]` **it keeps traces in memory**, which is perfect for development, **restarted, and they're gone**, in production, Jaeger stores traces in **something like Elastixure, or Cassandra**, or you send them to a hosted backend,

**译文**：**它把 trace 存在内存里**，开发环境完美——**一重启就没了**。生产环境里 Jaeger 把 trace 存在**Elasticsearch、Cassandra 之类的地方**，或者你直接送去托管后端。

```yaml
  # docker-compose.yml（新增的三个服务）
  jaeger:
    image: jaegertracing/jaeger:2.22.0
    ports:
      - "4317:4317"      # OTLP over gRPC
      - "4318:4318"      # OTLP over HTTP ← 我们用的这个
      - "16686:16686"    # UI
  prometheus:
    image: prom/prometheus:v3.15.1
    volumes:
      - ./deploy/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
    ports:
      - "9090:9090"
    extra_hosts:
      - "host.docker.internal:host-gateway"
  grafana:
    image: grafana/grafana:13.2.6
    environment:
      GF_AUTH_ANONYMOUS_ENABLED: "true"
      GF_AUTH_ANONYMOUS_ORG_ROLE: Admin
      GF_AUTH_DISABLE_LOGIN_FORM: "true"
    volumes:
      - ./deploy/grafana/provisioning:/etc/grafana/provisioning:ro
      - ./deploy/grafana/dashboards:/var/lib/grafana/dashboards:ro
    ports:
      - "3000:3000"
```

💡 三个都是 **all-in-one 镜像**，三个都被 **pin 了版本**（`2.22.0` / `v3.15.1` / `13.2.6`）。这和 EP02 起就有的一条纪律一致：**开发环境里的每个组件都要可复现**。`jaeger:latest` 某天换了 UI，你的截图和文档全部过期。

💡 `extra_hosts: host.docker.internal:host-gateway` 这一行是**给 Linux 用的**。作者在 Docker Desktop（macOS）上不需要它，而我们在 Debian 上需要——**没有它，Prometheus 永远抓不到 `host.docker.internal:8081`，而报错只是一个 `context deadline exceeded`**。这是"抄配置要抄全"的典型：教程里没有的一行，往往正是你平台上需要的一行。

💡 注意这里的**拓扑故意不对称**：三个可观测性组件在 compose 里，**五个业务服务却在宿主机上跑**（`make run-wallet` 之类）。这是一个很好的开发取舍：

| 放哪里 | 好处 | 代价 |
|---|---|---|
| 业务服务在宿主机 | 改代码重启 0.3 秒，能直接 `dlv` | Prometheus 必须能访问宿主机（`host.docker.internal`） |
| 基础设施在 compose | 一条 `docker compose up -d` 就位 | 端口要记得开 |

---

## 5. 全部从文件来

> `[10:38:14]` and the dashboards themselves, **everything comes from files in the repo**, so **every developer gets the same dashboards**, and **the dashboard change gets reviewed like any other change**,

**译文**：还有 dashboard 本身——**一切都来自仓库里的文件**，所以**每个开发者拿到的是同一套 dashboard**，而且**dashboard 的改动会像其他改动一样被 code review**。

> `[10:38:43]` payments, with the target per service, and **the service label on each**, so **a query can say service equals wallet, instead of a port number**, the gateways metrics get **a port of their own**,

**译文**：一个 job 叫 `payments`，每个服务一个 target，**每个 target 上打 `service` label**，这样**查询里可以写 `service="wallet"`，而不是写端口号**。而网关的指标**有它自己的端口**。

```yaml
# deploy/prometheus/prometheus.yml
global:
  scrape_interval: 5s          # 演示要"活"；15–30s 更常见也更便宜

scrape_configs:
  - job_name: payments
    static_configs:
      - targets: ["host.docker.internal:9080"]
        labels: {service: gateway}      # ← 网关：自己的 metrics 端口
      - targets: ["host.docker.internal:8081"]
        labels: {service: wallet}
      - targets: ["host.docker.internal:8082"]
        labels: {service: auth}
      - targets: ["host.docker.internal:8083"]
        labels: {service: transfer}
      - targets: ["host.docker.internal:8084"]
        labels: {service: notification}
```

```yaml
# deploy/grafana/provisioning/datasources/datasources.yml
datasources:
  - name: Prometheus
    uid: prometheus            # ← 固定 UID：dashboard 里引用它
    type: prometheus
    url: http://prometheus:9090
    isDefault: true
  - name: Jaeger
    uid: jaeger
    type: jaeger
    url: http://jaeger:16686
```

💡 为什么 `service` label 比端口重要：**端口是部署细节，`service` 是语义**。如果 Grafana 的查询里写 `instance="host.docker.internal:8081"`，那么**换个端口、加个副本、搬到 k8s，全部面板一起坏**。而 `by (service)` 在任何一个环境里都成立。

**这和 EP08 的 `kid`、EP07 的 `fingerprint` 是同一个思路：在数据里放"稳定的标识"，而不是"这一次的地址"。**

💡 `uid: prometheus` / `uid: jaeger` 这个固定 UID 同样是给引用用的。Grafana 允许用名字引用数据源，但那会在重命名时静默失败——**而 dashboard JSON 里指向一个不存在的 uid，面板就直接空掉，不报错**。固定 UID 让"这个面板属于哪个数据源"变成一次编译期（其实是提交期）决定。

💡 那段 `docker would create a missing folder for us, but owned by root on Linux`（`10:39:43`）是一个真实的坑：**bind mount 一个不存在的目录，Docker 会替你建，但属主是 root**，然后 Grafana 容器（uid 472）写不进去，dashboard 永远空白。**这类问题不报错、只有"没东西"，正是这一集的主题：没有数据 ≠ 一切正常。**

---

## 6. 白拿的第一个信号：五个 target 全是 down

> `[10:40:31]` **it knows when a service it expects isn't answering, before the code**,

**译文**：**它知道一个它期望的服务没有应答——在写任何代码之前。**

```
Prometheus → Status → Targets
  gateway       down   connection refused
  wallet        down   connection refused
  auth          down   connection refused
  transfer      down   connection refused
  notification  down   connection refused
```

💡 这是全集最便宜的一课：**先在 Prometheus 里写下"应该有哪五个服务"，然后才去实现 `/metrics`。** 此刻五个 target 全是 `down`，而这**不是错误，是清单**——它把你脑子里的"我们的系统有五个服务"变成了一个可执行的断言。

**pull 模型免费送你的东西，清单如下：**

| 你免费得到 | 怎么来的 |
|---|---|
| 服务活着吗（`up`） | 抓不到就是 0 |
| 抓取本身的延迟/失败 | `scrape_duration_seconds`、`up` |
| 服务发现的结果 | `targets` 页 |
| **"谁该在这里"这份清单** | 就是那份 `static_configs` |

**push 模型一样都没有**：Jaeger 不知道"wallet 应该给我发 trace 但它没发"，因为在 Jaeger 眼里"没有 trace"和"wallet 没有流量"是同一件事。

---

## 7. trace 是什么：一棵 span 树，加一个 header

> `[10:40:47]` **a trace is one request journey made of spans**, one operation each, with a start and an end, **the gateway handling the request is one**, inside it **the transfer service handling its part**, and its insert, and the wallets hold with its queries, **every span carries the trace id**,

**译文**：**一条 trace 是一次请求的旅程，由 span 组成**，每个 span 是一次操作，有开始和结束。**网关处理这个请求是一个 span**；它里面是**transfer 服务处理自己那部分**，还有它的 insert；再里面是 wallet 的 hold 和它的那些查询。**每个 span 都带着同一个 trace id。**

> `[10:41:19]` **trace parent**, a w3c standard, **a version, the trace id, the id of the calling span, which becomes the parent, and flags, where one bit says this trace is sampled**,

**译文**：**`traceparent`**，一个 W3C 标准：**版本、trace id、调用方那个 span 的 id（它成为父 id）、以及 flags——其中一位表示"这条 trace 被采样了"**。

> `[10:41:35]` **that's propagation**, wherever a hop leaves a process, **we inject the context**, wherever the next one starts, **we extract it**, libraries do that for HTTP and gRPC, for our own hops,

**译文**：**这就是传播（propagation）**：每逢一跳离开一个进程，**我们把 context 注入（inject）**；每当下一个进程开始，**我们把它取出（extract）**。HTTP 和 gRPC 由库替我们做；至于我们自己的那些跳——

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             │  │                              │                │
             │  └ trace id（16 字节，整棵树共享） └ 父 span id（8 字节）└ flags: 01 = sampled
             └ version
```

| span 里有什么 | 谁给的 | 用途 |
|---|---|---|
| trace id | **root 生成**，之后只复制 | 把五个服务的记录缝在一起 |
| span id | 每个 span 自己生成 | 树上的一个节点 |
| **parent span id** | 从上游的 context 里取出 | **Jaeger 靠它重建整棵树** |
| 起止时间 | 本进程的时钟 | 时间轴、时长 |
| attributes | 代码 | `http.route`、`db.query.text`、`transfer.id` |
| flags | root 决定 | **sampled: 这一整条留不留** |

💡 注意那个 `00f067aa0ba902b7` —— 这不是随便编的十六进制。这正是 **W3C Trace Context 规范里的示例 trace id/span id**，而 `internal/platform/outbox/relay_test.go` 里用的常量是：

```go
TraceID:    trace.TraceID{0x4b, 0xf9, 0x2f, 0x35},
SpanID:     trace.SpanID{0x00, 0xf0, 0x67},
```

**同一条规范示例的前几个字节。** 顺带一个必须知道的细节：**全零的 trace id / span id 是"无效"的**，`IsValid()` 会返回 false——所以测试里必须给非零字节，否则 `Carry` 出来的 carrier 是空的，这个测试会变成"永远通过"的空测试。

💡 **"parent id 建树，而不是时间建树"** 这句话值得单独记。它带来两个后果：

1. **五个时钟不需要同步**。哪怕 wallet 的时钟比 gateway 慢 3 秒，树的结构依然正确（只是时间条画得难看）。
2. **异步跳是合法的**。saga 的 span 可以在请求结束 200ms 之后才开始——它仍是那棵树的子节点。**§17 整个设计都建立在这个性质上。**

---

## 8. 采样：一次决定，整棵树

> `[10:42:07]` **the gateway keeps one, the wallet drops its half**, **a parent based ratio decides once, at the root**, and **the sampled flag carries the decision downstream**, every service follows its parent,

**译文**：**网关留下了这一条，wallet 却把它那一半丢了。** 而**基于父级的比例采样只在根上决定一次**，**sampled 标志把决定带到下游**，每个服务都跟随它的父级。

> `[10:42:56]` otherwise **anyone could mark every request as sampled, and fill up our tracing bill**, free sets of modules, first the open telemetry SDK, and the OTLP exporter over HTTP,

**译文**：否则**任何人都能把每个请求标成"已采样"，然后把我们的追踪账单打满。**

### 两种采样，一张图

```
❌ 每个服务各自按比例采（错的）
   gateway  ──保留──▶ transfer ──丢──▶ ✗
   结果：半棵树。你看到 transfer 有个 300ms 的 span，但看不到它下面是哪条 SQL。

✅ parent-based（他选的）
   gateway: root → roll dice(1/10) → 决定 sampled
        │  traceparent ...-01
        ▼
   transfer: 我只跟随父级 → 01 → 保留
        │
        ▼
   wallet / outbox / NATS / notification ……全部保留
   结果：要么整棵，要么没有。
```

💡 这就是为什么他反复说 **"a trace is either whole, or not there at all"**。半棵树比没有树**更糟**：它会让你以为"wallet 什么都没做"，而实际上 wallet 做了，只是它那一半没被采。

> `[10:42:23]` **so a trace is either whole, or not there at all**, **tail sampling** is the fancy option, a collector holds every trace until it's complete, **then keeps all the slow ones and all the errors**,

**译文**：**所以一条 trace 要么完整，要么根本不存在。** **尾部采样（tail sampling）**是更高级的选项：一个 collector 把每条 trace 都留到完整，**然后留下所有慢的和所有出错的**。

💡 尾部采样听起来完美（"错误 100% 保留 + 正常流量 1%"），但它有三个代价，作者只说了第一个：

| 代价 | 后果 |
|---|---|
| **多一个服务**（collector） | 又一处要部署、要监控、要扩容 |
| **必须缓冲整条 trace** | 内存压力；一条 trace 可能跨几秒（我们的 saga 就是） |
| **要按 trace id 路由到同一个 collector 实例** | 否则一个实例看到头、另一个看到尾，"完整"永远不成立 |

**所以他的选择是诚实的**：开发环境 100%，生产 10%，在边缘决定。**代价是生产环境里 90% 的 5xx 没有 trace。** 这个代价在后面 §32 我会再算一次——因为它是这套设计里最值得知道的一处妥协。

---

## 9. 依赖：API / SDK / contrib

> `[10:43:11]` the API package or tail comes along with them, **that splits matters**, **libraries only depend on the API, which does nothing at all until an application installs an SDK**,

**译文**：API 包（`otel`）跟着一起来。**这个分层很重要**：**库只依赖 API，而 API 在应用装上 SDK 之前什么都不做。**

💡 这句话解释了一件后面会反复出现的事：**为什么在测试里 tracing 是"关"的，但 context 仍然流动**。

```
        ┌───────────── 你的库代码 ─────────────┐
        │  tracer.Start(ctx, ...)              │  ← 只调 API
        └───────────────┬──────────────────────┘
                        │
        ┌───────────────▼──────────────────────┐
        │  otel.GetTracerProvider()             │
        │  · 没装 SDK → no-op provider           │  ← span 是假的，几个纳秒
        │  · 装了 SDK → 真的 provider            │
        └───────────────────────────────────────┘
                        │
        ┌───────────────▼──────────────────────┐
        │  propagator（W3C）                    │  ← 这一层和 SDK 无关！
        └───────────────────────────────────────┘
```

**关键在最后一行：propagation 是独立于 SDK 的。** 即使没有 exporter、没有 Jaeger，`inject`/`extract` 依然把 `traceparent` 写进 header、读出来。**这就是为什么"关掉 tracing"不等于"断掉 trace"** —— 而这也正是 §33 那个测试能成立的前提。

> `[10:43:26]` **that's why instrumentation is cheap, and safe in tests**, second instrumentation from open telemetry's contrib repository, **hotel HTTP for net slash HTTP service and clients, and hotel gRPC for gRPC**,

**译文**：**这就是为什么埋点很便宜，而且在测试里也安全。** 第二组是来自 OpenTelemetry contrib 仓库的插桩：**`otelhttp`（用于 `net/http` 的服务端和客户端）和 `otelgrpc`（用于 gRPC）**。

| 模块 | 谁维护 | 我们用它做 |
|---|---|---|
| `go.opentelemetry.io/otel`（API） | OTel | 库代码只 import 它 |
| `.../otel/sdk` + `otlptracehttp` | OTel | **只有 `cmd/*` 和 telemetry 包** |
| `.../contrib/.../otelhttp` | OTel 官方 | HTTP 服务端中间件、代理 transport、HTTP client |
| `.../contrib/.../otelgrpc` | OTel 官方 | gRPC 服务端 stats handler、客户端 |
| `prometheus/client_golang/prometheus/promhttp` | Prometheus | `/metrics` handler |

💡 注意最后一行是**直接**用 Prometheus 客户端库，而不是走 OTel 的 Prometheus exporter。作者的理由（`10:36:28`）是"最成熟的方式"。这是一个**有意的分裂**：trace 走标准（因为要能换后端），metric 走原生（因为 Prometheus 的库就是最地道的 Prometheus）。

---

## 10. `telemetry.go`：没有 endpoint 也要装 propagator

> `[10:44:29]` **trace parent and trace state plus baggage** for key value pairs that travel with a request, **that's it even with tracing off**, so **a service that doesn't export still passes the context on**,

**译文**：**`traceparent`、`tracestate`，还有 baggage**（跟着请求旅行的键值对）。**就这些——而且即使 tracing 关着也做**，所以**一个不导出数据的服务，仍然会把 context 传下去**。

> `[10:45:30]` exactly as on the slide, **parent-based, with a ratio at the root**, **the provider batches spends, and exports them in the background**, so **a request never waits for yaga**,

**译文**：和幻灯片上完全一样：**parent-based，在根上用比例**。**provider 批量缓存 span，在后台导出**，所以**请求永远不会等 Jaeger**。

```go
// internal/platform/telemetry/telemetry.go
func Setup(ctx context.Context, o Options) (shutdown func(context.Context) error, err error) {
	// Trace context travels in the W3C headers, traceparent and tracestate,
	// and so does baggage. With tracing off, we still pass them on.
	otel.SetTextMapPropagator(propagation.NewCompositeTextMapPropagator(
		propagation.TraceContext{}, propagation.Baggage{},
	))
	if os.Getenv("OTEL_EXPORTER_OTLP_ENDPOINT") == "" {
		return func(context.Context) error { return nil }, nil   // ← 到这里就返回了
	}
	exporter, err := otlptracehttp.New(ctx)   // ← 自己也读那个标准变量
	...
	res := resource.NewWithAttributes(semconv.SchemaURL,
		semconv.ServiceName(o.Service),
		semconv.ServiceVersion(o.Version),
		semconv.DeploymentEnvironmentName(o.Env),
	)
	ratio := 1.0
	if o.Env == "production" {
		ratio = 0.1
	}
	provider := sdktrace.NewTracerProvider(
		sdktrace.WithBatcher(exporter),   // in the background, a batch at a time
		sdktrace.WithResource(res),
		sdktrace.WithSampler(sdktrace.ParentBased(sdktrace.TraceIDRatioBased(ratio))),
	)
	otel.SetTracerProvider(provider)
	return provider.Shutdown, nil
}
```

**六个决定，每个都值得一行注释：**

| # | 决定 | 理由 |
|---|---|---|
| 1 | **propagator 在 `if` 之前** | 关掉导出 ≠ 断掉传播（§9） |
| 2 | endpoint 从**标准环境变量**读 | `otlptracehttp.New` 自己读 `OTEL_EXPORTER_OTLP_ENDPOINT`，我们不需要再传一遍 |
| 3 | **没有 endpoint 就 no-op 返回** | 测试、CI、本地跑单个服务，都不需要 collector |
| 4 | **resource 手写，不让 SDK 探测** | 默认会塞 hostname、pid、进程命令行；"only what we choose ends up in our traces"（`10:45:16`） |
| 5 | **`ParentBased(TraceIDRatioBased)`** | 只在根上掷骰子，其余跟随父级 |
| 6 | **`WithBatcher`** | 请求不等导出；代价是崩溃会丢最后一批 → 所以 §26 要求**最后 flush** |

> `[10:44:45]` stays are no up, **a spend cost a few nanoseconds**, and **tests need no yaga**, otherwise the OTLP exporter, which reads that same standard variable itself, and **an error handler**,

**译文**：**span 是 no-op，一个 span 花几个纳秒**，而且**测试不需要 Jaeger**。否则（有 endpoint 时）才建 OTLP exporter——它自己会读那个标准变量。还有一个**错误处理器**……

💡 第 4 条那个"手写 resource"值得多想一秒：OTel 的默认 resource 里包含 `host.name`、`process.pid`、`process.command_line`。**`process.command_line` 里可能有 DSN、key 路径、feature flag。** 这些都是"你不觉得自己在泄露、但确实在泄露"的东西。**和 EP08 只打 `kid` 不打私钥是同一条纪律。**

💡 第 6 条那个 batcher 有一个必须配对的义务：**进程退出前必须 flush**。批处理 = 有一批 span 还没发出去。`os.Exit` 或者崩溃会丢掉它们——而"服务为什么会退出"恰恰是那批 span 最有价值的时候。**§26 的 shutdown 顺序就是为它服务的。**

> `[10:45:01]` **so a failed export becomes a warning in our own logs**, the resource **what every spend says about where it came from**, the services name, its version, and the environment,

**译文**：**所以一次失败的导出，会变成我们自己日志里的一条 warning。** 而 resource 是**每个 span 都带着的"我来自哪"**：服务名、版本、环境。

💡 一行细节：`otel.SetErrorHandler(...)` 把 SDK 的**内部错误**（导出失败、队列满）导进我们自己的 slog。**没有这一行，导出失败是完全静默的**——你会盯着空荡荡的 Jaeger，以为是采样率的问题，其实是网络不通。**这又是一个"没有数据 ≠ 一切正常"的实例。**

---

## 11. `carry.go`：三个函数，异步跳的全部秘密

> `[10:46:17]` **the next spend we start becomes a child of the spend that wrote it**, save, **these three functions are the whole trick for the async hops**, as we'll see,

**译文**：**我们接下来启动的那个 span，就成了写下它的那个 span 的子节点。** 保存。**这三个函数就是异步跳的全部诀窍**，后面会看到。

> `[10:46:32]` **a map of strings is the most portable shape a trace context can take**, **it fits in a JSON column, a message header, or a job's metadata**, and **any open telemetry SDK**,

**译文**：**一个字符串 map 是 trace context 能有的最便携的形状**：**它塞得进一个 JSON 列、一个消息 header、或者一个任务的 metadata**，而且**任何语言的 OpenTelemetry SDK**……

```go
// internal/platform/telemetry/carry.go
// Carry returns ctx's trace context as a map, to keep with work that goes on
// later, like a row in the outbox. Extract continues the trace from it.
func Carry(ctx context.Context) propagation.MapCarrier {
	c := propagation.MapCarrier{}
	otel.GetTextMapPropagator().Inject(ctx, c)
	return c
}

// Inject writes ctx's trace context into c, like a message's headers.
func Inject(ctx context.Context, c propagation.TextMapCarrier) {
	otel.GetTextMapPropagator().Inject(ctx, c)
}

// Extract returns ctx, with the trace context in c: the next span we start
// is a child of the span that wrote it.
func Extract(ctx context.Context, c propagation.TextMapCarrier) context.Context {
	return otel.GetTextMapPropagator().Extract(ctx, c)
}
```

💡 这就是全集的中心思想，用一个 27 行的文件说完了：**`Carry` 把 context 变成数据；`Extract` 把数据变回 context。** 两个方向都只经过 **propagator**，不经过 SDK。

于是"异步"这件事在概念上消失了：**写一行 = `Carry`；读一行 = `Extract`**。

```
   请求（有 span）
        │ Carry(ctx)
        ▼
   ┌────────────────┐
   │ outbox 行       │  trace_context = {"traceparent": "...", ...}
   └────────────────┘
        │ （事务提交。此刻进程可以死了。）
        │  Extract(row.TraceContext)
        ▼
   relay 的 publish span  ← 它是"写这行的人"的子节点
        │ Inject(msg.Header)
        ▼
   ┌────────────────┐
   │ NATS 消息       │  header: traceparent: ...
   └────────────────┘
        │ Extract(msg.Headers())
        ▼
   notification 的 process span  ← 同一条 trace 的下一层
```

💡 `Carry` 返回的是 `propagation.MapCarrier`（`map[string]string`），**这正是它能变成 JSON、能变成 header、能变成任务 metadata 的原因**。作者特意强调"任何语言的 SDK 都能读回来"——这意味着**将来你的 outbox 消费者可以是 Python 写的**，它照样能接上这条 trace。**这是"用标准形状"而不是"用方便的形状"的价值。**

💡 注意 `Inject` 和 `Carry` 的实现是同一行：`Inject(ctx, c)`。**`Carry` 就是"新建一个空 map 然后 Inject 进去"。** 三个函数里有两个是薄封装——但它们的**名字**是设计的一部分：读代码的人看到 `Carry` 就知道"这东西要存起来"，看到 `Inject` 就知道"这是往一个已存在的载体里写"。

---

## 12. `observe.go`：一个 histogram，三种指标

> `[10:47:18]` the method, the root, and the status code, **why a histogram and not a summary**, **a summary computes percentiles inside each process, and percentiles don't adapt across instances**,

**译文**：method、route、status code。**为什么用 histogram 而不用 summary？** **summary 在每个进程内部算分位数，而分位数不能跨实例合并。**

> `[10:48:31]` **but our maxes match the route deep inside, on copies of the request**, so once the handler returns, **we read the slot, the spend gets its name**, like get slash v1 slash wallet slash id,

**译文**：**但我们的 mux 是在很深处、在请求的副本上匹配 route 的。** 所以等 handler 返回之后，**我们读那个槽，span 就有了名字**，比如 `GET /v1/wallets/{id}`。

```go
// internal/platform/httpx/observe.go
var requestDuration = promauto.NewHistogramVec(prometheus.HistogramOpts{
	Name: "http_request_duration_seconds",
	// A millisecond to ten seconds: every timeout we have is shorter.
	Buckets: []float64{.001, .0025, .005, .01, .025, .05, .1, .25, .5, 1, 2.5, 5, 10},
}, []string{"method", "route", "code"})

func Observe(opts ...otelhttp.Option) Middleware {
	opts = append(opts, otelhttp.WithFilter(func(r *http.Request) bool { return !quiet(r) }))
	traced := otelhttp.NewMiddleware("http", opts...)
	return func(next http.Handler) http.Handler {
		return traced(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			if quiet(r) {
				next.ServeHTTP(w, r)
				return
			}
			start := time.Now()
			route := new(string)                    // ← 空槽
			rec := &statusRecorder{ResponseWriter: w}
			next.ServeHTTP(rec, r.WithContext(context.WithValue(r.Context(), routeKey{}, route)))

			// Label by route, never by path: /v1/wallets/{id} is one series,
			// while every wallet ID would be a series of its own.
			if *route == "" {
				*route = "unmatched"
			}
			span := trace.SpanFromContext(r.Context())
			span.SetName(r.Method + " " + *route)
			span.SetAttributes(attribute.String("http.route", *route))
			requestDuration.WithLabelValues(r.Method, *route, strconv.Itoa(rec.status)).
				Observe(time.Since(start).Seconds())
		}))
	}
}
```

### 为什么 histogram 而不是 summary

这条区分是**分布式系统里的算术问题**，不是风格问题：

```
summary 的 p99：每个实例各算一个 p99，然后呢？
   gateway-1 的 p99 = 40ms
   gateway-2 的 p99 = 60ms
   合起来是多少？  ← 没有办法算。p99 不可加。

histogram 的桶：每个实例上报"落在每个桶里的次数"
   {0.025: 900, 0.05: 95, 0.1: 5}
   加起来？        ← 直接相加。
   然后由 Prometheus 在查询时算 p99。
```

有了 `sum by (le) (rate(..._bucket[1m]))`，**Prometheus 就能对"N 个实例、最近一分钟"的全部请求算一个真正的 p99**。这就是为什么 `prometheus/client_golang` 的 `HistogramVec` 是**默认选择**，而 summary 只在"单实例、不需要聚合"的场景下才用。

💡 顺便解释那个 bucket 边界为什么从 **1ms 到 10s**：他说 "because every timeout we have is shorter than that"。回顾一下我们设过的超时：gRPC 到 wallet 有 deadline、网关到上游有 `ResponseHeaderTimeout: 10s`、DB 有 `ConnectTimeout: 5s`。**10 秒之上的请求已经不存在了**（它们变成了错误）。桶的上界跟超时对齐，**是一个可以推导出来的数字，不是拍出来的**。

### 三个指标，一个 histogram

| RED 指标 | 从哪来 | PromQL |
|---|---|---|
| **R**ate | `_count` | `sum by (service) (rate(http_request_duration_seconds_count[1m]))` |
| **E**rrors | `code` label | `..._count{code=~"5.."}` |
| **D**uration | `_bucket` | `histogram_quantile(0.99, sum by (le, route) (rate(..._bucket[1m])))` |

💡 **一个 histogram 同时提供了 RED 三个数**，这就是为什么它的名字叫 `requestDuration` 而注释写着 "holds all three RED metrics"。**如果只用一个 counter + 一个 gauge，你会需要三个指标、三次 `WithLabelValues`、三处可能写错的 label。** 用一个数据结构同时喂三个问题，是这一集里最"省"的一个设计。

### 那个 `route := new(string)` 的槽

这是全集最巧妙的一处，也是最容易看不懂的一处。问题很具体：

> **span 的名字和 metric 的 label 都需要 route，但 route 只有等 handler 返回之后才知道。**

因为 `http.ServeMux` 在 Go 1.22 之后才把匹配到的 pattern 写进 `r.Pattern`，而**中间件看到的 `r` 是它自己的那一份副本**——handler 里的 `r` 是另一个 `*http.Request`（`r.WithContext` 产生的新副本）。

所以做法是：**先放一个空槽进 context（`*string`），再让 handler 把它填上。**

```go
route := new(string)                                              // ① 分配槽
ctx := context.WithValue(r.Context(), routeKey{}, route)          // ② 放进 context
next.ServeHTTP(rec, r.WithContext(ctx))                           // ③ handler 跑
// ...
route, _ := r.Context().Value(routeKey{}).(*string)               // ④ 读回同一个指针
*route = r.Pattern[i:]                                            // ⑤ Routes 填的
```

**指针是关键**：`*string` 是共享的，`string` 不是。如果放一个 `string` 进去，`Routes` 里改的只是它自己的副本。

```go
// Routes wraps a ServeMux, and tells Observe which pattern matched.
func Routes(mux *http.ServeMux) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		mux.ServeHTTP(w, r) // which sets r.Pattern
		route, ok := r.Context().Value(routeKey{}).(*string)
		if i := strings.Index(r.Pattern, "/"); ok && *route == "" && i >= 0 {
			*route = r.Pattern[i:] // without the method
		}
	})
}
```

💡 `*route == ""` 那个判断就是 "**the innermost one fills the slot first, and wins**"（`10:49:06`）。因为一个请求可能经过**两个 mux**：外层 `mux` 的 pattern 是 `/v1/`，内层（`verifier.Require(httpx.Routes(api))` 里那个 `api`）才是 `GET /v1/wallets/{id}`。**内层先返回、先填；外层看到槽已满，就不填。** 这就得到了最长、最精确的 route。

💡 那个 `strings.Index(r.Pattern, "/")` 是把 method 切掉：`"GET /v1/wallets/{id}"` → `"/v1/wallets/{id}"`。**为什么要切？** 因为 method 已经是单独的 label 了——不切的话，`method="GET"` 和 `route="GET /v1/wallets/{id}"` 里都有 GET，冗余，而且 span 名会变成 `GET GET /v1/wallets/{id}`。

### `quiet()`：被排除的那三个路径

`quiet(r)` 就是一个 switch：`/healthz`、`/readyz`、`/metrics` 返回 true，其余 false。`Observe` 和 `AccessLog` 都在最前面 `if quiet(r)` 里提前返回。

> `[10:49:06]` ...and quiet, **Prometheus will call every service every five seconds, and load balancers for health checks, traced and logged**,

**译文**：……然后是 quiet。**Prometheus 每五秒会敲每个服务一次，负载均衡器还要做健康检查——如果这些都被追踪、被记录**……

> `[10:49:20]` **they drown out the real traffic**, save, **the access log skips quiet requests too**, in middleware dot go, and **notice where observe has to sit, outermost, the access log runs inside it**,

**译文**：**它们会把真实流量淹掉。** 保存。**access log 也跳过 quiet 请求**（在 `middleware.go` 里）。注意 **`Observe` 必须坐在最外层，access log 跑在它里面**。

💡 算一下这个数字：5 个服务 × 每 5 秒 = **每秒 1 条 scrape**，再加 5 个 `/healthz`（假设 5 秒一次）= 每秒 2 条。而演示里 `traffic.sh` 是**每 2 秒一个请求**。**噪音是信号的 4 倍。** 如果不排除，你的 p99 面板上有一半是 Prometheus 自己。

💡 但 `quiet` 有一个诚实的副作用：**你观测不到"观测本身"**。Prometheus 抓不动了，只会在 Prometheus 的 `up` 里体现。这是可接受的——**但要知道它是盲区**。

---

## 13. 日志：`trace_id` 不是 request id 的替代

> `[10:49:54]` **if the context holds a valid spend, add the trace id and the spend id**, **the import is typed, because there's more than one package called trace**, **every line logged with a context now names its trace**,

**译文**：**如果 context 里有一个有效的 span，就加上 trace id 和 span id。** **import 要写别名，因为不止一个包叫 trace。** **现在每一行带 context 的日志都指明了它属于哪条 trace。**

```go
// internal/platform/logging/context.go
func (h contextHandler) Handle(ctx context.Context, r slog.Record) error {
	if attrs, ok := ctx.Value(attrsKey{}).([]slog.Attr); ok {
		r.AddAttrs(attrs...)
	}
	// The trace this line belongs to: search for its ID in Jaeger, or in the
	// logs of every service.
	if sc := trace.SpanContextFromContext(ctx); sc.IsValid() {
		r.AddAttrs(slog.String("trace_id", sc.TraceID().String()),
			slog.String("span_id", sc.SpanID().String()))
	}
	return h.Handler.Handle(ctx, r)
}
```

💡 这 6 行是**全集投入产出比最高的改动**。它没有任何调用方需要改——EP04 的 `contextHandler` 早就把"每行日志自动带 context 里的属性"这条路铺好了，现在只是**多加两个属性**。

这就是 EP04 建平台层的第四次收利息：

| EP04 建的 | EP08 用它加 | EP14 用它加 |
|---|---|---|
| `logging.With(ctx, attrs...)` + `contextHandler` | `user_id` | **`trace_id`、`span_id`** |

**"我该在每行日志里手写什么"这个问题，答案永远是不手写。**

### 为什么 request id 还要留着

> `[10:49:54]` ...**request ids stay, client see those in a response header**, save, gRPC in gRPCX, hotel gRPC works as a stats handler, rather than an interceptor, **it sees every rpc from the very start**,

**译文**：……**request id 留着，客户端在响应头里看得到它。** 保存。gRPC 那边在 `grpcx`：**`otelgrpc` 是以 stats handler 的方式工作的，而不是 interceptor**，**它从最开始就能看到每一个 RPC**。

| | request id | trace id |
|---|---|---|
| 谁看见 | **客户端**（响应头 `X-Request-ID`）+ 我们 | **只有我们** |
| 生命周期 | 一次 HTTP 请求 | **整条链路，含异步** |
| 谁生成 | 客户端可带、否则我们生成 | **只由我们决定**（见 §15） |
| 用途 | **工单对账**："把你响应头里那串给我" | 排查：贴进 Jaeger |
| 能替换对方吗 | ❌ | ❌ |

💡 **两个 id 同时存在不是冗余，是两个受众**——和 EP08 §8 那个 `fmt.Errorf("%w: %w", ErrInvalidToken, err)` 完全同一个模式：**同一个事件，两种信息量，给两拨人。**

- 客户端拿到 `X-Request-ID`，能在工单里说"这次请求"。
- 我们拿到 `trace_id`，能一次看到这次请求经过的五个服务。

**如果只用 trace id：** 客户没法报，因为你不能让他拿到内部 trace 结构。
**如果只用 request id：** 你没法跨异步跳，因为它断在 saga 和 outbox（§0）。

---

## 14. gRPC：为什么是 stats handler 而不是 interceptor

> `[10:50:30]` **before any interceptor runs, so our logging and request id interceptors all see the spend**, **one option on the server**, save, **one on the client**, in wallet client,

**译文**：**在任何 interceptor 跑之前**——所以**我们自己的日志和 request id 拦截器都能看到这个 span。** **服务端加一个选项**，保存，**客户端加一个**，在 `walletclient` 里。

```go
// internal/platform/grpcx/interceptors.go
// The stats handler traces every RPC, and runs before any interceptor, so
// they all see the span.
return grpc.NewServer(
	grpc.StatsHandler(otelgrpc.NewServerHandler()),
	grpc.ChainUnaryInterceptor(chain...),
)
```

```go
// internal/wallet/walletclient/client.go
grpc.WithStatsHandler(otelgrpc.NewClientHandler()), // a span per call, and the context
```

💡 这个选择有一个精确的理由，值得画出来：

```
gRPC 服务端一次 RPC 的生命周期：

  收到 transport 帧
        │
        ├── StatsHandler 的 TagRPC  ← 这里生出 span，写进 ctx
        │
        ├── interceptor 链：RequestID → Log → Recover → Errors
        │        ↑ 它们拿到的 ctx 里已经有 span 了
        │
        ├── handler
        │
        └── StatsHandler 的 HandleRPC（End）← span 在这里结束
```

**interceptor 只是链上的一环，它看不到"链建立之前"和"链结束之后"。** StatsHandler 包住整个 RPC 生命周期，所以**它能给出准确的时长，也能让排在它后面的所有 interceptor 都拿到 span**。这和 §12 的 `Observe` 必须是"最外层中间件"是**同一个约束的不同实现**。

💡 另一件事被这句话顺带说了：**客户端只改一处，两个调用方同时受益**。`walletclient.New` 同时被 **transfer 服务**和**网关**使用（一个走 gRPC 做 hold/capture，一个走 gRPC 查余额）。所以 `11:xx` 那句 "so they both get it for free" 是真的免费——**这是 EP09 把 gRPC 客户端封装成一个包的直接红利。**

---

## 15. 网关：边缘上"只链接，不续接"

> `[10:51:35]` **never apparent**, **nobody outside decides what we sample, or attaches our traces to theirs**, save, and vet what we've changed so far, **every service talks to Postgres, and that's where the time often goes**,

**译文**：**而绝不是"父子"关系**。**外面没有人能决定我们采样什么，也没人能把他们的 trace 接到我们的树上。** 保存，然后 vet 一下我们到目前为止改的东西。**每个服务都要跟 Postgres 说话，而时间往往就花在那儿。**

```go
// internal/gateway/gateway.go
// Observe goes first. We face the internet, so a client's trace context
// is only linked, never continued: nobody outside decides what we sample.
edge := otelhttp.WithPublicEndpointFn(func(*http.Request) bool { return true })
return httpx.Chain(httpx.Routes(mux),
	httpx.Observe(edge),
	...
```

💡 这一行是本集**唯一一个安全决定**，而它藏在一个看起来纯技术的选项里。两种做法的区别：

```
❌ 续接（ChildOf）——默认行为
   客户端发 traceparent: 00-<他们的 trace>-<他们的 span>-01（sampled!）
        │
        ▼
   我们的 gateway span 变成他们的子节点
   · 采样标志 = 01 → 我们 100% 采这条
   · 我们的树挂到他们的树上 → 拓扑泄露给他们
   · 他们可以永久污染我们的一条 trace id

✅ 链接（SpanLink）——WithPublicEndpointFn
   客户端发什么都一样：
   · 我们开一条新 trace（自己的 trace id）
   · 他们的 context 记成一条 link（"相关"，不是"上游"）
   · sampled 由我们的 ratio 决定
```

**"续接"听起来更"正确"（毕竟它真的是一次请求），但它把三个开关交给了外部：采样率、trace id、树的结构。** 这三个都是**成本和安全**问题，不是"追踪完整性"问题。

💡 顺带一个很实际的攻击：如果续接，攻击者只要发一个 `traceparent: 00-<x>-<y>-01` 的循环请求，就能让你的 tracing 后端**按全量采样计费**。这一集里唯一提到"账单"的地方（§8 的 "fill up our tracing bill"）说的就是这件事。

💡 还有一处更隐蔽的改动：网关的**代理 transport** 被包了一层——

```go
// internal/gateway/proxy.go
Transport: otelhttp.NewTransport(&http.Transport{
	DialContext:           (&net.Dialer{Timeout: 2 * time.Second, ...}).DialContext,
	MaxIdleConns:          100,
	MaxIdleConnsPerHost:   100,
	...
}),
```

**注意它包的是我们自己那个 `&http.Transport{...}`，不是 `http.DefaultTransport`。** 所以 EP10 为了"别用默认的两个 idle 连接"调的那些参数（`MaxIdleConnsPerHost: 100`）**一个都没丢**。这是 `otelhttp.NewTransport` 这个 API 形状的价值：**它装饰，不替换。**

---

## 16. Postgres：只记录"已经在 trace 里"的查询

> `[10:52:09]` **it only records queries that run inside a trace**, **the outbox relay post Postgres several times a second, and the orchestrator every second**, without that rule, **Jaeger would fill up with traces of a single select all day long**,

**译文**：**它只记录跑在一条 trace 里面的查询。** **outbox relay 每秒会问 Postgres 好几次，orchestrator 每秒一次**。没有这条规则，**Jaeger 会被同一条 select 的 trace 塞满，一整天。**

```go
// internal/platform/postgres/tracing.go
func (queryTracer) TraceQueryStart(
	ctx context.Context, _ *pgx.Conn, d pgx.TraceQueryStartData,
) context.Context {
	if !trace.SpanContextFromContext(ctx).IsValid() {
		return ctx            // ← 不在 trace 里：什么都不记
	}
	// The SQL, but never the arguments: they're amounts, emails and IDs.
	ctx, _ = tracer.Start(ctx, spanName(d.SQL), trace.WithSpanKind(trace.SpanKindClient),
		trace.WithAttributes(semconv.DBSystemNamePostgreSQL, semconv.DBQueryText(d.SQL)))
	return ctx
}
```

💡 那个 `IsValid()` 判断是**全集最省钱的四行**。算一下不做会怎样：

| 后台循环 | 频率 | 一天 |
|---|---|---|
| outbox relay 的 `SELECT ... FOR UPDATE SKIP LOCKED` | 每秒数次 | ~26 万次 |
| orchestrator 的 `ClaimTransfers` | 每秒一次 | 8.6 万次 |
| Prometheus scrape 触发的 outbox 计数 | 每 5 秒 3 次 | ~5 万次 |

**这些查询本身不是任何人的请求。** 它们如果各生成一条"只有一层"的 trace，你的 Jaeger 里 99% 是这种一条 select 的垃圾 trace，真正那条 60 个 span 的转账被淹得找不到。

**这就是"采样的第二道闸"**：第一道在 root（10%），第二道在这里（**只记录属于 trace 的**）。两道闸管的是不同的事——第一道省钱，第二道**保信噪比**。

> `[10:52:44]` **SQL, but never the arguments**, those are **amounts, email addresses and IDs**, and **traces are read by far more people than the database is**,

**译文**：**记录 SQL，但绝不记录参数**——那些是**金额、邮箱地址和 ID**。而且**看 trace 的人，比能看数据库的人多得多。**

💡 这句话的分量在最后半句：**"读的人更多"就是"权限更低"的同义词。** 一个能在 Jaeger 里搜到 `amount=1500` 的人，可能根本没有数据库的读权限。这和 EP08 "日志里打 `kid` 不打私钥"、EP13 "不把邮箱放进事件里"是**同一条纪律的第三次应用**：

> **凡是被采集、被转发、被贴在工单里的东西，都该被当作公开的。**

`semconv.DBQueryText` 只放 `d.SQL`（带 `$1, $2` 占位符的原句），参数永远在另一个结构里，**它根本没被传进来**。这是"用类型系统保证不说错话"。

💡 最后那个 `spanName` 的设计（`10:53:18`）值得单独说：

```go
func spanName(sql string) string {
	if name, ok := strings.CutPrefix(sql, "-- name: "); ok {
		name, _, _ = strings.Cut(name, " ")
		return name
	}
	word, _, _ := strings.Cut(strings.TrimSpace(sql), " ")
	return strings.ToUpper(word)
}
```

于是 Jaeger 里的 span 叫 **`GetAccountBalance`**，而不是 `SELECT id, balance FROM accounts WHERE ...` 的前 40 个字符。**这不是小事**：在 §29 的现场排查里，他"两下点击就找到那条慢查询"，靠的就是**可读的 span 名**。

而这个可读性来自 **sqlc 写在每个 query 文件顶部的 `-- name: GetAccountBalance :one` 注释**——EP03 选 sqlc 时那条注释是给代码生成用的，**九集之后变成了可观测性的一部分**。

---

## 17. 本集真正的难点：请求结束之后的两个跳

> `[10:54:50]` **the rule, write the context next to the work, and whoever picks up the work continues the trace**, and **notice that this parent and child are apart in time**,

**译文**：**规则是：把 context 写在 work 旁边，谁接起这份 work，谁就继续这条 trace。** 而且**注意这对父子在时间上是分开的**。

> `[10:55:05]` **Jager will draw that gap, and the gap is your outbox lag made visible**, two migrations, make migrate new, for the wallet, and for the transfer service, **both called trace context**,

**译文**：**Jaeger 会把这段空隙画出来，而那段空隙就是"可见化了的 outbox lag"。** 两个迁移，`make migrate new`，一个给 wallet，一个给 transfer 服务，**都叫 `trace_context`**。

### 两个没有请求的跳

```
① 202 → saga

  POST /v1/transfers  ──202──▶ 客户端（走了）
        │
        │ CREATE transfers 行，trace_context = Carry(ctx)
        ▼
  ┌───────────────────┐
  │ transfers 行       │ ← 请求在这里"结束"
  └───────────────────┘
        │  （200ms 后，另一个 goroutine；进程可能重启过）
        │  saga step: Extract(t.TraceContext)
        ▼
  saga hold ── gRPC ──▶ wallet ── 每条 SQL

② 事务 → relay → NATS

  wallet 的 capture ──同一事务──▶ outbox 行（trace_context = Carry(ctx)）
                                       │
                                       ▼
                               relay 的 publish span（Extract）
                                       │ Inject → nats.Header
                                       ▼
                               notification 的 process span（Extract）
```

**这两条路径，"请求"都不存在了。** 只有一行数据、一条消息。所以 context 必须**变成数据**（§11 的 `Carry`），而数据必须**存在 work 旁边**。

💡 "写在 work 旁边"这个措辞很精确，它排除了两种错误做法：

| 做法 | 为什么错 |
|---|---|
| 存在一个全局 map / 内存队列里 | 进程重启就没了；多副本时另一个实例看不到 |
| 存在另一个表里，用 event_id 关联 | 多一次写、多一次读、多一个不一致的可能；**而且它和 work 不同事务** |

**存在同一行里，和 work 在同一个事务里**——于是"有这条 work 就一定有它的 context"是**原子成立**的。这跟 EP11 的 outbox（事件和业务改动同事务）是同一个论证，只是把"事件"换成了"trace context"。

💡 那句 **"the gap is your outbox lag made visible"** 是全集最漂亮的一句。它说明了一件不显然的事：

**队列延迟原本是一个数字（`outbox_lag_seconds`，§25 的 metric）。在 flamegraph 上，它变成了一个几何形状。** 你不需要读任何数字，就能看见"这笔转账在 outbox 里躺了 200ms"。

> **可观测性做到最后，是把时间变成图形。**

---

## 18. 迁移：`DEFAULT '{}'` 为什么是瞬间的

> `[10:55:21]` the wallet's outbox gets a trace context column, **JSON B, not null, with an empty object as the default**, **a constant default means Postgres adds the column without rewriting the table**,

**译文**：wallet 的 outbox 加一个 `trace_context` 列，**jsonb、NOT NULL、默认值是空对象 `{}`**。**常量默认值意味着 Postgres 加这一列时不用重写整张表。**

```sql
-- db/wallet/migrations/000006_trace_context.up.sql
ALTER TABLE outbox ADD COLUMN trace_context jsonb NOT NULL DEFAULT '{}';
```

```sql
-- db/transfer/migrations/000003_trace_context.up.sql
BEGIN;
ALTER TABLE transfers ADD COLUMN trace_context jsonb NOT NULL DEFAULT '{}';
ALTER TABLE outbox    ADD COLUMN trace_context jsonb NOT NULL DEFAULT '{}';
COMMIT;
```

💡 这一条知识值一整节课，而且**只有在大表上才显形**：

| `DEFAULT` 是 | PG 怎么做 | 代价 |
|---|---|---|
| **常量**（`'{}'`、`0`、`false`） | PG 11+ 只写元数据（attmissingval） | **O(1)**，毫秒 |
| **易变表达式**（`now()`、`gen_random_uuid()`） | 必须**逐行**算出值再写回 | **O(n)**，几百万行 = 锁表几分钟 |

**为什么强调 "once an outbox is big"？** 因为 outbox 是一张**只增不减**的表（EP11 起就是这样，发布之后行还在）。它**必然**会变成库里最大的那张表。在同一张表上，选错默认值的代价是"一次部署窗口内的写入全部阻塞"。

💡 顺带一个**必须承认的副作用**：`DEFAULT '{}'` 让**旧行**的 `trace_context` 是空的。所以**上线那一刻正在 outbox 里等待的事件，发布时会开一条新 trace** —— 它们是孤儿。作者明说了这一点（`10:59:51`："a row written before today's migration has the default, an empty object, and simply starts a new trace"）。**这是可接受的**：一个已存在的积压事件，本来就没有"请求"可归属。

### 为什么是 jsonb，而不是两列 `trace_id` / `span_id`

| 方案 | 问题 |
|---|---|
| `trace_id uuid, span_id bigint` | `tracestate`、`baggage` 没地方放；而且 `MapCarrier` 需要自定义转换（§19） |
| **`jsonb` 存整个 carrier** | **和 `propagation.MapCarrier` 直接互转**；任何未来加的 header 都不用迁移 |

**第二个理由才是决定性的**：trace context 是**别人的规范**（W3C），它今天有两个 header，明天可能加第三个。**存"整个 carrier"就永远不会因为规范演进而改表。**

---

## 19. sqlc 的一个 override

> `[10:55:21]` ...which matters once an outbox is big, the down migration drops it, **the transfer service gets it twice, in one transaction**, on transfers, for the saga, and on its outbox for the events,

**译文**：……这在 outbox 变大的时候才有所谓。down 迁移把它删掉。**transfer 服务要加两次，在同一个事务里**：`transfers` 上给 saga 用，`outbox` 上给事件用。

```yaml
# sqlc.yaml
          - db_type: timestamptz
            go_type: time.Time
          # Trace context columns come out as OpenTelemetry's own carrier.
          - column: "*.trace_context"
            go_type: go.opentelemetry.io/otel/propagation.MapCarrier
```

生成出来的类型就变成了（两个服务都一样）：

```go
type Outbox struct {
	Seq          int64
	EventID      uuid.UUID
	Subject      string
	Payload      []byte
	CreatedAt    time.Time
	PublishedAt  pgtype.Timestamptz
	TraceContext propagation.MapCarrier   // ← 一个 override 换来的
}
```

💡 这个 override 的收益不是"少写几行"，而是**消除一整类边界**。没有它，你会需要：

```go
// 每个用到的地方都手写一遍（4 处 × 2 个服务 = 8 处）
var c propagation.MapCarrier
json.Unmarshal(row.TraceContext, &c)      // 忘了 = trace 断在这
b, _ := json.Marshal(carrier)              // 忘了 = 存进去是 null
```

**8 处里漏一处，trace 就静默地断在那里。** 而这个断点不会报错、不会 panic、不会让测试变红——它只会让某一天的排查多花两小时。

`pgx` 之所以能自动做 JSON ↔ map 的转换，是因为 `MapCarrier` 就是 `map[string]string`，`pgx` 对 map 有内建的 jsonb 编解码。**所以这行 override 的实质是："告诉 sqlc，这个列的 Go 类型是那个 map"**，之后一切自动。

💡 这里还有一个更一般的模式：**"跨边界的类型必须在一处定义"**。trace context 从 HTTP header 进来 → 进 context → 进 struct → 进 JSON 列 → 出 JSON → 进 NATS header → 出 NATS header → 进 context。**同一条数据换了六种容器，但只要 Go 里的类型一直是 `MapCarrier`，就没有一处需要"翻译"。**

---

## 20. saga：每一步一个 span，一个业务指标

> `[10:57:12]` **each step extracts the transfer's trace context, and starts a span**, **saga hold, or saga capture, with the transfer's id as an attribute**, so **we can find a transfer in yiga by its id**,

**译文**：**每一步取出这笔转账的 trace context，然后开一个 span**：**`saga hold` 或 `saga capture`，把转账 id 作为 attribute** —— 这样**我们可以在 Jaeger 里按转账 id 找到它**。

```go
// internal/transfer/saga.go
func (o *Orchestrator) step(ctx context.Context, t Transfer) {
	s := saga[t.State]
	// Each step is a span in the trace of the request that created t.
	ctx, span := tracer.Start(telemetry.Extract(ctx, t.traceContext), "saga "+s.name,
		trace.WithAttributes(attribute.String("transfer.id", t.ID.String())))
	defer span.End()
	log := o.logger.With("transfer", t.ID, "step", s.name)
	...
```

💡 注意 span 名的形状：**`saga hold`、`saga capture`**——一个**前缀 + 动词**。这个约定让 Jaeger 的搜索框里能直接写 `saga` 过滤出所有 saga 步骤。**span 名是一种查询接口**，它值得像 URL 一样被设计。

💡 更值得注意的是 `Extract(ctx, t.traceContext)` 里的那个 `ctx` 是**编排器的后台 ctx**（来自 `RunOnce` 的循环），它**本身没有 span**。所以这里 `Extract` 的作用是**从零造出一个属于这笔转账的 context**，而不是"延续"一个已经存在的。**这是 `Extract` 的第二种用法**：

| 场景 | 传入的 `ctx` | `Extract` 之后 |
|---|---|---|
| gRPC/HTTP 入站 | 已经有 span | 不需要（库做了） |
| **消费者 / 编排器** | **没有 span** | **凭空接上一条 trace** |

**第二行是整个异步设计能成立的关键**：一个没有请求的后台循环，也能"加入"一条几分钟前开始的 trace。

💡 然后是同一次提交里的那个细节——**`log.Info` 全部改成 `log.InfoContext`**：

```go
-			log.Info("step succeeded", "state", t.State)
+			log.InfoContext(ctx, "step succeeded", "state", t.State)
+			finished(t)
```

**这不是风格改动，是功能改动。** 不带 ctx 的 `log.Info` 走的是 `contextHandler.Handle(context.Background(), ...)`，那里**取不到 span**，于是那一行就**没有 trace_id**。作者的原话（`10:57:58`）："our logger call without the context loses the trace id"。

**这个 diff 里有 5 处 `Info` → `InfoContext`，全在 `saga.go`。** 它们一个都不会导致测试失败——这正是这一集最典型的坑：**静默的、只在"我真的需要查日志"的那一刻才暴露的功能缺失。**

> `[10:58:43]` and **a detail that bites everybody once**, **a counter with labels only exists after its first increment**, so **increase over five minutes misses the very first transfer**, in it creates every series at zero,

**译文**：还有一个**每个人都会被咬一次的细节**：**带 label 的 counter 只有在第一次自增之后才存在**，所以**五分钟窗口的 `increase()` 会漏掉第一笔转账**。于是在 `init()` 里把每条序列都建成零。

```go
// internal/transfer/metrics.go
var (
	transfersFinished = promauto.NewCounterVec(prometheus.CounterOpts{
		Name: "transfers_finished_total",
		Help: "Transfers that reached a final state: completed, failed or reversed.",
	}, []string{"state"})
	stepRetries = promauto.NewCounterVec(prometheus.CounterOpts{
		Name: "transfer_step_retries_total",
		Help: "Saga steps that failed, and will be tried again, by step.",
	}, []string{"step"})
)

// Every series starts at zero, so increase() sees the first transfer too.
func init() {
	for _, s := range []State{Completed, Failed, Reversed} {
		transfersFinished.WithLabelValues(string(s))
	}
	for _, step := range saga {
		stepRetries.WithLabelValues(step.name)
	}
}
```

💡 这个坑的机制值得说清：`CounterVec` 是**懒创建**的——`WithLabelValues` 第一次调用时才会注册一条 series。而 `increase()` 需要**窗口内两个采样点**；如果 series 在第 90 秒才出现，那第一笔转账只贡献了一个点，`increase()` 给出的是 **0**。

**后果**：某天你上线了一个新状态（比如 `refunded`），然后发现"退款指标一直是 0"——不是没有退款，是**那个 series 还没有存在过**。

💡 那句 `for _, step := range saga` 也值得看一眼：**label 的取值集合直接来自 saga 的状态表**，而不是手写字符串。**少一处能写错的地方**——这和 §12 的路由槽、§19 的 override 是同一个思路：**让"可能的取值"从数据结构里来，而不是从人的记忆里来。**

---

## 21. NATS：一个 `Keys()` 方法，一个 producer span

> `[11:00:40]` **a failure marks the span**, save, **why a span for publishing at all, because the publish is real work, with its own timing and failures**, and **the gap before it is exactly the outbox lag**,

**译文**：**失败会给 span 打上错误标记。** 保存。**为什么要给"发布"这件事一个 span？因为发布是真实的活，有它自己的耗时和失败**；而**它之前的那段空隙，正好就是 outbox lag。**

```go
// internal/platform/natsx/natsx.go
// HeaderCarrier lets OpenTelemetry read and write a message's headers: Get
// and Set come with nats.Header, and Keys lists them.
type HeaderCarrier struct{ nats.Header }

func (c HeaderCarrier) Keys() []string {
	return slices.Collect(maps.Keys(c.Header))
}
```

```go
// internal/platform/outbox/relay.go
func (r *Relay) publish(ctx context.Context, m message) error {
	ctx, span := tracer.Start(telemetry.Extract(ctx, m.TraceContext), "publish "+m.Subject,
		trace.WithSpanKind(trace.SpanKindProducer))
	defer span.End()
	msg := &nats.Msg{Subject: m.Subject, Data: m.Payload, Header: nats.Header{}}
	telemetry.Inject(ctx, natsx.HeaderCarrier{Header: msg.Header})
	if _, err := r.js.PublishMsg(ctx, msg, jetstream.WithMsgID(m.EventID.String())); err != nil {
		span.SetStatus(codes.Error, err.Error())
		return fmt.Errorf("outbox: publish %s: %w", m.EventID, err)
	}
	return nil
}
```

💡 `HeaderCarrier` 只有 **6 行**，其中 5 行是"白拿"的：`nats.Header` 本身是 `map[string][]string`，它的 `Get`/`Set` **签名刚好和 `propagation.TextMapCarrier` 要求的完全一致**，所以只需要补一个 `Keys()`。

**这是"接口定义得小"的红利**：`TextMapCarrier` 只要 3 个方法，于是任何"字符串 map 类"的东西都能在 6 行内接上。对比一下：如果 OTel 的接口是 `SetHeader(key, value string, metadata Metadata)`，那每个协议都要写一个 adapter。

💡 但这段代码里藏着一个**改错就出事**的地方，作者没有强调，我觉得必须点名：

```
原代码：  r.js.Publish(ctx, m.Subject, m.Payload, jetstream.WithMsgID(m.EventID.String()))
现在的：  r.js.PublishMsg(ctx, msg, jetstream.WithMsgID(m.EventID.String()))
                                            └────────── 这一项必须跟着搬过来 ──────────┘
```

`Publish` → `PublishMsg` 是为了能带 header。**但 `WithMsgID` 必须一起带过去**——它是 **JetStream 的幂等键**（EP11 的"至少一次投递 + 服务端去重"就靠它）。

如果移植时漏掉 `WithMsgID`：relay 崩溃重发 → 同一条事件进 stream 两次 → 消费者发两封邮件。**而这不会报错，只会让 `notification_dead_letters_total` 之外的一切看起来正常。**

> **加一个 header 是无害改动吗？** 在这个位置，不是。它碰到了同一个函数的另一个参数。

💡 `trace.SpanKindProducer` / `SpanKindConsumer` 这两个 kind 是为了让 Jaeger 能画**服务依赖图**（§28）。kind 不是装饰：`producer`/`consumer` 让 Jaeger 知道"这条跨服务的边是消息，不是 RPC"，画出来的箭头才带消息图标。

---

## 22. 消费端：一次投递一个 span

> `[11:01:28]` **not in a matrix label's handle**, **extract the context from the message's headers, and start a consumer span, process, plus the subject**, **every delivery gets a span of its own**,

**译文**：（细节在死信表里，）**不在指标 label 里。** **从消息 header 里取出 context，开一个 consumer span `process <subject>`**。**每一次投递都有自己的 span。**

```go
// internal/notification/consume.go
ctx, span := tracer.Start(telemetry.Extract(ctx, natsx.HeaderCarrier{Header: msg.Headers()}),
	"process "+msg.Subject(), trace.WithSpanKind(trace.SpanKindConsumer))
defer span.End()
```

💡 **"每次投递一个 span"** 是这句话里最重要的一半。因为 EP13 的模型是 **at-least-once**，同一条消息会被投递多次。如果 span 名固定、每次投递复用一个 span，你就**看不到重试**。而现在：

```
一条消息的 trace，在 notification 里的样子：

  process payments.transfer.completed   ← 第 1 次投递，失败（mark error）
       │  Nak / ackWait 超时
  process payments.transfer.completed   ← 第 2 次投递，失败
       │
  process payments.transfer.completed   ← 第 3 次，成功
       │
       └── smtp send
```

**三个同名 span，横向排开，中间隔着 ackWait。** 作者的原话（`11:01:43`）："that's exactly what you want to see when an email went out late"。**"邮件为什么晚发了 40 秒"这个问题，在一张图里被回答了。**

💡 那个 `deadLetters` counter 的设计值得单独说：

```go
// deadLetters should stay at zero. When it moves, someone should look.
var deadLetters = promauto.NewCounter(prometheus.CounterOpts{
	Name: "notification_dead_letters_total",
	Help: "Messages we gave up on, and wrote to the dead letters table.",
})
```

**没有 label。** 作者的理由（`11:01:13`）："a dead letter is rare and serious enough that any increase deserves a look, and the details live in the dead letter's table"。

| 设计 | 代价 |
|---|---|
| 加 `subject` label | 5 条 series。**但你还是要去表里查细节** |
| **不加 label（他选的）** | 1 条 series。一个数字，"动了就去看" |

**cardinality 是稀缺资源，应该花在"你需要按维度切片"的地方。** 死信不需要切片——因为**一年也不该有一条**。需要切片的东西（哪些路由慢、哪个步骤在重试）才配得上 label。

> `[11:01:58]` **a failure marks the span, and every dead letter is counted**, save, **not everything comes instrumented**, **nobody traces NATS slash SMTP for us, so the SMTP sender makes its own span SMTP send**,

**译文**：**失败会给 span 打标记，每一封死信都会被计数。** 保存。**不是所有东西都自带插桩**：**没有人替我们追踪 NATS 或 SMTP**，所以 SMTP 发送器自己做了一个 span `smtp send`。

```go
// internal/notification/sender.go
func (s SMTP) Send(ctx context.Context, m Message) error {
	// No library traces net/smtp for us, so we make the span ourselves.
	ctx, span := tracer.Start(ctx, "smtp send", trace.WithSpanKind(trace.SpanKindClient))
	defer span.End()
	err := s.send(ctx, m)
	if err != nil {
		span.SetStatus(codes.Error, err.Error())
	}
	...
```

💡 这条规则可以直接抄进你的项目 checklist：

> **凡是"慢"或者"会失败"的外部调用，都包一个 span，并在失败时 `SetStatus(codes.Error, ...)`。**
>
> 因为**没有 span 的那一段，在 flamegraph 上就是空白**——而空白会被误读成"这里不花时间"，实际它是"这里没人看"。

`net/smtp` 没有 OTel 插桩（它太冷门），`database/sql` 有但 `pgx` 需要自己写（§16）——**"生态覆盖不均匀"是埋点的常态**。所以总有一两个地方要手写，而手写的地方就是最容易被忘掉的地方。

---

## 23. RED：三个数，一个 histogram

> `[11:02:59]` **millions of them, and Prometheus falls over**, **labeled by root slash v1 slash wallets slash id is a single series**, and **the number of series is bounded forever**,

**译文**：**几百万条，然后 Prometheus 就倒了。** 而**按 `route="/v1/wallets/{id}"` 打标签只有一条 series**，**序列的数量永久有界**。

> `[11:03:14]` **every label value is a new time series**, **never put ids, emails, or raw paths in a label**, **those belong in traces and logs, which handle that just fine**,

**译文**：**每个 label 的取值都是一条新的时间序列。** **永远不要把 id、邮箱、或者原始路径放进 label**——**那些东西属于 trace 和日志，它们处理这些毫无问题。**

### 基数的算术

```
一条 series = 一个 label 取值组合。加一个 label = 乘以它的取值数。

method(5) × route(12) × code(8)      = 480 条    ✅
method(5) × path(∞)  × code(8)      = ∞        💀
```

`path` 是**用户输入**：`/v1/wallets/0193f...`、`/v1/wallets/0193f...`、……**每个钱包一条 series**。演示里一个用户就创造了一条；生产里一万个用户就是一万条——而且**每一条都永久保留**（Prometheus 不会自动删 series）。

这就是为什么 §12 要花那么大力气从 `r.Pattern` 里取 route，而不是 `r.URL.Path`：

| 用 `path` | 用 `route` |
|---|---|
| `/v1/wallets/0193f2a1-...` | `/v1/wallets/{id}` |
| 每条一个 series | **一条 series** |
| 上界 = 用户数 | **上界 = 代码里的路由数** |
| Prometheus OOM | 永远健康 |

💡 注意这两个数字的关系：**`route` 的上界由代码决定，`path` 的上界由用户决定。** 前者你能 review，后者你不能。**任何"由外部输入决定上界"的 label 都是定时炸弹**——`user_id`、`email`、`tenant_id`、`request_body` 全都是。

### 那 id 到底该放哪

> **"those belong in traces and logs, which handle that just fine"**

这句"handle that just fine"是有实质内容的，不是敷衍：

| | 指标 | trace attribute | 日志字段 |
|---|---|---|---|
| 能按 id 查吗 | ❌ 会炸 | ✅ Jaeger 支持按 attribute 搜索 | ✅ grep / Loki |
| 有界吗 | **必须** | 不需要（本来就要存很多条） | 不需要 |
| 生命周期 | 永久 | **受采样和保留期约束** | 看后端 |
| 成本 | 每条 series 常驻内存 | 每个 span 一点字节，**大部分被采样丢掉** | 每行一点字节 |

**采样在这里第二次发挥作用**：因为只有 10% 的 trace 被留下，所以 trace attribute 里放 id 的成本**自动降到 1/10**。**指标没有"采样"这个杠杆**，所以它必须靠"维度有界"来保护自己。

💡 一句话总结这一节，也适用于 §22 的死信和 §24 的业务指标：

> **指标回答"哪一类"，trace 和日志回答"哪一个"。**
>
> 把"哪一个"放进指标，就是把成本交给用户；把"哪一类"放进 trace，就是浪费一次采样机会。

---

## 24. 业务指标：数结果，不数东西

> `[11:03:58]` or NATS is down, and notification dead letters, which should never move, **count outcomes, not things**, **a counter per state, never a label per transfer**, outbox lag lives in the outbox package,

**译文**：或者 NATS 挂了；还有通知死信——它永远不该动。**要数"结果"，不要数"东西"**：**每个状态一个计数器，绝不给每笔转账一个 label**。outbox lag 住在 outbox 包里。

```
✅ 数结果
   transfers_finished_total{state="completed"}   3
   transfers_finished_total{state="failed"}      0
   transfers_finished_total{state="reversed"}    1
   transfer_step_retries_total{step="capture"}   7

❌ 数东西
   transfer_total{id="0193f2a1-..."}  1
   transfer_total{id="0193f2b7-..."}  1
   ……每笔转账一条 series
```

💡 这两行是**同一个基数纪律的正反两面**：

| 说法 | 什么时候用 |
|---|---|
| "**永远不要拿 id 当 label**"（§23） | 描述一个**已经存在**的指标该不该加维度 |
| "**数结果，不数东西**"（这里） | 描述**该造什么新指标** |

而"结果"之所以有界，是因为**状态机的状态是有限的**——`Completed` / `Failed` / `Reversed` 来自代码里的 `[]State`，`step` 来自 `saga` 那张表。**指标的上界又一次由数据结构决定，而不是由用户决定。**

### 四个业务指标，各回答一个"客户能感觉到"的问题

| 指标 | PromQL 里的样子 | 面板上出现说明什么 |
|---|---|---|
| `transfers_finished_total{state}` | `sum by (state) (increase(...[5m]))` | **失败数跳升 → 该叫人** |
| `transfer_step_retries_total{step}` | `sum by (step) (increase(...[5m]))` | **wallet 在抖，客户还没发现** |
| `outbox_lag_seconds` | `max by (service) (...)` | **relay 卡了 / NATS 挂了** |
| `notification_dead_letters_total` | `sum(...)` | **该看死信表了** |

💡 第二行的"客户还没发现"是关键。**RED 指标告诉你"服务在正常工作"，业务指标告诉你"业务在正常工作"。** 一个 wallet 每 10 笔就超时一次、saga 自动重试成功——RED 上 p99 只是"有点高"，错误率是 0；而 `transfer_step_retries_total{step="hold"}` 已经在尖叫。

**这类"被优雅地掩盖了的故障"，只有业务指标看得见。**

---

## 25. outbox lag：gauge func 与 NaN

> `[11:04:33]` **each one runs a query with a one second timeout**, **why not count in the relay, because there can be several relays or none if it crashed**, **the table is the truth**,

**译文**：**每一个都在一次查询里跑，超时一秒。** **为什么不在 relay 里计数？因为 relay 可能有多个，也可能一个都没有（如果它崩了）。表才是真相。**

```go
// internal/platform/outbox/metrics.go
func RegisterMetrics(pool *pgxpool.Pool) {
	query := func(sql string) func() float64 {
		return func() float64 {
			ctx, cancel := context.WithTimeout(context.Background(), time.Second)
			defer cancel()
			var v float64
			if err := pool.QueryRow(ctx, sql).Scan(&v); err != nil {
				return math.NaN()   // unknown, which isn't zero
			}
			return v
		}
	}
	promauto.NewGaugeFunc(prometheus.GaugeOpts{
		Name: "outbox_pending_events",
		Help: "Events written to the outbox, and not published yet.",
	}, query(`SELECT count(*) FROM outbox WHERE published_at IS NULL`))
	promauto.NewGaugeFunc(prometheus.GaugeOpts{
		Name: "outbox_lag_seconds",
		Help: "How long the oldest unpublished event has waited.",
	}, query(`SELECT coalesce(extract(epoch FROM now() - min(created_at)), 0)
		FROM outbox WHERE published_at IS NULL`))
}
```

**三个决定，一个比一个重要：**

### ① 为什么是 `GaugeFunc`，不是"在 relay 里 `Inc()`"

```
进程内计数（错）                      查询式（对）
   relay.Inc()  ──▶ /metrics             /metrics ──▶ SELECT count(*) ...
   · 多副本：3 个 relay 各数各的             · 谁在跑、跑几个、有没有崩，都不影响
   · 崩了：计数归零，看起来"没有积压"         · 崩了：数字继续涨 ← 这正是你要的
   · 重启：计数从 0 开始，历史丢了             · 无状态，永远准确
```

作者的原话是 "the table is the truth"。**这是 EP07 那条"Postgres 是 source of truth"的第五次应用**——只不过这次真相不是用来做决定的，是用来**看**的。

💡 更细的一层：`GaugeFunc` 是**每次抓取时现算**的。所以这个数字永远"刚刚好"。没有后台任务、没有同步延迟、没有"这个 gauge 多久更新一次"这个问题。**它把一个状态问题变成了一个查询问题。**

### ② 为什么失败要返回 `NaN`

```
prometheus 的 /metrics 输出：
   outbox_lag_seconds NaN          ← 查询失败
   outbox_lag_seconds 0            ← "没有积压"
```

**这两个在 Grafana 上长得完全不同**：`NaN` 画成**缺口**，`0` 画成**一条贴底的线**。而一条贴底的线会让你安心，让你不去看。

关于这条，作者说得很直白：`unknown, which isn't zero` / `instead of a reassuring zero`。

**"没有数据"和"数据是零"必须可区分**——这是可观测性里最容易被违反的一条原则，而它有三个常见变体：

| 场景 | 错误的做法 | 正确的做法 |
|---|---|---|
| 查询失败 | 返回 0 | **NaN / 不返回** |
| 服务没上报 | Prometheus 显示 0 | **`up == 0` 单独一条告警** |
| 计数器还没自增 | 序列不存在 | **`init()` 建零值序列**（§20） |

**三个变体的共同点：不要用一个"看起来正常"的值，去代替"我不知道"。**

### ③ 为什么一秒超时、为什么只走 partial index

`WHERE published_at IS NULL` 正好能吃到 EP11 那个 **outbox 的 partial index**。所以这两条查询在"没有任何积压"时几乎不花时间（索引里是空的）。

而那个 `context.WithTimeout(..., time.Second)`：**抓取是 Prometheus 发起的，它有自己的超时（默认 10s）**。如果我们的查询卡住 10 秒，Prometheus 会认为整个 target 挂了——**一个"看积压"的指标把自己的服务拖成 down，是最讽刺的故障。** 一秒超时 + NaN 是一个恰当的自我保护。

---

## 26. 接进 main：三处改动，flush 必须最后

> `[11:05:37]` **right after the logger, telemetry setup, with the services name, its version, and the environment**, **if it fails, the service doesn't start**, **a broken telemetry config is a deploy that should fail loudly**,

**译文**：**就在 logger 之后，做 telemetry setup**，带上服务名、版本、环境。**如果它失败，服务就不启动**——**一份坏掉的遥测配置，是一次应该大声失败的部署。**

> `[11:06:23]` the servers, the relay and the pull all record spans as they shutdown, though **this has to be the last thing we do**, save, **off gets the same**,

**译文**：服务器、relay、消费者在关闭时都会记录 span——**所以这必须是最后一件做的事。** 保存。**auth 也一样。**

### 每个服务的三处改动（+ gateway 的第四处）

```go
// ① 最前面：telemetry，失败就退出
stopTracing, err := telemetry.Setup(context.Background(),
	telemetry.Options{Service: "wallet", Version: version, Env: cfg.Env})
if err != nil {
	logger.Error("telemetry", "err", err)
	os.Exit(1)
}

// ② 加 /metrics，并把它包进 Routes + Observe
mux.Handle("GET /metrics", promhttp.Handler())     // ← 网关永远不路由它
Handler: httpx.Chain(httpx.Routes(mux), httpx.Observe(), httpx.RequestID,
	httpx.AccessLog(logger), ...)

// ③ 最后面：flush
if err := stopTracing(shutdownCtx); err != nil {
	logger.Error("flush traces", "err", err)
}
```

| 服务 | `/metrics` | Observe | flush | 额外 |
|---|---|---|---|---|
| auth | ✅ 内部端口 | ✅ | ✅ | — |
| wallet | ✅ | ✅ | ✅ | `outbox.RegisterMetrics(pool)` |
| transfer | ✅ | ✅ | ✅ | `outbox.RegisterMetrics(pool)` |
| notification | ✅ | ✅ | ✅ | Anthropic → SMTP span |
| **gateway** | ✅ **独立端口 9080** | ✅ `WithPublicEndpointFn` | ✅ | 代理 transport |

### 为什么 "setup 失败就不启动"

这是全集**唯一一处"宁可不上线也要拒绝启动"**的地方，而它有一个和 EP08 一模一样的论证：

> **一个坏掉的遥测配置，在一次正常部署里安静地通过，然后在一次事故里让你瞎。**

对比两种处理：

| 处理 | 后果 |
|---|---|
| `logger.Warn` 然后继续 | 服务跑起来了，`/metrics` 也在，但 Jaeger 里什么都没有。**三个月后你才发现** |
| **`os.Exit(1)`（他选的）** | 部署立即失败，你立刻去修环境变量。**五分钟的麻烦换三个月的可见性** |

和 EP08 的 `env.Invalid("AUTH_ACCESS_TOKEN_TTL", ...)` 是同一条原则：**宁可启动失败，也不要带着一个安静的洞上线。** 而这里比 EP08 更需要它——**因为遥测坏了，你连"坏了"都看不见。**

### shutdown 的顺序

```
Ctrl+C
  │
  ├─ 1. srv.Shutdown(10s)       停止接受新请求，等在飞的请求完成
  ├─ 2. relay.Stop / consumer   停后台循环
  ├─ 3. nc.Close()              NATS
  ├─ 4. pool.Close()            Postgres（最后，因为请求还要用）
  └─ 5. stopTracing(ctx)        ← 刷出还在 batch 里的 span
```

💡 **为什么 flush 必须最后**：前面四步**每一件都会产生 span**——关闭中的 relay 会记录最后一个 publish，正在完成的请求会记录它最后一条 SQL。**先 flush 就会把"关闭过程"这段最重要的数据丢掉。**

而"关闭过程"恰恰是最需要 trace 的时刻：**一个卡在 shutdown 里的服务，它最后那几个 span 会告诉你它卡在哪。** `WithBatcher` 的代价（§10 第 6 条）就在这里被付清。

💡 `stopTracing(shutdownCtx)` 传入的是**关停的 ctx**——所以 flush 也受 10 秒 deadline 约束。这是一个正确的默认：**宁可丢几个 span，不可永不退出。** （进程管理器杀你的时候更难看。）

---

## 27. 顺序：`Routes` 最内，`Observe` 最外

> `[11:07:23]` and **is filled by the time observe reads it**, **the wrong way around, and every route is labeled unmatched**, **the kind of mistake you only notice on a dashboard**,

**译文**：**等 `Observe` 去读它时，它已经被填好了。** **顺序反过来，那每一条路由都会被标成 `unmatched`**——**这种错误你只有在 dashboard 上才会发现。**

```
httpx.Chain(
    httpx.Routes(mux),      ← 最内：包住 mux，handler 返回后回填 r.Pattern
    httpx.Observe(),        ← 最外：建 span、放槽、读槽、观察
    httpx.RequestID,
    httpx.AccessLog(),      ← 在 Observe 里面，所以日志里有 trace_id
    httpx.Recover(),
    ...
)
```

| 顺序错了会怎样 | 症状 |
|---|---|
| `Observe` 不在最外 | access log 那一行**没有 trace_id**（span 还没进 context） |
| `Routes` 不在最内 | 每一条 route 都是 `unmatched`；p99 面板只有一条线 |
| `Routes` 忘了包（只 `Chain(mux, ...)`） | 同上，**而且没有任何报错** |

💡 "the kind of mistake you only notice on a dashboard, weeks later" —— 这句话把这一集的主题说透了：

**这一集所有的 bug 都是"不报错的 bug"。** 漏一个 `InfoContext`、漏一次 `Carry`、漏一个 `Routes`——编译通过、测试通过、钱照样流动，**只有你某天在 panel 上看到一个奇怪的形状**。

这类问题的**唯一防线**是：**让"没有数据"变成一个能被看见的信号**。这就是为什么 §6 的 `up`、§25 的 NaN、§20 的零值序列都那么重要——**它们是这一集真正的测试。**

---

## 28. 演示（一）：一条转账，60 个 span

> `[11:11:22]` and under the capture, publish, the relay span, then process, in the notification across all five services, **in system architecture, jega draws our services dependencies from the traces alone**,

**译文**：再往下是 capture 下面的 publish、relay 的 span，然后是 process——通知服务，横跨全部五个服务。**在 System Architecture 视图里，Jaeger 光靠 trace 就画出了我们服务之间的依赖。**

一条 `POST /v1/transfers` 在 Jaeger 里的样子（`11:10:21` 说"around 60 spans for one transfer"）：

```
POST /v1/transfers                          ← gateway（root）
└── POST /v1/transfers                      ← 代理到 transfer（otelhttp client）
    └── POST /v1/transfers                  ← transfer 的 handler（server）
        └── CreateTransfer                  ← pgx span，名字来自 sqlc
    ······（202 已经返回给客户端，下面是另一个 goroutine）······
└── saga hold                               ← 编排器，从行里 Extract
    └── /wallet.v1.WalletService/Hold       ← otelgrpc client → server（wallet）
        ├── GetAccount / GetAccountForUpdate / GetBalance / PostTransaction
└── saga capture
    └── publish payments.wallet.funds_captured   ← relay 的 producer span
        └── process payments.wallet.funds_captured  ← notification 的 consumer
            └── smtp send
```

💡 **注意中间那个 `······`**。那段空隙就是 202 返回之后、saga 被唤醒之前的时间——**§17 说的 "the gap is your outbox lag made visible"**。在 flamegraph 上它是一个空白，但它是**有宽度**的空白。

💡 `CreateTransfer` 这个 span 名，来自 §16 的 `spanName()` + sqlc 注释。**在 60 个 span 里，只有 4 个是"框架"（HTTP handler / gRPC call），其余全是"你的代码在干什么"。** 这就是"每一层都命名"的价值——**如果 SQL span 都叫 `SELECT`，这张图就没法看了。**

### 三张图，三种问题

| Jaeger 视图 | 回答 |
|---|---|
| **Timeline**（瀑布） | 一次请求里谁先谁后，每段多长 |
| **Flamegraph** | 树的层次：request → saga steps → wallet 的活 |
| **System Architecture** | **服务之间的依赖图，从 trace 自动推导** |

💡 第三张图值得停一下。作者的原话（`11:11:37`）：**"nobody drew this diagram, and it can't go out of date"**。

对比一下 EP13 讲通知服务时画的那张拓扑图——**那是人画的，会过期**。而 Jaeger 这张是从**实际的调用关系**里长出来的：gateway→transfer、gateway→wallet、wallet→NATS→notification、notification→auth。

**这类"从遥测里长出来的文档"有一个性质：它无法撒谎。** 你可以有一份错的架构图，但你不会有一条错的 trace。

### 然后是日志

`11:11:53` 之后他在终端里看的是：**transfer 的日志每一行都以 trace id 和 span id 结尾，而那个 trace id 和网关 access log 里那一行是同一个。**

> **一个 trace id 就是一根线：把它贴进 Jaeger，你得到那一行前后的整个故事。**

这就是 §13 那 6 行代码的全部回报：**日志从"一条孤立的时间戳加消息"变成了"trace 里的一个坐标"。**

💡 演示里还有一个细节我要点名，因为它是一个很容易犯的测量错误：`traffic.sh` 每 2 秒请求一次（`sleep 0.5` 两次），而**网关的限流是 120 请求/分钟/用户**（EP10）。作者特意说（`11:12:27`）："any faster, and we'd be measuring our own rate limiter"。

**你想看的是系统的 p99，不是你的保护机制的 p99。** 压测之前先算一下：你的流量会不会先撞上自己的限流、自己的连接池、自己的 `MaxConns`。**否则你调优的是一个你根本没在测的东西。**

---

## 29. 演示（二）：从 p99 面板到那条慢查询

这是全集的高潮，也是这门课第一次**"用监控找 bug"**而不是"用测试证明正确"。

### 制造问题

> `[11:18:25]` and **one select that takes all the time**, click it, and **the query text says exactly what it is**, our pg slip, **in real life, this is where you'd find the query that lost its index**,

**译文**：然后**一条 select 吃掉了全部时间**。点开它，**SQL 文本直接告诉你它是什么**——我们的 `pg_sleep`。**在现实里，这里就是你会找到那条丢掉索引的查询的地方。**

他做的改动（`11:16:35`）：在 wallet 的 store 里加一个**只为演示存在**的 flag；打开时，balance 先跑一条 `pg_sleep(300ms)` 的查询。"think of it as an index someone dropped, or a lock nobody expected"。

### 四个可读的信号，按顺序出现

```
① 面板：p99 for /v1/wallets/{id}/balance 从几十毫秒跳到 ~400ms
        （真实值 300ms；histogram 只报"落在 0.25–0.5 这个桶里"，所以是估计值）

② 面板：server errors 出现一个 blip
        （wallet 重启的那几秒，gateway 回了 503）

③ Jaeger：按 route 过滤 + 只看 > 250ms 的 trace → 每一条都刚好 300ms 出头

④ span 树：gateway → gRPC → wallet handler（300ms）
                        ├── GetAccount            2ms
                        ├── GetAccountBalance     1ms
                        └── SELECT pg_sleep(...)  298ms  ← 就是它
```

**两下点击。** 从"哪条路由坏了"到"哪一条 SQL 坏了"。

### 这个演示里最重要的三个细节

**① histogram 的 p99 是估计值**

桶的边界是 `... .1, .25, .5, 1 ...`，所以一个 300ms 的请求落在 `(0.25, 0.5]`。`histogram_quantile(0.99, ...)` 在这个桶**内部做线性插值**，报出来的值可能是 350ms、400ms。

> **这不是 bug，是你要为"能算聚合 p99"付的价。** 想更准就加密桶（`.25, .3, .35, .4, .5`），代价是 series 里多了几个 `le` 值（还不算多）。

**而演示里那个"跳动幅度"恰好就是桶的宽度。** 知道这件事，你就不会为了"p99 报 400 但实际 300"去查一个不存在的 bug。

**② 重启的 503 是一个真实的信号**

`11:17:40`："while the wallet restarted, the gateway answered 503, real users would have seen those too"。

**发布期间的错误率也是信号。** 没有这块面板，你会以为"滚动更新是无感的"。有了它，你第一次看见：**每一次部署，都有几十个用户拿到了 503。** 要不要为此做优雅摘流，是一个**只有看见了才能做的决定**。

**③ 恢复也是验证**

去掉 flag、重启、等一分钟，p99 回到几毫秒（`11:18:43`）。

💡 **"改回来之后指标回去了"这一步经常被跳过，但它很重要**：它证明你找到的是**那个**原因，而不是"它自己好了"。**排查的闭环不是"好了"，是"我改的那一处让它好了"。**

> `[11:19:01]` **that's the loop you live in production**, **a dashboard or an alert says something's wrong, a trace says where, and the logs through the trace id say why**,

**译文**：**这就是你在生产里生活的那个循环**：**一个面板或一条告警说"出事了"，一条 trace 说"在哪"，而日志通过 trace id 说"为什么"。**

💡 这个循环就是 §2 那三句话的可执行版本：

```
            ┌──────────────────────────────────────────┐
            │                                          │
   ┌────────▼────────┐   ┌──────────────┐   ┌─────────▼──────┐
   │ metrics：出事了   │──▶│ traces：在哪  │──▶│ logs：为什么    │
   │ 哪条 route        │   │ 哪个 span     │   │ 那一行说了什么  │
   └─────────────────┘   └──────────────┘   └────────────────┘
        PTAL              Jaeger              grep / Loki
                          （trace id ─────────────┘）
```

**注意箭头是单向的，而且只有一根线连着两端：trace id。** 这条线就是这一集的交付物。

---

## 30. 测试：一条最可能静默断掉的链路

> `[11:19:46]` **one day someone rewrites the relay, forgets the headers, and traces just stop at the outbox, with no error anywhere**, in relaytest.go, the imports, typed, **test relay continuous trace**,

**译文**：**总有一天有人重写 relay，忘了 header，于是 trace 就在 outbox 那里停住了——而哪儿都没有报错。** 在 `relay_test.go` 里，imports 打好了，测试叫 **`TestRelayContinuesTrace`**。

```go
// internal/platform/outbox/relay_test.go
func TestRelayContinuesTrace(t *testing.T) {
	t.Parallel()
	pool := newOutbox(t)
	js, stream, prefix := newStream(t)
	if _, err := telemetry.Setup(t.Context(), telemetry.Options{}); err != nil {
		t.Fatalf("telemetry: %v", err)
	}
	// The span of the request that wrote the event.
	written := trace.NewSpanContext(trace.SpanContextConfig{
		TraceID:    trace.TraceID{0x4b, 0xf9, 0x2f, 0x35},
		SpanID:     trace.SpanID{0x00, 0xf0, 0x67},
		TraceFlags: trace.FlagsSampled,
	})
	carrier := telemetry.Carry(trace.ContextWithSpanContext(t.Context(), written))
	// INSERT INTO outbox (event_id, subject, payload, trace_context) VALUES (...) — 和业务代码一样
	...
	ctx := telemetry.Extract(t.Context(), natsx.HeaderCarrier{Header: msg.Header})
	if got := trace.SpanContextFromContext(ctx).TraceID(); got != written.TraceID() {
		t.Errorf("message's trace ID is %s, want %s", got, written.TraceID())
	}
}
```

**这个测试有四个设计决定，每个都值得抄：**

| 决定 | 为什么 |
|---|---|
| **`Setup` 传空 `Options{}`** | 只装 propagator，不装 exporter。**不需要 Jaeger 就能跑** |
| 手工造一个 `SpanContext` | 不需要真的发一个 HTTP 请求，**模拟"某个请求写下了这条事件"** |
| 直接往 outbox 插一行 | 不经过业务代码，**只测 relay → NATS 这一个跳** |
| **从 stream 里读回消息、`Extract`、比 trace id** | 测的是**"到底传过去了没有"**，不是"代码里有没有调 Inject" |

💡 最后一行是重点。**它测的是链路，不是调用。** 如果只断言 `Inject` 被调用过，那这个测试会在"`Inject` 调了但 carrier 没挂到 msg 上"的时候通过——而那正是最可能发生的错误。

💡 `telemetry.Options{}` 那个空结构体也值得看一眼：它传进去的 `Service`/`Version`/`Env` 都是空字符串，`ratio` 会是 1.0，但**这些都无关紧要**——因为没有 exporter，provider 根本不会被创建。**这个测试只依赖 `Setup` 的第一行（propagator）。** 这恰好是 §10 那个"propagator 在 if 之前"的兑现。

### 全套测试在 tracing = no-op 下运行

`11:21:22` 之后他跑了**整个 test suite，带 `-race`**：wallet、auth、gateway、transfer、notification、platform 包，**全绿**，而"every one of them ran with tracing as a no-op"。

作者对它的定性是 **cheap insurance**（`11:20:53`）：**如果有人在重构里把这些 header 丢了，这个测试会变红，而不是让 trace 在 outbox 那里安静地断掉几个月。**

💡 **"安静地断几个月"是一个真实的失败模式**，而且它几乎必然发生：

- 没有编译错误（`Inject` 只是没被调用）
- 没有运行时错误（消息照发、事件照收）
- **没有用户可见的影响**（钱照走、邮件照发）
- 唯一的症状：某天你排查一个问题，发现 trace 到 outbox 就没了，而你以为"哦可能采样丢了"

**这类 bug 的平均发现时间以月计。** 而一个 40 行的测试把它变成以秒计。

💡 还记得 §10 那句 "**invisible until you switch it on**"（`11:21:38`）吗？整套测试在没有 exporter 的情况下通过，恰恰证明了**埋点不改变行为**。这是"可观测性代码"的特殊要求：**它必须是透明的——加了一堆 span，钱还是那样走，日志还是那样打，测试还是那样绿。**

如果埋点改变了行为（比如某个 span 让请求变慢、某个 `Carry` 让事务变长），那它不是可观测性，是 bug。

---

## 31. 一页总结

> `[11:22:24]` and **through the async hops, the trace context stored in the row, next to the work, and carried on in NATS headers**, so **one transfer is one trace**,

**译文**：而且**穿过了异步跳**：**trace context 存在那一行里、存在 work 旁边，然后由 NATS header 继续带下去**——所以**一笔转账就是一条 trace**。

### 这一集交付了什么

| 层 | 交付物 | 文件 |
|---|---|---|
| **trace** | HTTP 服务端/代理/客户端、gRPC 两侧、**每一条 SQL** | `httpx/observe.go`、`grpcx`、`postgres/tracing.go` |
| **异步 trace** | 行里的 `trace_context` + NATS header + `Carry`/`Extract` | `telemetry/carry.go`、迁移、`outbox/relay.go` |
| **日志 + 指标** | 每行带 `trace_id`；每路由一个 histogram（RED 三合一） | `logging/context.go`（6 行）、`httpx/observe.go` |
| **业务指标** | 完成数、步骤重试、outbox 积压、死信 | `transfer/metrics.go`、`outbox/metrics.go`、`consume.go` |
| **面板** | 一个 JSON 文件，7 个面板 | `deploy/grafana/dashboards/payments.json` |
| **测试** | 一个"便宜保险" | `outbox/relay_test.go` |

### 三根支柱的最终对照表

| | 日志 | 指标 | 追踪 |
|---|---|---|---|
| **写入时机** | 每次事件 | **抓取时**（GaugeFunc 现算） | 每个操作 |
| **成本随流量** | 线性 | **常数** | 线性 → **采样** |
| **能带 id** | ✅ | ❌ **绝不** | ✅ |
| **可跨服务** | 靠 trace_id 缝合 | 靠 `service` label 聚合 | **本质就是跨服务** |
| **能跨异步** | ✅（有 ctx 就行） | ✅（看的是表） | ✅ **只有存进 work 才能** |
| **失败长什么样** | 少一行 | `up == 0` / NaN | **没有数据**（和没流量一样） |
| **答案** | 为什么 | 出事了、哪一类 | 在哪、多长 |

### part 1 的收尾

`11:24:26` 他把 14 集数了一遍：**5 个服务，一个能正确搬钱、能扛住失败、并且能告诉你它在干什么的后端。**

我自己的盘点，14 集真正学到的东西（按"哪一集第一次出现"排）：

| 集 | 一个不会过期的想法 |
|---|---|
| 02 | 余额是推导出来的，不是存下来的 |
| 04 | 平台层不是复用代码，是**让每个服务在生产里行为一致** |
| 07 | 原子性的边界是 COMMIT |
| 08 | 快和能撤销，必须拆成两个东西 |
| 11 | 双写要么别做，要么用 outbox |
| 12 | 失败路径和成功路径一样需要设计 |
| 13 | 至少一次投递 → 处理必须两次无害 |
| **14** | **context 必须跟着 work 走** |

**最后这条是这一集唯一需要背下来的一句话。** 它同时解释了：为什么 `Carry` 是那个形状、为什么 context 要存进数据库行、为什么 NATS header 要带 `traceparent`、为什么 `Observe` 必须最外、为什么 `flush` 必须最后。

---

## 32. 我的补注

### ① 那个"两下点击"其实是三步，缺一步它就断

演示里从 panel 跳到 span，是靠**人手工**完成的：眼睛看到 p99 跳了 → 记住 route → 去 Jaeger 按 route + 时长过滤 → 找到 trace。

**这一步可以自动化，而且标准早就有了：exemplar。** histogram 的每次 `Observe` 可以挂一个 exemplar（一个 trace id），Grafana 会在图上画成小点，点开直达 trace。

代价：OTel Go 的 Prometheus exporter 要显式调 `ObserveWithExemplar`，而我们这里用的是**原生** `prometheus/client_golang`（§9 的选择）。所以要么在 `observe.go` 里改成：

改成 `ObserveWithExemplar(d, prometheus.Labels{"trace_id": ...})` 就行，只动 3 行；要么接受"手工两步"。作者没做，我猜是因为演示里"手工找"更有说服力——但**生产里你应该做**。

### ② head sampling 丢了 90% 的错误，这是本集最贵的妥协

§8 的方案是 **head sampling**：在 root 掷骰子，10% 保留。它的代价没有被说出来：**生产环境 100 次失败请求里，只有 10 条有 trace，90 条只剩 metrics 上 +1 和一行日志。** 而**你最想要 trace 的，恰恰是那 90 条**。

三条出路，按代价排：

| 方案 | 代价 |
|---|---|
| **tail sampling**（collector 按 trace id 缓冲，错误全留） | 多一个服务 + 内存 + 路由（§8 已列） |
| **错误强制采样**：在 `Observe` 里看到 5xx 时…… | **做不到**。采样标志在 root 就定了，之后不能改 |
| **提高整体比例到 100%** | 账单 |

所以第二行是一个重要的"不能"：**head sampling 一旦决定，事后无法补救**。这也解释了为什么"错误 100% + 正常 1%"这种需求**必须**靠 tail sampling——它需要"事后看结果"的能力，而 head sampling 在时间上根本到不了那个位置。

**一个诚实的结论：这套设计在开发环境完美，在生产环境需要 tail sampling 才能兑现"trace 说 where"。**

### ③ `code` label 里混着 4xx，而 4xx 不是错误

`requestDuration` 的 `code` 是原始状态码。于是 `code="404"`、`code="401"`、`code="429"` 都在里面，而 dashboard 上的 "Server errors per second" 用的是 `code=~"5.."`——**这个正则是对的**。

但你要小心两件事：

1. **`unmatched` 的 route 会吃掉所有 404**。一个拼错的 URL 会变成 `route="unmatched", code="404"`，你的 404 曲线里混着"客户端打错"和"我们删了一个路由"。
2. **限流 429 会让"错误率"看起来像故障**。演示里靠 `traffic.sh` 故意慢来避开它（§28）；生产里 429 应该单独看。

**指标的名字（`http_request_duration_seconds`）不重要，label 的组合方式才是它的语义。** 这一点在跨服务对比时尤其明显——五个服务共用一个指标名，如果不共用 label 语义，那个 dashboard 就是错的。

### ④ `pgx` 的 tracer 看不见"排队等连接"的时间

`TraceQueryStart` 只包住**语句执行**。而一次查询的完整时间还包括**从池里拿连接**和**归还连接**，这两段没有任何 span。

如果 `MaxConns` 打满了，你的 p99 会涨，而**每一条 SQL span 都很快**——于是"trace 说 where"这一刻**失灵了**。

正解是导出 pool 的指标：`pgxpool.Stat()` 里有 `AcquireCount`、`AcquireDuration`、`EmptyAcquireCount`（等了多少次空池）。**作者没有导**，而 `promhttp.Handler()` 的默认 registry 只带 Go runtime 的指标（goroutine、GC、内存）。

> **未插桩的等待是观测盲区。** 任何"排队"的地方（连接池、信号量、channel、NATS 发布队列）都需要自己的指标。

### ⑤ 两个小不对称

**`quiet()` 里的 `"/metrics"` 对网关是死代码。** 网关的 metrics 在独立端口 9080（§26），主 mux 上没有这条路由。无害，但它说明：**同一段中间件被五个服务共用，而它们的路由表不一样。**

**`trace_id` 不进响应头，`request_id` 进。** 这是对的：给客户端 trace id 会暴露我们的 trace id 格式，还让它能构造 `traceparent` 来"关联"我们的树（§15 的防护挡住了后果，但没必要开这个口子）。如果哪天要支持"客户报 trace id"，正确做法是给一个**不透明的关联 id**——那其实就是 request id。**这和你不会把内部 IP 写进错误响应是同一条纪律。**

### ⑥ 这套东西的"最小可用子集"

如果明天你要在一个新项目里照抄，**按这个顺序做**，每一步都有独立价值：

```
1. /metrics + promhttp            （一小时，白拿 up 指标和 Go runtime）
2. Observe 中间件 + route label    （一天，RED 三合一 + 有界基数）
3. trace_id 进日志                 （一小时，6 行代码，回报最高）
4. OTel + Jaeger + HTTP/gRPC 插桩  （一天，跨服务就通了）
5. Postgres tracer                （半天，慢查询可见）
6. Carry/Extract + 异步跳          （**取决于你有没有异步**，但这是唯一"必须设计"的部分）
7. 业务指标                        （半天，但你需要先想清楚"业务怎么算正常"）
```

**第 3 步的性价比高得不成比例**：6 行代码，让所有已经存在的日志立刻变成可搜索的。**而第 6 步是唯一不能"事后加"的**——它要求你**在写异步代码的那一刻**就把 context 存进 work 旁边。加在事后，你要改 schema、改查询、改所有写入点。

**可观测性里，只有异步那一块是"设计"，其余都是"配置"。**

---

## 33. 自测题

1. request id 为什么在 EP14 之前就"断死"了？断在哪两个跳上？这两个跳有什么共同点？
2. 为什么 trace 的树靠 `parent span id` 建，而不是靠时间戳？这对多副本部署意味着什么？
3. push（trace）和 pull（metric）在"服务挂了"这件事上分别长什么样？为什么这个差别决定了两个协议不一样？
4. 如果每个服务各自按 10% 采样，你会看到什么？为什么"半棵树"比"没有树"更糟？
5. tail sampling 能解决 head sampling 的什么问题？代价是什么（列三条）？
6. 为什么 `telemetry.Setup` 里设置 propagator 的那一行必须在 `if endpoint == ""` **之前**？
7. `resource` 为什么要手写，而不让 SDK 自动探测？默认的 resource 里有什么危险字段？
8. 为什么 histogram 的 p99 可以跨实例聚合，而 summary 的不行？给出那个关键的 PromQL 片段。
9. `Observe` 为什么必须是**最外层**中间件？如果它在 access log 里面会怎样？
10. `route := new(string)` 为什么必须是指针？换成 `string` 会怎样？
11. `Routes` 里的 `if *route == ""` 判断为什么必要？一个请求会经过几个 mux？
12. `WithPublicEndpointFn` 让外部 trace context 变成 **link** 而不是 **parent**，这防住了哪三件事？
13. 网关的代理 transport 为什么要写成 `otelhttp.NewTransport(&http.Transport{...})` 而不是 `otelhttp.NewTransport(http.DefaultTransport)`？
14. pgx tracer 里 `if !trace.SpanContextFromContext(ctx).IsValid() { return ctx }` 这四行为什么值钱？不做的话 Jaeger 里会多出什么？
15. `semconv.DBQueryText(d.SQL)` 为什么只放 SQL 不放参数？"traces are read by far more people than the database is" 这句话的含义是什么？
16. `ALTER TABLE ... ADD COLUMN ... DEFAULT '{}'` 为什么是 O(1)，而 `DEFAULT now()` 是 O(n)？为什么这一条在 outbox 上特别重要？
17. `sqlc.yaml` 里那行 `column: "*.trace_context"` 的 override 消除了哪一类 bug？
18. 为什么 `saga.go` 里 5 处 `log.Info` → `log.InfoContext` 是**功能改动**而不是风格改动？
19. 为什么 `init()` 里要把 `transfers_finished_total` 的每条序列都建成零？不建的话"第一笔转账"会怎样？
20. `Publish` → `PublishMsg` 这个改动里，如果漏掉 `jetstream.WithMsgID(...)` 会发生什么？为什么这个错误不会报错？
21. 为什么"每一次投递一个 span"能让你看见重试？如果每次投递复用同一个 span 会丢失什么？
22. `GaugeFunc` 相比"在 relay 里 `Inc()`"解决了哪三个问题？
23. 为什么查询失败时要返回 `NaN` 而不是 `0`？举出这个原则在本文里的另外两个实例。
24. 为什么 `telemetry.Setup` 失败要 `os.Exit(1)`，而不是 log 一条 warning 继续跑？
25. `Observe` 和 `Routes` 的顺序搞反了，症状是什么？为什么这个 bug "只有在 dashboard 上才看得见"？
26. 那个测试里为什么断言"从 stream 读回消息、Extract、比 trace id"，而不是断言"代码调用了 Inject"？
27. 从 p99 面板到那条慢查询，一共需要哪三步？exemplar 能把哪一步自动化？
28. 生产环境 10% 采样下，100 次 5xx 里有多少条有 trace？这个数字说明 head sampling 有什么固有缺陷？
