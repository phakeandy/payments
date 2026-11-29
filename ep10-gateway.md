# EP10 讲义：The API Gateway（前门，和"这钱包是谁的"）

- **视频** `7:01:26 – 7:54:50`（53 分）｜分支 `ep10` ｜ diff：`+1598 / -143`（24 个文件）
- **转录** `media/ep10.txt`（198 句，6,358 词）
- 时间戳是视频绝对时间（起点正好是 EP09 的终点 `7:01:26`）

一句话：**这一集同时做两件事——给系统装一扇前门，和把 EP07 那句"每个 caller 都是 anonymous"真正删掉；而两件事的正确答案是同一个：网关处理请求，服务处理钱。**

> 关于区间的一处更正：任务书写的 `6:56:51 – 7:49:02` 与转录、`tools/episodes.tsv`（第 10 行 `7:01:26 7:54:50`）都不符，而且 `6:56:51` 落在 EP09（`6:08:47 – 7:01:26`）里。本文一律用**转录里的真实时间戳**——这是唯一不编造的选择。

```
git diff --stat upstream/ep09 upstream/ep10 | tail -3
 24 files changed, 1598 insertions(+), 143 deletions(-)
```

💡 那 `-143` 行里**没有一行带走了业务能力**：`caller()` 从返回 `"anonymous"` 变成返回 `uuid.UUID`（-4/+9）、`transferKey` 改名 `requestKey`（-8/+9）、`newAPI` 从返回 handler 变成返回一个带 signer 的结构体。**这是"重写接口"，不是"回滚功能"，所以测试才是这一集工作量最大的地方。**

---

## 0. 读转录前先看这张表

这一集的 whisper 失真比 EP08 还密，因为新名词多（Redis、CORS、Rewrite、EVALSHA）。**引用一律逐字保留原样，译文按真实含义写。**

| 转录里的样子 | 实际是 | 出现处 |
|---|---|---|
| `off` / `off-service` / `off db` | `auth` / auth 服务 / authdb | 全集 |
| `off-end` / `off ends` | `authn`（平台里的认证包） | `[7:04:21]` 起 |
| `readies` / `reddis` | Redis | 全集 |
| `cause` / `costs` / `calls` | CORS | `[7:01:44]`、`[7:02:59]`、`[7:19:56]` |
| `825519` | Ed25519 | `[7:06:14]` |
| `the x` | `WithTx`（把事务传给 Service） | `[7:07:33]`、`[7:07:50]` |
| `ASU` / `A's` / `as` | `As(user)`（Service 的用户作用域方法） | `[7:07:50]`、`[7:10:49]` |
| `a max of its own` / `the marks` | a **mux** of its own / the **mux** | `[7:10:17]`、`[7:10:33]` |
| `root` | route（路由） | `[7:09:10]` 起 |
| `keeper` | key pair（密钥对） | `[7:07:16]` |
| `HTTP utils reverse proxy` | `net/http/httputil.ReverseProxy` | `[7:22:34]` |
| `the newer and safer hook` / `director hook` | `Rewrite` / `Director` | `[7:22:50]`、`[7:23:06]` |
| `keeper lives` | keep-alive | `[7:23:25]` |
| `third precondition` | `FailedPrecondition` | `[7:25:04]` |
| `backcode` / `backyard` | `BadRequest`（gRPC 的 errdetails） | `[7:26:09]`、`[7:44:30]` |
| `from RPC` / `pc adapts` | `fromRPC` / `rpc` 包装器 | `[7:25:35]`、`[7:27:52]` |
| `HTTP X` | `httpx` | `[7:25:51]` |
| `destruct` | the struct（`gateway.Config`） | `[7:20:59]` |
| `old hashes passwords` | **auth** hashes passwords | `[7:21:14]` |
| `the wallet gets free` | the wallet gets **three** (seconds) | `[7:21:14]` |
| `new builds to rate limiters` | `New` builds **two** rate limiters | `[7:21:14]` |
| `road balancers` | load balancers | `[7:21:48]` |
| `redlimit.lua` | `ratelimit.lua` | `[7:32:30]` |
| `catch`（作为来源时） | `KEYS`（Lua 的键数组） | `[7:32:30]` |
| `use eval char` | `EVALSHA` | `[7:34:08]` |
| `64 slides` | `Int64Slice` | `[7:34:58]` |
| `xrate limit headers` | `X-RateLimit-*` | `[7:35:43]` |
| `depart your own proxy set` | **trust** your own proxy set | `[7:36:14]` |
| `very origin` | `Vary: Origin` | `[7:36:45]` |
| `rod config` | `loadConfig` | `[7:38:50]` |
| `n.go` / `exit with code too` | `main.go` / exit with code **2** | `[7:39:42]`、`[7:39:57]` |
| `a guillotine` | a **goroutine** | `[7:41:52]` |
| `slow lorries` | slowloris | `[7:41:21]` |
| `with stime` | `.AsTime()`（protobuf timestamp） | `[7:27:37]` |
| `perf`（读 ID 时） | path（`r.PathValue("id")`） | `[7:28:38]` |
| `x4 did for` | `X-Forwarded-For` | `[7:45:25]` |
| `from guide` | `{{$guid}}`（REST Client 的随机 UUID） | `[7:48:32]` |
| `no hope to the wallet` | no **hop** to the wallet | `[7:49:48]` |

⚠️ 还有**一处语意反了**，比名词错危险得多：

> `[7:44:14]` exactly 10 may get through, if the script went atomic this is where it would show, save, errors test dot go inside the package this time because from rpc isn't exported,

**译文**：恰好 10 个能通过。**如果脚本不是原子的，这里就会暴露出来。** 保存。这次 `errors_test.go` 放在包内，因为 `fromRPC` 没有导出。

⚠️ 转录是 "if the script **went** atomic"，照字面读成"如果脚本变原子了"完全说不通；真实意思是 "if the script **weren't** atomic"。**这是"转录不能当推理依据"的最好例证：术语可以查，逻辑必须自己走一遍。**

💡 反向观察也成立：**这一集普通英文质量很高**（"the hard part of a gateway is knowing what to leave out" 一字不差），**而所有技术专名几乎全错**。所以读法没变：**叙述信它，标识符查代码。**

---

## 1. 为什么要有网关（`7:02:39 – 7:04:05`）

> `[7:02:59]` worse every service is the edge, each one has to handle calls, rate limits and token checks on its own the same way forever, and clients learn our whole internal map so we can never change it,

**译文**：更糟的是，**每个服务都成了边缘**：每一个都得自己、并且永远以同样的方式处理 CORS、限流和令牌检查。**而客户端学会了我们整张内部地图，于是我们再也改不动它。**

💡 这句是全集第一个论证，而它有**三个**独立的杀伤面，很多人只看到第一个：

| 问题 | 后果 | 谁受损 |
|---|---|---|
| 客户端要知道所有端口 | 客户端配置随部署变化 | 客户端开发者 |
| 每个服务都要实现边缘逻辑 | N 份实现、N 份漂移 | 我们自己 |
| 内部拓扑变成公共知识 | 想拆服务、换协议就是 breaking change | **未来的我们** |

> `[7:03:50]` or switch it to another protocol, and no client ever notices because the public API didn't change, the hard part of a gateway is knowing what to leave out,

**译文**：或者把它换成另一个协议，**而没有任何客户端会注意到，因为公共 API 没变**。**网关的难点在于知道该把什么排除在外。**

💡 "**the hard part is knowing what to leave out**" 是整集的题眼。绝大多数 API 网关最后死掉，不是因为功能太少，是因为**它什么都想做**。所以下一节他立刻给判据。

---

## 2. 薄而无聊：网关的边界（`7:04:05 – 7:05:08`）

> `[7:04:05]` routing belongs in it, which path goes to which service, business rules don't, balances, limits, who owns a wallet, those stay in the services, checking access tokens belongs in it,

**译文**：**路由属于它**——哪条路径去哪个服务。**业务规则不属于它**——余额、限额、钱包归谁，那些留在服务里。**检查访问令牌属于它。**

| 属于网关 | 不属于网关 |
|---|---|
| 路由（path → service） | 业务规则（余额、限额、归属） |
| 验 access token（用同一个 `authn` 包） | 签发令牌、校验密码（auth 的活） |
| 限流、body 上限、超时 | 数据库（**永远不**） |
| CORS、request id、访问日志 | 多步工作流（EP12 的 transfer 服务） |
| JSON ↔ gRPC 转译、错误转译 | 给某个客户或某个合作方的特例 |

> `[7:04:53]` no, so the rule, a gateway should be thin and boring, if a change to the gateway needs a product decision, the change is in the wrong place,

**译文**：不。所以规则是：**网关应该是薄的、无聊的。如果一次对网关的改动需要做产品决策，那这个改动就放错了地方。**

💡 "**需要产品决策 ⇒ 放错了地方**" 是一条**可执行的判据**：它把"架构品味"翻译成了"看这次 PR 的讨论里有没有 PM 出现"。同类的判据这门课里还有两条：

| 判据 | 出处 | 用法 |
|---|---|---|
| 需要产品决策 → 不在网关 | EP10 `[7:04:53]` | 一段逻辑该不该在边缘 |
| 影响 API 语义 → 不做成配置 | EP07 `[4:46:56]` | 一个值该不该进 env |
| 缺了它，一致性就靠"记得" | EP08 `citext` | 该用类型，还是该写注释 |

---

## 3. 先修那根线头：令牌怎么往下传（`7:05:23 – 7:06:28`）

> `[7:05:23]` anyone can read or move anyone's money, the wallet checks the token, but it never asks whose wallet it is, and once a gateway checks tokens, there's a choice to make,

**译文**：**任何人都能读或动任何人的钱。** wallet 检查了令牌，但它**从来不问这钱包是谁的**。而一旦网关开始检查令牌，就有一个选择要做。

> `[7:05:39]` option one, the gateway checks the token, and forwards just the user id, in a header, the wallet trusts the header, that makes the network the security, anything that can reach the wallet,

**译文**：**方案一**：网关检查令牌，只把 user id 放进一个 header 转发下去，**wallet 信任这个 header**。**那等于让网络成为安全边界**——任何能到达 wallet 的东西……

> `[7:05:57]` a compromised pod, a misconfigured job, can claim to be anyone, option two, which we'll use, the gateway checks the token, and forwards the token itself, the wallet checks the signature again,

**译文**：**一个被攻破的 pod、一个配错的 job，都能声称自己是任何人。方案二，也是我们要用的**：网关检查令牌，**然后把令牌本身转发下去**，wallet **再验一次签名**。

> `[7:06:14]` nothing inside our network can forge one, and verifying an 825519 signature costs microseconds, that's defense in depth, the gateway is the first check, not the only one,

**译文**：我们网络里的任何东西都伪造不了它，而**验证一个 Ed25519 签名只要几微秒**。**这就是纵深防御：网关是第一道检查，不是唯一一道。**

💡 这一节六句话，是整集最重要的一次取舍，因为两个方案在"功能上"完全等价——都能让 wallet 知道用户是谁。差别只在**信任的锚点**：

```
方案一（转发 user id）：  锚点 = 网络位置
  wallet 相信：能连上我的人，都是网关转发来的
  一旦有一条别的路径能到 wallet（kubectl port-forward、调试 job、
  未来的 sidecar），整条链就破了

方案二（转发 token）：    锚点 = 密码学
  wallet 相信：这个签名是 auth 的私钥签的
  网络里没有任何东西持有私钥 ⇒ 伪造不了
```

| | 方案一：转发 user id | 方案二：转发 token（他选的） |
|---|---|---|
| wallet 验什么 | 一个 header 字符串 | **Ed25519 签名** |
| 攻破网络内任意 pod | **可以冒充任何人** | **不能**，没有私钥 |
| 成本 | 0 | **几微秒 CPU** |
| 绕过网关直连 | 能，且完全绕过检查 | 能，但**有效性仍由 wallet 自己判** |

⚠️ 诚实地说：方案二**并没有让 wallet 变安全**，它让 wallet 的安全**不依赖网关**。这跟 EP08"别用 HS256，否则每个验证者都成了签发者"是同一个错误的两副面孔——**都把信任放在一个可复制、可绕过的东西上。**

---

## 4. 403 还是 404：一个枚举问题（`7:06:28 – 7:07:01`）

> `[7:06:28]` then when Alice asks for Bob's wallet, what should she get, a 403 says it exists and it isn't yours, that confirms every wallet ID someone guesses, a 404 says nothing at all,

**译文**：那么当 Alice 请求 Bob 的钱包，她该拿到什么？**403 说"它存在，但不是你的"**——**那等于确认了别人猜的每一个钱包 ID**。**404 什么都不说。**

> `[7:06:46]` because it's exactly what a missing wallet looks like, github does the same with private repositories, and ownership is a business rule, so it lives in the wallet service layer,

**译文**：因为它和"钱包不存在"**看起来一模一样**。GitHub 对私有仓库就是这么做。**而归属是一条业务规则，所以它住在 wallet 的 service 层**——在那一层，**HTTP、gRPC，以及未来每一个调用方都免费拿到它**。

💡 两个决定压在一句话里：

**① 404 而不是 403。** 理由不是"更符合 REST"，是**不可区分性**——`403`/`404` 的差别本身就是信息。这和 EP08 用 `dummyHash` 让登录耗时一致是同一类手法：

| EP08 | EP10 |
|---|---|
| 未知邮箱也要算一次哈希 | 别人的钱包也要走完整查询再当成不存在 |
| 防：**枚举用户** | 防：**枚举钱包** |

**② 规则在 service 层**，不在 handler、不在网关。回报立刻可见：`Wallet()` 被 `Balance()`、`Deposit()`、`Entries()` 全部调用，于是**一条规则自动覆盖四个入口**——这也是下一节改动能小到"每个 handler 改一行"的原因。

---

## 5. wallet 学会"这是谁的"（`7:07:16 – `7:10:49`）

### 5.1 `As(user)`：一个作用域化的 service 副本

> `[7:07:50]` which you already know, a copy of the service, scope to something, here scope to a user, request from clients always go through ASU, the plain service without a user sees everything,

**译文**：你已经知道了：**service 的一个副本，作用域到某个东西**——这里是作用域到一个用户。**来自客户端的请求永远走 `As`**；不带 user 的朴素 service **能看见一切**。

```go
type Service struct {
	store *Store
	user  *uuid.UUID // set by As: the one owner whose wallets we see
}

func (s *Service) WithTx(tx pgx.Tx) *Service {
	return &Service{store: s.store.WithTx(tx), user: s.user}   // ← 多带一个 user
}

// As returns a Service that acts for a user: it only sees their wallets. The
// Service without a user sees everything, for our own code, like tests.
func (s *Service) As(user uuid.UUID) *Service {
	return &Service{store: s.store, user: &user}
}
```

💡 **`user: s.user` 这一行是全集最容易漏的一行。** 漏了它，`h.as(r).WithTx(tx)` 会得到一个**不带 user 的 service**——于是"别人的钱包不存在"在**所有走幂等路径的写操作上静默失效**：读还安全，转账和充值却能看到所有人的钱包。

**为什么编译器不报错？** 因为 `user` 的零值 `nil` 是个**合法语义**（"不带作用域的 service"），所以漏传不报错、不 panic，只**放松一条安全规则**。这是"用指针表达可选"的代价——它换来"测试与后台任务可以不带 user"，很划算，**但必须在 `WithTx` 里显式继承。**

💡 "不带 user 的 service 能看见一切"还有一个好听的副作用：**它把"特权"变成了眼睛能看见的东西**。`s.Wallet(...)` 和 `s.As(u).Wallet(...)` 的差别在调用点就写明了。

| 设计 | 越权风险长什么样 |
|---|---|
| `Wallet(ctx, id, userID)` 传参 | 传 `uuid.Nil` 还是"跳过检查"？**看实现才知道** |
| `s.As(u)` vs `s` | **调用点本身就是声明** |

### 5.2 `sees()`：一条规则，四个入口

> `[7:08:23]` it asks sees, sees says yes for a wallet, and when the service acts for a user, only for one of theirs, anything else is wallet not found,

**译文**：它问 `sees`。`sees` 说：是个 wallet 就 yes；**而当 service 在替某个用户办事时，只有他自己的才 yes**。其他任何情况都是 `wallet not found`。

```go
// sees reports whether acc is a wallet this Service may see.
func (s *Service) sees(acc Account) bool {
	if acc.Kind != KindWallet {
		return false
	}
	return s.user == nil || (acc.OwnerID != nil && *acc.OwnerID == *s.user)
}
```

> `[7:08:38]` balance, deposits and entries all load the wallet through this method, so they all get the rule, one exception, a transfers receiver, you can only send from your own wallet,

**译文**：**余额、充值、流水全都通过这个方法加载钱包，所以它们全都拿到了这条规则。一个例外：转账的收款方**——你只能从自己的钱包发钱……

> `[7:08:54]` but you can send to anyone's, so the receiving wallet is looked up by a service without a user, save, now the HTTP handler, remember caller which returned anonymous for everyone,

**译文**：**但你可以发给任何人的**。所以收款方的钱包是用**一个不带 user 的 service** 去查的。

```go
	// Money can go to anyone's wallet: look the receiver up without a user.
	to, err := (&Service{store: s.store}).walletField(ctx, &v, "to", toID)
```

💡 这是全集**唯一一次**故意丢掉 user，而且写得**非常显眼**——一个裸的复合字面量，没有方法名，旁边一行注释解释。**这是好事**：它让"这里放松了作用域"变成一行**需要解释的代码**，而不是一个隐含的默认行为。

| 操作 | 从谁的角度查 | 为什么 |
|---|---|---|
| `Wallet` / `Balance` / `Entries` | **调用者** | 别人的钱包不该存在 |
| `CreateWallet` | **调用者**（owner 来自令牌） | 没人能替别人开钱包 |
| `Transfer` 的 `from` | **调用者** | 只能动自己的 |
| `Transfer` 的 `to` | **无 user** | 钱可以发给任何人 |
| `Deposit` | **调用者** | 只能给自己充值 |

**"能不能看见"和"能不能收"是两个不同的权限。** 写成一条规则（"只能操作自己的钱包"）会让转账彻底不可用；写成两条又会漏第三条。他的做法是**同一个方法 + 一个可选的 user**：规则只有一条，作用域是参数。

### 5.3 `caller`：从 `"anonymous"` 到 `uuid.Nil`

> `[7:09:10]` now it returns the user that off-ends require middleware stored in the context, and if a root were ever missing require, caller is the nil UUID, a user who owns no wallets,

**译文**：现在它返回 `authn.Require` 中间件存进 context 的那个用户。**而如果哪条路由哪天漏了 `Require`，`caller` 就是 nil UUID——一个不拥有任何钱包的用户。**

```go
// caller returns the user who sent a request, as authn.Require stored it. If a
// route ever misses Require, it's uuid.Nil, who owns nothing: it fails closed.
func caller(ctx context.Context) uuid.UUID {
	user, _ := authn.UserID(ctx)
	return user
}
```

💡 **`user, _ :=` 那个下划线是本集最漂亮的一处。** EP08 的 `authn.UserID` 返回 `(uuid.UUID, bool)`，大多数代码会写 `if !ok { return 401 }`。他**故意忽略 `ok`**：

```
有令牌 → 真实 user  → 只能看见自己的
没令牌 → uuid.Nil   → 不拥有任何钱包 → 一切都 404
```

两种情况的最终结果都是"看不到别人的东西"，所以 `bool` 在**这一层**没有决策价值——它只影响"401 还是 404"，而 401 已经由 `Require` 在更外层做掉了。**不是消除错误，是让错误无害。**

对比 EP07 那个洞：`caller(*http.Request) string { return "anonymous" }`。**同一个函数名，从"所有人都一样"变成"各是各的"，而返回类型从 `string` 变成 `uuid.UUID`，让"忘了传 user"不可能编译通过。**

> `[7:09:44]` so Alice and Bob can both use the key order one without colliding, requests that move money run as the caller, creating a wallet no longer takes an owner id from the body,

**译文**：于是 Alice 和 Bob 都能用 `order-1` 这个 key 而不撞车。**动钱的请求都以调用者的身份运行**。建钱包不再从 body 里拿 owner id。

💡 **`sending an owner in the body is now an unknown field`** —— 这一集真正的收尾在这里。因为 EP04 的 decoder 有 `DisallowUnknownFields`，`{"owner_id": "...", "currency": "USD"}` 变成 **400 bad_request**：

```go
{"owner in the body", `{"owner_id": "alice", "currency": "EUR"}`, 400, "bad_request"},
```

**一个 EP04 的"严格性"决定，第三次变成安全属性**（第一次是 EP07 的指纹完整性，第二次是 EP08 的密码哈希不进 JSON）。这次它做的是**删掉一个字段，并把"还在用它"变成报错**——比静默忽略强得多，因为静默忽略会让旧客户端以为自己在指定 owner。

### 5.4 挂载点：`Require` 在 mux 上，不在路由上

> `[7:10:33]` a root added next month, can't forget the check, because it lives on the marks, not on each root, health checks stay public because load balancers have no token,

**译文**：**下个月新加的一条路由不可能忘掉这个检查**，因为**它住在 mux 上，不住在每条路由上**。健康检查保持公开，因为负载均衡器没有令牌。

```go
	api := http.NewServeMux()
	wallet.NewHandler(svc, keys).Register(api)
	api.HandleFunc("/", httpx.NotFound)
	mux.Handle("/v1/", verifier.Require(api))
	mux.HandleFunc("/", httpx.NotFound)
```

💡 四行结构，值得逐行看：子 mux 装业务路由且**自带 404**（这样 `/v1/whatever` 不会掉进外层兜底）；`Require` **包住整个子树**，一条语句覆盖未来所有路由；外层 `/` 只管非 `/v1/` 的东西。

| 挂载方式 | 后果 |
|---|---|
| 每条路由各包一次 | 新路由的人**必须知道**要包；漏了，只测 happy path 的测试仍然绿 |
| **包在子树/前缀上** | 漏不了，**因为它不发生在路由这一层** |

**这就是"默认安全"的具体形状：不是"记得加检查"，而是"没有不加检查的写法"。** 这一集里它出现三次（这里、`private()` 包住所有私有路由、预检在 `Require` 之前就返回）。

---

## 6. 测试跟着改：真令牌，不是假中间件（`7:11:05 – 7:14:32`）

一旦路由要令牌，**所有测试都变成"未认证"**，所以这一集测试的改动量比生产代码还大。

> `[7:11:57]` and passes it on, so each test decides who's calling, and a test with two people simply asks for two users, these are real tokens, signed and verified,

**译文**：然后把它传下去，**这样每个测试自己决定是谁在调用**；一个需要两个人的测试，就简单地要两个 user。**这些是真令牌，被真正签了名、真正验证过。**

> `[7:12:12]` not a fake middleware that skips the check, wallet bodies lose the owner id, and so does the create-wallet-helper, tests create wallet runs as one user, which is exactly what its rows need,

**译文**：**不是一个跳过检查的假中间件。** wallet 的 body 里去掉 owner id，create-wallet helper 也一样；测试的 `createWallet` 以某个 user 的身份运行——**而这正是它的那几行数据需要的**。

```go
type testAPI struct {
	api    http.Handler
	signer *auth.Signer
}

func newAPI(t *testing.T) testAPI {
	pool := newPool(t)
	svc := wallet.NewService(wallet.NewStore(pool))
	mux := http.NewServeMux()
	wallet.NewHandler(svc, idempotency.NewStore(pool, nil)).Register(mux)
	pub, key, _ := ed25519.GenerateKey(nil)
	return testAPI{authn.NewVerifier(pub).Require(mux), auth.NewSigner(key, time.Minute)}
}
```

💡 测试里做认证有三条路，只有一条对：

| 做法 | 断言的是什么 | 漏掉 bug 的能力 |
|---|---|---|
| 跳过中间件 | 业务逻辑 | **完全测不到鉴权**；忘了挂 `Require` 也绿 |
| 假中间件（塞假 user 进 context） | 业务逻辑 + "有人调 `UserID`" | **测不到签名、过期、kid** |
| **真签名 + 真 `Require`（他选的）** | **整条链** | 只会被"太慢"抱怨（而它并不慢） |

代价确实小：`ed25519.GenerateKey(nil)` 是**几微秒**（EP08 §17 已论证"没有理由共享一对密钥"）。**用真的更便宜，那就没有理由用假的。**

💡 gRPC 那边的连锁反应也值得看：`as(t)` 原本给随机用户签令牌（反正谁都能看一切），现在 `as(t, wallet)` 必须**先用朴素 service 查出 owner** 再签。**这不是测试变复杂了，是测试终于说出了它一直在假设的东西**——"这次调用是谁发的"。而"用朴素 service 查 owner"是**测试专属特权**的正当使用：生产代码里没有任何地方该这么做。

---

## 7. 契约扩展，和一次安静的 `buf breaking`（`7:14:48 – 7:19:26`）

> `[7:15:03]` adding RPCs is one of the changes old clients survived, as we saw last time, their messages, create-wallet request is just the currency, there's no owner field on purpose,

**译文**：**加 RPC 是老客户端能活下来的那种改动**，上一集我们见过了。`CreateWalletRequest` 只有 currency，**故意没有 owner 字段**——owner 就是调用者，它来自令牌。

> `[7:15:34]` and the response describes the deposit that happened, save, make generate, and then buff breaking against the last commit, it's quiet, we only added things, so every client built against yesterday's contract still works,

**译文**：而响应描述"发生的那笔充值"。保存，`make generate`，然后对着上一个 commit 跑 `buf breaking`——**它很安静。我们只加了东西**，所以任何针对昨天的契约构建的客户端**仍然能用**。

```protobuf
service WalletService {
  rpc CreateWallet(CreateWalletRequest) returns (CreateWalletResponse);
  rpc GetWallet(GetWalletRequest) returns (GetWalletResponse);
  rpc GetBalance(GetBalanceRequest) returns (GetBalanceResponse);
  rpc Deposit(DepositRequest) returns (DepositResponse);
  rpc Transfer(TransferRequest) returns (TransferResponse);
}

message CreateWalletRequest {
  string currency = 1;        // ← 没有 owner，故意的
}
```

💡 一条必须建立的肌肉记忆：**`buf breaking` 通过 ≠ 契约没变**，它的意思是"**没有破坏性变更**"。判断要看三件事：

| 变更 | 老客户端 | `buf breaking` |
|---|---|---|
| 加 RPC | 不受影响（它不调用） | ✅ 安静 |
| 加 message 字段 | 不受影响（不认识但会忽略） | ✅ 安静 |
| 改字段号 / 改类型 / 删字段 | **坏** | ❌ 报错 |
| **改语义**（注释里写"现在必须有值"） | **受影响** | ✅ 安静 ⚠️ |

**"改字段号"是最阴的**：它安静地通过编译，然后在运行时把 amount 读成 currency。`buf breaking` 存在的全部理由就是抓这一行——**它抓不到第四行，那只能靠 review。**

### 7.1 `once`：把幂等抽成一份

> `[7:16:42]` run once per key, store the response, replay it on a retry, instead of copying that, let's pull it out into once, once takes the key's value, the request for the fingerprint,

**译文**：每个键跑一次、存下响应、重试时重放它。**与其复制这段，我们把它抽成 `once`。** `once` 接收键的值、用来算指纹的请求……

```go
// once runs do once per idempotency key, as the caller, and decodes the stored
// response into out: a first answer and a replay take the same path.
func (s *GRPCServer) once(
	ctx context.Context, value string, req, out proto.Message,
	do func(svc *Service) (proto.Message, error),
) error {
	key, err := requestKey(ctx, value, req)
	if err != nil {
		return err
	}
	stored, err := s.keys.Run(ctx, key, func(tx pgx.Tx) (idempotency.Response, error) {
		resp, err := do(s.svc.As(caller(ctx)).WithTx(tx))
		if err != nil {
			return idempotency.Response{}, err
		}
		body, err := proto.Marshal(resp)
		return idempotency.Response{Status: int(codes.OK), Body: body}, err
	})
	...
	if err := proto.Unmarshal(stored.Body, out); err != nil {
		return fmt.Errorf("decode stored response: %w", err)
	}
	return nil
}
```

> `[7:17:16]` flags replace in the response headers, and the codes what was stored, so our first answer and a replay still take exactly one code path, and it works with any message through the protomessage interface,

**译文**：重放标志进响应头，状态码用存下的那个——**所以第一次回答和重放仍然走同一条代码路径**。而它通过 `proto.Message` 接口**对任何 message 都成立**。

💡 `out proto.Message` + `proto.Unmarshal(stored.Body, out)` 这个签名选择很关键：**解码目标由调用方给**，所以 `once` 里**不需要 switch**。对比"返回 `any` 让调用方断言"——那会在运行时炸；这里是编译期就要求"你得告诉我解成什么"。

> `[7:17:50]` and the fingerprint now takes the method's name from the context with grpc.method, so a deposit and a transfer with the same key can never be mistaken for each other,

**译文**：而**指纹现在从 context 里用 `grpc.Method` 取方法名**，所以**同一个 key 下的 deposit 和 transfer 永远不会被互相认错**。

```go
	method, _ := grpc.Method(ctx)
	fp, err := idempotency.Fingerprint("gRPC", method, body)
```

⚠️ **这是本集最容易漏掉的一行安全改动。** EP09 的版本硬编码了 `Transfer` 的全名：

```go
	fp, err := idempotency.Fingerprint("gRPC", walletv1.WalletService_Transfer_FullMethodName, body)
```

抽成 `requestKey` 之后如果**没**改成从 context 取，两个 RPC 会算出**同一个指纹**：

```
Deposit (key=order-1, wallet=W, 100)   fp = H("gRPC" + "/wallet.v1.WalletService/Transfer" + body)
Transfer(key=order-1, from=W, to=X, 100) fp = 同一个 H(...)
```

**同一个 key、同一个指纹、不同的操作** → 按 EP07 的决策表本该是"情况 3：422"，但因为指纹相同，第二个请求会被当成**重放**，**直接拿到第一个的响应**——一次充值会替用户执行一笔他根本没发出的转账，或者反过来。

**这是"重构时最危险的一类改动"：把一个常量变成了参数，却忘了让它真的随上下文变。** 编译器不报（都是 string），测试也不一定报（如果只测 transfer）。

> `[7:18:21]` the key, the transaction, the encoding, and the replay flag are all gone from here, written once, notice the work receives a service that already acts for the caller,

**译文**：**key、事务、编码、重放标志，全从这里消失了，只写一次。** 注意 work 收到的**是一个已经在替调用者办事的 service**。

```
Before（Transfer 里）                     After（once 里）
──────────────────────────────            ─────────────────────────────
transferKey(ctx, req)                     requestKey(ctx, value, req)
keys.Run(ctx, key, func(tx) {             keys.Run(ctx, key, func(tx) {
    svc.WithTx(tx).Transfer(...)              do(svc.As(caller).WithTx(tx))
    proto.Marshal(resp)                   })
    return Response{codes.OK, body}           proto.Marshal(resp)
})                                        codes.OK
if stored.Replayed { SetHeader(...) }     if stored.Replayed { SetHeader(...) }
proto.Unmarshal(stored.Body, resp)        proto.Unmarshal(stored.Body, out)
```

💡 这是"**抽象的正确时机**"的教科书例子。他**没有在写 Deposit 之前就抽**，而是先承认"deposit 需要的恰好是 transfer 已经做过的事"，然后才抽——**规则的形状是先有的（EP07），第二个使用者才让它值得被提取**。

| 如果… | 结果 |
|---|---|
| EP09 就抽（只有一个使用者） | 猜错接口的概率很高，比如没有 `out proto.Message` |
| EP10 复制粘贴 | 两份 `keys.Run` + 两份 `SetHeader`，**下一集改一处忘一处** |
| **EP10 抽共享的那部分** | `Transfer` 剩 15 行，`Deposit` 15 行，测试只需重测"接线" |

---

## 8. 网关的结构：顺序就是设计（`7:19:41 – 7:22:34`）

> `[7:19:41]` now the gateway itself, here's the path of a request through it, every request goes through the same outer chain, a request id, an access log line, panic recovery,

**译文**：现在说网关本身。这是一个请求穿过它的路径：**每个请求都走同一条外层链**——request id、一行访问日志、panic 恢复……

> `[7:20:11]` and go through a reverse proxy to notice the order, cheap checks first, a request will refuse anyway, never cost a Redis call, or a hop to a service,

**译文**：然后穿过反向代理。**注意这个顺序：便宜的检查在前。一个反正要被拒绝的请求，绝不该花掉一次 Redis 调用，或者一次到服务的跳跃。**

💡 "**cheap checks first**" 是这一集**唯一一条性能原则**，落到代码上就是这个嵌套：

```
请求
 ├── RequestID        ← 先生成，后面每行日志都要用
 ├── AccessLog        ← 从最外层开始计时
 │   ├── Recover      ← panic 也要被记进访问日志
 │   │   ├── cors     ← 预检在这里就返回 204，不进路由
 │   │   │   ├── limitBody(64KB)
 │   │   │   │   ├── mux → 路由
 │   │   │   │   │   ├── public:  byIP → timeout → proxy
 │   │   │   │   │   └── private: Require → byUser → timeout → handler
```

| 顺序 | 为什么不能换 |
|---|---|
| `RequestID` 最外 | 后面每行日志都要带它；换到里层，外面的日志就没有 id |
| `AccessLog` 第二 | 它要看到**最终**状态码，包括 `Recover` 产生的 500 |
| `Recover` 在 `AccessLog` 里 | 否则 panic 直接杀掉连接，访问日志一行都没有 |
| `cors` 在路由之前 | **预检没有令牌**，让它进 `Require` 会被 401 |
| `limitBody` 在路由之前 | 一个 1 GB 的 body 不该先被路由匹配 |
| `Require` 在 `byUser` 之前 | **用户限流需要 user**，而 user 是 `Require` 找到的 |

> `[7:21:32]` public, the IP limit, then the deadline, private, require, then the user limit, then the deadline, the order matters here too, the user limit needs the user that require found,

**译文**：公开的：IP 限流、然后 deadline。私有的：`Require`、然后用户限流、然后 deadline。**这里顺序也很重要——用户限流需要 `Require` 找到的那个用户。**

```go
	byIP := NewLimiter(cfg.Redis, cfg.IPLimit, time.Minute).Middleware(clientIP)
	byUser := NewLimiter(cfg.Redis, cfg.UserLimit, time.Minute).Middleware(userID)
	public := func(d time.Duration, h http.Handler) http.Handler {
		return httpx.Chain(h, byIP, timeout(d))
	}
	private := func(d time.Duration, h http.Handler) http.Handler {
		return httpx.Chain(h, cfg.Verifier.Require, byUser, timeout(d))
	}
```

💡 `timeout` 放在**最内层**不是随便放的：

```
限流在外 → 被 429 的请求不消耗 deadline
deadline 在内 → 它只包住"真正干活"的那一段
```

反过来（`timeout` 在外），**限流检查本身**也被计进 deadline——平时无所谓，但 Redis 慢的时候一个 429 会变成 504。**错误的状态码会指向错误的原因**，这比性能更严重。

> `[7:20:26]` a new package, internal slash gateway, and gateway.go, the package comment says what it does, and what it doesn't, no business rules, I type the inputs we need from our own code,

**译文**：一个新包 `internal/gateway`，和 `gateway.go`。**包的注释说清了它做什么，和不做什么：没有业务规则。**

```go
// Package gateway is the payments API's front door. It routes requests to
// our services, and holds no business rules: the services decide everything.
```

💡 **"包的注释说清它不做什么"** 很少见但很有用。Go 的包注释通常只写"这是什么"，而**一个架构边界最需要写下来的恰恰是"这里不该出现什么"**——因为读者（三个月后的自己）判断"这段代码该放这吗"时，需要的是**排除法**。

> `[7:21:14]` old hashes passwords, slowly on purpose, so it gets five seconds, the wallet gets free, new builds to rate limiters per IP and per user, and two small helpers that wrap a route,

**译文**：**auth 故意慢慢地哈希密码，所以它拿 5 秒；wallet 拿 3 秒。** `New` 建两个限流器：按 IP 的、按用户的；还有两个包住路由的小 helper。

```go
const (
	authTimeout   = 5 * time.Second   // Auth hashes passwords, slowly.
	walletTimeout = 3 * time.Second
)
```

💡 这两个数字**从下游的性质推出来**，不是拍的：

| 上游 | deadline | 理由 |
|---|---|---|
| auth | **5 s** | argon2id 一次 ~50 ms，且有信号量排队（EP08 §6）。**登录风暴时排队是正常状态** |
| wallet | **3 s** | 一次转账是几个数据库事务，正常几十毫秒 |

而且两者必须 **< `WriteTimeout`（15 s）**，否则网关会在回答之前把连接掐掉——§13 讲这条链条。

---

## 9. 反向代理：Rewrite，和被丢掉的伪造头（`7:22:34 – 7:24:14`）

> `[7:22:50]` the newer and safer hook, rewrite starts from a clean outgoing request, any x forwarded headers the client made up are dropped, and set x forwarded as the real ones,

**译文**：**更新、更安全的那个 hook**：`Rewrite` **从一个干净的出站请求开始**，客户端编造的 `X-Forwarded-*` 全被丢掉，然后把 `X-Forwarded-*` 设成真的值。

```go
	return &httputil.ReverseProxy{
		// Rewrite drops X-Forwarded headers a client made up.
		Rewrite: func(pr *httputil.ProxyRequest) {
			pr.SetURL(target)
			pr.SetXForwarded()
			pr.Out.Header.Set(httpx.RequestIDHeader, httpx.RequestIDFrom(pr.In.Context()))
		},
```

> `[7:23:06]` the client's IP address, the host and the scheme, with the older director hook, a client could forge its own IP address, we also set the request id header to the one in our context,

**译文**：客户端的 IP、host 和 scheme。**用旧的 `Director` hook，客户端可以伪造自己的 IP 地址。** 我们还把 request id header 设成我们 context 里的那个……

💡 `Director` 和 `Rewrite` 的差别，一句话能说清但值得展开：

```
Director(req *http.Request)
  ← 拿到的是"已经带着客户端所有 header 的请求"
  ← 你必须自己记得删 X-Forwarded-For
  ← 忘了删 ⇒ 客户端可以说"我是 1.2.3.4"

Rewrite(pr *httputil.ProxyRequest)
  ← pr.In  = 客户端的原请求（只读）
  ← pr.Out = 一个全新的出站请求，header 是干净的
  ← SetXForwarded() 把想要的真值写进去
```

**这是"API 设计决定安全性"的例子**：`Rewrite` 更安全不是因为它做了什么，而是因为它**从空开始**。忘了设，代价是"少一个头"；忘了删，代价是"一个伪造漏洞"。

⚠️ 但它**并不把所有头都清掉**——它保留 end-to-end 的 header（`Authorization`、`Content-Type`、`Idempotency-Key` 必须保留，否则网关毫无用处），只清 hop-by-hop 的和 `X-Forwarded-*`。**所以 `Authorization` 是原样转发的**——这正是 §3 方案二和 §11 `asCaller` 的实现基础。

> `[7:23:25]` which may be one we just made, the transport deserves care, because the defaults are made for one-off clients, a two-second dial timeout, and keeper lives, and the classic trap,

**译文**：那个 id 可能是我们刚生成的。**Transport 值得用心，因为默认值是为"一次性客户端"设计的**：2 秒拨号超时、keep-alive，还有那个经典的陷阱……

> `[7:23:40]` the limit on how long we wait for the response headers, modify response removes the service's request id header, because our middleware already set it, and the client would get the same header twice,

**译文**：**等待响应头的时限**。`ModifyResponse` **删掉服务自己的 request id header**，因为我们的中间件已经设过了，**否则客户端会收到同一个 header 两次。**

```go
		Transport: &http.Transport{
			DialContext: (&net.Dialer{Timeout: 2 * time.Second, KeepAlive: 30 * time.Second}).DialContext,
			// The default keeps only two idle connections per host.
			MaxIdleConns:          100,
			MaxIdleConnsPerHost:   100,
			IdleConnTimeout:       90 * time.Second,
			ResponseHeaderTimeout: 10 * time.Second,
		},
		// Our RequestID middleware already set it: don't send it twice.
		ModifyResponse: func(resp *http.Response) error {
			resp.Header.Del(httpx.RequestIDHeader)
			return nil
		},
		ErrorHandler: proxyError,
```

💡 四个参数，每个对应一个真实故障模式：

| 参数 | 默认值 | 问题的形状 |
|---|---|---|
| `MaxIdleConnsPerHost` | **2** | 网关到 auth 只要 3 个并发，第 3 个就**每次新建 TCP**。表上看不出来，`ss -s` 里全是 TIME_WAIT |
| `IdleConnTimeout` | 90 s | 和 auth 那边 `IdleTimeout` 一致，恰好不互相踢 |
| `ResponseHeaderTimeout` | **0（不限）** | 上游接了连接但永不回 header → **goroutine 永久挂着**（`dial` 超时管不到这个阶段） |
| `DialContext.Timeout` | 30 s | 上游 pod 挂了、SYN 没人回 → 30 秒的连接堆积 |

**注意 `ResponseHeaderTimeout: 10s` 比两个上游 deadline 都长**，这是故意的：正常的放弃由 request context 的 deadline 触发（它能返回一个漂亮的 504），`ResponseHeaderTimeout` 只是**最后一道保险**，防止 context 传播出问题时 goroutine 永久泄漏。

> `[7:23:58]` and error handler when off doesn't answer, the client still gets our JSON error format, a deadline that passed is a 504, a client that hung up needs no answer,

**译文**：还有 error handler：当 auth 不回答时，**客户端仍然拿到我们的 JSON 错误格式**。**过了 deadline 是 504；客户端自己挂断了，不需要回答。**

```go
func proxyError(w http.ResponseWriter, r *http.Request, err error) {
	switch {
	case errors.Is(err, context.DeadlineExceeded):
		httpx.Error(w, r, errUpstreamTimeout)
	case errors.Is(err, context.Canceled):
		// The client hung up: no one to answer.
	default:
		httpx.Error(w, r, fmt.Errorf("%w: %v", errUpstreamDown, err))
	}
}
```

💡 `context.Canceled` 那个分支**什么都不做**，这是对的：客户端断开 → ctx 取消 → proxy 放弃 → ErrorHandler 被调用；此时**往一个已关闭的连接写响应是白费**，还可能打出一条误导性的 502 日志。

**"无人在听的时候，不要说话"** —— 这一条在 EP07 是 `context.WithoutCancel`（清理必须完成），这里是**它的反面**（回答必须放弃）。同一个机制，两种正确用法，区别是**这个动作对别人有没有用**。

---

## 10. 错误映射：一张表，一个方向（`7:24:14 – `7:26:24`）

> `[7:24:48]` a 504, gateway timeout, and an upstream that's down or unreachable, a 502, bad gateway, each has a stable code as always, because clients branch on codes never on messages,

**译文**：504 gateway timeout；上游挂了或不可达，502 bad gateway。**每一个都有一个稳定的 code，一如既往——因为客户端按 code 分支，从不按 message 分支。**

```go
var (
	errRateLimited = httpx.NewError(http.StatusTooManyRequests, "rate_limited", ...)
	errUpstreamTimeout = httpx.NewError(http.StatusGatewayTimeout, "upstream_timeout", ...)
	errUpstreamDown = httpx.NewError(http.StatusBadGateway, "upstream_unavailable", ...)
)
```

💡 三个错误全是**"只有网关这一层才可能发生"**的语义，这个划分很重要：

| 错误 | 发生在哪 | 客户端该做什么 |
|---|---|---|
| `rate_limited` 429 | 网关 | **等 `Retry-After`**，别立刻重试 |
| `upstream_timeout` 504 | 网关等上游 | 可重试（**带同一个幂等键**） |
| `upstream_unavailable` 502 | 网关连不上上游 | 可重试，但**先退避** |

**"客户端按 code 分支"** 是 EP04 那条规矩的第三次使用，好处很实际：**`message` 可以随时改，而不破坏任何客户端。**

> `[7:25:19]` the request was fine, but the state of the world says no, not found is a 404, already exists and aborted our 409s, and unauthenticated our 401, its last episodes mapping backwards,

**译文**：**请求本身没问题，是世界状态说不行**（所以 422）。`NotFound` 是 404，`AlreadyExists` 和 `Aborted` 是 409，`Unauthenticated` 是 401。**这是上一集的映射反过来走。**

```go
var fromCode = map[codes.Code]struct {
	status int
	code   string
}{
	codes.InvalidArgument:    {http.StatusUnprocessableEntity, "invalid_input"},
	codes.FailedPrecondition: {http.StatusUnprocessableEntity, "failed_precondition"},
	codes.NotFound:           {http.StatusNotFound, "not_found"},
	codes.AlreadyExists:      {http.StatusConflict, "conflict"},
	codes.Aborted:            {http.StatusConflict, "request_in_progress"},
	codes.Unauthenticated:    {http.StatusUnauthorized, "unauthenticated"},
}
```

💡 EP09 建的是 `grpcx.ToStatus`（HTTP → gRPC），这一集建的是 `fromRPC`（gRPC → HTTP）。**两张表必须一致，而它们的一致不是自动的**：

```
EP09: apperr.ErrValidation ──► codes.InvalidArgument + BadRequest details
EP10: codes.InvalidArgument + BadRequest details ──► apperr.ValidationError ──► 422
```

**这是全书里唯一一次"映射的往返"。** 它的用途不是"防止信息丢失"，是**让网关能用 wallet REST API 的同一套 JSON 回答客户端——即使它自己根本没见过 REST handler**。

> `[7:26:09]` a backcode becomes a validation error again, so the client gets the same fields map as before, an error info's reason, like insufficient funds, becomes the error code,

**译文**：`BadRequest` **变回一个 validation error**，所以客户端拿到**和以前一样的 fields map**。`ErrorInfo` 的 reason——比如 `insufficient_funds`——**变成错误 code**。

```go
	for _, d := range s.Details() {
		switch d := d.(type) {
		case *errdetails.BadRequest:
			var v apperr.ValidationError
			for _, f := range d.GetFieldViolations() {
				v.Add(f.GetField(), f.GetDescription())
			}
			if err := v.Err(); err != nil {
				return err
			}
		case *errdetails.ErrorInfo:
			to.code = d.GetReason()
		}
	}
```

💡 两个 details 类型，对应**两种"422 的含义"**：

| details | gRPC code | 变回什么 | 客户端看到 |
|---|---|---|---|
| `BadRequest`（字段+问题） | `InvalidArgument` | `apperr.ValidationError` | `{"fields": {"amount": "must be positive"}}` |
| `ErrorInfo`（reason） | `FailedPrecondition` | code 被**替换** | `{"code": "insufficient_funds"}` |

```
"请求本身哪里写错了"        → 字段级，可枚举，一起返回
"请求写得对，但世界不允许"  → 一个 code，告诉客户端"换个思路"
```

**`ErrorInfo` 直接覆盖 `to.code`** 看着野蛮（`failed_precondition` 被 `insufficient_funds` 顶掉），但它是对的：**业务原因比技术分类更有用**。客户端看到 `failed_precondition` 不知道怎么办，看到 `insufficient_funds` 知道去充值。

⚠️ 还有一处**必需**的防御：`status.FromError` 对 `nil` 返回 `(nil, true)`，对任何非 status 错误返回 `(..., false)`。所以 `err == nil || !ok` 两个条件都写了——`err == nil` 其实被 `!ok` 覆盖，但**紧接着的 `switch s.Code()` 会在 `s == nil` 时 panic**，而这个包装器**恰好经常传 nil**：

```go
func rpc(fn httpx.HandlerFunc) httpx.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) error {
		return fromRPC(fn(w, r))    // ← 成功的 handler 返回 nil
	}
}
```

**所以那个 nil 检查不是洁癖，是必需的**：漏了它，每一个**成功**的 wallet 请求都会 panic → `Recover` → 500。

---

## 11. 公共 JSON 不是 protobuf 的 JSON（`7:26:24 – `7:27:37`）

> `[7:26:42]` why not just use protobuf's JSON mapping, and skip all this, because that would make our internal contract the public one, camel case names, amounts as strings, and every change to a proto file would be visible to clients,

**译文**：为什么不用 protobuf 自带的 JSON 映射，省掉这些？**因为那会把我们的内部契约变成公共契约**：驼峰命名、金额变成字符串，而且**proto 文件的每一次改动都会对客户端可见**。

> `[7:27:02]` the public API is a contract of its own, for the same reason we never send our database models as JSON, the deposit and transfer responses, field for field what the REST API sent,

**译文**：**公共 API 是它自己的契约**——理由和我们从不把数据库模型当 JSON 发出去一样。充值和转账的响应，**逐字段**就是 REST API 发过的那些。

```go
type (
	money struct {
		Amount   int64  `json:"amount"`
		Currency string `json:"currency"`
	}
	walletJSON struct {
		ID        string    `json:"id"`
		OwnerID   string    `json:"owner_id"`
		Currency  string    `json:"currency"`
		CreatedAt time.Time `json:"created_at"`
	}
)
```

💡 三个"契约层"是**同一条原则的三次应用**：

| 层 | 内部形状 | 外部形状 | 为什么必须分开 |
|---|---|---|---|
| 数据库 | `walletdb.Account`（sqlc） | `walletResponse` | schema 会变，API 不该跟着变 |
| 服务 | `walletResponse`（REST DTO） | `walletv1.Wallet`（protobuf） | 内部协议要演进（加字段、换传输） |
| 边缘 | `walletv1.Wallet` | `walletJSON` | 内部契约不该成为公共契约 |

而**每一次省掉一层**的诱惑都出现过，也都被回答过：

```
"为什么不直接返回 DB model？"   → EP05：密码哈希、内部字段
"为什么不直接用 protobuf JSON？" → 这一集：命名、金额类型、字段可见性
"为什么 owner_id 不放 body？"    → 这一集：没人该指定 owner
```

具体到 protobuf JSON 的两个坑，他点得很准：

| protobuf JSON 映射 | 结果 | 为什么不能给客户端 |
|---|---|---|
| 字段名 → `lowerCamelCase` | `{"createdAt": ...}` | 现有客户端读 `created_at`，**全部坏掉** |
| `int64` → **string** | `{"amount": "5000"}` | protobuf 这么做是对的（JSON number 是 float64，大整数丢精度），**但和 REST 的约定冲突** |

**两个决定都对，只是不能混用** —— 这正是"公共契约必须自己定义"的本质。

⚠️ 一个顺手记下的坑：`GetXxx()` 在接收者为 nil 时返回零值（protobuf 生成的 Go 代码的特性），所以 `w.GetCreateTime().AsTime()` 在缺失时返回 **Unix 零点**，JSON 里变成 `"created_at": "1970-01-01T00:00:00Z"`——**看起来是数据，其实是缺失**。当零值是一个合法时间时，nil 检查不能省。

---

## 12. `wallet.go`：网关里一个字规则都不许有（`7:27:52 – `7:30:43`）

> `[7:28:09]` in one line, the outgoing gRPC metadata carries the user's own authorization header, the token required just checked, and the wallet checks it again, create, decode the currency,

**译文**：在**一行**里：出站的 gRPC metadata 带上**用户自己的** authorization header——那个 `Require` 刚刚检查过的令牌，**而 wallet 会再检查它一次**。

```go
// asCaller sends the user's own token along, for the service to check again.
func asCaller(r *http.Request) context.Context {
	return metadata.AppendToOutgoingContext(r.Context(), "authorization", r.Header.Get("Authorization"))
}
```

💡 **这一行就是 §3 "方案二"的全部实现。** 它简单到有点反高潮，但请看清它**没有**做什么：

| 它没有做 | 如果做了会怎样 |
|---|---|
| 没有把 user id 放进 metadata | 那就是方案一，网络变成安全边界 |
| 没有重新签发一个"内部令牌" | 多一套令牌生命周期、多一个密钥要轮换 |
| 没有 strip `Bearer ` 再拼回去 | 无意义的转换，只增加出错面 |

**它做的是"原样透传用户自己的凭证"**，于是 wallet 那边的 `authn` 拦截器**完全不用改**——它本来就期望一个 `Authorization` header。**这是"不发明新机制"的胜利。**

> `[7:28:23]` call create wallet as the caller, and answer 201 with a location header, like the REST API did, notice there's no rule anywhere in here, no currency check,

**译文**：以调用者的身份调用 create wallet，然后用 **201 加一个 `Location` header** 回答，就像 REST API 以前那样。**注意这里任何地方都没有规则：没有币种检查……**

> `[7:28:53]` there's no validation here at all, if the ID isn't even a UUID, the wallet says invalid argument naming the field, and from RPC turns that into a 422 with the field's map,

**译文**：**这里根本没有校验。** 如果那个 ID 连 UUID 都不是，**wallet 会说 `InvalidArgument` 并点名字段**，而 `fromRPC` 把它变成带 fields map 的 422。

💡 "**这里根本没有校验**"在一个"生产级"课程里是反直觉的——大多数人会想在网关加一层"格式校验，早点拒绝"。理由他没明说，但很清楚：

| 在网关加校验 | 结果 |
|---|---|
| 校验"id 是 UUID" | **两处规则**（网关 + wallet）。wallet 改了格式，网关必须同步 |
| 校验"currency 在允许列表" | 允许列表在两个地方，**总有一个会旧** |
| 校验"amount > 0" | 这是**业务规则**，违反 §2 |

而"早拒绝"的性能收益在这里是**负的**：一个非法 UUID 的请求打到 wallet 是一次本地 gRPC 调用（~1 ms），换来的是**规则只有一份**。

> `[7:29:11]` one place decides what a valid ID is, and it's the wallet, deposit takes the idempotency key header, and puts it into the request message, not into metadata,

**译文**：**只有一个地方决定"什么是一个合法的 ID"，那就是 wallet。** `deposit` 拿 `Idempotency-Key` header，**把它放进请求 message，而不是放进 metadata**……

> `[7:29:25]` because the key is part of what the wallet fingerprints, it also asks gRPC for the response headers, if the wallet says it replayed a stored response, replayed copies that into the idempotent repaired header,

**译文**：**因为这个键是 wallet 要算进指纹的东西**。它还向 gRPC 要响应头：如果 wallet 说它重放了一个存着的响应，`replayed` 就把它复制到 `Idempotent-Replayed` header 里。

```go
	resp, err := a.client.Deposit(asCaller(r), &walletv1.DepositRequest{
		IdempotencyKey: r.Header.Get(idempotency.KeyHeader),
		WalletId:       r.PathValue("id"),
		Amount:         amount.pb(),
	}, grpc.Header(&header))
	...
	replayed(w, header)
```

💡 **"放进 message，不放进 metadata"** 是一个特别具体、特别容易搞错的决定，理由只有一句：**指纹覆盖 message，不覆盖 metadata。**

```
如果 key 走 metadata：
  fingerprint = SHA256(method + protobuf(request))   ← request 里没有 key
  ⇒ 两个不同的 key、同一个请求体 → 同一个指纹
  ⇒ 客户端换了 key（本来是笔新操作）却被当成重放 ❌

实际：key 在 message 里
  ⇒ key 不同 → 指纹不同 → 新操作 ✅
```

而 EP07 的 `fingerprint = sha256(method + path + canonical body)` **也从来不含 header**。**这条规律在两个传输上一致：指纹覆盖"消息体"，不覆盖"信封"。** 所以任何需要参与指纹的东西，**都必须在 body 里**。

到这一节结束，可以清点网关里有多少"规则"：

| 网关里有的 | 性质 |
|---|---|
| 路由表 | 拓扑，不是规则 |
| `authTimeout` / `walletTimeout` | 运维参数 |
| `limitBody(64<<10)` | 防护，不是业务 |
| JSON 形状、`Location`、重放标志 | **翻译** |
| **币种校验 / 归属 / 金额 > 0** | **零** |

**最后一行是这一集的成绩单。**

---

## 13. 限流：两个数字的令牌桶（`7:30:43 – `7:36:29`）

> `[7:31:13]` 20 a minute, a new token every 3 seconds, so a burst is fine, but a steady flood isn't, and there's no timer anywhere, the bucket is just two numbers,

**译文**：**一分钟 20 个，也就是每 3 秒一个新令牌。所以一阵突发是可以的，但持续的洪水不行。而且这里没有任何 timer——桶就是两个数字。**

> `[7:31:29]` a token count, and when we last looked, the refill is computed on the next request, the catch, reading the bucket, deciding, and writing it back are three steps,

**译文**：**一个令牌数，和一个"我们上次看它是什么时候"**。回填是在**下一个请求时**算出来的。问题在于：读桶、判断、写回，是**三步**。

💡 "**there's no timer anywhere**" 是令牌桶相比"滑动窗口计数器"的核心优点：

```
滑动窗口计数器：每分钟一个计数器，窗口翻转要重置
  ⇒ 边界效应：59 秒发 100 个 + 61 秒发 100 个 = 2 秒内 200 个

令牌桶：tokens + at 两个数字，无定时器
  ⇒ 回填 = min(limit, tokens + (now-at) * limit/period)
  ⇒ 只在有人问的时候才计算：空闲时零成本、零写入
  ⇒ "平均速率"和"突发上限"由同一组参数决定
```

**"无定时器"还有一层运维价值**：不需要后台 goroutine 每 3 秒去改每个桶，所以**桶的数量可以是几百万**（每个 IP 一个），进程里没有一个循环在扫它们。

**突发是通过的**（一上来有 20 个），**持续洪水不行**——这正是要的形状：正常客户端**偶尔**连发几个（打开页面），攻击者是**持续**的。

> `[7:31:44]` with several gateway instances, two of them can read the same last token, and both let a request through, so the whole thing runs inside Redis as a Lua script,

**译文**：**有多个网关实例时，其中两个可能读到同一个"最后令牌数"，然后都放一个请求过去。** 所以整件事在 Redis 里跑，作为一个 Lua 脚本。

> `[7:32:15]` fail open, and there are no limits for a while, for a gateway we fail open, and log it loudly, the limits protect us from overload and abuse,

**译文**：**fail open，于是有一段时间没有限流。对网关，我们选 fail open，并且大声记日志。** 限流保护我们免于过载和滥用……

> `[7:32:30]` but they don't keep money safe, the services still check every token and every rule, the script, in its own file, redlimit.lua, the bucket's key comes in catch,

**译文**：**但它们不保证钱的安全。服务仍然检查每一个令牌和每一条规则。** 脚本放在自己的文件里，`ratelimit.lua`，桶的键从 `KEYS` 进来……

💡 **"fail open vs fail closed" 在这门课里出现两次，答案相反，而两次都对：**

| | EP07 幂等缓存 | EP10 限流 |
|---|---|---|
| Redis 挂了 | **fail open**：去问 Postgres | **fail open**：放行，记一条 warn |
| 为什么 | Postgres 是真相，缓存只是加速 | 限流是**保护**，不是**正确性** |
| fail closed 的代价 | 因为缓存挂了拒收支付 = 自己选的故障 | 整个 API 挂掉 = 自己选的故障 |

**判据是同一句：这个组件挂了，正确性还在不在别处？** 而 `[7:32:30]` 那句应该印在任何 WAF 配置的顶上——因为一旦有人相信"限流是安全边界"，他就会开始用它替代真正的鉴权。

```lua
-- A token bucket. KEYS[1] holds up to ARGV[1] tokens, refilled evenly over
-- ARGV[2] milliseconds, and every request takes one. Redis runs a script all
-- at once, so two gateways can never both take the last token.
local limit = tonumber(ARGV[1])
local period = tonumber(ARGV[2])

-- Redis's clock, not ours: every gateway instance agrees on the time.
local t = redis.call('TIME')
local now = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)

-- A new bucket starts full. Then add what trickled in since the last request.
local bucket = redis.call('HMGET', KEYS[1], 'tokens', 'at')
local tokens = tonumber(bucket[1]) or limit
local at = tonumber(bucket[2]) or now
tokens = math.min(limit, tokens + (now - at) * limit / period)

local allowed = 0
if tokens >= 1 then
  tokens = tokens - 1
  allowed = 1
end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'at', now)
-- After a whole period without requests the bucket is full: forget it.
redis.call('PEXPIRE', KEYS[1], period)

-- Milliseconds until the next whole token.
local wait = math.ceil(math.max(0, 1 - tokens) * period / limit)
return {allowed, math.floor(tokens), wait}
```

> `[7:32:44]` the limit and a period in argv, and the time comes from Redis itself, with the time command, not from the gateway's clock, with several gateways, the clock's drift,

**译文**：limit 和 period 从 `ARGV` 进来。**而时间来自 Redis 自己**，用 `TIME` 命令，**不是网关的时钟**——有多个网关时，时钟会漂移。

💡 这是 EP07 那条"**用数据库的时间，不用应用服务器的时间**"的第二次应用（`locked_at` 由 Postgres 的 `now()` 写）。**这一次更微妙**：网关自己算时间**在单实例下完全正确**，所以这个 bug 只有在扩容之后才出现，表现为"限流偶尔多放几个"——**一个几乎不可能被人工发现的偏差**。

> `[7:33:14]` times the rate, capped at the limit, if there's a whole token take it, write the bucket back, and give the key an expiry of one period, after a full period without requests,

**译文**：乘上速率，再用 limit 封顶。**如果有整整一个令牌，就取走它**，把桶写回去，并给这个键**一个周期的过期时间**——因为一整周期没有请求之后……

> `[7:33:31]` the bucket would be full anyway, so Redis can forget it, that keeps memory flat, even with millions of IP addresses, finally, how long until the next whole token,

**译文**：**桶反正是满的，所以 Redis 可以忘掉它。这让内存保持平坦，即使有上百万个 IP 地址。** 最后：距离下一个**完整的**令牌还有多久……

💡 `PEXPIRE period` 有一个非常漂亮的性质：**过期时间恰好等于"桶自然回满所需的时间"**。

```
桶满需要多久？  (limit - tokens) / (limit/period) ≤ period
⇒ 一个周期之后，桶一定满了
⇒ 一个周期之后，这个键和"不存在"语义等价
⇒ 所以可以删
```

注意 `(now-at)*limit/period` 是除法，所以 `tokens` 是**浮点数**，写回 Redis 是 `"2.7"` 这样的字符串，读回 `tonumber` 没问题；返回给 Go 的 `Remaining` 是 `math.floor`，**向下取整**。

> `[7:34:08]` so there's no file to ship next to it, Redis.new script wraps it, and calls use eval char, the first call loads the script, and every call after that only sends its hash,

**译文**：于是**没有文件需要跟着二进制一起发**。`redis.NewScript` 把它包起来，调用走 `EVALSHA`：**第一次调用加载脚本，之后每一次只发它的哈希。**

```go
//go:embed ratelimit.lua
var tokenBucketLua string

// tokenBucket runs with EVALSHA: after the first call, only its hash is sent.
var tokenBucket = redis.NewScript(tokenBucketLua)
```

💡 三个细节，各有理由：

| 细节 | 理由 |
|---|---|
| `_ "embed"` | 编译器要那个包存在，代码里没引用——`_` 是唯一写法 |
| `go:embed` 而不是运行时读文件 | **部署时不会出现"二进制在、lua 丢了"**。EP08 的私钥用文件是不得已（必须可换），Lua 脚本是**代码** |
| `EVALSHA` 而不是 `EVAL` | 不重发几 KB 脚本体；`go-redis` 会自动处理 `NOSCRIPT`**回退 `EVAL` 并重新缓存** |

**第三条就是演示里那个现象**（`[7:52:09]`）：Redis 重启后脚本缓存空了，下一次 `EVALSHA` 得到 `NOSCRIPT`，`go-redis` 自己重新 `EVAL` 一次。**这是库帮你做的事，值得知道它在做。**

> `[7:35:13]` so the log says whose bucket failed, the middleware, a function picks the key for each request, so one limiter type works for users, and for IP addresses,

**译文**：**这样日志就会说清是哪个桶失败了。** 中间件：**一个函数为每个请求挑键**，所以一种 limiter 同时服务用户和 IP 地址。

```go
// Middleware limits requests per client, as key names them.
func (l *Limiter) Middleware(key func(*http.Request) string) httpx.Middleware {
```

💡 `key func(*http.Request) string` 是这一集**最小的一个架构决定**，但复用价值很高：

```go
byIP   := NewLimiter(rdb, IPLimit,   time.Minute).Middleware(clientIP)
byUser := NewLimiter(rdb, UserLimit, time.Minute).Middleware(userID)
```

**两个 limiter，一个实现，两种维度。** 如果写成 `RateLimitByIP` / `RateLimitByUser`，就是两份几乎一样的中间件，而下一集要加"按钱包"或"按 API key"时就是第三份。

```go
			if err != nil {
				// Fail open: Redis being down mustn't take the whole API down.
				slog.WarnContext(r.Context(), "rate limiter unavailable, request allowed", "err", err)
				next.ServeHTTP(w, r)
				return
			}
			w.Header().Set("X-RateLimit-Limit", strconv.Itoa(l.limit))
			w.Header().Set("X-RateLimit-Remaining", strconv.Itoa(d.Remaining))
```

💡 `slog.WarnContext(r.Context(), ...)` 而不是 `slog.Warn(...)`——**一个参数的区别，决定这条日志有没有 request id。** 因为 EP04 的 `logging` 把 request id 放进了 context，而只有带 `Context` 的函数会去读它。

**这就是平台层回报在细节层面的样子**：写日志的人不需要知道 id 从哪来，只需要用对函数。而"用哪个函数"**`go vet` 不管**——只能靠约定和 review。

> `[7:35:59]` so well-behaved clients can slow down before they hit the wall, over the limit, retry after in whole seconds, rounded up, and our 429, and the two key functions,

**译文**：这样**行为良好的客户端可以在撞墙之前先减速**。超限时：`Retry-After` 用**整秒、向上取整**，加上我们的 429。以及那两个键函数……

```go
			if !d.Allowed {
				secs := math.Ceil(d.RetryAfter.Seconds()) // whole seconds, rounded up
				w.Header().Set("Retry-After", strconv.Itoa(int(secs)))
				httpx.Error(w, r, errRateLimited)
				return
			}
```

💡 **"向上取整"是必须的**：`Retry-After: 2.3` 向下取整成 `2`，客户端在第 2 秒重试时**令牌还没回来**，又吃一个 429——**客户端进入"提前重试→再被拒"的循环**。向上取整最多让它多等 0.7 秒。

**这是一个"错误方向的舍入会造成活锁"的例子**，同一条道理在 EP18 的金额舍入里会再出现（那一次是钱）。

> `[7:36:14]` client IP uses the connections address, behind a load balancer you'd read x forwarded for instead, but only depart your own proxy set, never what the client sent,

**译文**：客户端 IP 用**连接**的地址。**在负载均衡器后面，你会改读 `X-Forwarded-For`**——但**只信任你自己的代理集合**，**永远不要信客户端发来的那个**。

```go
func clientIP(r *http.Request) string {
	ip, _, err := net.SplitHostPort(r.RemoteAddr)
	if err != nil {
		ip = r.RemoteAddr
	}
	return "ip:" + ip
}
```

⚠️ **这是"代码只做了注释里的一半"的地方**：注释说"在 LB 后面要读 XFF"，代码只读 `RemoteAddr`。直连部署下这是对的；一旦前面放了 LB/Ingress，**所有客户端共享 LB 的 IP，共享一个 20/分钟的桶**——整个公网 API 变成 20 请求/分钟。§17 补注②详述。

💡 而 `userID` 里**也是 `id, _ :=`**（和 `caller` 同一模式）。这里的安全性依赖一个中间件顺序：`Require` 一定在 `byUser` 之前（由 `private` helper 保证）。顺序反了 `id` 就是 `uuid.Nil`，**所有未认证请求共享同一个桶**——不是漏洞，但限流完全失效。

---

## 14. CORS：预检不进路由（`7:36:29 – `7:37:53`）

> `[7:37:04]` and caches must keep them apart, we only allow origins on our list, never just echo any origin back, no credentials header, because we use bearer tokens, not cookies,

**译文**：**而缓存必须把它们区分开。我们只允许列表上的 origin，绝不把任意 origin 原样回显。没有 credentials header，因为我们用 bearer token，不用 cookie。**

> `[7:37:39]` either way, a preflight ends here with a 204, and never reaches the roots, that matters, because a preflight carries no token, and require would refuse it, save,

**译文**：**无论哪种情况，预检都在这里以 204 结束，永远到不了路由。这很重要，因为预检不带令牌，`Require` 会拒绝它。**

```go
			h.Add("Vary", "Origin")
			origin := r.Header.Get("Origin")
			allowed := origin != "" && slices.Contains(origins, origin)
			if allowed {
				h.Set("Access-Control-Allow-Origin", origin)
				h.Set("Access-Control-Expose-Headers", "X-Request-ID, Retry-After, "+
					"X-RateLimit-Limit, X-RateLimit-Remaining, Idempotent-Replayed")
			}
			if r.Method == http.MethodOptions && r.Header.Get("Access-Control-Request-Method") != "" {
				if allowed {
					h.Set("Access-Control-Allow-Methods", "GET, POST")
					h.Set("Access-Control-Allow-Headers",
						"Authorization, Content-Type, Idempotency-Key, X-Request-ID")
					h.Set("Access-Control-Max-Age", "600")
				}
				// A preflight never reaches the routes, or Require.
				w.WriteHeader(http.StatusNoContent)
				return
			}
```

💡 五个正确决定，每一个都对应一个真实存在的错误做法：

| 决定 | 错误做法 | 后果 |
|---|---|---|
| `Vary: Origin` | 不写 | CDN/代理把**一个 origin 的响应发给另一个 origin**，跨域策略被缓存污染 |
| 只回显**列表内**的 origin | `*` 或原样回显 | 任意网站都能在用户浏览器里调你的 API |
| **不**发 `Allow-Credentials` | 顺手写 `true` | 结合上一条 = **任意站点可读你的用户数据** |
| 预检在 `Require` **之前**返回 | 让它走完整链路 | 预检**必然 401**，所有跨域请求失败 |
| 允许 `Idempotency-Key` | 漏了它 | 浏览器的转账请求被**预检拒绝**——而 curl 完全正常（curl 不发预检），**这类 bug 只在真浏览器里出现** |

💡 **"没有 credentials header，因为我们用 bearer token"** 说明了一个架构选择的连锁效应：

```
用 cookie 的 API → 浏览器自动带 cookie → 必须防 CSRF → CORS 必须严格配 credentials
用 bearer token → 浏览器不会自动带 → CSRF 天然免疫 → CORS 可以更简单
```

**EP08 选"令牌放 Authorization header"这个决定，在 EP10 兑现成了"少一整类安全配置"。** 而这不是事后发现——令牌方案在 EP08 就是"每个服务本地验签"的需要。

⚠️ 还有一个**语义细节**：`OPTIONS` **不管 origin 是否允许都返回 204**，只是不带任何 `Access-Control-*`。这是对的——**浏览器看到没有 `Allow-Origin` 就自己放弃**，我们不需要用一个 403 去"告诉"攻击者他被拒了。**"沉默地不给许可"比"明确地拒绝"信息量更少**，和 EP08 的 `dummyHash`、logout 对未知令牌返回 204 是同一个原则。

---

## 15. 超时、body 上限，和 server 的四个时间（`7:37:53 – `7:41:52`）

> `[7:37:53]` back in gateway.go, the last two pieces, timeout gives each request a deadline, the context carries it everywhere, the reverse proxy gives up when it passes, and the gRPC call sends it to the wallet as part of the call,

**译文**：回到 `gateway.go`，最后两块。**`timeout` 给每个请求一个 deadline，context 把它带到所有地方**；反向代理在它过期时放弃；而 gRPC 调用**把它作为调用的一部分**发给 wallet（到了 wallet 那边，它会取消那个查询，EP09 讲过）。

```go
// timeout gives each request a deadline, which its context carries upstream.
func timeout(d time.Duration) httpx.Middleware {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			ctx, cancel := context.WithTimeout(r.Context(), d)
			defer cancel()
			next.ServeHTTP(w, r.WithContext(ctx))
		})
	}
}

// limitBody caps request bodies at n bytes, the proxied ones too.
func limitBody(n int64) httpx.Middleware {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			r.Body = http.MaxBytesReader(w, r.Body, n)
			next.ServeHTTP(w, r)
		})
	}
}
```

> `[7:38:14]` which cancels the query, as we saw last time, limit body caps everybody at 64 kilobytes, even the ones we only proxy and never decode, save, now cmd slash gateway,

**译文**：**它会取消那个查询**，上一集我们见过。`limitBody` 把所有人限制在 **64 KB**——**连那些我们只代理、从不解码的也一样。**

💡 **"连只代理的也一样"** 是这一行最重要的部分。如果只在解码 JSON 的 handler 上限 body，那么 `POST /v1/auth/login` 会**被网关原样流式转发**一个 2 GB 的 body，压力直接给到 auth。

而 `http.MaxBytesReader` **没有把 body 读进内存**——它只是给 `ReadCloser` 套了一个计数器，超限就返回错误并**关掉连接**。所以它是**流式的，内存成本 0**。

⚠️ 副作用：超限的错误是 `*http.MaxBytesError`，被 `DecodeJSON` 当成解码错误 → **400 而不是 413**。可以改进，见 §17 补注④。

### server 的四个时间，和它们各自防的东西

> `[7:41:21]` read header timeouts stop slow lorries, a client that sends its headers one byte at a time to hold connections open, read timeout covers the whole request, body included,

**译文**：`ReadHeaderTimeout` **阻止 slowloris**——一个客户端**一个字节一个字节地发 header** 来占住连接。`ReadTimeout` 覆盖整个请求，**包括 body**。

> `[7:41:36]` write timeout must be longer than any upstream deadline, or we'd cut off our own answers, idle timeout closes, keep alive connections nobody uses, and headers are capped at 16 kilobytes,

**译文**：`WriteTimeout` **必须比任何上游 deadline 都长，否则我们会掐断自己的回答。** `IdleTimeout` 关掉没人用的 keep-alive 连接。header 上限 16 KB。

```go
		// We face the internet: every phase of a request has a limit.
		ReadHeaderTimeout: 5 * time.Second,  // slowloris: headers sent a byte at a time
		ReadTimeout:       10 * time.Second, // the whole request, body included
		WriteTimeout:      15 * time.Second, // longer than any upstream timeout
		IdleTimeout:       60 * time.Second, // keep-alive connections between requests
		MaxHeaderBytes:    16 << 10,
```

💡 这五个值之间的**约束关系**，比它们各自的值更重要：

```
ReadHeaderTimeout (5s)  <  ReadTimeout (10s)        ← header 阶段是 request 阶段的子集
WriteTimeout (15s)      >  max(auth 5s, wallet 3s)  ← 否则掐断自己的答案
IdleTimeout (60s)       ≈  Transport.IdleConnTimeout (90s)
```

⚠️ **`WriteTimeout` 那一条最容易被写错**。它从**读完 header 之后**开始计时，覆盖**整个响应写入**。比上游 deadline 短的话：

```
auth 在 4.9 秒时返回 → 网关开始写 → 但 WriteTimeout 已到期 → 连接被关
→ 客户端看到"截断的响应"，而日志里是 200
```

**客户端和日志不一致是最难查的一类问题。** 他写的 15 秒旁边有一行注释 `// longer than any upstream timeout`——**那就是给未来改 `authTimeout` 的人看的。**

💡 还有一个**没人提但存在**的约束：walletclient 的 `maxAttempts: 3` 与 `walletTimeout = 3s` **共享同一个 context deadline**，所以最坏情况是 3 次尝试挤在 3 秒里，而不是 9 秒。**这正说明 deadline 比重试次数更重要**——如果每次尝试各算 3 秒，`WriteTimeout` 就不够用了。

---

## 16. `config`、`main`，和测试（`7:38:30 – `7:46:32`）

> `[7:38:30]` starting with its config, in the same style as the other services, the listen address, port 8080, where the wallet is, dns colon triple slash localhost, so gRPC can balance over every address the name resolves to,

**译文**：从它的 config 开始，**和其他服务同样的风格**：监听地址 8080；wallet 在哪——`dns:///localhost`，这样 gRPC 能**在名字解析出的每个地址上做负载均衡**。

```go
		WalletAddr:      env.String("GATEWAY_WALLET_ADDR", "dns:///localhost:9081"),
		PublicKeyFile:   env.Required("GATEWAY_AUTH_PUBLIC_KEY_FILE"),
		IPLimit:         env.Int("GATEWAY_IP_LIMIT", 20),
		UserLimit:       env.Int("GATEWAY_USER_LIMIT", 120),
```

💡 `dns:///` 是 **gRPC 的 resolver scheme**，不是笔误：

```
localhost:9081        → 一个地址，round_robin 没有意义
dns:///localhost:9081 → 解析出全部 A/AAAA 记录，round_robin 在它们之间轮转
```

配合 EP09 `serviceConfig` 里的 `"loadBalancingConfig": [{"round_robin": {}}]` 才真正生效。**没有 `dns:///`，那个 round_robin 就是安慰剂。**

> `[7:39:42]` because a limit of zero would lock everyone out, save, n.go, I type the inputs from our own code, the gateway, authn, config, logging, our readys package, and wallet client,

**译文**：**因为 0 的限值会把所有人锁在外面。** 保存，`main.go`——我手打 import：gateway、authn、config、logging、我们的 `redis` 包、wallet client。

```go
	if c.IPLimit < 1 || c.UserLimit < 1 {
		env.Invalid("GATEWAY_IP_LIMIT, GATEWAY_USER_LIMIT", "must be at least 1 a minute")
	}
	return c, env.Err()
```

💡 **"必填"只给了公钥文件**，这条边界划得很准：

| 配置 | 分类 | 为什么 |
|---|---|---|
| `GATEWAY_AUTH_PUBLIC_KEY_FILE` | **必填** | 没有它无法验证任何请求 → 启动了也没用 |
| `GATEWAY_REDIS_URL` | 有默认 | Redis 挂了是**功能降级**（fail-open 哲学） |
| 限值 | 默认 + **范围校验** | 默认合理，但 0 是一个**会导致全站不可用**的值 |
| origins | 有默认 | 空列表 = 没有浏览器能调，是安全的默认 |

**分界线是"缺了它还能不能提供服务"，不是"缺了它会不会报错"。** 而这条校验和 EP08 的 `AUTH_ACCESS_TOKEN_TTL` 必须在 1m–1h 之间是同一个模式：**把一个能造成事故的取值，变成启动时的一个错误。**

> `[7:40:49]` it doesn't connect yet, so the gateway can start before the wallet does, the server with the gateway as its handler, built from the config, the authurl, the wallet client,

**译文**：（wallet client）**还不会连接**，所以**网关可以在 wallet 之前启动**。server 把 gateway 当作 handler，用 config 构建：auth url、wallet client……

💡 加上 `[7:40:31]` 那句"Redis 在启动时挂了我们照样启动，因为它只装限流"，合起来是"**启动顺序无关**"：

| 依赖 | 启动时挂掉 | 网关能起？ |
|---|---|---|
| auth 服务 | proxy 第一次请求才拨号 | ✅ |
| wallet 服务 | gRPC 客户端懒连接 | ✅ |
| Redis | `NewClient` 只解析 URL | ✅ |
| 公钥文件 | 读不到就没法验令牌 | ❌ `os.Exit(1)` |

**只有"没有它就无法工作"的依赖会阻止启动。** 这条规则让滚动发布简单：先起网关再起 wallet，中间几秒的请求拿 502（客户端重试），而不是起不来。

> `[7:42:07]` shutdown stops accepting connections, and waits for the requests in flight up to the shutdown timeout, then we close the wallet client and readys last because those requests needed them,

**译文**：shutdown 停止接受连接，**并在 shutdown 超时之内等待在途的请求**；然后**最后**才关 wallet client 和 Redis，**因为那些在途请求需要它们**。

```go
	logger.Info("server stopped")

	wallet.Close()
	rdb.Close()
	logger.Info("wallet and redis clients closed")
```

💡 **关闭顺序 = 启动顺序的镜像**，EP01 定下的规矩第三次复用：

```
启动：config → logger → 公钥 → Redis → wallet client → server
关闭：server.Shutdown() → wallet.Close() → rdb.Close()
                        ↑ 必须在所有在途请求结束之后
```

**先关 wallet client 的话**，正在等 wallet 回答的请求会拿到 `grpc: the client connection is closing` 然后 502——**而这是一次正常的发布，不是故障**。**优雅关闭的意义就是"让发布不产生错误"。**

### 测试：假 Redis 什么都证明不了

> `[7:42:56]` so a fake readys would prove nothing, rate limit test dot go connects to the real one from the test url through our own readys package so the timeouts are the same as in production,

**译文**：**所以一个假 Redis 什么都证明不了。** `ratelimit_test.go` 通过**我们自己的 `redis` 包**连到真实的那一个，用的是测试 URL——**这样超时设置和生产完全一致。**

💡 这是全课程**关于测试最锋利的一句话**，而理由很精确，不是"真环境更好"：

```
被测的性质：多个客户端同时 EVALSHA 时，脚本内部不会被插队
假 Redis 的性质：你的 fake 里"原子性"是怎么实现的？
  · 加锁？   → 你测的是你自己的锁
  · 不加锁？ → 测试会失败，但失败的是 fake
⇒ 无论哪种，你都没测到 Redis 的脚本原子性
```

这和 EP07 那句"**no cache on purpose. Redis only ever makes things faster**"是同一条原则的两个方向：

| | EP07 幂等 | EP10 限流 |
|---|---|---|
| 被测的是 | **Postgres 的约束和事务** | **Redis 的脚本原子性** |
| 测试用 | **真 Postgres，不用 Redis** | **真 Redis** |
| 理由 | 规则必须在 Postgres 单独就成立 | 原子性只在真 Redis 里存在 |

**判据是同一句：测试必须包含"提供保证的那一层"，不多不少。**

> `[7:44:14]` exactly 10 may get through, if the script went atomic this is where it would show, save, errors test dot go inside the package this time because from rpc isn't exported,

**译文**：**恰好 10 个能通过。如果脚本不是原子的，这里就会暴露出来。** 保存。这次 `errors_test.go` 放在包内，因为 `fromRPC` 没有导出。

```go
	l := gateway.NewLimiter(testRedis(t), 10, time.Hour)
	key := uuid.NewString()

	// Fifty requests at once, like fifty gateways: exactly ten get a token.
	var allowed atomic.Int32
	var wg sync.WaitGroup
	for range 50 {
		wg.Go(func() {
			if d, err := l.Allow(t.Context(), key); err == nil && d.Allowed {
				allowed.Add(1)
			}
		})
	}
	wg.Wait()
	if n := allowed.Load(); n != 10 {
		t.Errorf("%d of 50 requests allowed, want 10", n)
	}
```

💡 参数选择值得逐个分析，因为它们合力排除了一个特定的错误实现：

| 参数 | 值 | 为什么 |
|---|---|---|
| 并发数 | 50 | 足够让"非原子"实现**几乎必然**出错（不靠运气） |
| limit | **10** | 一个明确可验证的数字——不是"不超过"，是**恰好** |
| period | **1 小时** | **关键**：period 太小时，"渗回来的令牌"会让通过数**大于 10**，断言就不再是"恰好" |

**"one hour" 是为了让回填量在测试期间严格为 0。** 一个 50 goroutine 的测试可能跑 50 ms；用 1 分钟的 period 意味着回填约 0.16 个令牌——不足以改变结果，但**它把"恰好 10"的余量吃掉了**。**测试参数的作用是消除不确定性，不是让测试快。**

💡 另一个 41 行的 `TestProxy` 覆盖了三条容易漏的回归：

| 断言 | 少了它会怎样 |
|---|---|
| auth 收到 `req-42` | 客户端传的 request id 被丢掉 → **跨服务追踪断裂** |
| auth 收到 `203.0.113.7` | 伪造的 XFF 被透传 → **日志/限流被污染** |
| 客户端只拿到**一个** `X-Request-ID` | 上游的回传头 + 我们的头 = 两个同名 header → **某些客户端 API 会拼成 `a, b`** |

第三行是**最难自己想到的**：两个正确的组件组合出一个错误——`RequestID` 正确地在我们的响应上设了头，`ReverseProxy` 正确地把上游响应头复制过来，**两个都对，加起来就重复了**。这就是 `ModifyResponse` 在这门课里唯一用途的来历。

---

## 17. 现场演示，和我的补注

### 演示：一个 request id 跨两个服务（`7:47:10 – `7:52:24`）

> `[7:49:03]` alice pays bob $15, with a request id of our own choosing, alice pays bob, 201, with the transaction, follow that id, in the gateway's log, the transfer request,

**译文**：Alice 付给 Bob 15 美元，**用一个我们自己挑的 request id：`alice-pays-bob`**。201，带着那笔交易。**跟着那个 id 走**：在网关的日志里，transfer 请求……

> `[7:49:19]` with request id alice pays bob, and in the wallet's log, the gRPC call, with the very same request id, the gateway sent it along in the metadata,

**译文**：**request id 是 `alice-pays-bob`**。而在 wallet 的日志里，那个 gRPC 调用——**带着完全相同的 request id**。**网关把它放在 metadata 里送过去了。**

```
客户端  X-Request-ID: alice-pays-bob
   ├─ gateway 日志：request_id=alice-pays-bob  POST /v1/transfers  201
   │        └─ gRPC metadata: x-request-id=alice-pays-bob
   │                 └─ wallet 日志：request_id=alice-pays-bob
```

💡 这条链靠三行代码搭起来：`httpx.RequestID` 保留客户端给的合法 id、`AccessLog` 从 context 取、`walletclient` 在出站 metadata 里带上。而 `alice-pays-bob` 之所以能当 id，是因为 EP04 的 `validRequestID` 允许连字符和小写字母——**一个"严格的输入校验"和一个"可读的追踪 id"之间的取舍，在 EP04 就定了。**

> `[7:50:03]` the token is valid, but the wallet says 404, wallet not found, exactly what a wallet that doesn't exist looks like, alice learns nothing about bob, across preflight,

**译文**：**令牌是有效的**，但 wallet 说 404 wallet not found——**和"这个钱包不存在"看起来完全一样**。**Alice 关于 Bob 什么都没学到。**

💡 演示里的两组失败，正好是 §3 和 §4 的现场验收：

| 请求 | 谁拒绝的 | 状态码 | 证明了什么 |
|---|---|---|---|
| 无令牌 | **网关**（`Require`） | 401 + `WWW-Authenticate` | 令牌在边缘检查，**不给 wallet 添压力** |
| Alice 的令牌 + Bob 的钱包 | **wallet**（`sees`） | **404** | 纵深防御第二道**真的在工作**，且不泄露存在性 |

**注意第二行**：网关**没有任何理由**拒绝它（令牌有效、路由存在），**所以拒绝它的必须是 wallet**。**如果 wallet 返回 200，网关不会救你。** 这就是方案二要求"wallet 再验一次"的原因——**不是不信任网关，是因为网关按设计就不该知道钱包归谁。**

> `[7:51:38]` and ask for alice's balance, $235, no rate limit headers this time, because there was no limiter to ask, the gateway's log says so, loudly, rate limiter unavailable,

**译文**：然后请求 Alice 的余额：**235 美元**。**这次没有限流 header，因为没有 limiter 可问。** 网关的日志**大声地**说了：`rate limiter unavailable`……

💡 **"the api stayed up"** 是 fail-open 决定的全部理由，而 `[7:51:53]` 那句 `in production that's a metric and an alert` 是它的**另一半**：

```
fail open 的两个必要条件：
  ① 功能降级而不是全站故障   ← 代码保证
  ② 你要知道它正在降级       ← warn 日志 + 指标 + 告警
只有 ① 没有 ② ⇒ 限流可能已经挂了一周
             ⇒ 等于没有限流，而你以为有
```

**这就是他专门强调"look at what's in that log line"的原因**：那条 warn 里有 error，还有 request id（来自 `WarnContext`）。**没有 request id 的告警，在凌晨三点等于没有。**

### 补注

**① 网关漏了一条路由：`GET /v1/wallets/{id}/entries`。** 这一集反复说"客户端感觉不到变化，除了端口"，但 wallet 的 REST 有**六条**路由，网关只映射了**五条**：

| wallet REST（`Handler.Register`） | 网关 |
|---|---|
| `POST /v1/wallets` | ✅ |
| `GET /v1/wallets/{id}` | ✅ |
| `GET /v1/wallets/{id}/balance` | ✅ |
| `POST /v1/wallets/{id}/deposits` | ✅ |
| **`GET /v1/wallets/{id}/entries`** | ❌ **缺失** |
| `POST /v1/transfers` | ✅ |

后果：它落到 `mux.HandleFunc("/", httpx.NotFound)` → **JSON 404**。EP05 花一整节讲的 keyset 分页流水，**对外部客户端不存在了**。

**为什么测试没抓住？** 网关的测试只有 `TestProxy`、`TestLimiter`、`TestFromRPC`——**没有一条断言"每一条 wallet REST 路由都能通过网关访问"**。那种测试写起来很笨（一个表 + 一个真 wallet），但它恰好能抓住"漏了一条"。

**② `clientIP` 只信 `RemoteAddr`，在 LB 后面会塌。** `[7:36:14]` 说了正确做法（读 XFF、只信自己的代理集合），但代码没实现：

| 部署形态 | 实际效果 |
|---|---|
| 直连（本集） | ✅ 正确 |
| 前面有 Nginx / Ingress / Cloudflare | ❌ **所有客户端共享 LB 的 IP → 全站 20 请求/分钟** |

⚠️ 而"无脑读 XFF 的第一个值"**比不读更糟**：客户端自带 `X-Forwarded-For: 1.2.3.4` 就能给自己换一个桶，**限流彻底失效**。正确写法是**从右往左剥，直到遇到不在可信代理 CIDR 里的地址**，并把可信代理做成配置。**当前默认是安全的（不可绕过），只是不可用（会误伤）——方向是对的：先安全，再可用。**

**③ 20/分钟 per IP 的真实含义。** 演示里一个假令牌的循环把**同一个 IP** 的桶打干，于是后续注册/登录也 429。

| 场景 | 一桶 = 多少人 |
|---|---|
| 家庭宽带 | 1 人（20/min 很宽） |
| 公司 NAT / 学校 | **几十到几千人** |
| 移动网络 CGNAT | **几百人**，且 IP 会在用户间漂移 |

**这就是 `UserLimit`（120/min）的意义**：认证之后按用户分桶，一个用户的洪水不会打干别人的。但未认证的 `register`/`login`/`refresh` 只有 IP 桶，**NAT 后面必然互相影响**——真正的解法是"按账号"限流 login（EP08 §13 已经预告过）。而 20/min 对公网 API 是保守的（一个正常 SPA 打开一次就可能 10 个请求），所以它被做成配置而不是常量——**和 EP07 的"租约不做配置"正好相反，因为限流额度是运营参数，不是协议的一部分。**

**④ `limitBody` 的错误变成 400 而不是 413。** 超限时 `Read` 返回 `*http.MaxBytesError`，被 `DecodeJSON` 当成解码错误 → 400。HTTP 有更准确的码：

```go
var maxErr *http.MaxBytesError
if errors.As(err, &maxErr) {
	return httpx.NewError(http.StatusRequestEntityTooLarge, "payload_too_large", ...)
}
```

影响不大（400 也会让客户端停下来），但 **413 能让客户端和报警规则区分"我发错了"和"我发太大了"**——和 §10 那张表是同一个价值观。

**⑤ 限流的 `period` 是硬编码的 `time.Minute`。** 这意味着你只能调"每分钟多少个"，不能调"每秒多少个"。当前语义下是对的（`X-RateLimit-Limit` 的注释就是 per minute），但它限制了突发容忍度：

```
limit=20,  period=1min  → 突发 20，之后每 3 秒 1 个
limit=1200, period=1h   → 突发 1200，之后每 3 秒 1 个（一样！）
```

**"每小时 1200"还是"每分钟 20"，在令牌桶里只差突发上限。** 如果哪天要"每秒 5 个、突发 50 个"，就需要**两个参数**（rate 和 burst），而不是一个 limit + 一个 period。

**⑥ `asCaller` 转发的是客户端发来的 header 字符串**，而不是 context 里那个已经验证过的令牌。

| 风险 | 分析 |
|---|---|
| 大小写/前缀不一致 | `Require` 用 `EqualFold("bearer")` 接受，wallet 那边也 `EqualFold` → **一致** ✅ |
| 多个 `Authorization` | `Header.Get` 只取第一个，`Require` 读的是同一个 ✅ |
| 验证过的 ≠ 转发的 | **不可能**：同一个 `r.Header`，中间没人改 |

**所以这是安全的**，但它依赖一个隐含假设："两处读的是同一个 header，且中间没人改。" 更稳的写法是**把验证通过的令牌串放进 context**，`asCaller` 从那里取——那样"验证过的"和"转发的"就是**同一个值**，而不是"两次读到同一个值"。**区别在未来**：如果哪天 `Require` 学会从 cookie 读令牌作为备选，两者就分叉，**而代码看起来完全正常**。

**⑦ 网关对 auth 的路由没有任何内容类型检查。** `limitBody(64<<10)` 限制了大小（`[7:38:14]` 专门强调过），所以 `Content-Type: text/plain` 的一坨东西会被原样送到 auth。当前没问题（auth 会自己拒绝），也符合"不做业务规则"——但它意味着**网关的 64 KB 上限是唯一的防线**。如果哪天为了支持批量导入把这个上限调大，**auth 的解析器就暴露在更大的输入面前**。**"一个上限值的安全性依赖于另一个服务的健壮性"这个依赖，值得写在注释里。**

---

## 18. 演进图与自测题

```
EP08                        EP09                        EP10
──────────────────────────────────────────────────────────────────────────────
platform/authn              grpcx                       （不变）
auth :8082                  wallet :8081 HTTP / :9081 gRPC
  users                       walletclient（重试 + deadline）
  refresh_tokens              ｜同一个 service 层
  私钥

wallet ── caller()="anonymous"          wallet ── As(user) ── 归属
  idempotency scope=anonymous             ├ HTTP：/v1/* 在 Require 后面
                                          ├ gRPC：拦截器往 context 放 user
                                          └ sees()：别人的钱包 = 404

                                        gateway :8080
                                          ├ 外层链：id → log → recover → cors → 64KB
                                          ├ public：IP 限流 → 5s → auth 反代
                                          ├ private：Require → 用户限流 → 3s
                                          └ 路由：auth 反代 + wallet gRPC
```

| 从 | 到 | 允许吗 |
|---|---|---|
| gateway | `platform/authn`、`walletclient` | ✅ |
| gateway | auth（HTTP 反代） | ✅ **但不是代码依赖** |
| wallet | `platform/authn` | ✅ |
| gateway | `internal/auth` / `internal/wallet`（服务端代码） | ❌ 永远不行 |

💡 最后一行值得单独看：网关 import 的是 `walletclient`（**客户端包**）和 `gen/wallet/v1`（**生成的契约**），**不是 `internal/wallet`**。所以**网关在类型层面就调不到 wallet 的 `Service` 或 `Store`**。**"依赖方向"在 Go 里不是靠约定，是靠 import 路径**——这条边界 EP09 建 `walletclient` 时就划好了，EP10 只是走进去。

### 自测题（20 题）

1. 网关"该做什么/不该做什么"的**可执行判据**是哪一句？用它判断"网关里加余额检查"。
2. 为什么"网关验令牌、转发 user id"是错的？给出一条**不经过网关**的路径，说明它怎么被利用。
3. 转发令牌方案里，wallet 为什么必须再验一次签名？"网关是唯一入口"能替代它吗？
4. 别人请求我的钱包，为什么是 404 不是 403？改成 403 会让攻击者额外获得什么？
5. `As(user)` 和 `WithTx(tx)` 必须怎么配合？漏掉哪一行会让安全规则静默失效，而编译器不报错？
6. `caller()` 为什么故意忽略 `authn.UserID` 的第二个返回值？`uuid.Nil` 在 `sees()` 里是什么行为？
7. `Require` 为什么挂在**子 mux** 上，而不是每条路由各包一次？
8. 测试里为什么用"真密钥 + 真签名"而不是"假中间件塞一个 user"？后者测不到什么？
9. `requestKey` 从 context 取 `grpc.Method` 参与指纹。如果保留 EP09 硬编码的 `Transfer` 全名，具体会发生什么？
10. 为什么 `cors` 必须在路由之前、`Require` 必须在 `byUser` 之前、`timeout` 必须在最内层？
11. `Rewrite` 比 `Director` 安全在哪？继续用 `Director` 且忘了删 `X-Forwarded-For`，攻击者能做什么？
12. `Transport` 默认的 `MaxIdleConnsPerHost` 是多少？它在"网关 → auth"链上造成什么可观测现象？
13. `proxyError` 里 `context.Canceled` 为什么什么都不做？改成返回 502 有什么坏处？
14. `fromRPC` 为什么必须先判 `err == nil`？`rpc` 包装器会传什么给它？
15. `BadRequest` 和 `ErrorInfo` 分别恢复成什么？为什么 `ErrorInfo` 的 reason 要**覆盖** `failed_precondition`？
16. 为什么不用 protobuf 自带的 JSON 映射？举出两个具体不兼容。
17. 令牌桶为什么不需要定时器？"两个数字"是哪两个？`PEXPIRE` 为什么恰好一个 period？
18. 为什么限流的读-判断-写必须放进 Lua？多实例下不加原子性会多放多少？**为什么单实例下完全看不出来？**
19. `TestLimiterIsAtomic` 为什么把 period 设成**一小时**？设成一分钟，断言的余量会怎样？
20. "a fake Redis would prove nothing" 的理由？这句话在 EP07 里对应的表述是哪一句？`GET /v1/wallets/{id}/entries` 现在能通过网关访问吗，为什么测试没抓住？
