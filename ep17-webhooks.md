# EP17 讲义：Outbound Webhooks（把事件送出大楼）

- **视频** `13:00:54 – 13:53:37`（52 分钟）｜分支 `ep17` ｜ diff：`+1638 / -1`（28 个文件）
- **转录** `media/ep17.txt`（204 句，6,031 词）
- 时间戳是视频绝对时间

一句话：**webhook 是"至少一次投递 + 签名 + 可重试 + 可重放"；它的安全边界不在 URL 校验，而在真正建立连接那一刻的 dialer。**

> 这是全课程第一次**我们的系统主动向互联网发起请求**——前 16 集所有出站流量都是我们自己的 Postgres、NATS、Redis，或者我们自己写的服务。这一集开始，对面是一台**我们不控制、可能很慢、可能挂着、也可能被攻击者注册的服务器**。
>
> 也是第一次：**URL 是用户给的**。所有 SSRF 的故事都从这句话开始。

---

## 0. 上一集与本集的位置

> `[13:01:01]` Last time, we shipped it, probes that know the difference between alive and ready, migrations inside every binary, distroless images from one Dockerfile, a CI pipeline, and the whole system running in Compose.

**译文**：上一集我们把它交付了：知道 alive 和 ready 区别的探针、每个二进制里的迁移、一个 Dockerfile 出来的 distroless 镜像、一条 CI 流水线，以及整个系统跑在 Compose 里。

EP16 解决的是"**怎么把服务放上线**"，EP17 解决的是"**上线之后怎么跟外面的世界说话**"。

> `[13:01:15]` Today, our system starts talking to the outside world, **outbound webhooks**.

**译文**：今天，我们的系统开始和外面的世界说话：**出站 webhook**。

💡 注意 **outbound** 这个词。前面所有事件都在我们自己的基础设施里流动（outbox → NATS → 消费者）。Webhook 是同一个"事件驱动"思想的**边界延伸**：消费者从"我们的 notification 服务"变成了"商户的服务器"。**技术模型没变，信任模型全变了。**

---

## 1. 为什么要有 webhook：从轮询到推送

> `[13:01:53]` Imagine a merchant, an online shop, that takes payments through our API, a customer pays, and **the transfer is accepted with a 202**, **it's a saga, it completes a moment later**.

**译文**：想象一个商户，一家网店，通过我们的 API 收款。顾客付了钱，**转账以 202 被接受**，**它是一个 saga，片刻之后才完成**。

> `[13:02:09]` **It asks for the transfer again and again until it's completed.**

**译文**：它**一遍又一遍地问那笔转账，直到它完成**。

💡 轮询的延迟等于轮询间隔。为了低延迟就得密集轮询，于是**绝大多数请求返回的都是"还没完成"**。

> `[13:02:19]` A webbook turns it around, **the merchant gives us a URL once**, and when something happens **we call them a post with the event in the body**.

**译文**：webhook 把它反转过来：**商户给我们一个 URL，一次就够**；有事情发生时，**我们给他们发一个 POST，事件在 body 里**。

> `[13:02:43]` **which we don't control at all.**

**译文**：**而我们完全控制不了它。**

💡 这一句是整集所有设计决策的源头。控制不了意味着：它可能**超时**、可能**挂一天**、可能**重复收到**、也可能**是攻击者**。

| | 轮询（poll） | Webhook（push） |
|---|---|---|
| 谁发起 | 商户 | 我们 |
| 延迟 | 等于轮询间隔 | 事件发生后立刻 |
| 无效请求 | 绝大多数 | 零 |
| 商户要暴露什么 | 一个我们能调的 API | **一个 URL** |
| 我们挂了谁受影响 | 商户继续问，拿到错误 | 商户收不到，等重试 |

---

## 2. 四个难点：至少一次、信任、顺序、我们自己的网络

> `[13:02:46]` That last part is what makes it hard, **delivery is at least once, never exactly once**, when a request times out, **we can't tell whether they got it**,

**译文**：最后这一点才是难点所在：**投递是至少一次，永远不是恰好一次**。当一个请求超时，**我们无法知道对方收没收**，

> `[13:02:55]` so **we send it again**, and **receivers must skip what they've seen**.

**译文**：所以我们**再发一次**，而**接收方必须跳过它已经见过的**。

> `[13:03:00]` **That needs a stable id on every delivery**, receivers are slow, down for a deploy, or gone for the weekend, so **a short timeout, retries for about a day**,

**译文**：**这要求每次投递都有一个稳定的 id**。接收方可能很慢、可能因为发布而宕机、可能整个周末都不在，所以**超时要短、重试要持续大约一天**。

> `[13:03:22]` so **every delivery is signed**, and **the signature covers a timestamp**, so **an old one can't be sent again**.

**译文**：所以**每次投递都签名**，而且**签名覆盖时间戳**，这样**旧的投递不能重放**。

> `[13:03:42]` and **our own network, the URL is there to choose**, and **we connect to it from inside our infrastructure**, **we'll see why that's dangerous in a minute**.

**译文**：还有**我们自己的网络：URL 是任人选择的**，而**我们是从自己的基础设施内部去连它**，**马上就会看到这为什么危险**。

### 四个问题，四个答案

| 问题 | 现实 | 本集答案 |
|---|---|---|
| **至少一次** | 超时无法区分"没收到"和"收到了" | 稳定 `Webhook-Id` + 接收方去重 |
| **信任** | URL 公开，谁都能 POST | HMAC 签名，覆盖 id + 时间戳 + body |
| **顺序** | 重试会被新事件超车 | **不承诺顺序**；事件带全量状态 |
| **SSRF** | 用户给的 URL 指向我们的内网 | 注册时校验 + **连接时 dialer 再校验** |

💡 这四行里，**只有第四行是本集独有的**。前三个都是前 16 集已经建立的思想换个场景：稳定 id（EP11 的 `event.ID`）、幂等（EP12/13）、状态快照（EP12 的版本号）。**新东西是"我们主动出站"带来的攻击面。**

---

## 3. 为什么是第六个服务，而不是 notification 里的一个模块

> `[13:04:10]` **in one process with one pool of workers, slow merchants would hold up everybody's emails**, **the data is different too**, endpoints, signing secrets, a delivery log, **none of it belongs next to email records**,

**译文**：**在同一个进程、同一个 worker 池里，慢的商户会拖住所有人的邮件**；**数据也不一样**——endpoint、签名密钥、投递日志，**没有一样应该和邮件记录放在一起**。

> `[13:04:35]` **the cost of a sixth service is real**, an image, a database, a port, but **we've spent 16 episodes making that cheap**, so **a webhook service, and a lean one**, config, logging, probes, migrations, tracing, **all come from our platform packages**,

**译文**：**第六个服务的成本是真实的**——一个镜像、一个数据库、一个端口，但**我们花了 16 集把这件事变便宜**，所以**就做一个 webhook 服务，而且做得很薄**：配置、日志、探针、迁移、追踪，**全部来自我们的平台包**。

💡 这段话的价值在于它**没有说"微服务更好"**。它说的是：**"新服务的固定成本"已经被平台摊薄了，所以判断标准回到"失败是否隔离、数据是否属于同一件事"。**

| 维度 | 塞进 notification | 独立 webhook 服务 |
|---|---|---|
| 失败隔离 | 慢商户拖住邮件 | 互不影响 |
| 数据 | 邮件记录 + endpoint/secret/日志 | 自己的库 |
| 伸缩 | 一个旋钮管两件事 | 各自伸缩 |
| 增量成本 | 0 | 镜像 + DB + 端口（已被平台摊薄） |

---

## 4. 形状：一张表，两个身份

> `[13:05:07]` **a fan out**, it writes **one row per event per endpoint that wants it** into a table called webhook deliveries, **a worker claims the rows that are due**,

**译文**：一个**扇出**：它为每个事件、每个想要它的 endpoint 写**一行**，写进一张叫 webhook deliveries 的表；**一个 worker 认领到期的行**，

> `[13:05:22]` signs them, and posts them, **the merchant server verifies and answers**, and **notice the table does two jobs, it's the work queue, and it's the delivery log**, attempts,

**译文**：给它们签名、发出去；**商户服务器验证并回答**。而且**注意这张表干了两件事：它既是工作队列，又是投递日志**——尝试次数、

```
                       ┌──────────────────────┐
  transfer ──outbox──► │ transfer.stream      │
                       └──────────┬───────────┘
                                  │ durable consumer "webhook"
                                  ▼
                        ┌───────────────────┐
   gateway ──/v1/webhooks──►│ webhook service │
                        │  fanout → worker  │
                        └─────┬───────┬─────┘
                              │       │
                     webhook DB       │ POST + HMAC
                  (endpoints,         ▼
                   deliveries)   商户服务器
                                  （验证签名、去重、204）
```

💡 "**一张表两个身份**"是这一集最经济的设计。很多系统会做成两张表：`jobs`（队列）和 `delivery_log`（历史）。这里不需要，因为**投递的状态机本来就同时描述"该做什么"和"做过什么"**：

```
pending   → 队列里的一条待办
succeeded → 历史里的一条成功记录
failed    → 历史里的一条放弃记录
```

代价是：每次查日志都会碰到队列表的索引。**在"投递量 = 商户数 × 事件数"这个量级上，这个代价可以忽略。**

---

## 5. 数据库：endpoints 与 deliveries

> `[13:05:37]` last starters, response time, last error, and **when it's due next**, **a database of its own**, so **the index script gets a fifth line, create database webhook**,

**译文**：最后一次的状态、响应时间、最后一次错误，以及**下一次什么时候到期**。**它有自己的数据库**，所以**初始化脚本多了第五行：create database webhook**。

### 5.1 endpoints

```sql
CREATE TABLE webhook_endpoints (
    id          uuid        PRIMARY KEY,
    user_id     uuid        NOT NULL,
    url         text        NOT NULL,
    event_types text[]      NOT NULL,
    secret      text        NOT NULL,
    created_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX webhook_endpoints_user_id_idx ON webhook_endpoints (user_id);
```

💡 `event_types text[]` 而不是 join 表，是一个**刻意的反范式**：事件类型只有两种，校验在 API 层做了，数组让 fan-out 一条 `= ANY (...)` 就够。**第二个例子出现之前不要建抽象**——EP13 的 `money()` 那条规则在这里的数据库版本。

**`user_id` 上的索引**对应两条查询：列出我的 endpoint、删我的 endpoint。`DeleteEndpoint` 的 `WHERE id = $1 AND user_id = $2` 和它是**一对**：授权不是先查再判断，而是直接写进 `WHERE`。这样"删别人的"和"删不存在的"在代码里是同一个结果——**零行**，然后同一个 404。

### 5.2 deliveries

> `[13:06:47]` **each one belongs to an endpoint, and goes when the endpoint goes**, the event's id and type, and **the payload, the exact bytes we sign and send, stored once, so every retry sends the same thing**,

**译文**：**每一行属于一个 endpoint，endpoint 没了它也没了**；事件的 id 和类型，以及**payload——我们签名并发送的精确字节，只存一次，所以每次重试发的都是同一个东西**。

```sql
CREATE TABLE webhook_deliveries (
    id               uuid        PRIMARY KEY DEFAULT gen_random_uuid(),
    endpoint_id      uuid        NOT NULL REFERENCES webhook_endpoints (id) ON DELETE CASCADE,
    event_id         uuid        NOT NULL,
    event_type       text        NOT NULL,
    -- the exact bytes we sign and send, every time
    payload          bytea       NOT NULL,
    state            text        NOT NULL DEFAULT 'pending'
                                 CHECK (state IN ('pending', 'succeeded', 'failed')),
    attempts         integer     NOT NULL DEFAULT 0,
    next_attempt_at  timestamptz NOT NULL DEFAULT now(),
    last_status      integer     NOT NULL DEFAULT 0, -- 0: no response at all
    last_error       text        NOT NULL DEFAULT '',
    last_response_ms integer     NOT NULL DEFAULT 0,
    created_at       timestamptz NOT NULL DEFAULT now(),
    UNIQUE (endpoint_id, event_id)
);
CREATE INDEX webhook_deliveries_due_idx ON webhook_deliveries (next_attempt_at)
    WHERE state = 'pending';
```

💡 逐列看，每一列都在回答一个**运维问题**：

| 列 | 回答的问题 |
|---|---|
| `payload bytea` | **重试时发什么**（精确字节，不是重新序列化） |
| `state` + `CHECK` | 这条投递现在算什么（队列 / 历史） |
| `attempts` | 商户问"你们试了几次" |
| `next_attempt_at` | worker 问"现在该发谁" |
| `last_status` | 商户问"你收到了什么"（0 = 连响应都没有） |
| `last_error` | 商户问"为什么失败" |
| `last_response_ms` | 商户问"是不是我太慢" |

**注意 `last_status` 的 0。** 用 0 表示"没有 HTTP 响应"，而不是 NULL，是为了让列 `NOT NULL`、让排序和展示都简单。HTTP 状态码里 0 不是合法值，所以没有歧义。

> `[13:07:03]` **a unique key on the endpoint and the event**, so **an event NATS delivers twice can't make two deliveries**,

**译文**：**endpoint 和 event 上的唯一键**，这样**NATS 投递两次的事件不可能造出两条投递**。

> `[13:07:23]` and **a partial index on the due time, only over pending rows**, because **the worker asks what's due every second**,

**译文**：还有**到期时间上的一个部分索引，只覆盖 pending 的行**，因为**worker 每秒都在问"什么到期了"**。

💡 部分索引（partial index）在这里是**双重收益**：

1. **更小**：`succeeded` / `failed` 的行不进索引，而它们会永久累积。
2. **更准**：worker 的查询谓词是 `state = 'pending' AND next_attempt_at <= now()`，索引和谓词**逐字匹配**。

而 `UNIQUE (endpoint_id, event_id)` 就是 fan-out 的幂等键：EP07 的 `ON CONFLICT DO NOTHING` 第四次出现。**建表正着建，删表反着删**——down 迁移先删 deliveries，因为它指向 endpoints。

---

## 6. 七条查询：每条都藏着一个决定

### 6.1 创建与列表：唯一一次看见 secret

> `[13:07:40]` **creating an endpoint returns all of it, secret included, that's the only time anyone sees it**,

**译文**：**创建 endpoint 会返回全部字段，包括 secret——那是任何人唯一一次看到它**。

> `[13:07:55]` **listing endpoints never selects the secret, so no handler can leak it by accident**,

**译文**：**列出 endpoint 永远不 select secret，所以没有任何 handler 能不小心泄露它**。

```sql
-- name: ListEndpoints :many
-- Never the secrets: they're shown once, when an endpoint is created.
SELECT id, url, event_types, created_at FROM webhook_endpoints
WHERE user_id = $1
ORDER BY created_at;
```

💡 这是**用 SQL 的列清单做安全边界**，而不是靠 handler 里的 `if`。`SELECT *` + 序列化时删字段的做法，以后加一个字段或加一个 handler 就可能忘；明确列清单则让 **secret 根本没进内存**，想泄露也泄露不了。

### 6.2 FanOut：一条 INSERT 完成扇出 + 幂等

> `[13:08:10]` find out, in one statement, **insert a delivery for every endpoint of this user that subscribed to this event type, on conflict, do nothing, that's the idempotency**,

**译文**：用一条语句搞定：**为这个用户订阅了这个事件类型的每个 endpoint 插入一条投递，on conflict 就什么都不做——那就是幂等**。

```sql
-- name: FanOut :execrows
INSERT INTO webhook_deliveries (endpoint_id, event_id, event_type, payload)
SELECT id, @event_id::uuid, @event_type::text, @payload::bytea FROM webhook_endpoints
WHERE user_id = @user_id AND @event_type = ANY (event_types)
ON CONFLICT (endpoint_id, event_id) DO NOTHING;
```

💡 为什么 `SELECT` 里的参数要写 `::uuid`、`::text`、`::bytea`？因为参数在 `SELECT` 列表里**没有列可以对照**，Postgres 推断不出类型。**cast 是给类型系统的上下文。**

这里**没有事务**：单条 `INSERT ... SELECT` 本身就是原子的。**"一件事一条语句"是这个设计里反复出现的简化。**

### 6.3 ClaimDue：全集的核心查询

> `[13:08:43]` **claimed due is the heart of the worker**, and **we look at it properly on a slide in a moment**, for now **it picks due deliveries, skipping any that another worker has locked**,

**译文**：**claim due 是 worker 的心脏**，我们马上在幻灯片上好好看它；现在只要知道**它挑出到期的投递，跳过任何被别的 worker 锁住的**。

```sql
-- name: ClaimDue :many
UPDATE webhook_deliveries d SET next_attempt_at = now() + interval '1 minute'
FROM webhook_endpoints e
WHERE e.id = d.endpoint_id AND d.id IN (
    SELECT id FROM webhook_deliveries
    WHERE state = 'pending' AND next_attempt_at <= now()
    ORDER BY next_attempt_at
    LIMIT $1
    FOR UPDATE SKIP LOCKED
)
RETURNING d.id, d.event_id, d.payload, d.attempts, e.url, e.secret;
```

💡 这一条语句同时做了四件事：

1. **选**：`state='pending' AND next_attempt_at <= now()` + `ORDER BY` + `LIMIT`
2. **锁**：`FOR UPDATE SKIP LOCKED`（多 worker 不抢同一行）
3. **租**：`next_attempt_at = now() + 1 minute`（崩溃后一分钟自动复活）
4. **取**：`RETURNING` 直接把 URL/secret join 出来（省一次查询）

**一秒后，这一行就不再"到期"了**——即使 worker 还没发完。这就是租约。

### 6.4 RecordAttempt：下一次什么时候，由数据库算

> `[13:09:18]` **from now, plus some seconds, one clock decides what's due, the databases**, so **a server whose clock drifts can't send things early or late**,

**译文**：**从现在起，加上若干秒——只有一个时钟决定什么到期：数据库的时钟**。这样**一台时钟漂移的服务器不可能让东西发得太早或太晚**。

```sql
-- name: RecordAttempt :exec
UPDATE webhook_deliveries
SET attempts = attempts + 1, state = @state,
    next_attempt_at = now() + make_interval(secs => @retry_in_seconds),
    last_status = @last_status, last_error = @last_error, last_response_ms = @last_response_ms
WHERE id = @id;
```

💡 这和 EP07 的 claim 租约、EP13 的 `now()` 是**同一条规则**：**凡是"到期"这个概念，只允许一个时钟定义。** 多副本部署时，`time.Now()` 在五台机器上是五个不同的值；`now()` 在 Postgres 里是一个。

`@retry_in_seconds` 是 `float64`（Go 侧 `wait.Seconds()`），所以支持毫秒级退避——测试里用 `time.Millisecond`。

### 6.5 日志与重放

> `[13:32:39]` **why only the last attempt in the row, and not every attempt**, **a table of attempts gives the full history**, but **it grows with every retry of every delivery**,

**译文**：**为什么一行里只存最后一次尝试，而不是每一次**？**一张 attempts 表能给出完整历史**，但它**会随着每次投递的每次重试增长**。

> `[13:33:32]` **run the replay query for this user, and a 404 if nothing changed**, then **wake the worker, so it goes out now**, and **answer 202 accepted**,

**译文**：**跑这个用户的重放查询，如果没改到任何行就 404**。**然后唤醒 worker，让它现在发**，并**回答 202 Accepted**。

```sql
-- name: Replay :execrows
UPDATE webhook_deliveries d SET state = 'pending', attempts = 0, next_attempt_at = now()
FROM webhook_endpoints e
WHERE e.id = d.endpoint_id AND d.id = $1 AND e.user_id = $2;
```

💡 "**attempts 归零**"是一个产品决定：重放的语义是"**请把这件事再送一遍**"，而不是"继续之前那次失败"。所以计数从 1 重新开始，**日志里的历史仍然在**（`created_at` 不变），但这一行现在代表一次新的尝试序列。

`202` 而不是 `200` 也是语义正确：重放只是把状态改回 `pending` 并唤醒 worker，**HTTP 调用发出去了没有，这个响应不知道。**

---

## 7. 签名：Standard Webhooks

> `[13:10:07]` then **sqlc generate**, now signatures, **there's a spec for this, called standard webhooks**, which **several webhook providers agreed on**,

**译文**：然后 **sqlc generate**。现在说签名：**这件事有一个规范，叫 Standard Webhooks**，**几个 webhook 提供商都同意了它**。

💡 为什么"跟随规范"很重要：如果每家支付公司都自己发明签名格式，商户就要为每家写一个验证器。**规范的网络效应 > 自己那点设计自由。**

### 7.1 三个 header，一次签名

> `[13:10:25]` **every delivery carries three headers**, **webhook id, the events id, the same on every retry**,

**译文**：**每次投递带三个 header**：**webhook id，就是事件的 id，每次重试都一样**。

> `[13:10:55]` **keyed with the endpoint secret**, over the id, adult, the timestamp, adult, and the body, **only we and the merchant know the secret**, so **nobody else can produce a valid signature**,

**译文**：**用 endpoint 的 secret 做 key**，覆盖 id、**点**、时间戳、**点**、以及 body。**只有我们和商户知道这个 secret**，所以**别的任何人都造不出合法签名**。

💡 转录把 "a dot" 听成了 "adult"（见 §20）。真实签名串是：

```
v1,base64(HMAC-SHA256(secret, id + "." + timestamp + "." + body))
```

> `[13:11:29]` **with the timestamp signed, the receiver sees it's too old**, and can't be fooled by a new one, **with the id signed**,

**译文**：**时间戳被签名覆盖了，接收方就能看出它太旧**，不会被换上的新时间戳骗过；**id 被签名覆盖了**，

> `[13:12:33]` **secrets start with whsec underscore**, then **42 random bytes from cryptorand, in base64**,

**译文**：**secret 以 `whsec_` 开头**，然后**来自 crypto/rand 的 42 个随机字节，base64 编码**。

⚠️ 代码里是 **32 字节**，不是 42：

```go
func NewSecret() string {
	key := make([]byte, 32)
	rand.Read(key) // never fails, says crypto/rand
	return secretPrefix + base64.StdEncoding.EncodeToString(key)
}
```

💡 32 字节 = 256 位，正好是 HMAC-SHA256 的 key 长度。42 是转录错误（见 §20）。**前缀 `whsec_` 才是真有用的部分**：人眼能认、GitHub 的 secret scanner 能按前缀拦截泄露、日志里出现 `whsec_...` 时你知道该立刻轮换。

### 7.2 实现

```go
// mac returns v1, then the base64 HMAC-SHA256 of id.timestamp.body.
func mac(secret, id string, ts int64, body []byte) (string, error) {
	key, err := base64.StdEncoding.DecodeString(strings.TrimPrefix(secret, secretPrefix))
	if err != nil {
		return "", fmt.Errorf("signature: invalid secret: %w", err)
	}
	h := hmac.New(sha256.New, key)
	fmt.Fprintf(h, "%s.%d.", id, ts)
	h.Write(body)
	return "v1," + base64.StdEncoding.EncodeToString(h.Sum(nil)), nil
}
```

💡 `fmt.Fprintf(h, ...)` **不在内存里拼一个 `id.timestamp.` 字符串**，而是直接写进 hash 的状态；body 用 `h.Write(body)` 而不是 `WriteString(string(body))`——不复制、不转码。

**"body 原样"是签名能验证的前提。** 任何 `json.Unmarshal` → `json.Marshal` 的往返都可能改变字节（字段顺序、空格、`1.0` vs `1`），签名立刻失效。**这也是 `payload` 存 `bytea` 而不是 `jsonb` 的原因**：`jsonb` 会重新格式化，签名就对不上了。

### 7.3 Verify：顺序就是安全

> `[13:13:21]` and **refuse it if it's more than five minutes from our clock, in either direction**, **that check is cheap, and it comes before any cryptography**,

**译文**：然后**如果它和我们时钟相差超过五分钟就拒绝，两个方向都算**。**这个检查很便宜，而且它在任何密码学运算之前**。

```go
func Verify(h http.Header, secret string, body []byte, now time.Time) error {
	id, ts, sigs := h.Get(HeaderID), h.Get(HeaderTimestamp), h.Get(HeaderSignature)
	if id == "" || ts == "" || sigs == "" {
		return ErrMissingHeaders
	}
	sec, err := strconv.ParseInt(ts, 10, 64)
	if err != nil {
		return ErrTimestamp
	}
	if d := now.Sub(time.Unix(sec, 0)); d > Tolerance || d < -Tolerance {
		return ErrTimestamp
	}
	want, err := mac(secret, id, sec, body)
	...
```

💡 顺序是**成本从低到高**：

```
查 header 存在（3 次 map 查找）
  → 解析时间戳（1 次 ParseInt）
    → 检查容差（1 次减法）
      → 计算 HMAC（1 次 SHA-256 + 分配）
        → 常数时间比较
```

**越贵的检查越靠后**，这样攻击者用垃圾请求打你时，你在最便宜的那一步就返回了。

> `[13:13:54]` and **the comparison is HMAC dot equal**, **never double equals**, **equals stops at the first byte that differs**, so **how long it takes, tells an attacker how many bytes they got right**,

**译文**：还有**比较用 `hmac.Equal`**，**绝不用 `==`**。**`==` 在第一个不同的字节就停**，所以**花多长时间，就告诉攻击者他们猜对了多少字节**。

```go
	// Several signatures, separated by spaces, while a secret is rotated.
	for sig := range strings.FieldsSeq(sigs) {
		// In constant time: == stops at the first wrong byte, and how long it
		// takes tells an attacker how many bytes they got right.
		if hmac.Equal([]byte(sig), []byte(want)) {
			return nil
		}
	}
	return ErrNoMatch
```

💡 这是**时序攻击**（timing attack）的最小防御。理论上要猜中 32 字节的 HMAC，逐字节猜需要 32 × 256 次——听起来很多，但**在网络上，每次猜测的响应时间差可以被统计出来**（几千次采样）。`hmac.Equal` 无论输入如何都花**相同的时间**。

而 **header 里可以有多个签名，用空格分隔**，是为了商户轮换 secret 时我们能同时用新旧两个签，**任何一个匹配就算过**。

### 7.4 三个导出的错误

```go
var (
	ErrMissingHeaders = errors.New("signature: missing webhook headers")
	ErrTimestamp      = errors.New("signature: timestamp outside the tolerance")
	ErrNoMatch        = errors.New("signature: no signature matches")
)
```

💡 **"日志里说清楚，响应里什么都不说"**：

| 对象 | 看到什么 |
|---|---|
| 接收方的运维（日志） | `timestamp outside the tolerance` |
| 攻击者（HTTP 响应） | `invalid signature`，401 |

**给攻击者更多信息 = 给他一个 oracle。** 这和 EP04 的"500 不泄露内部错误"是同一条规则，只是这里连"哪一步失败"都不能说。

---

## 8. 签名测试：六行表，一行一个攻击

```go
	tests := []struct {
		name   string
		header http.Header
		body   []byte
		want   error
	}{
		{"valid", signed(secret, now), body, nil},
		{"tampered body", signed(secret, now), []byte(`{"type":"transfer.completed.v1","data":{"amount":9999}}`),
			signature.ErrNoMatch},
		{"wrong secret", signed(signature.NewSecret(), now), body, signature.ErrNoMatch},
		{"ten minutes old", signed(secret, now.Add(-10*time.Minute)), body, signature.ErrTimestamp},
		{"old, with a new timestamp", retimed, body, signature.ErrNoMatch},
		{"no headers", http.Header{}, body, signature.ErrMissingHeaders},
	}
```

💡 六行测试里，**"old, with a new timestamp" 是唯一一行需要额外构造的**，也是唯一一行**真正证明"为什么签时间戳"**的：

```
合法签名 = HMAC(secret, id + "." + old_ts + "." + body)
攻击者改成 new_ts
验证方算 HMAC(secret, id + "." + new_ts + "." + body) ≠ 合法签名
→ ErrNoMatch（不是 ErrTimestamp）
```

**注意它报的是 `ErrNoMatch`，不是 `ErrTimestamp`。** 因为时间戳检查通过了（新时间戳很新），失败发生在密码学那一步。**这个区分本身就是测试的价值**：它证明攻击者不能通过"换时间戳"来绕过。

`errors.Is(err, tt.want)` 当 `tt.want == nil` 时，只有 `err == nil` 才通过——**一行断言同时覆盖成功和失败**。

---

## 9. SSRF：URL 是用户给的

> `[13:15:48]` on most clouds **169 to 54, 169 to 54 is the metadata service**, **it hands out the machine's credentials to anyone who asks from the machine**,

**译文**：在大多数云上，**169.254.169.254 是 metadata 服务**，**它把机器的凭据交给任何从这台机器上发问的人**。

> `[13:16:10]` **a private address could reach one of our own services which trusts its network**, and **a perfectly normal looking name can resolve to a loopback address, maybe only after we've checked it**, so **when an endpoint is registered, HTTPS only, in production**,

**译文**：**一个私有地址可能连到我们自己的某个信任内网的服务**；而**一个看起来完全正常的域名可以解析到 loopback 地址——也许就在我们检查之后才变成那样**。所以**注册 endpoint 时，生产环境只允许 HTTPS**。

💡 三种 SSRF 攻击，从直接到阴险：

| 攻击 | URL | 防御点 |
|---|---|---|
| 直接打 metadata | `http://169.254.169.254/...` | 注册时 `checkAddr` |
| 打内网服务 | `http://10.0.0.5/admin` | 注册时 + dialer |
| **DNS rebinding** | `http://evil.example`（先解析到 1.2.3.4，检查后改到 127.0.0.1） | **只有 dialer 能防** |

**第三种是为什么注册时检查不够。** 你检查 URL 的那一刻，域名解析到公网 IP；你真正发请求时，DNS 可能已经改成内网 IP。**检查和使用之间有一个时间窗（TOCTOU）。**

> `[13:16:25]` **no credentials in the URL, and no IP address that's internal**, and more important, **every time we connect, our dialer checks the address it's actually connecting to, after DNS**,

**译文**：**URL 里不能有凭据、不能是内网 IP**；而更重要的是，**每次连接时，我们的 dialer 检查它真正要连的地址——在 DNS 之后**。

### 9.1 `checkURL`：能查的当场查

```go
func checkURL(raw string, production bool) error {
	u, err := url.Parse(raw)
	switch {
	case err != nil || u.Host == "" || (u.Scheme != "https" && u.Scheme != "http"):
		return errors.New("must be an absolute http or https URL")
	case production && u.Scheme != "https":
		return errors.New("must be https")
	case u.User != nil:
		return errors.New("must not contain a username or password")
	}
	if ip, err := netip.ParseAddr(u.Hostname()); err == nil {
		return checkAddr(ip, production)
	}
	return nil // a name: the dialer checks what it resolves to, every time
}
```

💡 三个检查各有理由：绝对 URL 让错误在注册时就清楚；生产只允许 HTTPS，因为 body 里有金额、用户 id、事件类型，**明文 HTTP 等于把这些广播给路径上的每个人**；禁止 userinfo，因为 `https://user:pass@host/` 会让凭据出现在日志、代理、以及 `url.Error` 里。

### 9.2 `checkAddr`：地址本身的分类

```go
func checkAddr(ip netip.Addr, production bool) error {
	ip = ip.Unmap()
	if ip.IsUnspecified() || ip.IsLinkLocalUnicast() || ip.IsMulticast() ||
		production && (ip.IsLoopback() || ip.IsPrivate()) {
		return fmt.Errorf("must not point at %s, an internal address", ip)
	}
	return nil
}
```

💡 `Unmap()` 为什么重要：`::ffff:127.0.0.1` 在字符串层面**不是** `127.0.0.1`，但连上去是同一台机器。不做 unmap，`IsLoopback()` 可能返回 false。这是**绕过这类检查的经典手法**。

| 地址 | 为什么拒绝 | 开发环境 |
|---|---|---|
| `0.0.0.0` / `::`（unspecified） | 连它等于连本机，行为依赖平台 | **总是拒绝** |
| `169.254.0.0/16`（link-local） | **云 metadata、凭据** | **总是拒绝** |
| multicast | 不是单播目的地 | **总是拒绝** |
| `127.0.0.1`（loopback） | 我们自己的服务 | 生产拒绝，开发允许 |
| `10/8`、`172.16/12`、`192.168/16` | 我们的内网 | 生产拒绝，开发允许 |

**开发环境允许 loopback 和 private，是因为**接收方就跑在这台笔记本上（`host.docker.internal`），测试用 `httptest` 也监听 loopback。**metadata 地址永远拒绝，因为没有任何合法用途。**

### 9.3 dialer：真正的防线

> `[13:18:06]` **after DNS resolve the name, for every connection, does the check that can't be fooled by DNS**, **10 seconds for the whole delivery**, a receiver should answer at once,

**译文**：**在 DNS 解析完名字之后、对每一个连接**，做那个**不会被 DNS 骗过**的检查。**整个投递 10 秒**——接收方应该立刻回答。

```go
	dialer := &net.Dialer{
		Timeout: 5 * time.Second,
		Control: func(_, address string, _ syscall.RawConn) error {
			ap, err := netip.ParseAddrPort(address)
			if err != nil {
				return err
			}
			return checkAddr(ap.Addr(), production)
		},
	}
```

💡 `Control` 的调用时机是**关键**：它在 socket 创建之后、`connect(2)` 之前，**地址已经是 DNS 解析的最终结果**。所以域名解析到 `10.0.0.5` 会被拒；域名先解析到公网、后来改成 `127.0.0.1`，**每次连接都重新解析，每次都检查**。

**这是唯一一个"检查和使用之间没有窗口"的位置。** 因为它检查的就是即将 `connect` 的那个地址。

> `[13:16:40]` **no redirects, and no proxy**, in development, private addresses are allowed, so **a receiver on this laptop works, the metadata address never is**,

**译文**：**不跟随重定向，也不用代理**。开发环境允许私有地址，所以**这台笔记本上的接收方能工作**；而 metadata 地址永远不行。

> `[13:18:37]` and **redirects aren't followed, a redirect is a failed delivery, not an invitation to post our signed payload somewhere else**,

**译文**：**不跟随重定向：一次重定向就是一次失败的投递，而不是一个把我们的签名 payload POST 到别处的邀请**。

💡 两个"看起来无害"的默认值，在这里都是洞：

| 默认行为 | 为什么危险 |
|---|---|
| **跟随重定向** | 公网 URL 302 到 `http://169.254.169.254/`，`http.Client` 会带着签名 body 去 POST |
| **使用环境代理**（`ProxyFromEnvironment`） | 代理替我们建立连接，**dialer 的 Control 根本不会跑** |

所以 `Transport` 里**故意不设 `Proxy`**（零值 = 不用代理）。**"我们的检查没跑"比"检查失败"更可怕**，因为它静默。

---

## 10. API：五条路由，一个 `wake` 函数

```go
var EventTypes = []string{transferevents.Completed, transferevents.Failed}

var (
	ErrEndpointNotFound = fmt.Errorf("webhook endpoint %w", apperr.ErrNotFound)
	ErrDeliveryNotFound = fmt.Errorf("webhook delivery %w", apperr.ErrNotFound)
)
```

💡 两个错误都包装 `apperr.ErrNotFound`，于是 EP04 的 `classify` 自动把它们变成 404。**错误映射在平台层做了一次，每个服务都免费获得。**

> `[13:19:27]` the api holds the queries, whether we're in production, and **wake, a function that tells the worker there's something new to send**, so **a replay goes out at once**,

**译文**：API 持有 queries、当前是不是生产环境，以及 **wake——一个告诉 worker"有新东西要发"的函数**，这样**重放会立刻发出去**。

💡 为什么是一个 `func()` 而不是 `*Worker`？因为 **API 不需要知道存在一个 worker**，它只需要知道"有东西想听新工作"。测试里它可以是一个什么都不做的函数。**接口越窄，测试越轻**——不需要定义一个 `interface{ Wake() }`，一个 `func()` 就够了。

### 10.1 创建：校验一次说完

```go
	var v apperr.ValidationError
	if err := checkURL(req.URL, a.production); err != nil {
		v.Add("url", err.Error())
	}
	unknown := func(t string) bool { return !slices.Contains(EventTypes, t) }
	if len(req.EventTypes) == 0 || slices.ContainsFunc(req.EventTypes, unknown) {
		v.Add("event_types", "must list one or more of "+strings.Join(EventTypes, ", "))
	}
	if err := v.Err(); err != nil {
		return err
	}
```

💡 "**一次报告所有问题**"是 EP04 `ValidationError` 的收益。对比两种 API 体验：一次一个错误要"改 URL → 提交 → 再改事件类型 → 提交"；一次给全，开发者一次改完。**实现成本只是"不要 return 在第一个错误上"。**

> `[13:20:53]` **couldn't we hash it like a password? No, HMAC needs the secret itself to sign**,

**译文**：**我们不能像密码一样把它 hash 吗？不能，HMAC 需要 secret 本身来签名**。

💡 这是本集最容易搞混的一点：

| 场景 | 存储方式 | 为什么 |
|---|---|---|
| 用户密码 | **单向 hash**（bcrypt/argon2） | 只需要"验证是不是同一个"，不需要还原 |
| Webhook secret | **可还原**（明文 / 加密） | 每次投递都要**用它算 HMAC** |

**hash 是不可逆的，而签名需要原始 key。** 生产环境用 KMS 做信封加密：数据库里存密文，启动时解密到内存（EP21 详谈）。

创建时还有三个细节：`user_id` **永不来自 body**，只能来自 token；UUID **v7**（按时间可排序）；响应 **201 + 完整对象**，这是"secret 只显示一次"的唯一交付方式。

### 10.2 列表与删除

💡 **"列出我的"和"只列出我的"是同一个实现**——`WHERE user_id = $1` 同时完成了查询和授权。删除同理，`n == 0` 时返回 404，"别人的"和"不存在的"对调用者来说**没有区别**。

**级联删除是一个产品决定**，作者明确说出了它的代价：删了 endpoint，历史没了。软删除是备选，但会引入"已删除但仍可查"的复杂度（每个查询都要 `WHERE deleted_at IS NULL`）。**在这个阶段，硬删除 + 级联是对的。**

---

## 11. 投递的内容：一个公共契约

```go
type Payload struct {
	ID        uuid.UUID       `json:"id"`
	Type      string          `json:"type"`
	CreatedAt time.Time       `json:"created_at"`
	Data      json.RawMessage `json:"data"`
}
```

> `[13:21:59]` **it's our public contract now, so it's a type of its own**, **our internal events can change**,

**译文**：**它现在是我们的公共契约，所以它是自己的一个类型**。**我们内部的事件可以变**。

> `[13:22:18]` **never stale, and nothing sensitive in transit, at the cost of a round trip, either is fine, as long as it's a decision**,

**译文**：**永不陈旧，传输中也没有敏感数据，代价是一次往返。两种都行，只要它是一个决定**。

💡 这是本集最好的一张对比表：

| | 全量事件（这里） | 薄事件（Stripe 风格） |
|---|---|---|
| body | 整笔转账 | 一个 id |
| 接收方 | **直接处理** | 再 GET 一次 |
| 数据新鲜度 | **事件发生时的快照** | 读取时的最新状态 |
| 敏感数据 | 在途（已签名、HTTPS） | 不在 webhook 里 |
| 失败模式 | 无额外失败 | **多一次可能失败的请求** |

**关键认知：全量事件是"快照"，不是"当前值"。** 一个 10 分钟前签发的 `transfer.completed` 携带的是**当时**的金额和状态。如果转账后来被退款，这个事件**不会变**——退款是**另一个事件**。这是 EP13 那条"事件里放过去的事实"的延续。

**作者说"either is fine, as long as it's a decision"** —— 这句话值得抄下来。**最糟的不是选错，而是没意识到自己在选。**

---

## 12. FanOut：一个自己的消费者

> `[13:22:52]` **the first time it's created, it starts from now, not with the month of history**, **explicit acts, and 30 seconds to act**, **same pattern as the notification service**,

**译文**：**它第一次被创建时，从"现在"开始，不是从一个月的历史开始**；**显式 ack，30 秒内回答**。**和 notification 服务同一个模式**。

> `[13:23:07]` **why a consumer of our own, and not the notification services**, **every durable consumer keeps its own position in the stream**, **both services get every transfer event independently**,

**译文**：**为什么用我们自己的消费者，而不是 notification 的**？因为**每个持久消费者在流里保留自己的位置**，**两个服务各自独立地收到每一个 transfer 事件**。

💡 这是"**同一个流，多个独立消费者**"的关键性质：

```
transfer.stream
   ├─ durable "notification"  → 自己的 ack floor
   └─ durable "webhook"       → 自己的 ack floor
```

它们**不共享进度**。如果 webhook 服务挂了三天，notification 照常发邮件；webhook 恢复后从它自己的位置继续。**这和"共享一个消费者组"是相反的模式**：共享组是**分摊工作**（水平扩展），独立消费者是**各自完整**（不同用途）。

> `[13:23:40]` **then free outcomes, and decodable, log it, and terminate it, so NATS stops delivering it**, **any other error, like the database being down, knack it with a delay**,

**译文**：然后**三种结果：解不开的，记日志、terminate 它，让 NATS 停止投递**；**任何其他错误，比如数据库挂了，就带延迟 Nak 它**。

```go
	n, err := f.fanOut(ctx, msg.Data())
	switch {
	case errors.Is(err, errUndecodable):
		f.logger.ErrorContext(ctx, "dropping event", "subject", msg.Subject(), "err", err)
		msg.Term() // retrying can't fix it
	case err != nil:
		f.logger.WarnContext(ctx, "fan out failed, retrying", "err", err)
		msg.NakWithDelay(5 * time.Second)
	default:
		if n > 0 {
			f.wake()
		}
		msg.Ack()
	}
```

💡 三个分支对应三种**错误可修复性**：

| 错误 | 可修复？ | 动作 |
|---|---|---|
| JSON 解不开 | ❌ 发布者的 bug | `Term`（永久放弃） |
| 数据库挂了 | ✅ 等它恢复 | `NakWithDelay(5s)` |
| 成功（哪怕 0 行） | — | `Ack` + 有行才 `wake` |

**`n > 0` 才 wake** 是一个小优化：如果这个用户没有订阅这个事件，fan-out 插入 0 行，唤醒 worker 只会让它空跑一次查询。

而 **payload 只序列化一次、以字节存进 `bytea`**，保证所有 endpoint 收到**完全相同**的 body，且以后每次重试**原样取出**——不重新序列化，就不会因为字节变化让签名失效。

---

## 13. Worker：claim 是租约，不是锁

> `[13:25:15]` **you saw it in our outbox relay, but unlike the relay, we don't hold the transaction open while we work**,

**译文**：**你在我们的 outbox relay 里见过它；但和 relay 不同，我们不会在工作期间一直开着事务**。

> `[13:25:32]` **holding row locks during HTTP calls to slow merchants would tie up connections for seconds at a time**, **instead, the update commits at once**,

**译文**：**在对慢商户做 HTTP 调用期间一直持有行锁，会一次占住连接好几秒**。**相反，UPDATE 立刻提交**。

💡 这是本集最重要的架构对比：**EP11 的 relay 持有锁，EP17 的 worker 不持有。**

| | EP11 outbox relay | EP17 webhook worker |
|---|---|---|
| 锁的范围 | **事务内**，发布到 NATS 期间 | **一条 UPDATE**，立即提交 |
| 工作耗时 | 毫秒（NATS publish） | **秒级**（HTTP 到慢商户） |
| 崩溃恢复 | 事务回滚，消息还在 | **租约到期，重新到期** |
| 为什么可以不同 | 发布快 | **HTTP 可能 10 秒** |

**"能不能在锁里做 IO"的答案取决于 IO 的时长。** 毫秒级的 NATS publish 可以在事务里；秒级的 HTTP 不行。

> `[13:25:49]` **if our worker crashes mid-batch, nothing is lost**, **a minute later, those deliveries are simply due again, and someone sends them**,

**译文**：**如果我们的 worker 在批次中途崩溃，什么都不会丢**：**一分钟后，那些投递又到期了，有人会发它们**。

💡 租约的设计就是"用时间换安全"：

```
claim 时：next_attempt_at = now + 1min
  ├─ 正常工作：RecordAttempt 写入真正的下次时间 → 覆盖租约
  ├─ 崩溃：租约到期 → 一分钟后再次"到期" → 被重新 claim
  └─ 卡住 10 秒：仍在租约内 → 别人不会碰
```

**没有"恢复任务"，没有"孤儿清理"。** 租约本身就是恢复机制——这正是 EP13 "no recovery code anywhere" 的同一种思路。

---

## 14. 重试日程：一天多，带抖动

```go
// Schedule is how long we wait before each retry: a day and a bit, in all, so
// a receiver that's down overnight still gets everything.
var Schedule = []time.Duration{
	5 * time.Second, 5 * time.Minute, 30 * time.Minute,
	2 * time.Hour, 5 * time.Hour, 10 * time.Hour, 10 * time.Hour,
}
```

| 尝试 | 距上次等待 | 累计（约） |
|---|---|---|
| 1 | 立即 | 0 |
| 2 | 5 秒 | 5 秒 |
| 3 | 5 分钟 | 5 分 5 秒 |
| 4 | 30 分钟 | 35 分 |
| 5 | 2 小时 | 2 小时 35 分 |
| 6 | 5 小时 | 7 小时 35 分 |
| 7 | 10 小时 | 17 小时 35 分 |
| 8 | 10 小时 | **27 小时 35 分** |

> `[13:26:20]` **long enough for someone to be paged and fix it, and ten, and ten again, about 27 hours in all**, so **a receiver that's down on a weekend night**,

**译文**：**长到有人被叫醒并修好**；然后 10 小时、再 10 小时——**总共约 27 小时**。所以**一个周末夜里挂掉的接收方**，仍然能拿到全部。

💡 这个日程的形状是**指数退避 + 长尾**：

- **前 3 次很密**（5 秒、5 分、30 分）：覆盖"瞬时抖动"和"发布回滚"——**大多数故障在这段时间内恢复**
- **后 4 次很疏**（2h、5h、10h、10h）：覆盖"有人被叫醒修好"和"周末没人"
- **总共约一天**：跨过一夜，跨过一个工作日

作者还提到**本集没有实现**的一步：连续失败好几天的 endpoint 会被**自动禁用**，owner 收到邮件。必要性在于：一个坏 endpoint 会**永久占用重试预算**，日志里会堆垃圾。**"自动禁用 + 通知"把运维负担从我们的队列转移到商户的信箱。**

> `[13:27:08]` **without it, when a big receiver comes back after an outage, every delivery that failed at the same moment retries at the same moment, and knocks it over again**,

**译文**：**没有它，当一个大的接收方从故障中恢复时，所有在同一时刻失败的投递会在同一时刻重试，然后再次把它打翻**。

```go
func (w *Worker) retry(attempts int) (string, float64) {
	if attempts > len(w.Schedule) {
		return "failed", 0
	}
	// Up to a tenth more, at random: when a receiver comes back, its retries
	// arrive spread out, instead of all at once.
	wait := w.Schedule[attempts-1]
	wait += rand.N(wait/10 + 1)
	return "pending", wait.Round(time.Millisecond).Seconds()
}
```

💡 注意这里的抖动是 **[d, 1.1d]**，**只往上加，不往下减**。这和 EP06/EP13 的 full jitter `[0, d)` / `[d/2, d]` 不同：

| 策略 | 区间 | 特点 |
|---|---|---|
| full jitter | [0, d) | 最分散，但可能过早重试 |
| 这里 | **[d, 1.1d]** | **保证不早于计划**，只打散"同时" |

**为什么可以只往上？** 因为 webhook 的重试**没有"越早越好"的收益**——商户只要求"最终到达"。而往上加 10% 就足以把 1000 个同时的重试打散到 100 秒的窗口里。

**这些数字是可配置的**（`WEBHOOK_RETRY_SCHEDULE`），所以演示能用 `5s,10s,20s,40s` 把 27 小时压进一分钟。

---

## 15. 指标与主循环

> `[13:27:55]` **someone's integration is broken, the label has three possible values, and only three**, **never put an endpoints URL, or id in a label**, **every new merchant would create a new time series**,

**译文**：**某个人的集成坏了**。**这个标签只有三个可能的值，且只有三个**。**永远不要把 endpoint 的 URL 或 id 放进标签**——**每个新商户都会创造一条新的时间序列**。

💡 这是**基数爆炸**（cardinality explosion）的教科书例子：

```
label "state" ∈ {succeeded, pending, failed}     → 3 条序列
label "endpoint_id" ∈ 每个 endpoint              → 10,000 个商户 = 10,000 条序列
```

Prometheus 的每条时间序列都占内存和磁盘，而且**标签组合是笛卡尔积**——如果再乘上 `status_code`，就是几万条。**规则：标签的值必须是"有限的、可枚举的、你会用来聚合的"。** 商户 id 属于**日志**，不属于**指标**。

**这个计数器回答的问题**：`rate(...{state="failed"}[5m])` 爬升 = 有投递被永久放弃 → **告警**；`pending` 高 = 健康的抖动；`succeeded / total` = 商户集成的健康度。**在商户发现之前，我们先知道。**

> `[13:28:43]` **a wake channel with room for one**, **wake never blocks**, **if a wakeup is already waiting, another one adds nothing**, **a hundred replays in a row become one wakeup**,

**译文**：**一个容量为 1 的 wake channel**。**wake 永不阻塞**：**如果已经有一个唤醒在等着，再来一个也不增加什么**。**连续一百次重放会变成一次唤醒**。

```go
func (w *Worker) Wake() {
	select {
	case w.wake <- struct{}{}:
	default: // a wake-up is already waiting
	}
}
```

💡 这是**信号量合并**（coalescing）的经典写法：`select` 发送成功就放入唤醒，channel 满就走 `default` 丢弃。**"容量 1 + 非阻塞发送"** 保证了：

- 发送方**永远不会因为 worker 忙而阻塞**（API 请求不会被拖慢）
- 不会积累 100 个无用的唤醒
- **一次唤醒足以看到所有新工作**（因为 worker 查的是数据库，不是消息）

```go
	for {
		n, err := w.DeliverDue(ctx)
		if err != nil && ctx.Err() == nil {
			w.logger.Warn("deliver webhooks", "err", err)
		}
		if n == batchSize {
			continue // there may be more, right now
		}
		select {
		case <-ctx.Done():
			return
		case <-w.wake:
		case <-tick.C:
		}
	}
```

💡 三个退出条件和一个优化：`n == batchSize` → **满批说明可能还有**，立刻再来一轮；`<-w.wake` → 新工作；`<-tick.C` → **每秒检查一次到期**；`<-ctx.Done()` → 关闭。

**为什么需要每秒 tick？** 因为"重试到期"**没有事件通知**——是时间本身让 `next_attempt_at` 变成过去。所以必须轮询。**这就是部分索引存在的理由**：这个每秒一次的查询必须极便宜。

> `[13:29:35]` **notice context without cancel, once we've claimed a batch, we finish it and write it down, even if we are shutting down**, **abandoning it halfway would leave those deliveries waiting out their lease**,

**译文**：**注意 `context.WithoutCancel`：一旦我们认领了一批，就把它做完并写下来，即使我们正在关闭**。**半路放弃会让这些投递白等它们的租约**。

💡 代价是：关闭时，一批 20 个投递会**全部做完**（最多 10 秒）。这是**故意的**——不然它们要等 1 分钟租约。

---

## 16. `deliver` 与 `send`：一次尝试的完整生命周期

```go
func (w *Worker) deliver(ctx context.Context, d webhookdb.ClaimDueRow) {
	start := time.Now()
	status, err := w.send(ctx, d)
	attempt := webhookdb.RecordAttemptParams{
		ID: d.ID, State: "succeeded", LastStatus: int32(status),
		LastResponseMs: int32(time.Since(start).Milliseconds()),
	}
	log := w.logger.With("delivery", d.ID, "attempt", d.Attempts+1, "status", status)
	if err != nil {
		attempt.LastError = err.Error()
		attempt.State, attempt.RetryInSeconds = w.retry(int(d.Attempts) + 1)
		log.Warn("webhook failed", "state", attempt.State, "retry_in_s", attempt.RetryInSeconds, "err", err)
	} else {
		log.Info("webhook delivered", "ms", attempt.LastResponseMs)
	}
	attempts.WithLabelValues(attempt.State).Inc()
	if err := w.q.RecordAttempt(ctx, attempt); err != nil {
		log.Error("record attempt", "err", err) // the lease runs out, and it's sent again
	}
}
```

💡 注意 `RecordAttempt` 失败时的行为：**只记日志，不重试**。因为记录失败 → 数据库里 `next_attempt_at` 还是 claim 时的 `now + 1min` → 一分钟后它又"到期" → **被重新发送**。结果：商户可能收到重复（如果第一次其实成功了）。**这是"至少一次"的又一次体现**：宁可重复，不可丢失。而商户有 `Webhook-Id`，所以重复是安全的。

> `[13:31:32]` **when there's no response at all, the client's error wraps the reason in the method and the url**, which **the merchant already knows, so we keep only the reason**,

**译文**：**完全没有响应时，client 的错误把原因包在 method 和 URL 里**——**那些商户已经知道，所以我们只保留原因**。

```go
	resp, err := w.client.Do(req)
	if err != nil {
		// Do's errors are *url.Error: the method and the URL, which the
		// merchant knows, around what actually went wrong.
		return 0, errors.Unwrap(err)
	}
```

💡 `errors.Unwrap` 剥掉的是 `*url.Error`：

```
Post "http://host.docker.internal:8090/webhooks": dial tcp 172.17.0.1:8090: connect: connection refused
└────────────────── *url.Error ──────────────────┘ └──────────── 真正的原因 ────────────┘
```

**去掉前半段，日志里只剩 `dial tcp ...: connection refused`。** 因为 URL 已经在日志的其他字段里。**信息不重复，日志更短。**

> `[13:32:07]` but **a receiver can't make us read forever**, **any status in the 200s is a success, anything else is a failure**,

**译文**：但**接收方不能让我们永远读下去**。**任何 2xx 都是成功，其他都是失败**。

💡 三个细节：

1. **必须读 body 才能复用连接**：HTTP/1.1 的 keep-alive 要求 body 被完整消费。不读就 `Close()`，连接会被丢弃。
2. **`LimitReader(64<<10)` 防止恶意/失控的接收方**：一个返回 10GB body 的 endpoint 不能拖住我们的 worker。
3. **2xx 全部算成功**：200、201、202、204 都行。**我们只关心"你收下了没有"，不规定你返回什么。**

而 **`User-Agent: payments-webhooks/1`** 也是契约的一部分：商户在日志里能认出我们，能按 UA 做过滤或限流。

---

## 17. 投递日志与重放 API

```go
	endpoint, err := uuid.Parse(r.URL.Query().Get("endpoint"))
	if err != nil {
		var v apperr.ValidationError
		v.Add("endpoint", "must be the ID of one of your endpoints")
		return v.Err()
	}
```

💡 endpoint 从 query string 来，不是路径参数——因为它是**过滤条件**（哪个 endpoint 的日志），不是资源身份。解析失败是 422（`ValidationError` 的映射）。

```go
func (a *API) replay(w http.ResponseWriter, r *http.Request) error {
	id, err := uuid.Parse(r.PathValue("id"))
	if err != nil {
		return ErrDeliveryNotFound
	}
	user, _ := authn.UserID(r.Context())
	n, err := a.q.Replay(r.Context(), webhookdb.ReplayParams{ID: id, UserID: user})
	if err != nil {
		return err
	}
	if n == 0 {
		return ErrDeliveryNotFound
	}
	a.wake()
	httpx.WriteJSON(w, r, http.StatusAccepted, map[string]string{"id": id.String(), "state": "pending"})
	return nil
}
```

💡 注意 `n == 0` 同时覆盖两种情况：**投递不存在**，或者**不是你的**。两者都返回 404，调用者无法区分——这是有意的（不泄露"这个 id 存在但不属于你"）。

`{"deliveries": [...]}` 而不是裸数组，是为了**以后能加字段**（`next_cursor`、`total`）而不破坏客户端。EP05 的分页响应也是这个形状。

---

## 18. 测试：真的 Postgres，真的签名验证

```go
func receiver(t *testing.T, secret string, fails int32) (*httptest.Server, *atomic.Int32) {
	var got atomic.Int32
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		body, _ := io.ReadAll(r.Body)
		if err := signature.Verify(r.Header, secret, body, time.Now()); err != nil {
			t.Errorf("delivery %d: %v", got.Load()+1, err)
		}
		if got.Add(1) <= fails {
			w.WriteHeader(http.StatusServiceUnavailable)
			return
		}
		w.WriteHeader(http.StatusNoContent)
	}))
	t.Cleanup(srv.Close)
	return srv, &got
}
```

> `[13:34:22]` so **this test also proves the worker signs correctly, and keeps signing correctly on every retry**, **an atomic counter, because the handler runs on the server's coroutines**,

**译文**：所以**这个测试同时证明了 worker 签名正确，而且每次重试都保持正确**。**一个原子计数器，因为 handler 跑在服务器的 goroutine 上**。

> `[13:34:40]` **errorf is safe to call from another coroutine, fatalf stops the coroutine it runs on**, **which here would be the server's not the test**,

**译文**：**`Errorf` 从另一个 goroutine 调用是安全的；`Fatalf` 会停掉它所在的那个 goroutine**——**而这里那是服务器的 goroutine，不是测试的**。

💡 这是 Go 测试里**最常被忽略的坑**：

| 调用 | 作用 | 后果 |
|---|---|---|
| `t.Errorf` | 记录失败，继续 | 测试正常结束，报告错误 ✅ |
| `t.Fatalf` | `runtime.Goexit()` **当前 goroutine** | **handler goroutine 退出**；测试可能通过或挂起 ❌ |

`t.Fatalf` 只能从**测试自己的 goroutine** 调用。在 `httptest` 的 handler 里调它，**它不会让测试失败**——它只是杀掉了处理这个请求的 goroutine。**测试看起来通过了，但验证根本没跑完。**

```go
	worker := webhook.NewWorker(q, webhook.NewClient(false), slog.New(slog.DiscardHandler))
	worker.Schedule = []time.Duration{time.Millisecond, time.Millisecond}
```

💡 **`Schedule` 是导出字段，就是为了这个。** 这和 EP13 的 `MaxAttempts`/`Backoff` 是同一个模式：**默认值 + 测试可覆盖**，比"传 6 个参数"轻，比 `time.Sleep(5*time.Minute)` 快 300,000 倍。`NewClient(false)` 的 `false` 是 `production=false`，所以 **loopback 被允许**——`httptest` 监听在 `127.0.0.1`。

```go
			// One round more than it takes: once it's over, it must stay over.
			for range 4 {
				if _, err := w.DeliverDue(t.Context()); err != nil { ... }
				time.Sleep(10 * time.Millisecond) // the millisecond, and its jitter
			}
```

💡 这个测试断言的是**四个数**：

```go
if d := log[0]; got.Load() != 3 || d.Attempts != 3 || d.State != tt.state || d.LastStatus != tt.status {
```

| 断言 | 证明 |
|---|---|
| `got == 3` | 真的发了 3 次（不是 2 次也不是 4 次） |
| `attempts == 3` | 日志记对了 |
| `state == "succeeded"/"failed"` | 状态机对了 |
| `last_status == 204/503` | 最后一次响应码对了 |

**第 4 轮是关键**：如果 `RecordAttempt` 把 `state` 写成 `succeeded` 之后，`ClaimDue` 还把它捡起来，就会发出**第 4 个请求**。`got == 3` 同时证明了"结束就是结束"。

CI 里这一切跑在 **`-race`** 下：worker 每个投递一个 goroutine，测试读 `atomic.Int32`，**这正是 race detector 存在的意义**（EP13 同款）。

---

## 19. 装配：第六个服务

💡 `main.go` 是**从 notification 复制、再用 `sed` 改名**的。这不是偷懒，而是因为 EP16 已经把服务骨架标准化了：同样的 flag（`-healthcheck`、`-migrate`）、同样的启动顺序、同样的关闭顺序。**复制一个已知正确的 `main`，比从零写一个再调试便宜。** 代价是七个 `main.go` 有重复——作者在 EP16 已经承认：**服务骨架的重复是廉价的，因为它稳定、可见、每个服务都能独立改。**

> `[13:38:28]` **the API, on a max of its own, behind the token check, again exactly like the transfer service**, **the gateway checks tokens too, but a service never trusts that it's only reachable through the gateway**,

**译文**：**API 在自己的 mux 上，在 token 检查之后——又一次和 transfer 服务一模一样**。**网关也检查 token，但服务从不相信"只有网关能连到我"**。

```go
	api := http.NewServeMux()
	webhook.NewAPI(q, production, worker.Wake).Register(api)
	api.HandleFunc("/", httpx.NotFound)
	mux.Handle("/v1/", verifier.Require(httpx.Routes(api)))
```

💡 **纵深防御**（defense in depth）的最小版本：

```
请求 → 网关（验证 token + 限流）→ 服务（再验证 token）
```

如果服务信任网关，那么**任何能连到 8085 的东西**都能读写所有商户的 endpoint。在 compose 里那只是 localhost；在 Kubernetes 里是**整个集群**。**"零信任"不是"不信任网关"，是"不把网关当作唯一的安全边界"。**

> `[13:39:05]` and **shut down in order, the HTTP server stops first, as before, then the consumer drains, no new events, and the ones in hand finish, then the worker finishes its batch**,

**译文**：然后**按顺序关闭：HTTP 服务器先停，和以前一样；然后消费者 drain——没有新事件，手上的做完；然后 worker 做完它那一批**。

```go
	cc.Drain()
	<-cc.Closed()
	stopWorker()
	wg.Wait()
	logger.Info("consumer and worker stopped")

	nc.Close()
	pool.Close()
	logger.Info("nats and database pool closed")
```

💡 为什么顺序是 **consumer 先于 worker**：

```
consumer.Drain()   → 不再有新的 fan-out，不会产生新的 pending 行
<-cc.Closed()      → 所有事件都处理完了
stopWorker()       → worker 停止循环
wg.Wait()          → 当前批次做完（WithoutCancel 保证）
nc.Close()         → 消息层关
pool.Close()       → 数据库关
```

**如果反过来**（先停 worker）：consumer 还在写新的 pending 行，而 worker 已经停了——**这些行要等下一次启动才发**。不算丢数据，但**延迟了一个重启周期**。

### 19.1 网关与 compose

网关只加一条**前缀**路由：

```go
	// Webhook endpoints and their deliveries: the webhook service checks the rest.
	mux.Handle("/v1/webhooks/", private(webhookTimeout, newProxy(cfg.Webhooks)))
```

**好处**：webhook 服务加一条新路由，网关**不用改**。**代价**：网关无法做"每条路由的精细限流"——但它也不需要，因为**限流是按用户/按 IP 的**，不是按路由的。网关的 3 秒超时只管 API 调用；**投递不走网关**，worker 直连商户，用自己的 10 秒超时。**两条路径，两个超时，互不相干。**

compose 里有四个**容易漏**的点：

| 配置 | 为什么 |
|---|---|
| `extra_hosts: host.docker.internal:host-gateway` | **Linux 上 Docker 默认没有这个域名**，macOS 有。演示的接收方在宿主机 |
| `depends_on: transfer healthy` | 它消费 transfer 的流；流必须已存在 |
| `webhook-migrate` + `service_completed_successfully` | 迁移必须先跑完 |
| `WEBHOOK_RETRY_SCHEDULE: ${...:-}` | 空值时用默认日程 |

```yaml
  webhook:
    <<: *service
    build: {context: ., args: {SERVICE: webhook, VERSION: "${VERSION:-dev}"}}
    image: payments/webhook
    environment: &webhook-env
      <<: *env
      WEBHOOK_DATABASE_URL: postgres://payments:payments@postgres:5432/webhook?sslmode=disable
      WEBHOOK_NATS_URL: nats://nats:4222
      WEBHOOK_AUTH_PUBLIC_KEY_FILE: /run/secrets/auth_public_key
      WEBHOOK_RETRY_SCHEDULE: ${WEBHOOK_RETRY_SCHEDULE:-} # empty: the real one
    secrets: [auth_public_key]
    ports: ["8085:8085"]
    # For receivers on this machine, outside Docker: Linux needs this line.
    extra_hosts: ["host.docker.internal:host-gateway"]
    depends_on:
      webhook-migrate: {condition: service_completed_successfully}
      transfer: {condition: service_healthy}
```

---

## 20. 接收方：webhook 安全 bug 大多在这一侧

> `[13:41:12]` **and be the merchant, most webhook security bugs are on the receiving side**, so **we write a receiver the way it should be done, start from the raw body**,

**译文**：**然后站在商户这边。大多数 webhook 安全 bug 都在接收侧**，所以**我们按正确的方式写一个接收方：从原始 body 开始**。

> `[13:41:28]` **exactly the bytes we signed, decode it first and encode it again, and the bytes differ, and so does the signature**, **check the timestamp is recent, check the signature in constant time**,

**译文**：**就是我们签名的那串字节**。**先解码再重新编码，字节就变了，签名也就变了**。**检查时间戳够新，用常数时间检查签名**。

> `[13:41:45]` **skip ids you've already handled, and then answer with the success right away, and do the real work afterwards, from a queue**,

**译文**：**跳过已经处理过的 id，然后立刻回答成功，真正的活之后从队列里做**。

💡 这是"**slow is the same as down**"的另一面：**超时 → 重试 → 重复**。而且商户的业务逻辑会被**执行多次**（如果它在回答前就做了）。所以接收方必须：**先验证 → 先回答 204 → 再从队列做业务。** "先回答"不是偷懒，是协议要求。

### 20.1 完整实现

```go
		body, err := io.ReadAll(http.MaxBytesReader(w, r.Body, 1<<20))
		if err != nil {
			http.Error(w, "body too large", http.StatusRequestEntityTooLarge)
			return
		}
		// First, before decoding anything, or trusting a single byte of it.
		if err := signature.Verify(r.Header, secret, body, time.Now()); err != nil {
			log.Printf("rejected: %v", err)
			http.Error(w, "invalid signature", http.StatusUnauthorized)
			return
		}
		id := r.Header.Get(signature.HeaderID)
		if _, dup := seen.LoadOrStore(id, true); dup {
			log.Printf("duplicate %s: already handled, skipping", id)
			w.WriteHeader(http.StatusNoContent) // a success: don't send it again
			return
		}
```

> `[13:42:56]` **in the same transaction as its work, like our notification service does**, **the handler, read the body, at most a megabyte**, **then verify before anything else, before decoding**,

**译文**：**和它的业务在同一个事务里，就像我们的 notification 服务那样**。handler：**读 body，最多 1 MB**，**然后在做任何事之前、在解码之前先验证**。

> `[13:43:15]` **a bad signature is a 401, and the log says why, but the response doesn't, an attacker learns nothing**, **then the id, load or store tells us whether we've seen it**,

**译文**：**签名不对就是 401；日志说明原因，但响应不说——攻击者什么都学不到**。然后是 id：**`LoadOrStore` 告诉我们见没见过它**。

> `[13:43:32]` and **stores it if not, in one step, a duplicate gets a success answer too**, **answering with an error would only make us send it again**, **only now decode it**,

**译文**：**没见过就存下，一步完成**。**重复也得到成功回答**——**回错误只会让我们再发一次**。**到这时才解码**。

💡 这 20 行里有**四个安全/正确性决定**：

| 行 | 决定 | 错误的写法 |
|---|---|---|
| `MaxBytesReader(1<<20)` | **限制 body 大小** | 无限制 → 内存耗尽 |
| `Verify` 在读 body 之后、解码之前 | **先验签，再信任** | 先 `json.Unmarshal` → 解析恶意 JSON |
| `LoadOrStore` | **原子"查 + 存"** | 先 `Load` 再 `Store` → 竞态下重复处理 |
| 重复也回 **204** | **成功语义** | 回 409/400 → 我们重试 → 更多重复 |

💡 **`LoadOrStore` 而不是 `Load` + `Store`** 是这里最容易写错的地方。两个并发的重投同时到达：

```
goroutine A: Load(id) → 没有
goroutine B: Load(id) → 没有
goroutine A: Store(id)
goroutine B: Store(id)
→ 两侧都处理了
```

`LoadOrStore` 把这两步合成一个原子操作：**只有一个 goroutine 拿到 `loaded=false`。**

### 20.2 一个 `sync.Map` 的局限

💡 这个例子刻意用了 `sync.Map`，因为**它想让代码短**。但它在生产上有三个问题：

| 问题 | 后果 |
|---|---|
| 内存 | 重启就忘 → **会重复处理** |
| 无界 | 永远增长 → 内存泄漏 |
| 单机 | 多实例不共享 → 每个实例各处理一次 |

**正确的做法**：数据库唯一键 + **和业务在同一个事务里**（EP13 的 `Deliver`）。这样"记录处理过"和"处理"是原子的。**例子里的 `sync.Map` 下面有一行注释明说了这一点。**

---

## 21. 现场演示：五幕

### 第一幕：注册，secret 只出现一次

💡 流程：Alice 登录 → 注册 `http://host.docker.internal:8090/webhooks`，订阅两个事件类型 → **201**，响应里带 `whsec_...`。**这是唯一一次。** 商户把它复制进接收方配置，启动接收方。

> `[13:47:14]` **signature checked, timestamp fresh, never seen before**, **the delivery log says the same, from our side, succeeded, on the first attempt, status 204, in a few milliseconds**,

**译文**：**签名检查过、时间戳新鲜、从没见过**。**投递日志说的也一样**：从我们这边看，**succeeded，第一次尝试，状态 204，几毫秒**。

💡 这一条完整链路值得画出来：

```
POST /v1/transfers → 202
  → saga → outbox → NATS transfer.stream
    → fanout: 1 row per endpoint
      → wake → worker: claim → sign → POST
        → receiver: verify → 204
          → RecordAttempt: succeeded
```

**注意 202 和 204 的区别**：202 是"转账被接受了"（对 Alice），204 是"webhook 被收下了"（对 worker）。**两个异步，两层。**

### 第二幕：接收方挂掉

> `[13:47:14]` **the merchant's server goes down, ctrl c on the receiver, and alice pays bob again, accepted, and completed, as far as payments go, but the delivery fails**,

**译文**：**商户的服务器挂了**——在接收方上按 Ctrl-C；**Alice 再付给 Bob 一次，被接受、也完成了——就支付而言。但投递失败**。

💡 日志里会出现：**新的投递在最上面：pending，3 次尝试，状态 0——因为根本没有响应**；`last_error` 是 `dial tcp ...: connect: connection refused`；下一次尝试大约 20 秒后。**商户可以通过 API 读到这一切，不用问客服。**

### 第三幕：接收方回来

💡 商户修好服务器，用同一个 secret 重启接收方。**第四次尝试正好按日程到达，验证通过——谁都不用做任何事，重试自己做到的。** 日志变成 `succeeded`，4 次尝试之后，204。

| 证明了 | 机制 |
|---|---|
| 投递不丢 | `pending` 行在数据库里 |
| 重试自动 | tick + `next_attempt_at` |
| 日程正确 | 5 → 10 → 20 → 40 |
| 签名一致 | 每次重试用同一个 id 和 secret |
| **不需要人工** | 没有"重发"操作 |

**而且这一切在转账侧是零代码改动**——transfer 服务不知道 webhook 的存在。

### 第四幕：重放

> `[13:49:24]` **202 accepted, the delivery is pending, and the receiver says, duplicate already handled, skipping, same event, same webhook id, so it's recognized**,

**译文**：**202 Accepted，投递变成 pending；接收方说：duplicate，已经处理过，跳过。同一个事件、同一个 webhook id，所以被认出来了**。

> `[13:49:40]` **replays are safe, because the receiver is idempotent**, **a merchant who really wants to process it again, clears it on their side first**,

**译文**：**重放是安全的，因为接收方是幂等的**。**一个真的想再处理一次的商户，会先在自己这边清掉记录**。

💡 这里有一个**容易被误解的点**：重放**没有**让商户重新处理。它只是**重新投递**，而商户的幂等逻辑把它挡住了。

```
我们这边：replay → pending → 发送
商户那边：同一个 Webhook-Id → 已见过 → 204，跳过
```

**重放是"修复传输"，不是"重放业务"。** 如果商户要重放业务，那是**商户自己的操作**（清掉 id 记录），不是我们的 API 能替他做的。

### 第五幕：伪造与 SSRF

> `[13:50:28]` and **the metadata service as a webhook URL, 422, and the URL field says why, it must not point at 169, 254, 169, 254, an internal address**, **that one is refused even in development**,

**译文**：然后**把 metadata 服务当成 webhook URL：422，url 字段说明了原因——不能指向 `169.254.169.254`，一个内网地址**。**这一个在开发环境也被拒绝**。

💡 伪造演示的两个细节值得注意：

**① 攻击者的 header 是"合法形状"**：`Webhook-Id`、`Webhook-Timestamp`（新鲜的）、`Webhook-Signature`（`v1,...`）。**它通过了所有格式检查**，只在 HMAC 比较时失败。**这说明格式校验不是安全边界，密码学才是。** 接收方日志写 `no signature matches`，响应只写 `invalid signature`。

**② metadata 的 422 发生在注册时**，不是投递时。**在源头拒绝，比在投递时拒绝便宜得多**——而且用户立刻得到反馈。

> `[13:52:06]` **a webhook service with its own database, endpoints registered through the gateway, and secrets shown exactly once, no SSRF, IHTTPS in production, and internal addresses refused, checked by the dialer after DNS every time we connect**,

**译文**：**一个带自己数据库的 webhook 服务；endpoint 通过网关注册；secret 只显示一次；没有 SSRF；生产环境强制 HTTPS；内网地址被拒绝，而且每次连接都由 dialer 在 DNS 之后检查**。

---

## 22. 转录失真对照表

这一集的转录有几处**关键数字和标识符**被听错。读代码时以代码为准。

| 转录 | 实际 | 影响 |
|---|---|---|
| `webbook` / `webbook services` | **webhook** | 无（上下文清楚） |
| `finout.go` / `finout holds` | **`fanout.go` / `FanOut`** | 文件名和类型名 |
| `short 256` | **SHA-256** | 算法名 |
| `over the id, adult, the timestamp, adult, and the body` | **id, a dot, timestamp, a dot, body** | 签名串的分隔符 |
| `HMAC dot equal` / `HMAC.equal` | **`hmac.Equal`** | 常数时间比较 |
| `check IDDR` | **`checkAddr`** | 函数名 |
| `onsperson hide` | **unspecified**（`IsUnspecified`） | 地址分类 |
| `169 to 54, 169 to 54` | **169.254.169.254** | 云 metadata 地址 |
| `42 random bytes` | **32 bytes**（`make([]byte, 32)`） | secret 长度 |
| `port 1890` | **:8090**（receiver 监听，HTTP 文件也用 8090） | 演示端口 |
| `the 15 newest` | **`LIMIT 50`** | 投递日志条数 |
| `arrest client file` | **REST client file**（`api/webhooks.http`） | 文件名 |
| `waka.go` | **`worker.go`** | 文件名 |
| `knack it with a delay` | **`Nak` it with a delay** | JetStream 术语 |
| `most failures are bleeps` | **blips** | 语义不变 |
| `NIDA waits, and NIDA gets` | **one waits, and one gets** | 抢锁的语义 |
| `set-i` / `set rename` | **`sed -i`** / **`sed` rename** | 命令 |
| `promise you scrapes it` | **Prometheus scrapes it** | 组件名 |
| `nci builds a sixth image` | **CI builds a sixth image** | 流水线 |
| `it once, as a postgres text array` | **it wants** | 订阅的事件类型 |
| `It translates by however long` | **It's late by however long** | 轮询延迟 |
| `IHTTPS in production` | **HTTPS in production** | 安全要求 |
| `each with a lit t-legita on top` | 每条上面一个小标签（little tag） | 演示 UI |

💡 **最值得记住的两条**：`42 random bytes` → **32**，`port 1890` → **8090**。如果照着转录抄，secret 会多 10 字节（仍然安全，但和代码不一致），演示会连不上。

---

## 23. 一页总结

### 本集建立的七条规则

| # | 规则 | 为什么 |
|---|---|---|
| 1 | **稳定 id 是接收方去重的唯一抓手** | 至少一次是物理事实 |
| 2 | **签名覆盖 id + timestamp + body** | 缺一个就多一种攻击 |
| 3 | **`hmac.Equal`，不是 `==`** | 时序攻击 |
| 4 | **URL 校验在注册时，地址校验在连接时** | DNS rebinding |
| 5 | **claim 是租约，不是锁** | HTTP 太慢，不能持锁 |
| 6 | **到期时间只有数据库的时钟** | 多副本时钟漂移 |
| 7 | **重放是修复传输，不是重放业务** | 幂等在接收方 |

### 与 EP11/EP13 的关系

```
EP11  outbox       : 两次写 → 一次写              （发布端）
EP13  notification : 至少一次 + 幂等表 + 死信     （消费端，我们的）
EP17  webhook      : 至少一次 + 签名 + 租约 + 重放（消费端，别人的）
```

> **EP13 的消费者是我们自己的代码，所以幂等可以放在我们的事务里。**
> **EP17 的消费者是商户的服务器，所以幂等只能放在协议里（稳定 id），由商户自己实现。**

**这是两集最本质的区别：能不能控制消费端，决定了幂等放在哪里。**

### 三个"恰好一次"的层次

| 层次 | 能否做到恰好一次 | 本集做法 |
|---|---|---|
| 事件从 NATS 到 fan-out | ❌ | `UNIQUE (endpoint_id, event_id)` |
| 投递从我们到商户 | ❌ | 至少一次 + 稳定 id |
| 商户处理 | ❌（除非商户幂等） | 协议提供 id，商户负责 |

**我们能保证的只有第二层的一半：不丢。不重，是商户的责任。**

### 值得背下来的三句

> `[13:02:43]` **"which we don't control at all."**
> **译文**：而我们完全控制不了它。

> `[13:25:15]` **"unlike the relay, we don't hold the transaction open while we work."**
> **译文**：和 relay 不同，我们不会在工作期间一直开着事务。

> `[13:16:25]` **"every time we connect, our dialer checks the address it's actually connecting to, after DNS."**
> **译文**：每次连接时，我们的 dialer 检查它真正要连的地址——在 DNS 之后。

---

## 24. 自测题

1. 为什么 webhook 的投递**不可能**是恰好一次？用"超时"这个词解释。
2. 签名为什么必须覆盖时间戳？只覆盖 body 会留下什么攻击？
3. `retimed` 那个测试用例为什么报 `ErrNoMatch` 而不是 `ErrTimestamp`？这证明了什么？
4. 注册时已经检查了 IP，为什么还要在 dialer 里再检查一次？举出 DNS rebinding 的时间线。
5. 为什么 `http.Client` 不能跟随重定向、不能用环境代理？各会导致哪一个检查失效？
6. `ClaimDue` 里的 `FOR UPDATE SKIP LOCKED` 和 `next_attempt_at = now() + 1 minute` 分别解决什么问题？
7. 为什么 webhook worker 不学 EP11 的 relay 把事务开着？如果开着会发生什么？
8. 为什么 `payload` 存 `bytea` 而不是 `jsonb`？和签名有什么关系？
9. 重试日程为什么是 [5s, 5m, 30m, 2h, 5h, 10h, 10h]？每一段覆盖什么故障？
10. 为什么 jitter 只往上加 10%，而不是像 EP13 那样从 0 开始？
11. 指标标签为什么不能放 endpoint id？Prometheus 会付出什么代价？
12. 接收方为什么必须"先验签、再回答、最后处理"？顺序换一下会怎样？

---

## 25. 下一集

> `[13:52:57]` and **handles each event once, our events now leave the building, and they arrive signed**, next time, **money gets an exchange rate, multi-currency, and FX, codes that expire**,

**译文**：**而且每个事件只处理一次。我们的事件现在离开大楼了，而且是带着签名到达的**。下一次：**钱有了汇率、多币种、以及会过期的 FX 报价**。

💡 EP17 结束时，系统有六个服务：`auth` / `wallet` / `transfer` / `gateway` / `notification` / `webhook`。

而 EP18 会回到**钱本身**——从"事件怎么出去"回到"不同货币的钱怎么记"。**webhook 是管道，FX 是账本。**

> 这一集最像"基础设施"的一集：它几乎不碰钱，但它决定了**外面的人能不能信任我们发出的关于钱的消息**。
