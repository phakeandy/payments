# EP21 讲义：Security Hardening —— 一个容器被拿下，不等于整个系统被拿下

- **视频** `16:30:03 – 17:24:50`（54 分）｜分支 `ep21` ｜ diff：`+945 / -132`（55 个文件）
- **转录** `media/ep21.txt`（222 句，5,762 词）
- 时间戳是视频绝对时间

一句话：**这一集把"内网"从一个信任假设变成一件需要证明的事——用证书证明"谁在调用"，用数据库角色限制"它最多能干什么"。**

> 全课程只有这一集**以攻击收尾**：前 20 集建起来的东西，最后五分钟被自己一条一条打回去，只留下该留下的。

---

## 0. 上一集留下的那把 `UPDATE`

EP20 的演示里，一个人为了修一张支持工单，在生产上做了这件事：

```sql
SET session_replication_role = replica;              -- 关掉触发器
UPDATE entries SET amount = amount + 1000 WHERE ...;  -- 手工改账
```

没有报错、没有告警，账本从此是错的——直到 15 秒后对账把它抓出来。而 EP20 自己在讲解里就说了：只有超级用户能这么干，"这正是第 21 集最小权限角色的一个好理由"。

> `[16:30:19]` Today, we make sure **none of our services could ever do that tampering** and a lot more.

**译文**：今天，我们要确保**我们的任何服务都再也做不出那种篡改**，以及更多别的事。

💡 注意措辞：不是"我们会检测到篡改"，也不是"我们会告警"，是**"做不出来"**。

| 层次 | 手段 | 失败时的表现 |
|---|---|---|
| 检测 | 对账、告警、审计 | 事情已经发生，你事后知道 |
| **阻止** | **权限、mTLS、校验** | **事情根本没发生** |

对一个能动钱、能读个人数据的系统，**"阻止"永远优于"检测"**。

---

## 1. 威胁模型：谁能碰到什么

### 现在的三个圈

（`[16:31:03]`）**互联网只能碰到一个东西：网关**，而**我们到目前为止的力气都花在那里了**。

那里堆着 token 校验、限速、body 上限、超时（`[16:31:08]`）。然后是他那句总结——**我们自己的网络能碰到一切**（`[16:31:11]`）：

> `[16:31:14]` **Every service, Postgres, Redis, NATS, ending inside is enough.**

**译文**：**每个服务、Postgres、Redis、NATS——"在里面"就等于"可以"。**

（`ending inside is enough` = `being inside is enough`。）**"在内网"从来不是一种凭证，它只是一种位置。**

> `[16:31:19]` **The review API takes the reviewer's name from the request body**, and **the whole service takes no talking at all.**

**译文**：**review API 从请求 body 里拿复核者的名字**，而**整个 hold 服务完全不需要 token。**

（`the whole service` = `the hold service`；`no talking` = `no token`，见 `[16:47:05]` 的 "hold still take no user token"。）

``` 
review API： "你是谁"由请求者自己填   → 身份是伪造的
hold 服务：  "你是谁"根本不问         → 身份是缺失的
```

两件事在 EP12 都被**承诺过**会补上。

### 如果网关被拿下

> `[16:31:26]` **Now imagine one container is compromised**, a vulnerable library, a leaked key, a bad deploy, **whoever controls it has our network, its keys, and its database password.**

**译文**：**现在想象一个容器被拿下了**——一个有漏洞的库、一把泄露的 key、一次糟糕的部署——**控制它的人就拥有了我们的网络、它的 key，和它的数据库密码。**

> `[16:31:38]` **Today that's everything**, so **we assume it will happen and make sure one container can only do what its service needs.**

**译文**：**今天那就是一切**，所以**我们假设这件事会发生，并确保一个容器只能做它的服务需要做的事。**

💡 这两句是威胁模型的全部方法论：

```
① 假设它会发生            ← 不是"如果"，是"当"
② 问"它拿到的最大值是什么" ← 网络 + key + 数据库密码
③ 把最大值缩到最小         ← 这就是 least privilege
```

> `[16:31:49]` Concretely, **the gateway falls**. It could **call the whole service, which takes no talking**, because **sagas resume long after a user is gone.**

**译文**：具体地说，**网关倒下了**。它可以**调用 hold 服务，而那个服务不验任何 token**，因为 **saga 会在用户早已离开之后很久才恢复**。

随后是另外三条：**第 12 集承诺过要带着证明回答"是谁在调用"**，它可以**批准任何等待复核的转账**，可以**向 auth 服务索取每个用户的邮箱**，可以**下载试算平衡表**（`[16:31:58]`）。而最重的是最后一条：

> `[16:32:10]` and **with the database password in its environment, it could rewrite the ledger.**

**译文**：而**凭它环境变量里的数据库密码，它可以重写账本。**

因为**每个服务都是用超级用户连数据库的**（`[16:32:16]`）。

💡 这张清单之所以好，是因为**每一行都是一个具体的 API 调用**，不是"权限过大"这种空话：

| 被拿下的网关能做 | 后果 | 本集的补丁 |
|---|---|---|
| 调 hold 服务 | 动冻结中的钱 | gRPC 允许列表：只有 transfer |
| 调 review API | 自己批准自己的转账 | mTLS 限 ops + token 里的 reviewer |
| 调 `/internal/users/{id}` | 拖走全部个人数据 | mTLS 限 notification |
| 下载 trial balance | 拿到全部财务数据 | mTLS 限 ops |
| 用数据库密码改账 | 历史被改写 | 角色：只追加 |

> `[16:32:18]` **By the end of this episode, none of that works.**

**译文**：**到这一集结束，这些一个都不成立。**

### 两个诚实的例外

> `[16:32:21]` **Two things stay open, NATS and Redis trust the network too.**

**译文**：**有两样东西仍然敞着：NATS 和 Redis 也信任网络。**

（它们各自有 account+TLS、ACL 的答案，被排进了 Kubernetes 那一集。）

| 组件 | 现状 | 为什么可以暂时不动 |
|---|---|---|
| 网关后面的 5 个服务 | ✅ mTLS | — |
| Postgres | ✅ 角色 | — |
| **NATS** | ❌ 信任网络 | 消息里没有"人"，流是内部的 |
| **Redis** | ❌ 信任网络 | 只装限速计数和幂等缓存，丢了的后果是"慢"不是"错" |

**"还没做"和"不知道没做"是两件完全不同的事**：前者是排期，后者是事故。

---

## 2. mTLS：把"在里面"换成"我证明我是谁"

> `[16:32:34]` **Proving who's calling is what mutual TLS is for.**

**译文**：**证明"是谁在调用"，正是双向 TLS 的用途。**

普通 TLS（`[16:32:38]`）就像你的浏览器：服务端出示一张证书，客户端拿它去对一个自己信任的证书机构核对。然后：

> `[16:32:47]` **Mutual TLS adds the other direction, the client shows a certificate too, and the server checks it against the same CA.**

**译文**：**双向 TLS 加上了另一个方向：客户端也出示一张证书，服务端拿它去对同一个 CA 核对。**

**两端都知道对面是谁**（`[16:32:56]`）。

💡 关键差别**不是"加密"**——普通 TLS 已经加密了。差别是**服务端第一次有了一个不可伪造的"调用方身份"**：

```
普通 TLS（浏览器 → 网站）:
  客户端 ←── 证书（example.com，CA 签的）── 服务端
  客户端: 验签 → 你是 example.com   ✅
  服务端: 不知道客户端是谁            ❓

mTLS（服务 → 服务）:
  两端互换证书，两端都验签 → 都知道对面是谁   ✅
```

而"不可伪造"来自一件事：**证书只能由 CA 签，而 CA 的私钥只在签发时存在过几毫秒。**

### 允许列表：名字只能做名字该做的事

（`[16:33:08]`）**允许列表决定每个名字可以调用什么。**

而证书的生命周期很短（`[16:33:11]`）：**这里一周，生产里几小时——于是一把被偷的 key 会自己过期。**

💡 mTLS 只回答"你是谁"，**它不回答"你能干什么"**。这两个问题必须分开回答，因为答案的变更频率不同：

| 问题 | 机制 | 变更频率 |
|---|---|---|
| 你是谁 | 证书（CA 签名） | 一周 / 几小时 |
| 你能干什么 | 允许列表（代码里的 map） | 跟着代码走 |

**只有证书没有允许列表，你只是把"在内网"换成了"有证书"，威胁模型一点没变。**

（`[16:33:17]`）在 Kubernetes 里，**像 Istio 或 Linkerd 这样的 service mesh 在 sidecar 里做这一切**；**我们会在 Go 里自己建一遍，这样你能看清 mesh 到底做了什么。**

这是教学上的正确决定，也是工程上的：**mesh 把 mTLS 变成一个你看不见的行为**，而自己写 300 行你能指着 `Peer()` 说"就是这里读的名字"。

---

## 3. 自己写一个 CA：`devca`

（`[16:33:31]`）**大多数教程会去抓 openssl，配一页在各台机器上都不一样的参数。**

于是他用 Go 的 `x509` 包（`[16:33:37]`），**在任何操作系统上跑出来都一样**。这个理由比"省事"重要：**openssl 的默认值在 macOS、Debian、Alpine 上不一样**，而证书的默认值一旦不同，调试就变成了"在我机器上是好的"。

### 一条最重要的性质

> `[16:33:48]` The package docs says what matters most, **its private key only ever lives in memory.**

**译文**：包的文档说了最重要的一件事：**它的私钥只存在于内存里。**

```go
// Package devca is a certificate authority for development and tests. It
// gives each of our services a certificate with the service's name in it.
// Its private key only ever lives in memory: once it's gone, nobody can
// issue another certificate that our services trust.
```

💡 这句包注释没写"我们生成证书"，它写的是**私钥的寿命**——而寿命决定一切：

```
私钥写进磁盘 → 有人能偷 → 需要保护它、轮换它、审计谁读过它
私钥只在内存 → 进程退出即消失 → 没有东西需要保护
```

> `[16:36:24]` **The program exits, and the CA's private key goes with it.**

**译文**：**程序退出，CA 的私钥随之而去。**

它从来没被写到任何地方（`[16:36:27]`）。而后果是 `[16:36:29]` 那句：**再也没有人能签出我们的服务会信任的另一张证书。**

### 模板：四个刻意的字段

> `[16:34:15]` The template, **a common name, valid from five minutes ago, because crops drift between machines until validity from now.**

**译文**：模板里：**一个 common name，生效时间设成五分钟之前——因为不同机器的时钟会漂移，"从现在起生效"会被这个漂移咬到。**

（`crops drift` = `clocks drift`。）

```go
now := time.Now()
tmpl := &x509.Certificate{
	Subject:               pkix.Name{CommonName: "payments development CA"},
	NotBefore:             now.Add(-5 * time.Minute), // clocks drift
	NotAfter:              now.Add(validity),
	IsCA:                  true,
	BasicConstraintsValid: true,
	MaxPathLenZero:        true, // it signs services' certificates, never another CA's
	KeyUsage:              x509.KeyUsageCertSign,
}
```

💡 那个 `-5 * time.Minute` 是**整个 diff 里最小也最实用的一行**。没有它：CA 在机器 A 上签发（A 的表快 30 秒），服务在机器 B 上校验（B 的表准），B 认为证书"还没生效"，握手失败，报 `certificate is not yet valid`。**在容器里这个坑特别深**——每个容器有自己的时钟，同步是渐进完成的。

（`[16:34:27]`）**它签服务的证书，永远不签另一个 CA 的——于是一把被偷的服务 key 也造不出新证书。**

`MaxPathLenZero: true` **必须和 `BasicConstraintsValid: true` 一起出现**才生效——这是 `x509` 包的著名陷阱。

```
CA ──→ gateway      ✅ 叶子证书
CA ──→ 某个中间 CA  ❌ 被 MaxPathLenZero 禁止
```

**为什么重要**：如果允许中间 CA，那么"偷到一把 key"的后果就从"能冒充一个服务"升级成"能建立一个签发机构"。

### 一个服务一把 key

> `[16:34:57]` **A shared key is a key you can't revoke for just one of them.**

**译文**：**共享的 key，就是一把你没法只为其中某一个吊销的 key。**

| 方案 | 想吊销 gateway 的 key 时 |
|---|---|
| 五个服务共用一把 | **必须同时换掉全部五个** |
| **一个服务一把** | 只重签 gateway，重启它一个人 |

而"吊销"在 mTLS 里本来就是弱项（没有 CRL 分发），**唯一的现实手段是"短寿命 + 重签"——而重签要能只重签一个，就必须一个服务一把 key。**

> `[16:35:01]` **The name goes in twice, as the common name for humans, and as the only DNS name, which is what TLS actually checks, and what our allow lists will use.**

**译文**：**这个名字出现两次：一次作为 common name（给人看的），一次作为唯一的 DNS 名——这才是 TLS 真正检查的东西，也是我们的允许列表会用的东西。**

💡 **"给人看的"和"被机器检查的"是两个字段**：

```
CommonName  "payments development CA"   ← openssl x509 -text 里读的
DNSNames    ["wallet"]                   ← 握手校验的
```

`CommonName` 在现代 TLS 里**完全不参与验证**（被 SAN 取代已经十几年）。所以一个只设 `CommonName`、不设 `DNSNames` 的证书**在浏览器和 Go 里都是无效的，而它的 `-text` 输出看起来完全正常。**

（`[16:35:12]`）**和 CA 一样的寿命，以及两种用途——server 和 client——因为每个服务既要回答一些调用，也要发起一些调用。**

💡 「两种用途」这个选择解释了一个**初学者最常踩的坑**：

```
只设 ExtKeyUsageServerAuth → 能被调用，但调别人时握手失败
只设 ExtKeyUsageClientAuth → 反过来
两个都设                   → 都能 ✅
```

**而报错信息完全不会告诉你"是 ExtKeyUsage 的问题"**（只会说 `tls: bad certificate`）。

### 目录与权限

```
secrets/tls/wallet/
├── ca.pem     0644   ← 大家都信任的 CA 证书
├── cert.pem   0644   ← 服务自己的证书（公开的，打印出来没关系）
└── key.pem    0600   ← 私钥，只有主人可读
```

```go
if err := os.MkdirAll(dir, 0o700); err != nil {
	return err
}
return errors.Join(
	write(filepath.Join(dir, "ca.pem"), "CERTIFICATE", ca.cert.Raw, 0o644),
	write(filepath.Join(dir, "cert.pem"), "CERTIFICATE", der, 0o644),
	write(filepath.Join(dir, "key.pem"), "PRIVATE KEY", pkcs8, 0o600),
)
```

| 细节 | 值 | 为什么 |
|---|---|---|
| 目录 | `0o700` | **别人连 `ls` 都不行**——不知道文件名就猜不到 |
| 证书 | `0o644` | 证书是公开的 |
| 私钥 | `0o600` | 只有主人 |
| 错误 | `errors.Join` | **三个都要试**，不能第一个失败就返回 |

💡 `errors.Join` 在这里不是风格问题：如果 `ca.pem` 写失败就 `return`，你会得到一个"只有两个文件"的目录，而服务启动时会在**另一个地方**失败——**错误的位置被挪远了**。

> `[16:37:40]` **Keys will never print, and never commit.**

**译文**：**key 永远不会被打印，也永远不会被提交。**

（证书是公开的，打印出来没关系；而 `secrets` 从第 8 集起就在 `.gitignore` 里，`git check-ignore` 确认新的 key 也被覆盖了。）

💡 这条纪律值得单独记：**新增一类密钥时，第一件事是验证忽略规则真的覆盖它。**

```
❌ "secrets 目录已经 ignore 了"               ← 假设
✅ git check-ignore secrets/tls/*/key.pem     ← 证明
```

而 `secrets/tls/wallet/key.pem` 这种三层路径，**正是 `.gitignore` 里 `secrets/*` 会漏掉的东西**（`*` 不跨 `/`）。

### 五张证书，和一个什么都没拿到的服务

```makefile
certs:
	@go run ./cmd/devca -dir secrets/tls gateway wallet auth transfer notification ops
```

而 **webhook 服务不调用我们的任何服务**（`[16:36:52]`），**所以它拿不到证书**（`[16:37:06]`）。

💡 这个"缺席"是**故意**的：webhook 只消费 NATS 流、往外发 HTTP 请求，它不需要向任何内部服务证明自己。**给它一张证书只会扩大攻击面。**

**最小权限不只管"能做什么"，也管"持有什么"。** 一张用不到的证书，就是一份用不到的风险。

要续期，你就再跑一次，而一切都是新的——**包括 CA**（`[16:36:33]`）。**这就是短寿命的意义**（`[16:36:38]`）：

> `[16:36:40]` **Renew becomes routine, so nobody's afraid of it.**

**译文**：**续期变成例行公事，于是没人怕它。**

**"没人怕它"是这套设计真正的目标**：一个让人害怕的轮换流程，最终会被无限期推迟。

---

## 4. 401 与 403：多出来的那个错误

在此之前我们只有一个 `unauthenticated`——401，"我们不知道你是谁"。现在多一个（`[16:37:59]` 的 "Now we need forbidden"）：

> `[16:38:00]` **We know exactly who you are, and you may not do this.**

**译文**：**我们完全知道你是谁，而你不可以做这件事。**

> `[16:38:03]` **It's a 404 in HTTP and permission denied in gRPC, each mapped in the one place that knows.**

**译文**：**它在 HTTP 里是 403，在 gRPC 里是 permission denied，各自映射在唯一知道这件事的那个地方。**

⚠️ whisper 这里把 **403** 听成了 **404**；同一个播报在 `[16:44:23]` 和 `[17:02:50]` 都正确转成了 "403"。**以代码为准**：

```go
// apperr
ErrForbidden = errors.New("forbidden")             // 我们知道你是谁，你不可以做这件事
// httpx/errors.go
case errors.Is(err, apperr.ErrForbidden):
	return http.StatusForbidden, "forbidden"
// grpcx/errors.go
case errors.Is(err, apperr.ErrForbidden):
	return status.New(codes.PermissionDenied, err.Error())
```

💡 401 / 403 的区别在这里**不是语义洁癖，而是可运维性**：

| 状态码 | 含义 | 运维读到它时该做什么 |
|---|---|---|
| **401** | 没有/无效的凭证 | 客户端要重新登录 |
| **403** | 凭证有效，但没权限 | **我们配置错了，或者有人在探测** |

**处置完全不同，混用会让人查错方向。** 而 `each mapped in the one place that knows` 是 EP04 错误分层的延续：业务代码只返回 `apperr` 的哨兵值，HTTP 映射只在 `httpx`，gRPC 映射只在 `grpcx`。

---

## 5. `mtls` 包：三个函数，一条规则

> `[16:38:10]` Now the package itself, **mTLS.co, whose document sets the rule, being inside our network, proves nothing.**

**译文**：现在说这个包本身：**`mtls.go`，它的文档立下了规则——"在我们的网络里面"什么也证明不了。**

```go
// Package mtls is mutual TLS between our services. Each one proves who it is
// with a certificate from our CA, with its name in it, and checks who's
// calling the same way: being inside our network proves nothing.
```

💡 **包注释直接写威胁模型**，这是这一集最值得抄的一条注释风格：它没有描述 API，它**声明了一条安全不变量**。

### `Load`：启动时失败，而不是第一次调用时失败

> `[16:38:37]` **Load x509 keeper checks that the key really matches the certificate**, **though a mix-up fails at startup, not on the first call**, and **a CA file with no certificate in it is an error**,

**译文**：**`tls.LoadX509KeyPair` 检查 key 真的和证书匹配**，**于是一个弄混的组合会在启动时失败，而不是在第一次调用时**；而**一个里面没有证书的 CA 文件是一个错误**，

（`keeper` = `keypair`。）而作者说明了为什么不能只打日志（`[16:38:49]`）：那会是一个"悄悄谁也不信的池"，**让之后每一次握手都失败，报一个远为费解的错误。**（`pull` = `pool`。）

```go
cas := x509.NewCertPool()
if !cas.AppendCertsFromPEM(ca) {
	return nil, fmt.Errorf("mtls: no certificate in %s", filepath.Join(dir, "ca.pem"))
}
```

💡 `AppendCertsFromPEM` 返回 `bool`，而**很多代码忽略它**：

```
ca.pem 是空文件 / 格式错 / 只有注释
  → CertPool 是空的
  → 之后每次握手：x509: certificate signed by unknown authority
  → 而 Load 明明"成功"了
```

**一个空信任池的失败，会出现在离原因最远的地方。**

### `Server()`：三个字段，一个都不能错

> `[16:39:12]` **Server is the config for an internal API, require and verify client cert, no certificate, or one our CA didn't sign, and the handshake fails before a byte of HTTP**,

**译文**：**`Server` 是内部 API 的配置：要求并校验客户端证书——没有证书，或者证书不是我们 CA 签的，握手会在一个字节的 HTTP 之前就失败。**

```go
func (c *Config) Server() *tls.Config {
	return &tls.Config{
		MinVersion:   tls.VersionTLS13,
		Certificates: []tls.Certificate{c.cert},
		ClientAuth:   tls.RequireAndVerifyClientCert,
		ClientCAs:    c.cas,
	}
}
```

| 字段 | 选错会怎样 |
|---|---|
| `ClientAuth` 用 `RequestClientCert` | **证书被请求但从不校验**，等于没有 |
| 留 `MinVersion` 默认 | 接受 TLS 1.0/1.1 的降级 |
| **不设 `ClientCAs`** | **拿系统根证书校验 → 任何公网 CA 签的证书都能通过** |

💡 第三行是最危险的：`ClientCAs` 缺省时 Go 用系统根。于是**任何人都能花几美元买一张 `wallet` 的证书**——因为公网 CA 会为任何域名签。

> `handshake fails before a byte of HTTP` 也值得画出来：

```
mTLS 校验失败:  TCP ✅ → TLS 握手 ❌ → HTTP 请求（到不了）
应用层校验失败: TCP ✅ → TLS 握手 ✅ → HTTP ✅ → handler ❌ → 403
```

**在更早的地方失败，意味着攻击者连"这个路径存在"都学不到。**

### `Client()`：名字，不是地址

> `[16:39:29]` **Client is for calling a service, our certificate, our CA, and server name, the name the server certificate must have, not its address, wherever the wallet runs, its certificate must say wallet,**

**译文**：**`Client` 用来调用一个服务：我们的证书、我们的 CA、以及 server name——"服务端证书必须拥有的名字"，不是它的地址；不管 wallet 跑在哪里，它的证书必须写着 wallet。**

💡 `ServerName` 是**最容易做错的一个字段**，而做错的方式有三种：

```go
ServerName: "wallet"          // ✅ 证书里的名字
ServerName: "wallet:9081"     // ❌ 带端口 → 校验失败
// 不设（用 dial 的地址）       // ❌ 校验的是 IP 或 DNS 名，而不是证书里的名字
```

而正确的写法有一层额外价值（`[16:48:23]` 会展开）：**它把"连到哪儿"和"连到了谁"解耦了。**

---

## 6. `Peer`：恰好一个名字，歧义即拒绝

> `[16:39:57]` **so a homemade certificate that claims to be ops never gets this far**, **we take the one DNS name of the leaf, the first certificate in the chain**,

**译文**：**于是一张自称是 ops 的自制证书永远走不到这一步**；**我们取叶子证书——链里第一张——的那一个 DNS 名**，

```go
// Peer returns the name of the service at the other end of a connection: the
// one name in the certificate it showed, which our CA vouched for. It's ""
// when there's no verified certificate.
func Peer(cs *tls.ConnectionState) string {
	if cs == nil || len(cs.VerifiedChains) == 0 || len(cs.VerifiedChains[0][0].DNSNames) != 1 {
		return ""
	}
	return cs.VerifiedChains[0][0].DNSNames[0]
}
```

💡 这七行里，**三个条件是三道门**：

| 条件 | 挡住的攻击 |
|---|---|
| `cs == nil` | **明文连接**（没有 TLS） |
| `len(cs.VerifiedChains) == 0` | **自签证书 / 别的 CA 签的证书** |
| `len(...DNSNames) != 1` | **多名字证书带来的歧义** |

第二个条件最精妙：`VerifiedChains` **只在证书真的通过 CA 校验之后才会被填充**。所以不能用 `cs.PeerCertificates[0].DNSNames`——那是**对方说什么**，而 `VerifiedChains` 是**我们验过什么**。

> `[16:40:09]` and **if there isn't exactly one, nobody an empty string, which no allow list contains, ambiguity is a refusal**, **with PR puts the name in the context, and in every log line written with it**,

**译文**：而**如果不是恰好一个，就返回空字符串——而没有任何允许列表包含空字符串。"歧义即拒绝"**；然后 **`Peer` 把这个名字放进 context，也放进之后每一行用它的日志里**，

（`nobody` = `return`。）

💡 **"歧义即拒绝"（ambiguity is a refusal）** 值得背下来。一张带两个 DNS 名的证书要表达什么？

| 处理 | 后果 |
|---|---|
| 取第一个 | 作者是谁由证书里的顺序决定 → **签证书的人控制你的鉴权** |
| 全都接受 | **一把 key 拥有两个身份** → 权限合并 |
| **拒绝** | ✅ 没得商量 |

而"空字符串不在任何允许列表里"是第二道保险——**用"默认值天然不被允许"兜底，比"记得检查空值"可靠。**

（`[16:40:24]`）**所以我们的请求日志会写明是哪个服务发来的**，而 **`PeerFrom` 把它读回来——审计日志会需要它。**

```
没有 peer：  WARN caller refused path=/internal/transfers
有了 peer：  WARN caller refused peer=gateway path=/internal/transfers
```

**第二种日志能直接告诉你"谁在探测我们"。** 在一个有五个服务的系统里，第一种的信息量接近于零。

---

## 7. `Allow` / `Authorize`：默认拒绝

> `[16:40:54]` **our usual JSON error, and a warning in the log, a refusal here means a misconfiguration, or someone probing, and both deserve an alert**, **in the case without TLS at all**,

**译文**：**我们惯常的 JSON 错误，以及日志里的一条 warning——这里的一次拒绝要么意味着配置错了，要么意味着有人在探测，两者都值得一条告警**；至于**完全没有 TLS 的情况**，

```go
func Allow(names ...string) httpx.Middleware {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			name := Peer(r.TLS)
			if !slices.Contains(names, name) {
				// Misconfigured, or someone probing: either way, worth an alert.
				slog.WarnContext(r.Context(), "caller refused", "peer", name, "path", r.URL.Path)
				httpx.Error(w, r, fmt.Errorf("%w: %q may not call this", apperr.ErrForbidden, name))
				return
			}
			next.ServeHTTP(w, r.WithContext(withPeer(r.Context(), name)))
		})
	}
}
```

> `[16:41:16]` **r.TLS is nil, PR returns nothing, and the request is refused, deny by default, so anything we forget fails closed, never open.**

**译文**：**`r.TLS` 是 nil，`Peer` 返回空，而请求被拒绝。"默认拒绝"，所以我们忘掉的任何东西都是 fail closed，永远不会 fail open。**

💡 这是**整个 mTLS 设计里最重要的一句**，因为它解释了：

```
明文请求 → r.TLS == nil → Peer(nil) == "" → Contains(["ops"], "") == false → 403
```

**也就是说：忘了给某个路由加 mTLS，它的行为是"拒绝所有人"，而不是"接受所有人"。**

这个性质不靠"记得写检查"，靠两个选择的叠加：

| 选择 | 效果 |
|---|---|
| `Peer` 对"没证书"返回 `""` | 空值流进**普通的检查路径** |
| 允许列表里永远不会出现 `""` | 空值**必然被拒** |

（`[16:41:38]`）**`Authorize` 是同一件事的 gRPC 版本，作为一个 unary 拦截器；`Peer` 从 gRPC 自己的 context 里来——那里的 TLS info 持有同样的连接状态，所以 `Peer` 一行不改就能用。**

```go
// Authorize is Allow, for gRPC. callers lists who may call each service, by
// its full name, like wallet.v1.HoldService: a service that isn't listed
// can't be called at all.
func Authorize(callers map[string][]string) grpc.UnaryServerInterceptor {
	return func(ctx context.Context, req any, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler,
	) (any, error) {
		var name string
		if p, ok := peer.FromContext(ctx); ok {
			if t, ok := p.AuthInfo.(credentials.TLSInfo); ok {
				name = Peer(&t.State)
			}
		}
		service, _, _ := strings.Cut(strings.TrimPrefix(info.FullMethod, "/"), "/")
		if !slices.Contains(callers[service], name) {
			slog.WarnContext(ctx, "caller refused", "peer", name, "method", info.FullMethod)
			return nil, fmt.Errorf("%w: %q may not call %s", apperr.ErrForbidden, name, service)
		}
		return handler(withPeer(ctx, name), req)
	}
}
```

💡 这里有一个**很省事的复用**：`Peer` 的参数是 `*tls.ConnectionState`，而 gRPC 的 `credentials.TLSInfo.State` **就是同一个类型**。所以同一份校验逻辑能同时服务两个协议——**因为它不依赖 `http.Request`，也不依赖 `grpc.Context`。**

而允许列表按 **service**、不按 method 的分法是关键的：

```go
service, _, _ := strings.Cut(strings.TrimPrefix(info.FullMethod, "/"), "/")
// "/wallet.v1.HoldService/Release" → "wallet.v1.HoldService"
```

```
wallet.v1.WalletService → gateway（普通用户操作）
wallet.v1.HoldService   → transfer（冻结/解冻，saga 专用）
```

**这个粒度恰好就是"权限"的粒度，因为 EP12 已经把"能放款"和"能调余额"拆成了两个 service。** 如果 `HoldService` 是塞在 `WalletService` 里的一个方法，这个允许列表就写不出来——**权限的粒度受限于接口的粒度。**

---

## 8. 接线：第二个监听器

> `[16:47:24]` **the same HTTP server with the same roots, gets a second listener, a TLS one with our server config, a request for slash internal on the plain port has no TLS**,

**译文**：**同一个 HTTP server、同一套路由，拿到第二个监听器——一个用我们的 server config 的 TLS 监听器；一个走明文端口的 `/internal` 请求没有 TLS**，

（`[16:47:44]`）**所以 `Allow` 拒绝它；而走内部端口时它有一张验过的证书，`Allow` 检查那个名字；关闭时两个监听器一起关**，

```go
srv := &http.Server{...}                                      // 一份
mux.Handle("/internal/", mtls.Allow("ops")(httpx.Routes(internal)))
go func() {
	lis, err := tls.Listen("tcp", cfg.InternalAddr, certs.Server())
	if err == nil {
		err = srv.Serve(lis)                                   // 同一个 srv
	}
	if !errors.Is(err, http.ErrServerClosed) { ... }
}()
```

💡 三处设计，每处都有理由：

**① 同一个 `*http.Server`，两个 listener** —— 优雅关闭只要关一个对象。起两个 server 就得写两份关闭逻辑，而两份里总有一份会漏。

**② `/internal/` 在明文端口上也在路由表里** —— 这是故意的：`Allow` 会把明文请求拒掉。**这比"不注册这个路由"更好**，因为它给出明确的 403 和一条日志，而不是一个可能被误读成"不存在"的 404。

**③ `tls.Listen` + `srv.Serve`，而不是 `ServeTLS`** —— `ServeTLS` 会自己建 listener，那样就无法复用一个 `srv`。

### 五个服务的接线表

| 服务 | 内部端口 | HTTP 允许列表 | gRPC 允许列表 |
|---|---|---|---|
| **wallet** | `:9091` | `ops`（报表 / trial balance） | `WalletService` ← gateway；`HoldService` ← transfer |
| **auth** | `:9082` | `notification`（查邮箱） | — |
| **transfer** | `:9083` | `ops` + `Require` + `RequireRole("reviewer")` | — |
| **gateway** | — | — | （客户端：证书名 = `wallet`） |
| **notification** | — | — | （客户端：证书名 = `auth`） |

> `[16:47:05]` **hold service only the transfer service, that's episode 12's promise kept, hold still take no user token, but the wallet now knows exactly which service is asking**,

**译文**：**`HoldService` 只有 transfer 服务可以调——这就是第 12 集那个承诺被兑现了；hold 仍然不收用户 token，但 wallet 现在确切地知道是哪个服务在问。**

💡 这句话补上了 EP12 的洞，而方式很值得注意：**它不是给 hold 加用户 token，而是给它加"服务身份"。**

```
EP12 的问题：hold 不问"谁"          → 内网任何人都能冻结/解冻钱
错误的修法：  给 hold 加用户 token   → 但 saga 恢复时用户早走了（[16:31:49]）
正确的修法：  给 hold 加服务身份     → saga 有自己的证书，它本来就该是 transfer
```

**"谁"这个问题有两个答案：谁的用户，和谁的服务。对异步流程，第二个答案才是可用的那个。**

> `[16:49:26]` **the gateway's certificate is the name the wallets allow list gives wallet service, and nothing else, so a compromised gateway can still do what the gateway does**,

**译文**：**网关的证书就是 wallet 的允许列表里给 `WalletService` 的那个名字，除此之外什么也没有——于是一个被拿下的网关仍然只能做网关做的事。**

（"只能带着一个用户的 token，仅此而已"，是 `[16:49:50]` 补上的半句。）

💡 **"a compromised gateway can still do what the gateway does"** 是这一集最诚实的一句。它没有说"网关现在安全了"，它说的是：**被拿下之后，攻击者仍然拥有网关的全部能力**——而这是不可避免的，因为网关**就是**那个能力。

mTLS 能做到的是给它一个精确的边界：

```
被拿下的网关能做：  用某个用户的 token 调 WalletService（= 那个用户能做的事）
被拿下的网关不能做：动别人的钱 / 冻结解冻 / 看全部用户邮箱 / 下 trial balance
```

**这是"纵深防御"的真实含义**：不是让第一层不被攻破，而是让第一层被攻破之后的损失有上界。

### 没有证书就不启动

（`[16:46:22]`）**证书紧跟在 token verifier 之后加载——没有它们 wallet 做不了它的活，所以它不启动。**

| 方案 | 后果 |
|---|---|
| 没有证书时降级成明文 | **一个配置错误就悄悄关掉了整个 mTLS** |
| 没有证书时启动但拒绝内部请求 | 服务看起来健康，但实际半瘫 → 排查很久 |
| **不启动**（他选的） | 部署立刻失败，**必然被发现** |

**fail fast 在启动阶段是最便宜的。**

### 客户端：名字写死在代码里

> `[16:48:23]` **so whatever address it dials the certificate there must say wallet, going that address somewhere else by accident or on purpose, and the handshake fails, instead of handing our request to a stranger**,

**译文**：**所以不管它拨的是哪个地址，那里的证书必须写着 wallet——如果那个地址被意外或故意换成了别处，握手就失败，而不是把我们的请求交给一个陌生人。**

```
正常：  dial wallet:9081 → 证书 SAN = wallet   → ✅
投毒：  dial wallet:9081 → 实际连到 evil      → ❌ 握手失败
错配：  ADDR 写成 gateway:9081 → SAN = gateway → ❌ 握手失败
```

💡 **第二种（错配）在现实中比第一种常见得多**，而它以前的表现是"请求被发给了错误的服务，而那个服务恰好也认识这个 RPC"——可能成功了，也可能写坏了数据。

---

## 9. gRPC 凭证：参数，不是默认值

> `[16:42:23]` **gRPC servers come from gRPCX.newserver, and so far they were plaintext, newserver now takes the transport credentials as a parameter, mTLS in production, insecure ones in tests, a parameter not at default**,

**译文**：**gRPC server 都从 `grpcx.NewServer` 来，而到目前为止它们是明文的；`NewServer` 现在把传输凭证作为一个参数——生产里是 mTLS，测试里是 insecure，一个"没有默认值"的参数。**

理由是 `[16:42:43]` 那半句：**这样没有人会因为忘了什么而拿到明文。**

```go
func NewServer(logger *slog.Logger, creds credentials.TransportCredentials,
	interceptors ...grpc.UnaryServerInterceptor) *grpc.Server {
	...
	return grpc.NewServer(grpc.Creds(creds), ...)
}
```

💡 `a parameter not at default` 是一个**很强的设计约束**：

```go
// ❌ 默认明文，允许覆盖：忘了传 = 明文
func NewServer(logger *slog.Logger, opts ...grpc.ServerOption)
// ⚠️ 默认 mTLS，可选覆盖：看起来安全，但没有任何东西强制它
func NewServer(logger *slog.Logger, creds ...credentials.TransportCredentials)
// ✅ 必填参数（他选的）：明文必须被写出来
func NewServer(logger *slog.Logger, creds credentials.TransportCredentials, ...)
```

（`[16:45:44]`）**每个调用方现在都要做这个决定，而且必须做**；而 **wallet 的 gRPC 测试给两端都显式传了 insecure 凭证——一个测试内部的内存连接，没有什么需要保护。**

💡 测试里的 `insecure.NewCredentials()` **不是"我们的疏忽"，而是"我们写下的一个决定"**。而它以前的形状是一行注释：

```go
// Plain text inside our network, for now. Episode 21 adds mTLS.
grpc.WithTransportCredentials(insecure.NewCredentials()),
```

（`[16:45:25]`）**而不是那个带着注释的 insecure："暂时用明文，第 21 集加 mTLS"——我们到了。**

**那句注释是一张债务凭证，而这一集就是还款日。**

---

## 10. 数据库角色：owner 与 app

> `[16:52:44]` now **the database, every service connects as payments, the super-user, which can do anything in every database, including switching triggers off, exactly how we tempered with the ledger last time**,

**译文**：现在说数据库：**每个服务都用 `payments` 连——那个超级用户，它能在每个数据库里做任何事，包括关掉触发器，正是我们上次篡改账本的方式。**

（`tempered` = `tampered`。）

> `[16:53:03]` **each service gets two roles instead, the owner owns the schema, and runs the migrations, once per deploy, the app role is what the service runs as, it reads and writes its own tables**,

**译文**：**替代方案是每个服务两个角色：owner 拥有 schema、跑迁移（每次部署一次）；app 角色是服务自己运行用的身份，它读写自己的表。**

紧接着是这一集的收益陈述（`[16:53:25]`）：**账本它只能追加——于是一个被偷的 app 密码能读 wallet 的数据，但不能改写历史、不能关掉触发器、不能改 schema、也打不开另一个数据库。**

| | owner | app |
|---|---|---|
| 谁用 | **迁移**（秒级，每次部署一次） | **服务进程**（7×24） |
| 能改 schema | ✅ | ❌ |
| 能 UPDATE 账本 | ✅ | ❌ |
| 泄露窗口 | **几秒** | 长期 |

**泄露风险正比于"密码存在的时间 × 存在的位置数"。**

（`[16:54:47]`）**默认情况下，每个角色都能连到每个数据库——这里不是；我们从 PUBLIC 收回这个权限，然后每个 app 角色只能连自己的数据库，别的都不行。**

```sql
REVOKE CONNECT ON DATABASE wallet, auth, transfer, notification, webhook FROM PUBLIC;
GRANT CONNECT ON DATABASE wallet TO wallet_app;
-- ... 每个服务一行
```

💡 这一条针对的正是 `[17:21:44]` 演示里的第三个攻击：**拿着 `wallet_app` 的密码去连 transfer 数据库 → 没有 CONNECT 权限 → 连不上。**

而在 Postgres 里 `CONNECT` **默认对 `PUBLIC` 开放**——也就是说**默认状态下五个服务的密码互相通用，一个泄露，全部可读。**

### 默认权限：让"正确"成为唯一不需要记忆的路径

```sql
\connect wallet
ALTER DEFAULT PRIVILEGES FOR ROLE wallet_owner IN SCHEMA public
    GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO wallet_app;
```

> `[16:55:06]` **with alter default privileges, every table the owner creates, today or in any later migration, its app role may select, insert, update and delete**,

**译文**：**用 `ALTER DEFAULT PRIVILEGES`：owner 创建的每一张表——今天的，或者之后任何一次迁移里的——它的 app 角色都可以 SELECT、INSERT、UPDATE、DELETE。**

`[16:55:25]` 补上了另一半：**仅此而已——没有 CREATE、没有 ALTER、没有 TRUNCATE；而且不用在每次迁移里记得写 GRANT。**

| 方案 | 新加一张表时 | 漏了会怎样 |
|---|---|---|
| 迁移里手写 `GRANT` | **每次都要记得** | 服务**运行到那张表时**才 permission denied |
| `GRANT ... ON ALL TABLES` | 只覆盖**已存在**的表 | 更隐蔽：老表能用，新表不能 |
| **`ALTER DEFAULT PRIVILEGES`** | 自动生效 | **不可能漏** ✅ |

**这和 EP18 的 `exponents` 表、EP20 的 `checks` slice 是同一个思想**：让"正确"成为唯一不需要记忆的路径。

（`\connect` 那句解释了一个坑：默认权限是**每个数据库自己的**，所以必须在正确的数据库里执行。）

### 例外放在迁移里，和它们的表放在一起

> `[16:56:04]` **the ledger is appended only, so no update and no delete on transactions and entries, the triggers from episode 2 refuse them too, but a super-user can switch triggers off**,

**译文**：**账本只能追加，所以 `transactions` 和 `entries` 上没有 UPDATE、没有 DELETE——第 2 集的触发器也会拒绝它们，但超级用户能关掉触发器。**

```sql
-- db/wallet/migrations/000009_append_only.up.sql
-- The ledger is append-only. The triggers say so, and now the role does too:
-- even with the triggers switched off, the wallet can't rewrite history.
REVOKE UPDATE, DELETE ON transactions, entries FROM wallet_app;
```

> `[16:56:23]` **nothing gets around a missing privilege, and the done migration gives them back**,

**译文**：**而没有任何东西能绕过"缺少权限"；down 迁移把它们还回去。**

💡 **这六行是 EP20 那个演示的针对性解药：**

| 执行者 | 机制 | 谁能绕过 |
|---|---|---|
| **触发器**（EP02） | `BEFORE UPDATE` 里 `RAISE EXCEPTION` | **超级用户**：`SET session_replication_role = replica` |
| **权限**（EP21） | Postgres 的 ACL 检查 | **没有人**（改 ACL 本身需要权限） |

而 `SET session_replication_role` **本身也需要超级用户权限**，所以这一集连它也收走了（`[17:21:44]` 的 `permission denied to set parameter`）。

**"权限"比"触发器"更底层，因为触发器是应用逻辑，权限是数据库内核：**

| 层 | 防的是 |
|---|---|
| 触发器 | **正常代码里的 bug**（还能给你一个可读的错误） |
| 权限 | **有人拿着合法凭证做不该做的事**（信息更少，但无法绕过） |

### 角色的三个"没有"

```sql
CREATE ROLE wallet_owner LOGIN PASSWORD 'wallet_owner';
CREATE ROLE wallet_app   LOGIN PASSWORD 'wallet_app';
-- ... 每个服务一对
```

**没有 SUPERUSER、没有 CREATEROLE、没有 CREATEDB**——这三样比任何 `REVOKE` 都根本。一个拥有 `CREATEROLE` 的角色能：

```sql
CREATE ROLE sneaky LOGIN;      -- 成功
GRANT wallet_app TO sneaky;    -- 然后它就成了 wallet_app
```

**"能创建角色"等于"能给自己发任何身份"。** 而 `CREATE ROLE` 的默认值恰好就是"都没有"——**所以这里什么都不用写，但不写不等于不用知道。**

> `[16:53:45]` **the super-user stays for a person in an emergency, break glass, behind an approval, with its own audit trail**,

**译文**：**超级用户留给人、留给紧急情况——break glass，需要审批，有自己的审计轨迹。**

💡 **"break glass" 不是"禁止"，而是"有成本地允许"**：

```
❌ 删掉超级用户           → 真出事时没人能救，于是大家偷偷把它加回来
❌ 保留且无管控           → 等于没有
✅ 保留 + 审批 + 审计     → 能用，但每次用都留下痕迹
```

---

## 11. 测试跑在和生产一样的角色上

> `[16:56:23]` **tests run on what we run, so testkit now starts Postgres exactly the way Compost does**,

**译文**：**测试跑在和运行时一样的东西上，所以 testkit 现在完全按 Compose 的方式启动 Postgres。**

具体是（`[16:56:41]`）：**`deploy/postgres` 里的每个 init 脚本——角色、数据库和权限——然后它用 owner 身份应用服务的迁移，用的是 migrate 步骤用的同一批嵌入文件。**

（`Compost` = `Compose`。）

```go
scripts, _ := filepath.Glob(filepath.Join(moduleRoot(), "deploy", "postgres", "*.sql")) // sorted
c, err := postgres.Run(k.ctx, postgresImage,
	postgres.WithUsername("payments"),
	postgres.WithPassword("payments"),
	postgres.WithOrderedInitScripts(scripts...),
	...
)
u.Path = "/" + service
owner := *u
owner.User = url.UserPassword(service+"_owner", service+"_owner")
_, k.err = pg.Migrate(owner.String(), db.Migrations(service))
```

💡 这个改动看起来是"基础设施"，实际上是**一次测试哲学升级**：

```
改之前：建一个库，超级用户跑迁移，测试也用超级用户
        → 测试通过，而生产里的权限问题一个都测不出来
改之后：完全复刻 Compose：init 脚本 → owner 迁移 → 返回超级用户 URL
        → 同一个 schema、同一批角色、同一套权限
```

**"测试环境和生产一样"这句话，只有在能看见它具体做了什么时才成立。** 而它具体做的是那一个 glob：**同一个目录，同一批文件。**

### 那个 `-h 127.0.0.1`

```yaml
healthcheck:
  # Over TCP: while its init scripts run, Postgres only listens on its socket,
  # so a check through the socket says ready too early.
  test: ["CMD-SHELL", "pg_isready -U payments -h 127.0.0.1"]
```

（`[16:57:19]`）**Compose 里 Postgres 的健康检查现在走 TCP——因为第一次启动、init 脚本还在跑的那段时间，Postgres 只监听 socket，所以走 socket 的检查会说"准备好了"，而那太早了。**

```
pg_isready（socket）→ "accepting connections" → 健康
  ↓ 但 init 脚本还在跑（00-roles → 01-databases → 每个 ALTER DEFAULT PRIVILEGES）
迁移容器启动 → 角色还不存在 → "role wallet_owner does not exist"
  ↓ 整个 compose 卡住
```

**而这条路径只有在"我们加了 init 脚本"之后才出现。** 修法很朴素：**让检查表达"我真正需要的那个条件"。** 这和 EP20 的 "a check that silently stops running looks exactly like a ledger that's fine" 是同一类问题的两面：**一个过于宽松的检查，会给出一个看起来正确的答案。**

### 迁移容器：owner 只在几秒内存在

```yaml
wallet-migrate:
  <<: *migrate
  image: payments/wallet
  environment:
    <<: *wallet-env
    # The owner: the only role that can change the schema.
    WALLET_DATABASE_URL: postgres://wallet_owner:wallet_owner@postgres:5432/wallet?sslmode=disable
```

（`[16:58:00]`）**用 YAML 的 merge key 覆盖在服务的环境变量之上；owner 是唯一能改 schema 的角色，而它只在迁移那几秒里连着。**

💡 两个容器，99% 相同的环境，**一处不同**——而这一处恰好就是权限差异，**它被写在了 diff 里最显眼的位置，而不是藏在某个 `if` 里。**

> `[16:58:19]` **if a running service is ever compromised, the password it holds can't alter a single table**,

**译文**：**如果一个正在运行的服务被拿下了，它手里的密码一张表都改不了。**

**"a single table"** 是这句话的分量所在：它没说"权限更小了"，它说的是**一个具体的、可验证的界**。

---

## 12. `role_test.go`：42501 是这一集的证明

`TestRuntimeRole` 做的事是（`[16:58:57]`）：**它先能读账本，然后试一个被偷的密码会试的每一件事：给每条分录加 \$10、删掉 transactions、用 replica 模式关掉触发器、建一张自己的表。**

> `[16:59:17]` **each one must fail with 4 to 501, insufficient privilege**, save and run it, **the rest of the suite still connects as the super user, which episode 20's tampering test needs**,

**译文**：**每一件都必须以 42501（insufficient_privilege）失败**；保存并运行——**套件的其余部分仍然以超级用户连接，因为第 20 集的篡改测试需要那个。**

（`4 to 501` = `42501`。）

```go
// TestRuntimeRole connects as wallet_app, the role the wallet runs as, and
// tries what a stolen password would: rewrite the ledger, switch its
// triggers off, or change the schema. Postgres must refuse every one.
u.User = url.UserPassword("wallet_app", "wallet_app")
conn, err := pgx.Connect(t.Context(), u.String())
...
if _, err := conn.Exec(t.Context(), "SELECT count(*) FROM entries"); err != nil {
	t.Fatalf("read the ledger: %v", err)
}
for _, sql := range []string{
	"UPDATE entries SET amount = amount + 1000",
	"DELETE FROM transactions",
	"SET session_replication_role = replica",
	"CREATE TABLE backdoor (id int)",
} {
	_, err := conn.Exec(t.Context(), sql)
	if pgErr, ok := errors.AsType[*pgconn.PgError](err); !ok || pgErr.Code != "42501" {
		t.Errorf("%s: %v, want insufficient_privilege", sql, err)
	}
}
```

💡 四个值得学的结构：

**① 先证明"该能做的能做"** —— `SELECT count(*) FROM entries` 那一句。**没有它，整个测试是空的**：如果连接本身就失败，四条 SQL 都会失败，而"失败"恰好是期望的结果——**测试会因为错误的原因通过**。

**② 断言错误码，不是"有错误"**

| 如果只断言 `err != nil` | 实际原因 |
|---|---|
| ✅ 通过 | 权限被拒（**期望**） |
| ✅ 也通过 | **表不存在**、**连接断了**、**语法错误** |

**"以正确的方式失败"和"以任何方式失败"是两件事。**

**③ 四条 SQL 就是四个攻击** —— 第四条最容易被忘：**一个能在你数据库里建表的攻击者，可以建表存偷到的数据，或者建视图伪装成正常的表。**

**④ 它用的就是 Compose 里的那个密码** —— 所以这个测试同时验证了"密码配对了"和"那个密码没有多余权限"。

> `[16:59:37]` **it's a test of what happens when someone breaks the glass**,

**译文**：**它测的是"有人砸了玻璃之后会发生什么"。**

💡 这也回答了"为什么套件还用超级用户"：EP20 的篡改测试**必须**能关掉触发器，否则它无法模拟"有人破坏了系统"。

```
role_test.go：  以 app 身份，证明攻击不可能发生     ← 这一集
EP20 tampering：以超级用户身份，证明攻击能被发现     ← 上一集
```

**两个测试看起来矛盾，实际分工明确：一个测防线，一个测防线被突破之后的检测。**

---

## 13. 复核者必须登录

> `[16:59:56]` **now only ops tools reach it, but we still don't know which person is using them, so reviewers sign in, and their token says their review**,

**译文**：**现在只有 ops 工具能访问它，但我们仍然不知道是"哪个人"在用那些工具，所以复核者要登录，而他们的 token 里写着他们的复核身份。**

💡 这句话精确指出了 mTLS 的**边界**：

```
mTLS 证明的是"哪个服务"  → ops 工具
token 证明的是"哪个人"    → Dana
而"ops 工具"可能是三个人共用的一个跳板机
```

**服务身份和用户身份是两个正交的维度，缺一个就一定有一个洞。**

> `[17:00:35]` **a text array, empty by default, with a check that lists the roles we know, so a typo fails loudly, and off app may not update users at all**,

**译文**：**一个 text 数组，默认空，带一个列出我们已知角色的 CHECK——于是一个错字会大声失败；而 `auth_app` 根本不能 UPDATE users。**

```sql
-- db/auth/migrations/000003_roles.up.sql
-- What a user may do besides move their own money: review transfers, so far.
-- The check catches a typo, like reveiwer, before it locks someone out.
ALTER TABLE users ADD COLUMN roles text[] NOT NULL DEFAULT '{}'
    CHECK (roles <@ ARRAY['reviewer']);

-- auth_app reads roles, and puts them in tokens. It can't grant one: it has
-- no UPDATE on users at all. Only an admin can, by hand.
REVOKE UPDATE ON users FROM auth_app;
```

💡 **`REVOKE UPDATE ON users FROM auth_app`** 防的攻击极其具体：

```
如果 auth 服务能 UPDATE users：
  攻击者拿下 auth 服务（那个签发 token 的东西！）
  → UPDATE users SET roles = '{reviewer}' WHERE id = <自己>
  → 登录，拿到带 reviewer 的 token
  → 自己批准自己的转账 ✅ 攻击成功
```

**一个能签发 token 的服务，如果能改"谁能拥有什么角色"，那它就是一个能给自己发任何权限的服务。**

（`[17:00:53]`）**它读角色、把它们放进 token，但它没法把任何人变成复核者——即使有人把它整个接管了。**

### 角色进 token：每次签发都重新读

```go
// Roles are read every time: one that's taken away is gone from the next
// access token, fifteen minutes later at most.
u, err := q.GetUser(ctx, userID)
...
access, err := s.signer.Issue(userID, now, u.Roles...)
```

`Issue` 把它们作为最后的可变参数（`[17:01:11]`），**所以所有现有的调用都还能编译**；而 service 里的 `issue`（`[17:01:30]`）**在每次做 token 时都重新读一遍用户的角色。**

💡 可变参数这个选择值得说：`Issue(userID, now, roles ...string)`

```go
Issue(userID, now)                    // ❌ 改签名 = 所有调用点都要改
Issue(userID, now, []string{})        // ⚠️ 每个调用点都要写一个空切片
Issue(userID, now, roles ...string)   // ✅ 老调用不用改
```

**它让这个 diff 只包含一处真正的语义改动**，而不是几十个机械的编辑。

> `[17:01:52]` **at login, and at every refresh, take a role away, and the next access token doesn't have it, 15 minutes later at most**,

**译文**：**在登录时，也在每一次 refresh 时——把一个角色拿走，下一个 access token 里就没有它了，最迟 15 分钟后。**

💡 这两句定义了**权限撤销的延迟上界**，而它不是随便选的：**它就是 `AUTH_ACCESS_TOKEN_TTL`**。

| 设计 | 撤销延迟 | 代价 |
|---|---|---|
| 每次请求查数据库 | 0 | 一个查询在每条请求的关键路径上 |
| **token 里带角色 + 短 TTL** | **≤ TTL（15 分钟）** | 15 分钟的权力残留 |
| token 里带角色 + 24 小时 TTL | ≤ 24 小时 | **撤职之后他还能批一天的钱** |

**"权限撤销的延迟"是一条必须被写下来的安全参数**，而它藏在 `AUTH_ACCESS_TOKEN_TTL` 的默认值里。

（`[17:02:09]`）**`Claims`：内嵌的 registered claims，加上 roles——没有角色时它就不出现在 token 里，于是一个普通客户的 token 和以前完全一样。**

```go
type Claims struct {
	jwt.RegisteredClaims
	Roles []string `json:"roles,omitempty"`
}
```

💡 `omitempty` 在这里不是省字节，是**兼容性**：

```
改动前：              {..., "exp": ...}
改动后（omitempty）：  {..., "exp": ...}          ← 字节级相同
改动后（无 omitempty）：{..., "exp": ..., "roles": null}
```

**一个 `roles: null` 会让所有客户端的严格 JSON 解析器多一个需要处理的字段**——而 EP04 的 `DisallowUnknownFields` 会让它变成 400。

---

## 14. `RequireRole`：两个独立的检查

> `[17:03:54]` in the transfer services main, **the review api gets the whole chain, allow ops, then require which checks the token, then require a role reviewer, two independent checks**,

**译文**：在 transfer 服务的 main 里，**review API 拿到整条链：`Allow("ops")`，然后 `Require`（它检查 token），然后 `RequireRole("reviewer")`——两个独立的检查**，

```go
mux.Handle("/internal/", httpx.Chain(httpx.Routes(internal),
	mtls.Allow("ops"), verifier.Require, authn.RequireRole("reviewer")))
```

> `[17:04:12]` **the right tool, and the right person, and neither is enough alone**, save, **who grants the role then, not the off service it can't, an admin by hand as we'll see**,

**译文**：**对的工具，和对的人——而单独任何一个都不够**；那么谁来授予这个角色？**不是 auth 服务，它做不到；是管理员手工，我们马上会看到。**

💡 **"the right tool, and the right person"** 是这一集最好的一句总结：

| 检查 | 证明什么 | 谁被挡在外面 |
|---|---|---|
| `Allow("ops")` | **是 ops 这个服务** | 被拿下的 gateway、内网的随机容器 |
| `verifier.Require` | **有一个合法用户** | 未登录、伪造/过期的 token |
| `RequireRole("reviewer")` | **这个用户是复核者** | 普通客户、ops 工具的操作员 |

```
缺 Allow：       任何拿到用户 token 的人都能调（包括外部用户）
缺 Require：     ops 工具不需要人，谁拿到工具就能批
缺 RequireRole： ops 工具的十个操作员都能批钱
```

**而这三层的身份来自三个不同的地方**——证书、token 签名、数据库里的 `roles` 列。**攻击者要同时伪造这三样。**

```go
// RequireRole is middleware, behind Require, that only lets users with role
// through. Anyone else gets a 403.
user, _ := r.Context().Value(userKey{}).(User)
if !slices.Contains(user.Roles, role) {
	httpx.Error(w, r, fmt.Errorf("%w: only a %s may do this", apperr.ErrForbidden, role))
	return
}
```

💡 **`goes behind require`** 靠的是约定而不是类型：顺序错了（`RequireRole` 在 `Require` 之前）的表现是"context 里没有 user → 零值 → 403 给所有人"，也就是 **fail closed**——**方向是对的**，而且部署会立刻挂掉，能被快速发现。

### 谁授予角色？没有代码

> `[17:20:35]` **the admin grants the role, by hand, as the super user, update one**,

**译文**：**管理员手工授予这个角色——以超级用户身份，`UPDATE` 一行。**

而在生产里（`[17:20:51]`），**一个超级用户的会话由 Postgres 自己记录，用 pgaudit，所以连这一步都留下痕迹。**

💡 **"授予权限"这个动作没有 API，这是刻意的空缺：**

```
有 API 的授权：谁来调这个 API？→ 需要一个"能授权的人"的角色
              → 那谁授予那个角色？→ 递归
              → 最终一定有一个"不需要 API 的根"
```

| 方案 | 根在哪 | 可审计性 |
|---|---|---|
| 一个 `POST /admin/grant` 端点 | 代码里 | 需要自己写审计，且可能被同样的 bug 拿下 |
| **超级用户 + SQL** | **数据库里** | **pgaudit 自带，不依赖我们的代码** ✅ |

**这不是"没做完"，而是"授权链必须有一个不可再问的起点"。** 好的设计会**把这个起点放在最小、最可审计的地方**。

---

## 15. 审计日志：和动作同一个事务

> `[17:04:53]` **the request id, and the trace id, so a row leads straight to its trace in yaga, it's written in the same transaction as the action, no approval without its record**,

**译文**：**request id，以及 trace id——于是一行直接指向它在 Jaeger 里的那条 trace；它和那个动作写在同一个事务里：没有记录的批准不存在。**

（`yaga` = `Jaeger`。）

> `[17:05:13]` **the service may add rows and nothing else, not read, change, or delete, and in production rows are shipped somewhere nobody here can edit, so even an attacker with the database can't erase their tracks**,

**译文**：**这个服务只能加行，别的都不行——不能读、不能改、不能删；而在生产里，行会被送到一个这里没人能改的地方，所以即使一个拿到了数据库的攻击者也没法擦掉自己的痕迹。**

💡 三句话三个层次，**每一层堵住一类攻击者**：

| 层 | 机制 | 挡住谁 |
|---|---|---|
| 服务只能 INSERT | `GRANT INSERT` + 无 `RETURNING` | **被拿下的应用** |
| 行被送走 | 生产里的日志管道 | **能连数据库的人** |
| 独立存储 | 另一方保管 | **能改数据库的人**（包括 DBA） |

**"审计日志"经常被用来指"我们自己数据库里的一张表"——而那张表在 DBA 面前毫无抵抗力。真正的审计日志必须离开被审计的系统。**

### 表结构：每一列回答一个问题

```sql
CREATE TABLE audit_log (
    id         bigint      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    at         timestamptz NOT NULL DEFAULT now(),
    actor      text        NOT NULL, -- who: a user's ID, or a database role
    action     text        NOT NULL, -- what, like transfer.approve
    target     text        NOT NULL, -- to what: a transfer's ID, say
    details    jsonb       NOT NULL DEFAULT '{}',
    client     text        NOT NULL DEFAULT '', -- from where: the service that called us
    request_id text        NOT NULL DEFAULT '',
    trace_id   text        NOT NULL DEFAULT ''
);
REVOKE ALL ON audit_log FROM transfer_app;
GRANT INSERT ON audit_log TO transfer_app;
```

| 列 | 问题 | 没有它会怎样 |
|---|---|---|
| `at` / `actor` / `action` / `target` | 何时、何人、做了什么、对什么 | 只知道"有人批准了" |
| `client` | 从哪个服务来的？ | 不知道是 gateway 还是 ops |
| `trace_id` | **完整链路？** | 只能看到一行，看不到前后发生了什么 |

**审计的价值不在于"记录了什么"，而在于"能不能顺着它查下去"。**

💡 注意顺序：**先 `REVOKE ALL` 再 `GRANT INSERT`**。默认权限（`ALTER DEFAULT PRIVILEGES`）已经给了 SELECT/UPDATE/DELETE；只写 `GRANT INSERT` 的话，app 拥有全部四种。**而连 `SELECT` 都不给，这个选择必须在代码里被配合：**

> `[17:07:17]` so **a call from a background job, with no request at all, still writes a valid row**, and **no returning, an insert only row can't read back what it wrote.**

**译文**：所以**一个来自后台任务、根本没有请求的调用仍然写出一行合法的记录**；而且**没有 `RETURNING`——一个只能插入的行读不回它写了什么。**

**"不能读自己写的东西"听起来别扭，但它是这个设计的必要条件**：如果允许 `RETURNING`，`GRANT INSERT` 就变成了"INSERT + 读一行"，而那一行可能包含别人的审计数据。**"只写"的权限必须配上"只写"的代码，否则它会在第一次需要 id 时被放宽成"写 + 读"。**

### `DB` 是一个只有一个方法的接口

```go
// DB is a pool or a transaction: anything that runs a statement.
type DB interface {
	Exec(ctx context.Context, sql string, args ...any) (pgconn.CommandTag, error)
}
```

💡 **如果 `Record` 接受 `*pgxpool.Pool`，"和动作同一个事务"在类型上就是不可能的。** 而接受一个只有一个方法的接口，两种用法都成立——**而选择权在调用方，这正是它该在的地方。**

```go
moved, err := s.advance(ctx, t, next, step, func(tx pgx.Tx) error {
	// 先 InsertDecision，再 Record(ctx, tx, ...)
	return audit.Record(ctx, tx, audit.Event{
		Actor: v.Reviewer, Action: "transfer." + decision, Target: t.ID.String(),
		Details: map[string]any{"note": v.Note, "amount": t.Amount, ...},
	})
})
```

> `[17:08:14]` **the amount makes the log useful on its own, a reviewer approving a lot of large transfers is something to notice, if the audit insert fails, the whole review rolls back**,

**译文**：**金额让这条日志本身就有用——一个复核者在批准大量的大额转账，那是值得注意的事；而如果审计插入失败，整个复核回滚。**

💡 **这是 EP07 那条原理的第三次应用**：

| 集 | 必须原子的一对 | 后果 |
|---|---|---|
| EP07 | 移动钱 + 完成幂等键 | 否则双重扣款 |
| EP20 | 快照里的多个读数 | 否则报出假差异 |
| **EP21** | **动作 + 它的审计记录** | **否则"没有记录的批准"** |

而"审计失败就回滚"不是所有人都同意的：

| 设计 | 后果 |
|---|---|
| **审计失败 → 拒绝动作**（他选的） | 审计表挂了 = 业务停摆，但**不会有没有记录的批准** |
| 审计失败 → 记日志，动作照做 | **可能出现"没有记录的批准"** |
| 异步审计 | 崩溃时丢记录，且顺序错乱 |

**对一个"批准转账"的动作，第一种是对的**：宁可批不了，也不能有一个查不到的批准。

而 `"amount"` 放进 `details` 的理由也说明了审计的**第 0.5 个用途**：不只是事后追溯，还有**发现异常行为**——而要做到这一点，记录里必须有能被聚合的量。

### `advance` 的签名为什么变了

```go
extra func(*transferdb.Queries) error   // 改之前
extra func(pgx.Tx) error                // 改之后
```

这看起来是退步（`pgx.Tx` 更底层），但它是必要的：`*Queries` 无法交给 `audit.Record`（它要一个 `Exec`），而 `pgx.Tx` 两样都行。代价在函数体里——`s.q.WithTx(tx)` 又绑回 queries——**但 EP07 的 `WithTx` 已经提供了那条回来的路。**

---

## 16. 密钥：文件、轮换，和一个诚实的弱点

> `[17:10:14]` **so rotating it is routine, verify has learned the new public key next to the old one, off switches keys, and 15 minutes later, when the last old token expires**,

**译文**：**所以轮换它是例行公事：`verify` 已经学会了新的公钥（和旧的并排放着），auth 切换 key，而 15 分钟之后——当最后一个旧 token 过期时，旧 key 就走了。**

（mTLS 的 key 也以同样的方式活着：每个服务一个目录——`[17:10:33]`。）

💡 **`kid`（key id）是让轮换变成"例行公事"的机制**，逻辑只有三步：

```
① 新公钥先上线（verify 同时接受新旧两个 kid）
② 新 token 用新 key 签
③ 等最后一个旧 token 过期（= AccessTTL），再下掉旧 key
```

**没有 `kid` 就没有这个顺序**：换 key 的那一刻所有未过期的 token 全部失效，全站用户被登出——**于是"没人敢轮换密钥"。**

**一个不能轮换的强密钥，最终会变成一个泄露的强密钥。**

（`[17:11:10]`）**不在 git 里、不在环境变量的转储里、不在日志行里**；**一个密钥管理器增加了"一处管理"的地方——按身份访问、每次读取都有审计。**

> `[17:11:29]` **and secrets that expire, and the files our services read are exactly what vault's agent or Kubernetes would write for them**,

**译文**：**以及会过期的密钥；而我们的服务读的那些文件，正是 Vault 的 agent 或 Kubernetes 会为它们写出来的东西。**

💡 **最后这半句是这一节最聪明的论证**：

```
我们造的：  /run/secrets/wallet_tls/{ca,cert,key}.pem   ← 挂载的只读文件
Vault 的：  /vault/secrets/...                          ← 挂载的只读文件
K8s 的：    /var/run/secrets/...                        ← 挂载的只读文件
```

**形状完全一样**，所以从"开发用的 devca"迁移到"生产用的 Vault"，改的是**挂载**，不是**代码**。

> `[16:52:25]` **and notice what nobody gets, the ops key stays on this machine, and no container can read another's key**,

**译文**：**注意没有人拿到什么：`ops` 的 key 留在这台机器上，而没有任何容器能读另一个的 key。**

💡 `ops` 是"人的工具"，它跑在人的机器上，不在集群里——**所以它的 key 不应该被部署到任何服务器**，否则"ops 身份"就变成了"任何能进那个容器的人"。**谁持有密钥，决定了那个身份实际上代表谁。**

### 诚实的弱点

> `[17:10:33]` **database passwords are the weak spot, they sit in the database URL, in compose**,

**译文**：**数据库密码是弱点——它们躺在数据库 URL 里，在 compose 里。**

💡 作者**主动指出了自己方案里最弱的一环**，而它确实弱：

```
证书：      有 CA、有名字、有期限、能轮换、能只重签一个
数据库密码： 一个字符串，在 URL 里，抄在 compose 里，没有期限，也没有身份
```

而缓解手段是**能力限制**而不是**保密**：

| 手段 | 效果 |
|---|---|
| 短命证书 | 泄露的影响有上界 |
| **app 角色只有数据权限** | **泄露的影响有上界（不能改 schema、不能改账本）** |
| 动态密码（Vault / IAM） | 泄露的影响有个时间窗 |

**"假设它会泄露，然后限制泄露的后果"**——这条线从 `[16:31:38]` 一直贯到这一集的最后。

---

## 17. OWASP API Top 10：逐条对照

> `[17:11:48]` **let's hold ours against it, object level authorization, someone else's wallet, or transfer is a 404**, **authentication, argon2id, short tokens, refresh rotation that catches reuse, property level, strict JSON**,

**译文**：**让我们拿自己的系统去对一遍：对象级授权——别人的钱包或转账是 404；认证——argon2id、短 token、能抓住重用的 refresh 轮换；属性级——严格 JSON。**

> `[17:12:06]` **limit limits, timeouts, function level authorization was our biggest gap, internal APIs anyone inside could call, that's today's mTLS and the reviewer role**, **business flows, velocity limits and reviews**,

**译文**：**资源上限、超时；函数级授权是我们最大的缺口——内部 API 任何一个在里面的人都能调，那就是今天的 mTLS 和 reviewer 角色；业务流——速度限制和复核。**

（`limit limits` = `resource limits`。）

| OWASP API 项 | 我们的现状 | 本集做了什么 |
|---|---|---|
| **API1 对象级授权** | 别人的钱包/转账 → 404（EP05/EP06） | — |
| **API2 认证** | argon2id、短 token、refresh 轮换抓重用 | 角色进 token |
| **API3 属性级授权** | 严格 JSON（EP04） | — |
| **API4 资源消耗** | body 上限、超时、IP 限速 | — |
| **API5 函数级授权** | ❌ **最大的缺口** | **mTLS + `Allow`/`Authorize` + `RequireRole`** |
| **API6 业务流** | 速度限制 + 人工复核（EP19） | — |
| **API7 SSRF** | webhook 地址解析后再检查 | — |
| **API8 配置错误** | — | **安全头 + 错误信息收敛** |
| **API9 清单管理** | — | **一个前门**（EP01 起） |
| **API10 不安全地消费 API** | — | **`govulncheck`** |

💡 **"function level authorization was our biggest gap"** 承认了一个**结构性**问题：

```
对象级授权（API1）：这道门后面是不是你的东西？   ← 我们一直在做
函数级授权（API5）：你能不能走到这道门？         ← 我们从来没做过
```

而 API5 的漏洞有一个特征：**它不留任何痕迹。** 一个调用了不该调的内部 API 的请求，在业务日志里看起来完全正常。

**所以这一类洞不是"实现得不对"，而是"从来没有一个地方负责这件事"。** 而 mTLS 恰好给了它一个地方。

---

## 18. 安全响应头与错误的嘴

> `[17:12:44]` **security headers at the gateway, as one more middleware in its chain, we speak JSON, but browser still deserve instructions, no sniff, never guessed that JSON is HTML**,

**译文**：**网关上的安全响应头，作为它中间件链里再多一个：我们说的是 JSON，但浏览器仍然值得被叮嘱——`nosniff`，永远不要猜那段 JSON 是 HTML。**

`[17:13:02]` 接着是其余四条：**永远不要把我们放进 frame；一个什么都不允许的 CSP，因为 API 响应本来就不该运行任何东西；`no-referrer`；以及严格传输安全——只用 HTTPS，有效期两年**（`[17:13:19]`）。

```go
func secureHeaders(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		h := w.Header()
		h.Set("X-Content-Type-Options", "nosniff")
		h.Set("X-Frame-Options", "DENY")
		h.Set("Content-Security-Policy", "default-src 'none'; frame-ancestors 'none'")
		h.Set("Referrer-Policy", "no-referrer")
		// Browsers only heed it over HTTPS, which our load balancer serves.
		h.Set("Strict-Transport-Security", "max-age=63072000; includeSubDomains")
		next.ServeHTTP(w, r)
	})
}
```

💡 **"we speak JSON, but browsers still deserve instructions"** 是这一节的核心论点——**浏览器不知道它是 API**：

| 头 | 没有它的攻击 |
|---|---|
| `nosniff` | 浏览器把 JSON 猜成 HTML → 里面的 `<script>` 被执行 |
| `X-Frame-Options: DENY` | 把 API 响应嵌进 iframe → **点击劫持** |
| `CSP: default-src 'none'` | 任何被注入的内容都能加载外部资源（**纵深防御里最便宜的一层**） |
| `Referrer-Policy: no-referrer` | URL 里的 id 通过 Referer 泄露给第三方 |
| `HSTS` | 第一次请求走 http → **降级攻击** |

而 `max-age=63072000`（两年）是个需要认真决定的数字：**HSTS 是一扇单向门**——设了之后，浏览器在 max-age 内**拒绝**用 http 访问你的域名。

### 第二项：错误信息的嘴

> `[17:13:40]` **dialed TCP, an internal IP address, and a port, that's our network layout handed to whoever asks, now the details go to our logs, and the client gets service unavailable**,

**译文**：**"拨 TCP 失败"、一个内部 IP、一个端口——那是把我们的网络拓扑交给任何来问的人；现在细节进我们的日志，而客户端拿到 service unavailable。**

```go
// internal/gateway/proxy.go
default:
	// The details, like an internal address, are for our logs only.
	slog.WarnContext(r.Context(), "upstream unavailable", "err", err)
	httpx.Error(w, r, errUpstreamDown)
```

（`[17:13:59]`）**gRPC 也一样——一个 unavailable 的 wallet 的消息里带地址；TLS 错误现在也只进日志、永不外发；而 permission denied 变成一个 403，万一它真的到了网关。**

💡 这个改动**只有两行**，但它关掉的信息泄露比看起来严重：

```
改之前客户端看到的：
  Post "http://10.0.3.17:9081/v1/wallets": dial tcp 10.0.3.17:9081: connection refused
  → 协议、内部 IP、内部端口、服务名、服务状态
```

**这五样合起来，就是一张内网地图的第一版。**

而 `permission denied becomes a 403` 补上了网关这一环：

```go
codes.PermissionDenied: {http.StatusForbidden, "forbidden"},
```

**没有这一行，`PermissionDenied` 会走进 `default`，变成 500**——而 500 会让人以为是我们的 bug，不是"你不该调这个"。**一个错误的状态码会让值班的人查错方向。**

---

## 19. 开发汇率，与供应链的 21 个漏洞

> `[17:14:42]` **devrates now takes the environment, and refuses in production, a service that can't price a conversion properly doesn't start**,

**译文**：**`DevRates` 现在接受环境参数，并在生产里拒绝；一个没法正确定价一次换汇的服务，不启动。**

```go
func DevRates(env string) (Static, error) {
	if env == "production" {
		return nil, errors.New("fx: the development rates can't price real money: configure a provider")
	}
	...
}
```

💡 五行代码，是**"用环境变量关掉一个危险默认值"**的教科书案例：

| 方案 | 效果 |
|---|---|
| 文档里写"生产要配真汇率" | **没人读，或者读了不做** |
| 启动时 log 一条 warning | 日志被淹没，服务照常给假价 |
| **`env == "production"` → 返回 error** | **服务起不来，部署失败，必然被发现** |

而错误信息做了三件事：**说清问题**、**说清后果**（这是钱）、**说清下一步**（配一个 provider）。`[17:22:18]` 的演示证明了它有效：生产模式跑一次 wallet，它拒绝开发汇率，然后停下——**一个没有 provider 的生产部署不会带着假价格悄悄地跑起来。**

### 供应链

> `[17:15:15]` **not just version numbers, we add it to go.mod as a tool, like static check, so everyone and CI runs the same version**,

**译文**：**不只是版本号**；我们把它作为 tool 加进 `go.mod`，像 staticcheck 一样，**这样每个人和 CI 跑的是同一个版本。**

```go
// go.mod
tool (
	golang.org/x/vuln/cmd/govulncheck
	honnef.co/go/tools/cmd/staticcheck
)
```

💡 **"not just version numbers"** 是 `govulncheck` 和"依赖扫描器"的根本差别：

```
版本扫描：    module X v1.2.3 有 CVE-2026-1234 → 报告一个漏洞
govulncheck： 你的代码里有没有一条路径能调到那个有漏洞的函数？
              → 没有：不报（因为打不到）
              → 有：报，并给出调用栈
```

**它做的是"可达性分析"。** 所以输出更少，但每一条都更真。

> `[17:15:51]` **then crypto x509, 21 in all, one module, and the standard library of go 126.5, and everyone is fixed in a later patch release, so upgrade, go 126.11**,

**译文**：**然后 `crypto/x509`——一共 21 个，一个模块，加上 Go 1.26.5 的标准库；而每一个都在后来的补丁版里修好了，所以升级到 Go 1.26.11。**

（`go 126.5` = `go 1.26.5`。）而演示里最值得注意的一点是：**这些漏洞没有一个是我们自己的 bug**——它们在 `compress`、`net/http`、`crypto/x509` 里。**而 `crypto/x509` 尤其讽刺：这一集刚刚用它来写 CA。**

（`[17:16:43]`）**运行时镜像是 distroless，没有 shell、没有包管理器，所以里面几乎没有东西需要打补丁**；**在生产里按 digest 钉住镜像，让 Dependabot 或 Renovate 来提升级。**

💡 **"no shell and no package manager"** 是容器安全最有效的一条措施，效果可以枚举：

| 攻击者的下一步 | 有 shell 的镜像 | distroless |
|---|---|---|
| 反弹 shell | ✅ `bash -i >& /dev/tcp/...` | ❌ 没有 shell |
| `curl` 下载工具 | ✅ | ❌ |
| `apk`/`apt` 装工具 | ✅ | ❌ 没有包管理器 |

**"几乎没有东西需要打补丁"是同一个事实的另一面：攻击面 = 你能执行的东西 + 你能利用的东西。**

### CI：两种触发，两个目的

```yaml
on:
  pull_request:
  push:
    branches: [main]
  # New vulnerabilities are found in code that hasn't changed: main gets
  # checked every morning too.
  schedule:
    - cron: "0 6 * * *"
```

```yaml
  images:
    needs: [lint, test, integration]
    if: github.event_name != 'schedule'
```

（`[17:17:04]`）lint 那个 job 跑 `go mod verify` 和 `govulncheck`，**于是一个引入了有漏洞依赖的 PR 会失败；但新的漏洞会出现在没有变过的代码里。**

> `[17:17:22]` **so CI also runs every morning on a schedule, without building images, and the load test job sets up go, and makes certificates too, now that the system needs them**,

**译文**：**所以 CI 也在每天早晨按计划跑一次，不构建镜像；而负载测试 job 现在装 Go、也生成证书——因为这个系统现在需要它们了。**

💡 **这两段加起来是一句完整的话**：

```
PR 触发：  "你这次改动有没有引入漏洞？"      → 拦住人
定时触发： "上周还好好的代码今天有漏洞了吗？"  → 拦住时间
```

**第二种是这一集唯一一个"防不住、只能持续检查"的东西**，因为**漏洞不是我们引入的，是别人发现的**。而 `if: github.event_name != 'schedule'` 是成本控制：**每天早上全量构建镜像纯属浪费，只跑检查。**

而 `go mod verify` 防的是**另一类完全不同的攻击**：

```
govulncheck：  依赖里有已知的公开漏洞       （上游的问题）
go mod verify： 依赖的字节和 go.sum 不一致  （本地/传输被篡改）
               ↑ 没有 CVE，没有公开记录，只有字节比对能发现
```

**而它的成本是一秒。**

---

## 20. 现场：八次攻击

### 先搭一个真实的场景

第 19 集的 `api/risk.http` 里，复核请求被删掉了：**它们现在需要一张证书，而 REST Client 没法出示证书**，所以复核改用 `curl` 发（`[17:18:13]`）。**工具的能力边界变成了文档的边界**——在文档里明确写出"这个工具做不到，用那个"，比让人试半小时再猜要好得多。

场景：Dana 注册（她将做复核），Alice 存 5000 美元，付给 Bob 1500——超过复核阈值，于是钱被冻结，等一个复核者。

### 攻击一：没有证书

> `[17:19:42]` **the handshake fails, certificate required, without one, there's no request at all**, **with the gateways stolen certificate, the handshake works, our CA signed it, but permission denied, gateway may not call wallet.v1.hold service**,

**译文**：**握手失败："certificate required"——没有证书，就根本没有请求。** **用偷来的网关证书：握手成功——是我们 CA 签的——但 permission denied："gateway may not call wallet.v1.hold service"。**

💡 两次尝试，**失败在完全不同的层**，而正是这个分层让结果可解释：

| 层 | 谁在管 | 拒绝的措辞 |
|---|---|---|
| TLS 握手 | `RequireAndVerifyClientCert` | `certificate required` |
| 允许列表 | `Authorize` | `gateway may not call wallet.v1.hold service` |
| 用户角色 | `RequireRole` | `only a reviewer may do this` |

**三层三句话，每一句都告诉你"该去哪一层修"。** 它不泄露我们的实现，但它泄露"规则本身"——而那正是调用方需要知道的。

同一件事在 review API 上再重复一次（`[17:20:01]`）：**用网关的证书 → 403，"gateway may not call this"。** **一个被拿下的网关动不了被冻结的钱。**

### 攻击二：对的工具，错的人

> `[17:20:18]` **she logs in through the gateway, and we keep her token in a variable rather than printing it, approve, 403, only a reviewer may do this, ops is allowed**,

**译文**：**她通过网关登录，我们把她的 token 放进一个变量里而不是打印出来；approve → 403："only a reviewer may do this"**——ops 是被允许的。

💡 `we keep her token in a variable rather than printing it` 是一个很小的动作，但它是**演示里一个正确的示范**：

```
❌ curl -H "Authorization: Bearer eyJ..."  → token 进了 shell history、终端回滚、录屏
✅ TOKEN=$(curl ... | jq -r .access_token) → 屏幕上只有一个变量名
```

**"录屏里的 token 也是泄露的 token"**——而这门课是会被录下来给人看的。

💡 而那条错误信息在这里发挥了作用：**它告诉了 Dana 缺的是什么。**

```
"forbidden"                     → 不知道是自己没登录，还是工具错了
"only a reviewer may do this"   → 知道要去找管理员申请 reviewer 角色
```

**能说出"缺什么"的错误，是一个可运维的错误**，而它不泄露实现——它说的就是规则本身。

### 攻击三：拿着数据库密码

> `[17:21:44]` **ten dollars more on an entry, permission denied for table entries, switch the triggers off, permission denied to set parameter, transfer services database, no connect privilege, one stolen password**,

**译文**：**给一条分录加十美元 → "permission denied for table entries"；关掉触发器 → "permission denied to set parameter"；transfer 服务的数据库 → 没有 connect 权限。一个被偷的密码……**

> `[17:22:01]` **one database**, and secrets in images, **the wallet image's history** ... **no secret in any layer**,

**译文**：**一个数据库**，仅此而已。以及镜像里的密钥：wallet 镜像的 history（健康检查、entrypoint、user、二进制）、distroless 的各层——**没有任何一层里有密钥。**

它们在运行时作为文件到达，别的什么都没有（`[17:22:18]`）。

💡 三次尝试，三个不同的错误，合起来是**EP20 那个演示的完整反转**：

| 攻击 | EP20 里的结果 | EP21 里的结果 |
|---|---|---|
| `UPDATE entries SET amount = amount + 1000` | ✅ 成功，无报错 | ❌ `permission denied for table entries` |
| `SET session_replication_role = replica` | ✅ 成功 | ❌ `permission denied to set parameter` |
| 连 transfer 的数据库 | ✅ 成功 | ❌ `no connect privilege` |

**"one stolen password, one database"** —— 这就是这一集的收益陈述，而它精确到了"一个"：

```
改之前：一个泄露的密码 = 五个数据库 + 每个数据库里的一切能力
改之后：一个泄露的密码 = 一个数据库里的数据读写 + 追加
```

### 修好之后，以及审计的那一行

> `[17:21:08]` **approve, funds held, the saga is capturing it now, through the hold service, with the transfer services certificate**,

**译文**：**approve → "funds held"，saga 现在正通过 hold 服务、用 transfer 服务的证书去 capture 它。**

然后读 transfer 服务的审计日志——**以超级用户身份读，因为它的 app 角色读不了**（`[17:21:25]`）：里面有时间、Dana 的用户 id、`transfer.approve`、client 是 `ops`、以及金额。

💡 这一句把设计的两面都说清了：

```
✅ 好的一面：app 角色读不了审计日志 → 被拿下的 transfer 服务看不到审计数据
⚠️ 代价：     想读审计日志的人必须有超级用户 → 那是一个很重的权限
```

**作者的取舍是：读审计是"人的工作"，不是"服务的工作"。** 而在生产里，这些行会被送到一个独立的地方，那里才是人读的地方。

（`[17:22:35]`）**失败的样子。停止系统。**然后看 CI 跑：**每个测试，在一次性容器上，在 race detector 下——握手、运行时角色、审计，以及过去 20 集的所有东西。**

> `[17:23:11]` **roles in tokens, the review api, the gateways headers and errors, the rates guard, go.mod, the docker file, ci, the makefile, compose, and the REST client file, and no secrets**,

**译文**：**token 里的角色、review API、网关的头和错误、汇率守卫、`go.mod`、Dockerfile、CI、Makefile、compose，以及 REST client 文件——而且没有密钥。**

💡 **"and no secrets"** 是这条 `git status` 里最重要的一项，而它出现的时机是对的：**提交之前。**

**一次 `git status` 花三秒，能避免一次密钥泄露。而密钥一旦进了 git 历史，"删掉那个文件"是没用的**——它还在历史里，而且已经被 clone 出去了。

---

## 21. 一页总结

### 本集建立的七条规则

| # | 规则 | 为什么 |
|---|---|---|
| 1 | **"在内网"不是凭证** | 一个被拿下的容器就在内网里 |
| 2 | **证书证明"是谁"，允许列表决定"能干什么"** | 缺一，威胁模型不变 |
| 3 | **歧义即拒绝**（恰好一个名字） | 否则签证书的人控制你的鉴权 |
| 4 | **忘了接线 = 拒绝所有人**（fail closed） | 空名字不在任何列表里 |
| 5 | **owner 迁移，app 运行** | 泄露的密码只有几秒的 schema 权限 |
| 6 | **权限比触发器更底层** | 触发器能被超级用户关掉，ACL 不能 |
| 7 | **动作和它的审计在同一个事务** | 否则"没有记录的批准" |

### 三层递进：谁在证明什么

```
第 1 层  TLS 证书         ：是哪个服务       （CA 签名，一周/几小时）
第 2 层  token            ：是哪个用户       （Ed25519，15 分钟）
第 3 层  数据库 roles 列  ：这个人有什么权限 （CHECK 约束，管理员授予）
```

> **攻击者要同时伪造这三样才能批一笔转账。** 而这三样分别由三套完全不同的机制保护：CA 的私钥、token 的签名密钥、和数据库的 ACL。

**这就是纵深防御的真实形态**：不是"多加几层检查"，而是**让每一层的伪造成本互相独立**。

### 值得背下来的三句

> `[16:38:10]` **being inside our network, proves nothing.**
> **译文**：在我们的网络里面，什么也证明不了。

> `[17:04:12]` **the right tool, and the right person, and neither is enough alone.**
> **译文**：对的工具，和对的人——而单独任何一个都不够。

> `[17:05:13]` **the service may add rows and nothing else, not read, change, or delete,**
> **译文**：这个服务只能加行，别的都不行——不能读、不能改、不能删。

### 这一集没有解决的

| 遗留 | 为什么可以留 | 什么时候必须做 |
|---|---|---|
| **NATS / Redis 信任网络** | 里面没有"人"，流是内部的 | Kubernetes 那集（account / ACL / TLS） |
| **数据库密码在 URL 里** | app 角色的能力已被限制 | 上生产前换成 Vault / IAM |
| **没有真正的 IdP** | 形状一样（验过的 token + 角色） | 接公司的 SSO |
| **没有 CRL / 吊销** | 短寿命 + 重签是唯一的现实手段 | 保持寿命足够短 |
| **审计日志还在同一个数据库** | 开发环境可以接受 | 生产里必须送出去 |

**这一集让"一个容器被拿下"不再等于"全部被拿下"**——但它离零信任还有距离，而作者把那距离明确地列了出来。

---

## 22. 自测题

1. 为什么 `ClientCAs` 不设会让 mTLS **完全失效**？缺省时 Go 用哪个池校验客户端证书？
2. `Peer` 里的三个条件分别挡住什么？为什么不能用 `cs.PeerCertificates[0].DNSNames`？
3. `MaxPathLenZero: true` 单独设置为什么不生效？它防的是哪种攻击？
4. 为什么 `Allow` 对"没有 TLS 的请求"返回 403，而不是"不注册这个路由"？两者的可运维性差在哪？
5. `ALTER DEFAULT PRIVILEGES` 相比"每次迁移手写 GRANT"，省掉的到底是哪一类错误？
6. 为什么 `audit_log` 连 `SELECT` 都不给 `transfer_app`？这个选择在代码里要求了什么配合？
7. `role_test.go` 里为什么先 `SELECT count(*) FROM entries` 再跑那四条 SQL？去掉它会发生什么？
8. `REVOKE UPDATE ON users FROM auth_app` 防的是什么攻击？为什么它比"检查角色是否合法"更强？
9. 撤销一个用户的 reviewer 角色后，最长多久生效？这个数字由哪个配置决定？
10. 为什么 `DevRates` 在 production 里返回 error，而不是打一条 warning？
11. `govulncheck` 和"Dependabot 报 CVE"的区别是什么？为什么它的输出更少但更可信？
12. 为什么 CI 要多一个每天早上的 schedule 触发？它为什么不构建镜像？

---

## 23. 下一集

> `[17:24:38]` **on go 12611, one container falling no longer means everything falls**, **next time, performance, we'll profile with pprof, write benchmarks, read, explain, analyze, add the indexes that matter**,

**译文**：**在 Go 1.26.11 上。一个容器倒下不再意味着一切倒下。** 下一次：**性能——我们用 pprof 做剖析、写 benchmark、读 `EXPLAIN`、分析、加该加的索引。**

（`on go 12611` = `on Go 1.26.11`。）

💡 `one container falling no longer means everything falls` 是全课程的**结构性总结**：

```
EP01–EP20：让系统在"某一部分坏了"的时候还能正确工作
EP21：     让系统在"某一部分被拿下了"的时候还能安全限定
```

**共同点是：都不假设"不会有坏事发生"。** 而下一集要问第三个问题：**在坏事不发生的时候，它跑得有多快？**

---

## 24. 附：这一集改了哪些文件

```
internal/platform/mtls/          ← 新包：证书、Peer、Allow、Authorize
internal/platform/mtls/devca/    ← 新包：CA，私钥只在内存
cmd/devca/                       ← 新命令：make certs 跑它
internal/platform/audit/         ← 新包：Record，只插不读
deploy/postgres/00-roles.sql     ← 新：十个角色
deploy/postgres/01-create-databases.sql  ← 改：OWNER、REVOKE CONNECT、默认权限
db/wallet/migrations/000009_*    ← 新：账本 REVOKE UPDATE/DELETE
db/transfer/migrations/000005_*  ← 新：audit_log，只 GRANT INSERT
db/auth/migrations/000003_*      ← 新：roles 列 + REVOKE UPDATE
cmd/*/{config,main}.go           ← 五个服务：TLSDir、内部端口、凭证接线
internal/platform/authn/         ← Claims、User、RequireRole
internal/gateway/                ← secureHeaders、错误收敛、PermissionDenied → 403
internal/fx/provider.go          ← DevRates(env)，生产里拒绝
go.mod / Dockerfile / ci.yml     ← Go 1.26.11、govulncheck、每日 schedule
```

**55 个文件，+945 / -132。** 而其中真正"新逻辑"的部分不到 400 行——剩下的是接线、迁移，和测试。

> **安全加固的形状通常就是这样：很多小改动，每个都不复杂，而它们的价值来自"同时存在"。** 单独一个 mTLS 救不了你，单独一个角色也不能；而它们一起，让 `[16:32:18]` 那句 "none of that works" 成立。
