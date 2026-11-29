# EP09 讲义：gRPC Between Services（一个请求，一份预算）

- **视频** `6:08:47 – 7:01:26`（52 分）｜分支 `ep09` ｜ diff：`+1711 / -17`（18 个文件）
- **转录** `media/ep09.txt`（184 句，5,552 词）
- 时间戳是视频绝对时间

一句话：**同一个 service 层开两个门；gRPC 真正带来的不是二进制，而是"契约被编译器执行"和"deadline 会旅行"。**

> 先交代转录的坑：whisper 把 buf 写成 buff、auth 写成 off、authn 写成 offn、grpcurl 写成 gRPC call、BadRequest 写成 bracket、Makefile 写成 mech file、WaitGroup 写成 weight group、hop 写成 half、端口 9081 写成 1981。引用保持逐字原样，译文按真实含义写。

---

## 0. 上一集：知道是谁在调用了，但服务之间还不能说话

> `[6:08:53]` Last time we built the O2 service, so we finally know who's calling, but our services still can't talk to each other, today they learn too.

**译文**：上一集我们建了 auth 服务，所以终于知道是谁在调用，但我们的服务之间还不能说话——今天它们学会。

💡 "O2" 是 auth。到 EP09 为止，系统里真正能对外提供服务的只有 wallet 的 REST API，而 gateway 还没建（EP10）。所以这一集的工作是**先把"内部通道"修好**，等 gateway 来了直接接上。

今天的工作范围，他自己先列了一遍：

> `[6:09:37]` Today, first, a contract, the wallet's API as a protobuf file, managed with buff, a gRPC server inside the wallet on port 9081 next to the HTTP server sharing the same service layer,

**译文**：今天，第一，一份契约——wallet 的 API 作为一个 protobuf 文件，用 buf 管理；wallet 里一个 gRPC server 在 9081 端口上，就在 HTTP server 旁边，共享同一个 service 层。

| 做的事 | 落在哪 |
|---|---|
| 契约 | `proto/wallet/v1/wallet.proto` + `buf.yaml` / `buf.gen.yaml` |
| 第二个门 | `internal/wallet/grpc.go`、`cmd/wallet/main.go` |
| 错误映射 | `internal/platform/grpcx/errors.go` |
| 拦截器 | `internal/platform/grpcx/interceptors.go`、`authn/grpc.go` |
| 客户端 | `internal/wallet/walletclient/client.go` |
| 证明 | `internal/wallet/grpc_test.go` + grpcurl 现场演示 |

⚠️ 注意 diff 里那 `-17` 行：`main.go` 删掉了旧的单 server 关闭块，`Makefile` 删掉两行命令，`requestid.go` 把中间件体提成函数，`authn.go` 把 bearer/user 提成 helper。**没有一行是业务规则。** 这是本集最值得先记住的事实：**加一个传输层，不应该改业务。**

---

## 1. 为什么是 gRPC，以及什么时候不要用

> `[6:10:14]` Why gRPC at all, when we already have a nice JSON API? Because the two have different jobs.

**译文**：既然已经有一个很好的 JSON API，为什么还要 gRPC？因为两者的工作不同。

> `[6:10:27]` With gRPC, the contract is a proto file, and the code on both sides is generated from it, change a field, and the compiler tells every caller.

**译文**：用 gRPC，契约是一个 proto 文件，两边的代码都从它生成——改一个字段，编译器会告诉每一个调用方。

💡 这两句的差别不在"二进制比 JSON 小"，而在**"契约是强制的还是自愿的"**。OpenAPI 文件可以和实现漂移，编译器不会管；proto 一旦生成代码，字段名错了就编译不过。**这是把一类 review 意见变成了编译错误。**

> `[6:10:52]` Deadlines are part of the protocol, every call says when the caller will give up, and the server knows it too, that one matters most for us, and we'll see it live.

**译文**：deadline 是协议的一部分——每个调用都说明调用方什么时候放弃，而服务端也知道。**这一条对我们最重要**，我们会现场看到它。

💡 他把 gRPC 的好处列了四条：类型化契约、紧凑编码、HTTP/2 多路复用、**协议级 deadline**。前三条都是"更好"，第四条是**"以前做不到"**。整集的重心就在第四条——§11 会看到它一路传到 `pgx`，取消掉一条正在等锁的 SQL。

> `[6:11:18]` So the rule most teams land on, REST at the edge, for apps and partners we don't control, and gRPC inside, between our own services, where we own both ends.

**译文**：所以大多数团队最终落到这条规则上：**REST 在边缘**，给那些我们不控制的应用和合作方；**gRPC 在内部**，在我们自己的服务之间，两端都是我们的。

💡 最后半句（"我们拥有两端"）才是判据：**他不是在推销 gRPC**。选型的标准是"两端是否都归你"，而不是"哪个更快"。反过来说，公开 API、浏览器、以及"两个服务、下周就上线"这类场景，用 HTTP + JSON 是**完全够好的答案**——**gRPC 的成本是工具链和契约管理**，小规模时不划算。

| | REST / JSON | gRPC / protobuf |
|---|---|---|
| 契约 | OpenAPI，**靠人维护** | proto，**编译器执行** |
| 编码 | 字段名重复，文本 | 字段编号，二进制 |
| 传输 | HTTP/1.1（或 h2） | HTTP/2，多路复用 |
| 超时 | 各客户端自己约定 | **协议字段，服务端可见** |
| 浏览器 | 直接可用 | 需要 grpc-web / 代理 |
| 适合 | **边缘**：我们不控制调用方 | **内部**：两端都是我们的 |

---

## 2. 工具链：buf 替掉 protoc 的一堆 flag

`protoc` 的真实痛点是：**生成命令是一串 flag**——include 路径、插件参数、输出参数，写在 README 里、写在某人的 shell history 里，然后每个人跑出来的结果不一样。buf 把这些放进两个 YAML 文件，于是**生成命令本身进了 git**。

> `[6:12:32]` The first build takes a minute, I'll skip ahead, notice I pin a version, so everyone on the team gets the same output.

**译文**：第一次构建要一分钟，我快进一下。注意我钉了版本，这样团队里每个人得到同样的输出。

`buf.yaml` 的 `lint: STANDARD` 定了一整套命名与结构约定：包名带版本、服务名以 `Service` 结尾、字段名用 lower_snake_case、每个 RPC 有自己的 request/response……

> `[6:13:42]` Rules like that end arguments in code review, and breaking uses the file rules, we'll see what those catch at the end.

**译文**：这类规则终结了 code review 里的争论；而 breaking 用 FILE 级规则，我们最后会看到它们抓住什么。

💡 **lint 的价值不是"好看"，是"不用讨论"。** 命名风格一旦由工具规定，review 的注意力就能放到设计上。这和 EP01 那条"用 gofmt 终结格式争论"是同一个思路。

```yaml
# buf.yaml
version: v2
modules:
  - path: proto
lint:
  use:
    - STANDARD
breaking:
  use:
    - FILE
```

```yaml
# buf.gen.yaml
version: v2
clean: true
managed:
  enabled: true
  override:
    - file_option: go_package_prefix
      value: github.com/fiston-user/payments/gen
plugins:
  - local: protoc-gen-go
    out: gen
    opt: paths=source_relative
  - local: protoc-gen-go-grpc
    out: gen
    opt: paths=source_relative
```

💡 三个决定，每个都在防一种具体的坏结果：

| 配置 | 防的是什么 |
|---|---|
| 钉版本 | 同事 A 和 CI 生成出不同的代码 → **diff 里全是噪音** |
| `clean: true` | 删了 `old.proto`，`gen/old.pb.go` 还活着 → **幽灵类型** |
| `managed` | proto 里出现 `option go_package` → **契约被一种语言绑架** |

💡 `local:` 意味着插件必须是**装在机器上的二进制**，而不是 buf 去远端拉。这是有意的：**生成过程不应该依赖网络**，否则 CI 和离线开发会表现不同。

> `[6:19:21]` in the makefile a contract that breaks the rules, never becomes code, generate, and get status, sqlc's code didn't change, and there's a new folder gen, two files,

**译文**：在 Makefile 里——**一个违反规则的契约永远不会变成代码**。跑 `generate`，然后 `git status`：sqlc 生成的代码没变，多了一个 `gen` 目录，两个文件。

```make
generate:
	@sqlc generate
	@buf lint
	@buf generate
```

💡 注意 `buf lint` 在 `buf generate` **之前**：lint 失败就不生成。**"规则"在这里不是建议，是闸门。** 整个 generator pipeline 只有三行，而且顺序就是它的语义。

---

## 3. proto：字段编号才是契约

契约放在 `proto/wallet/v1/wallet.proto`：proto3 语法，包名 `wallet.v1`，**名字里的版本号是有意义的**。

> `[6:14:48]` inside version 1 we only make changes that old clients survive.

**译文**：在 version 1 里面，我们只做**老客户端能活下来**的改动。

> `[6:14:53]` A breaking change gets a new package, served next to the old one until every client has moved, we import the timestamp type, one of protobuf's well known types,

**译文**：破坏性改动拿一个新包，**和旧包并排提供**，直到所有客户端都搬走。我们 import timestamp 类型，protobuf 的 well-known types 之一。

💡 "**served next to the old one**" 是这整套版本策略的核心：不是"发新版、大家升级"，而是**两个版本同时在跑**。这需要服务端同时注册 `wallet.v1` 和 `wallet.v2` 两个 service——本集没做，但 proto 的包名已经为它留好了位置。

```proto
syntax = "proto3";

package wallet.v1;

import "google/protobuf/timestamp.proto";

service WalletService {
  rpc GetWallet(GetWalletRequest) returns (GetWalletResponse);
  rpc GetBalance(GetBalanceRequest) returns (GetBalanceResponse);
  rpc Transfer(TransferRequest) returns (TransferResponse);
}

message Money {
  // 1050 is 10.50 USD.
  int64 amount_minor = 1;
  string currency = 2;
}

message Wallet {
  string id = 1;
  string owner_id = 2;
  string currency = 3;
  google.protobuf.Timestamp create_time = 4;
}

message TransferRequest {
  string idempotency_key = 1;
  string from_wallet_id = 2;
  string to_wallet_id = 3;
  Money amount = 4;
}
```

> `[6:17:39]` every RPC gets its own request in response, even when they hold a single field, get wallet request takes a wallet id, as a string, protobuf has no uuid type,

**译文**：每个 RPC 都有自己的 request 和 response，**即使它们只装一个字段**。`GetWalletRequest` 拿一个 wallet id，类型是 string——**protobuf 没有 UUID 类型**。

💡 两条规则被这一句同时说出：

1. **每个 RPC 独立的消息类型**。否则你没法在不影响别人的前提下给它加字段——这是"消息类型是 API 的一部分"的直接推论。
2. **UUID 编成 string**。所以服务端必须校验（§9 的 `parseID`），而且**校验失败的错误类型取决于传输**——这是本集一个很细的取舍。

### 字段编号：可以在线上升级的东西

> `[6:16:58]` ... it breaks generated code and JSON, and we'll prove that at the end, changing a field's number or type is breaking full stop, one proto free detail to know,

**译文**：但它会破坏生成的代码和 JSON——我们最后会证明这一点。**改字段的编号或类型是彻底的破坏**。还有一个 proto3 的细节要知道：

> `[6:17:19]` zero and missing look the same, an amount of zero and no amount at all arrive identically, for us that's each, wallet v2, served next to v1, request messages,

**译文**：**零和缺失看起来一样**——金额 0 和完全没有金额到达时一模一样。对我们来说这没问题（转录此处含糊）……wallet v2 会和 v1 并排提供。

💡 这就是 proto3 的 **implicit presence**：标量字段没有"未设置"这个状态，`0` / `""` / `false` 和"没发"无法区分。

⚠️ 但代码里有一个他没展开的细节：`TransferRequest.amount` 的类型是 **`Money`（message）**，而 proto3 里 **message 字段是有 presence 的**——`req.GetAmount() == nil` 可以判断"没给金额"。标量字段才没有。所以"零和缺失一样"这句话对 `amount_minor` 成立，对 `amount` 不成立。**选 message 而不是扁平化成两个标量，顺手修好了这个歧义。**

| 变更 | 二进制 | 生成代码 | JSON | 判定 |
|---|---|---|---|---|
| 加字段（新编号） | ✅ 兼容 | ✅ | ✅ | 安全 |
| 加 RPC | ✅ | ✅ 老 server 返回 UNIMPLEMENTED | ✅ | 安全 |
| 删字段 | ✅ 兼容 | ❌ 编译错 | ❌ | **破坏** |
| 改名 | ✅ 字节不变 | ❌ | ❌ | **破坏**（§16 现场证明） |
| 改编号 | ❌ | ✅ | ✅ | **破坏**（读到别人的字段） |
| 改类型 | ❌ | ❌ | ❌ | **破坏** |

### `GetBalanceResponse`：一次 lint 修正，讲清了 message 的复用

> `[6:18:40]` it looks pedantic, but it's about the money is used everywhere, and adding a field there, changes it for every message that holds money, with its own response message,

**译文**：这看起来吹毛求疵，但问题在于 `Money` 到处都在用——**在它上面加一个字段，会改变每一个持有 Money 的消息**。给它自己的 response 消息之后……

💡 他原本想让 `GetBalance` 直接 `returns (Money)`，因为"返回钱"听起来很自然。buf 的 STANDARD 规则要求 response 类型叫 `GetBalanceResponse`，**而这个规则碰巧是对的**：

- `GetBalance` 返回 `Money` → 以后想加"可用余额 / 冻结余额"就只能改 `Money` → **所有用 Money 的接口一起变**
- `GetBalance` 返回 `GetBalanceResponse{ wallet_id, balance }` → 加字段只影响这一个接口

**这是一条关于"复用"的通用教训：不要把一个共享类型直接当 API 的返回类型。** 共享类型是词汇表，response 是句子；给句子加词不该改词汇表。

---

## 4. 生成代码：`Unimplemented` 不是样板代码

> `[6:20:00]` money is a plain struct, amount minor is an int 64, the comment came along, and the tags hold the field numbers, below the getters, get amount minor works even on a nil money,

**译文**：`Money` 是一个普通 struct，`AmountMinor` 是 int64，**注释跟过来了**，tag 里是字段编号；下面是一堆 getter，而且 **`GetAmountMinor` 在 nil 的 Money 上也能工作**。

💡 两个可以少写很多防御代码的性质：

- **注释进生成代码**：所以 proto 里的注释就是调用方读的文档，不是给 review 看的装饰。
- **nil 安全的 getter**：`req.GetAmount().GetAmountMinor()` 在 `amount` 没给时返回 0，不 panic。这让服务端代码能写成一行。

> `[6:20:42]` every implementation must embed unimplemented wallet service server, when we add an RPC to the proto file, all servers still compile, and answer the new method with unimplemented,

**译文**：每个实现都必须内嵌 `UnimplementedWalletServiceServer`。当我们在 proto 文件里加一个 RPC 时，**所有 server 仍然能编译**，并用 UNIMPLEMENTED 回答那个新方法。

💡 这是**向前兼容在代码层的落地**：`Unimplemented...Server` 提供了所有方法的默认实现，所以"proto 加了方法"不会变成"所有实现者编译失败"。代价是**你可能忘了实现它**——那就只能在集成测试里发现（返回 UNIMPLEMENTED 而不是 200）。

**这是 proto 演进的第三条腿**：字段有编号（老代码跳过）、方法有默认实现（老代码能编译）、包有版本（破坏性改动另开一个）。

---

## 5. 错误码：一套映射，两个传输

gRPC 没有 HTTP 状态码，它有一份很短的 code 列表，**客户端看到的每个错误都必须是其中之一**。我们的领域错误本来就不知道 HTTP 的存在，httpx 用一个函数把它们映射出去；gRPC 得到同样的待遇，`grpcx/errors.go` 是 httpx 的兄弟。

> `[6:21:47]` like insufficient funds, is failed precondition, the request was fine, the state of the world says no, the rules code travels as the reason in an error info detail,

**译文**：比如余额不足，是 FAILED_PRECONDITION——**请求本身没问题，是世界状态说了不**。规则的 code 作为 `ErrorInfo` detail 里的 `reason` 一起旅行。

💡 **"请求没问题，是世界状态说不"** 是这一集对错误分类最好的一句解释。它把 `FAILED_PRECONDITION` 和 `INVALID_ARGUMENT` 分开了：

| 错误 | HTTP（EP04） | gRPC | 客户端该做什么 |
|---|---|---|---|
| 字段非法 | 400 | `INVALID_ARGUMENT` + `BadRequest` | **改请求**，重试没用 |
| 余额不足 / 状态不允许 | 422 | `FAILED_PRECONDITION` + `ErrorInfo{reason}` | **别重试**，等状态变化 |
| 找不到 | 404 | `NOT_FOUND` | 别重试 |
| 冲突（重复创建） | 409 | `ALREADY_EXISTS` | 别重试 |
| 没认证 | 401 | `UNAUTHENTICATED` | 去拿 token |
| 幂等 key 复用于别的请求 | 422 | `FAILED_PRECONDITION` | **修客户端 bug** |
| 幂等 key 正在处理 | 409 | `ABORTED` | **可以重试**（§12） |
| 内部错误 | 500 | `INTERNAL` | 别重试，报障 |
| 超时 / 取消 | 504 | `DEADLINE_EXCEEDED` / `CANCELED` | 看情况 |

> `[6:22:29]` choosing codes carefully pays off later, because clients decide whether to retry from the code alone, unavailable means try again, aborted means try again, elite and telete,

**译文**：仔细选 code 以后会有回报，因为**客户端只凭 code 就能决定要不要重试**：UNAVAILABLE 表示再试，ABORTED 表示再试，UNAUTHENTICATED……

⚠️ 转录把 UNAUTHENTICATED 听成了 "elite and telete"。

> `[6:22:49]` failed precondition means don't, until something changes isn't, never on the message, messages are for humans, and we are free to reward them,

**译文**：FAILED_PRECONDITION 表示别试，除非有什么变了。**永远不要靠 message 判断**——message 是给人看的，我们随时可以改写它们。

⚠️ 转录把 "reword" 听成了 "reward"（"we are free to reword them"）——意思正是"文案随时可改"。

💡 这是**整集最重要的一条 API 设计规则**，而且它直接支撑了 §12 的自动重试：

```
code    = 机器读的，是契约，进 service config 的重试列表
message = 人读的，随时可以改，改它不是 breaking change
details = 机器读的结构化补充（reason、field）
```

**如果客户端靠 message 里的字符串判断"余额不足"，那我们改一次文案就是一次事故。**

### `ToStatus`：唯一知道"我们的错误怎么变成 gRPC"的地方

```go
func ToStatus(err error) *status.Status {
	if s, ok := status.FromError(err); ok {
		return s                       // 已经是 status：原样透传
	}
	var valErr *apperr.ValidationError
	var ruleErr *apperr.RuleError
	switch {
	case errors.As(err, &valErr):
		return withDetails(codes.InvalidArgument, err.Error(), fieldViolations(valErr))
	case errors.As(err, &ruleErr):
		return withDetails(codes.FailedPrecondition, err.Error(),
			&errdetails.ErrorInfo{Reason: ruleErr.Code, Domain: Domain})
	case errors.Is(err, apperr.ErrNotFound):
		return status.New(codes.NotFound, err.Error())
	...
	default:
		return status.New(codes.Internal, "internal error")
	}
}
```

> `[6:23:55]` then the switch, in the same order as HTTPX becomes failed precondition, with the rules called as the error in force reason, not found, already exists, unauthenticated, the two idempotency errors,

**译文**：然后是 switch，**顺序和 httpx 完全一样**——变成 FAILED_PRECONDITION，规则的 code 放进 error info 的 reason；NOT_FOUND、ALREADY_EXISTS、UNAUTHENTICATED，还有两个幂等错误。

> `[6:24:16]` a key used for a different request is a failed precondition, and a key in progress is aborted, a context that was canceled, or ran out of time becomes nothing,

**译文**：**key 被用在不同的请求上是 FAILED_PRECONDITION；key 还在处理中是 ABORTED**；被取消或超时的 context 变成……（`DEADLINE_EXCEEDED` / `CANCELED`）。

💡 两个幂等错误被映射成**不同**的 code，这是有理由的，而且理由在 §12：

- `ErrKeyReused` → **FAILED_PRECONDITION**：重试也没用，客户端得换个 key
- `ErrInProgress` → **ABORTED**：*现在*不行，等一下再来 → **可以进自动重试列表**

如果两者都是 409/FAILED_PRECONDITION，客户端就只能放弃，或者无脑重试到死。

### 两个细节：内部错误不外泄，字段顺序稳定

`fieldViolations` 把 `ValidationError` 的字段表转成 `BadRequest` 的 `FieldViolation`，这里藏着一个很小的决定：**按字段名排序**。

💡 **排序是为了可测试**。Go 的 map 遍历顺序是随机的；不排序，同一个请求两次可能返回不同的 detail 顺序，测试就得做集合比较。**一个 `slices.Sorted(maps.Keys(...))` 换来的是确定性。**

💡 而 `default: Internal, "internal error"` 和 EP04 的 `%v` 是同一个决定的第二次出现：**真实的错误只进日志，客户端拿通用文案。** 数据库连接串、SQL、内部主机名都不该出现在客户端的错误里。

---

## 6. 拦截器：gRPC 的中间件，顺序就是设计

> `[6:25:44]` because gRPC go, unlike net slash HTTP, doesn't catch panics checks the access token, using off n, and puts the user's id in the context, and then the handler,

**译文**：因为 grpc-go 和 `net/http` 不同，**它不捕获 panic**；然后检查 access token——用 authn——把用户 ID 放进 context，最后才是 handler。

💡 这是很多人的盲区：**`net/http` 每个连接有 recover，grpc-go 没有。** 一个 nil map 写、一个越界，整个进程就没了——而且是在**别的服务**的请求上。所以 `Recover` 不是"防御性编程"，是**必需品**。

```go
func NewServer(logger *slog.Logger, interceptors ...grpc.UnaryServerInterceptor) *grpc.Server {
	chain := append([]grpc.UnaryServerInterceptor{
		RequestID, Log(logger), Recover(logger), Errors,
	}, interceptors...)
	return grpc.NewServer(grpc.ChainUnaryInterceptor(chain...))
}
```

| 顺序 | 拦截器 | 为什么在这个位置 |
|---|---|---|
| 1 | `RequestID` | **最外层**：后面每一行日志都要带它 |
| 2 | `Log` | 在 `Recover` **外面**：panic 也要被记成一行 `code=INTERNAL` |
| 3 | `Recover` | 在 handler 外面：任何 panic 变成 status，而不是杀进程 |
| 4 | `Errors` | 最内层的通用拦截器：**把 handler 和 auth 的错误都转成 status** |
| 5 | `authn` | 服务自己的拦截器，传进来的 |
| 6 | handler | —— |

> `[6:27:49]` and the order is deliberate, the request id comes first, so every later line has it, log sits outside recover, so a panic shows up in the log,

**译文**：顺序是刻意的：request id 在最前面，这样后面每一行都有它；**log 在 recover 外面，所以 panic 会出现在日志里**。

> `[6:28:52]` log the error, and logs one line, the method, the code, and the duration, internal and unknown are our fault, so they're errors, are not found is a normal day,

**译文**：……记日志。它写一行：方法、code、耗时。**INTERNAL 和 UNKNOWN 是我们的错，所以记 ERROR 级；NOT_FOUND 只是普通的一天。**

💡 日志级别是**运维契约**：`NOT_FOUND` 记 ERROR 会让仪表盘永远红着，然后所有人学会忽略红色。这和 EP04 "404 不该产生 ERROR 日志"是同一条规则的第二次落地。

💡 还有一个容易忽略的连锁：`Errors` 在 `authn` **外面**，所以 auth 拦截器只需要 `return nil, ErrMissingToken`，**不需要自己转成 status**。`ToStatus` 里有 `ErrUnauthenticated` 的那一条，正好接住它。**一个映射函数，两个拦截器都受益。**

---

## 7. request ID：跨传输，也跨服务

> `[6:26:23]` request id's, they live in httpx, and the context key is private, which is good, so httpx gets one exported function, that gRPC can use too,

**译文**：request id 的逻辑住在 httpx 里，而 **context key 是私有的——这很好**，所以 httpx 提供一个导出函数，gRPC 也能用。

```go
// httpx/requestid.go —— 中间件瘦成一行
func RequestID(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		ctx, id := WithRequestID(r.Context(), r.Header.Get(RequestIDHeader))
		w.Header().Set(RequestIDHeader, id)
		next.ServeHTTP(w, r.WithContext(ctx))
	})
}

// WithRequestID 也可以被 gRPC 调用：id 合法就用，否则生成一个
func WithRequestID(ctx context.Context, id string) (context.Context, string) { ... }
```

💡 **私有 context key 是一个好的设计约束**：它逼着你把"读/写 request id"这件事收敛成一对函数，而不是让每个包都 `ctx.Value("request_id")`。于是 gRPC 支持只需要**一个导出函数**，而不是重写一遍逻辑。

> `[6:46:48]` the gateway takes an HTTP request with an id, calls the wallet, and the wallet logs the very same id, one id followed across services, save, and vet,

**译文**：gateway 收到一个带 id 的 HTTP 请求，调用 wallet，**wallet 记下完全相同的 id**——**一个 id 跟着请求跨过服务**。保存，然后 vet。

💡 客户端的那一半只有 6 行：

```go
func PropagateRequestID(ctx context.Context, method string, req, reply any,
	cc *grpc.ClientConn, invoker grpc.UnaryInvoker, opts ...grpc.CallOption) error {
	if id := httpx.RequestIDFrom(ctx); id != "" {
		ctx = metadata.AppendToOutgoingContext(ctx, requestIDKey, id)
	}
	return invoker(ctx, method, req, reply, cc, opts...)
}
```

⚠️ 一个协议级的坑：**gRPC 的 metadata key 必须是小写**。HTTP header 大小写不敏感，gRPC 强制小写，写 `X-Request-ID` 会被拒。所以常量是 `const requestIDKey = "x-request-id"`——**不是风格，是规范**。

---

## 8. 认证：一套规则，两个传输

EP08 的 `Require` 做三件事：读 bearer token、验证它、把用户 ID 放进 context（以及每一行日志）。这一集把它拆成 `bearer()`、`withUser()` 两个 helper，再给 gRPC 写一个拦截器——**规则不变，只换入口**。

💡 这是"**让第二个传输复用第一套规则**"的标准动作：

| 原来在 `Require` 里 | 抽成 | 谁用 |
|---|---|---|
| `strings.Cut(header, " ")` + 大小写判断 | `bearer(value)` | HTTP、gRPC |
| `context.WithValue` + `logging.With` | `withUser(ctx, id)` | HTTP、gRPC |
| 读 header → 验 token → 放 ctx | `Require` / `UnaryInterceptor` | 各自一层 |

> `[6:31:02]` ... it takes the names of public services, the full method name looks like slash wallet dot v1, dot wallet service, slash get balance, authentication. Otherwise, the authorization metadata must hold exactly one bearer token,

**译文**：……它接受"公开服务"的名字。完整的 method 名形如 `/wallet.v1.WalletService/GetBalance`。否则，**authorization metadata 必须恰好装一个 bearer token**。

```go
func (v *Verifier) UnaryInterceptor(public ...string) grpc.UnaryServerInterceptor {
	return func(ctx context.Context, req any, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (any, error) {
		service, _, _ := strings.Cut(strings.TrimPrefix(info.FullMethod, "/"), "/")
		if slices.Contains(public, service) {
			return handler(ctx, req)
		}
		values := metadata.ValueFromIncomingContext(ctx, "authorization")
		if len(values) != 1 || bearer(values[0]) == "" {
			return nil, ErrMissingToken
		}
		...
	}
}
```

💡 注意 `public ...string` 是**白名单**，不是黑名单。所以默认是"每条 RPC 都要 token"（他原话：*auth is secure by default*）。这个方向很关键：

| 设计 | 新加一个 RPC 时 |
|---|---|
| 白名单公开（他选的） | **默认受保护**，忘了申请就 401 → 安全 |
| 黑名单豁免 | 默认公开，忘了加就**裸奔** → 事故 |

> `[6:31:48]` so Ofn's user id works in gRPC handler's too. Why does this live in Ofn and not in gRPCX? Because it's about tokens, not transport, and it can reach Ofn's private context key,

**译文**：于是 authn 的 `UserID` 在 gRPC handler 里也能用。**为什么这段住在 authn 而不是 grpcx？因为它关于 token，不关于传输**，而且它能访问 authn 的私有 context key。

💡 这是一条**依赖方向的判断**：`grpcx` 是传输层的工具箱，它不该知道"token 长什么样"；`authn` 知道，所以它提供拦截器，`main` 把它传进 `grpcx.NewServer`。**于是仍然只有一个地方往 context 里放 user。**

而 `public` 里唯一的名字是 health 服务：

> `[6:48:34]` test gRPC auth, no token unauthenticated, something that isn't a token unauthenticated, a valid token okay, and the health check with no token at all must say serving,

**译文**：测 gRPC 认证：没 token → UNAUTHENTICATED；不是 token 的东西 → UNAUTHENTICATED；合法 token → OK；**而完全没有 token 的 health check 必须回答 SERVING**。

💡 为什么 health 必须公开：**负载均衡器没有 token**。如果健康检查也要认证，LB 会认为所有实例都挂了，然后**把整个服务摘掉**——一次"安全加固"变成一次全站故障。测试里那句 "we didn't lock our load balancer out" 就是在防这个。

---

## 9. 服务层复用：门只做翻译

> `[6:32:30]` ... now the payoff of a decision from episode 5, the HTTP handler never contained business rules, it decodes JSON, calls the service, and encodes the answer. So the gRPC server is the same idea,

**译文**：……现在收 EP05 那个决定的回报：**HTTP handler 里从来没有业务规则**——它解 JSON、调 service、编答案。gRPC server 是同一个思路。

> `[6:33:16]` Each door only translates, and the number of changes to the service layer today is zero.

**译文**：**每扇门只做翻译**，而今天 service 层的改动行数是**零**。

💡 这是整集**最省钱的一段**。如果 EP05 把校验写在 handler 里，今天就要写第二份；两份规则一定会漂移，然后"REST 拒绝的请求 gRPC 能过"变成一个安全洞。**"门只翻译"不是架构洁癖，它是防止规则分叉的唯一办法。**

> `[6:34:32]` Over HTTP, a malformed id in the URL is a 404, because that URL doesn't exist.

**译文**：在 HTTP 上，URL 里一个畸形 id 是 **404**，因为那条 URL 不存在。

```go
// parseID：typed request 里的坏 id 是 InvalidArgument，不是 NotFound
func parseID(field, id string) (uuid.UUID, error) {
	wid, err := uuid.Parse(id)
	if err != nil {
		var v apperr.ValidationError
		v.Add(field, "must be a wallet ID")
		return uuid.Nil, v.Err()
	}
	return wid, nil
}
```

💡 这是一个**很细但很对**的区分：

| 传输 | 坏 id 的意思 | 正确的 code |
|---|---|---|
| HTTP `GET /wallets/42` | **这条 URL 不存在** | 404 |
| gRPC `GetBalance{wallet_id: "42"}` | **这个字段的值不合法** | `INVALID_ARGUMENT` + `field: wallet_id` |

**同一个 bug，在不同传输里的"正确表达"不同。** 因为 HTTP 的路由空间是 URL，而 gRPC 的请求是类型化的——字段名可以精确指出来，客户端能定位到具体哪个参数错了。

> `[6:35:02]` The gateway will use it in the next episode to check that a wallet belongs to the user who's asking.

**译文**：gateway 会在下一集用它来检查**一个 wallet 是否属于提问的那个用户**。

💡 这句话提前说明了这一集和下一集的分工：**这一集解决"你是谁"，下一集解决"你能不能看这个"。** `GetWallet` 这个 RPC 是专门为那个检查加的——它返回 `owner_id`，让 gateway 能比对。

💡 handler 里没有一行 `status.Error(...)`。这是好的分层：**handler 只返回领域错误，拦截器决定它长成什么 code。** 于是 `ToStatus` 可以被单测，handler 也可以被单测。

---

## 10. 幂等 + gRPC：同一个技巧，第二次

> `[6:36:08]` and our retry must never move money twice. Transfer key builds the key, which we write next, run runs the work once per key, inside the transaction that completes the key,

**译文**：而我们的重试**绝不能移动两次钱**。`transferKey` 造 key（下面写），`Run` 每个 key 只跑一次活，**在完成 key 的那个事务里**。

> `[6:37:02]` one code path means a replay can never look different from the original. Transfer key, the scope is the user from the access token, so two callers can collide on a key,

**译文**：**一条代码路径意味着重放永远不可能长得和原始回答不一样。** 至于 `transferKey`：作用域是 access token 里的用户，所以两个调用方**不可能**在 key 上撞车。

⚠️ 注意转录这里漏了 "can't"（原句是 "so two callers **can't** collide on a key"）：原意是"**两个调用方不会**在同一个 key 上撞车"（scope 隔离）。这正是 EP07 §12 那个洞的补丁——**scope 从 `"anonymous"` 变成了真实 user id**。

```go
stored, err := s.keys.Run(ctx, key, func(tx pgx.Tx) (idempotency.Response, error) {
	tr, err := s.svc.WithTx(tx).Transfer(ctx, req.GetFromWalletId(), req.GetToWalletId(), amount)
	if err != nil {
		return idempotency.Response{}, err
	}
	body, err := proto.Marshal(&walletv1.TransferResponse{...})
	// 存 protobuf 字节 + codes.OK 的数值（HTTP 那边存的是 201）
	return idempotency.Response{Status: int(codes.OK), Body: body}, err
})
...
resp := &walletv1.TransferResponse{}
if err := proto.Unmarshal(stored.Body, resp); err != nil { ... }
return resp, nil
```

> `[6:37:21]` ... then the fingerprint over the whole request encoded deterministically, so the same request always gives the same bytes,

**译文**：……然后指纹是对**整个请求**做的，用确定性编码，所以**同一个请求永远给出同样的字节**。

💡 三件事在这里对齐了：

| HTTP（EP07） | gRPC（EP09） |
|---|---|
| 指纹 = `sha256(method + path + canonical JSON)` | 指纹 = `sha256("gRPC" + FullMethod + deterministic proto)` |
| 响应存 `status code + JSON body` | 响应存 `codes.OK + proto bytes` |
| `Idempotent-Replayed: true` 头 | `idempotent-replayed: true` metadata |

> 💡 **`proto.MarshalOptions{Deterministic: true}` 是必需的**：protobuf 的 map 字段和未知字段顺序默认不保证稳定，同一份数据可能序列化出不同字节。**不定长的指纹 = 永远认为"请求变了" = 幂等失效。**

💡 还有一个漂亮的细节：**重放和首次都走 `proto.Unmarshal(stored.Body)`**，没有"首次直接用 `tr` 构造响应、重放才解码"的分叉。所以两者的字段、顺序、默认值**不可能不同**。EP07 里"逐字节一致"这件事，在这里靠"一条路径"实现。

---

## 11. deadline：整集的核心

先看没有 deadline 传播时会怎样。用户请求从 gateway 进来，gateway 调 wallet，wallet 跑一条查询；客户端 2 秒后放弃，而 wallet 不知道。

> `[6:41:50]` it keeps waiting on a row lock, holding a database connection, doing work for nobody, then the client retries, and now two requests do the same work, under load,

**译文**：它继续等一个行锁、**占着一条数据库连接、为一个已经不存在的人干活**；然后客户端重试，于是**两个请求做同样的活**——在负载下。

> `[6:42:07]` that's how a slow database turns into an outage, gRPC fixes this in the protocol, every call carries its deadline, into pgx, the query gets cancelled too, everything stops together,

**译文**：**一个慢数据库就是这样变成一次故障的**。gRPC 在协议里修好了这件事：每个调用带着自己的 deadline，一路传进 pgx，**查询也被取消，所有东西一起停**。

```
没有 deadline 传播：

gateway ──2s 放弃──✗
   │
   └──► wallet handler ──► pgx query ──► 等行锁 8s …… 白干 6 秒
                                              ▲
                       客户端已经重试 ─────────┘  两个请求做同一件事

有 deadline 传播：

gateway ──2s──► wallet（ctx 还剩 2s）──► pgx query
                                              │
                        2s 到：gRPC cancel ───┴──► pgx 取消查询，连接归还
```

> `[6:42:25]` it only works if you follow one rule, pass the context to everything, and never start from context dot background, on a request path, and every outgoing call needs a deadline,

**译文**：**只有遵守一条规则才有效：把 context 传给所有东西，永远不要在请求路径上从 `context.Background()` 开始**；而且**每一个出站调用都需要 deadline**。

> `[6:46:07]` because a child's context never outlives its parent, so a call made while handling a request never outlasts the request, and a call made with no deadline at all still gets one,

**译文**：因为**子 context 永远不会比父 context 活得更久**，所以处理请求时发起的调用永远不会超过那个请求；而一个**完全没有 deadline 的调用也仍然会拿到一个**。

💡 这两句合起来，就是这一集的题眼（他在结尾又重复了一次：*a request has one budget, and every hop spends from it*——转录里的 "every half" 是 hop）：

```go
func deadline(d time.Duration) grpc.UnaryClientInterceptor {
	return func(ctx context.Context, method string, req, reply any,
		cc *grpc.ClientConn, invoker grpc.UnaryInvoker, opts ...grpc.CallOption) error {
		ctx, cancel := context.WithTimeout(ctx, d)
		defer cancel()
		return invoker(ctx, method, req, reply, cc, opts...)
	}
}
```

💡 这段 8 行代码里有两个决定：

1. **`WithTimeout(ctx, d)` 不会延长父的 deadline**，因为 `context` 的规则是"取更早的那个"。所以这个 interceptor 是**兜底**，不是覆盖：上游给了 2 秒，就是 2 秒；上游没给，才用默认的 `d`。
2. **每个调用都有 deadline，包括"忘了设"的那些**。原话很重：*a forgotten deadline is how one slow dependency ties up every goroutine in a service*——一个没设超时的下游，会把你的 goroutine 全部占满，然后你的服务也挂了。**故障就这样沿着调用链爬上来。**

⚠️ 但 deadline 传播有一个**必须遵守的对称性**：既然 deadline 会一路传下去，那么**服务端就不该在 deadline 之后继续改状态**。这也是为什么 §10 的 `Transfer` 失败时 `idempotency` 会 release key —— 一次被 deadline 取消的转账，不能留下一个"永远 in progress"的 claim。

---

## 12. 客户端：只在重试安全的地方重试

客户端的行为写在 `serviceConfig` 里——gRPC 自己的 JSON 格式，按方法配置重试和负载均衡。第一条规则是**只重试那些"重试不可能有害"的 code**：

> `[6:43:40]` but only for unavailable, meaning the call never reached a working server, transfer is on the list too, and only because of the idempotency key, a gRPC retry sends exactly the same message,

**译文**：但只对 UNAVAILABLE 重试——意思是**这个调用根本没到达一台能工作的服务器**。`Transfer` 也在名单上，**仅仅因为幂等 key**：gRPC 的重试发送**完全相同的消息**。

> `[6:43:59]` with the same key, so it can't move money twice, it also retries aborted, a key still in progress, a method that moves money without a key, must never be on this list,

**译文**：带同一个 key，所以不可能移动两次钱。它也重试 ABORTED——**一个还在处理中的 key**。**一个动钱但没有 key 的方法，绝不能出现在这个名单上。**

> `[6:44:18]` that's the difference between a retry and a double charge, and retry fraud dealing, the safety net for all of it, every failure costs the client a token,

**译文**：**这就是"一次重试"和"一次双重扣款"的区别。** 还有 retry throttling——所有这一切的安全网：每次失败花掉客户端一个 token……

⚠️ "retry fraud dealing" 是 `retry throttling`。

```json
{
  "loadBalancingConfig": [{"round_robin": {}}],
  "methodConfig": [{
    "name": [{"service": "wallet.v1.WalletService", "method": "GetWallet"},
             {"service": "wallet.v1.WalletService", "method": "GetBalance"}],
    "retryPolicy": {"maxAttempts": 3, "initialBackoff": "0.1s", "maxBackoff": "1s",
                    "backoffMultiplier": 2, "retryableStatusCodes": ["UNAVAILABLE"]}
  }, {
    "name": [{"service": "wallet.v1.WalletService", "method": "Transfer"}],
    "retryPolicy": {"maxAttempts": 3, "initialBackoff": "0.2s", "maxBackoff": "2s",
                    "backoffMultiplier": 2, "retryableStatusCodes": ["UNAVAILABLE", "ABORTED"]}
  }],
  "retryThrottling": {"maxTokens": 10, "tokenRatio": 0.1}
}
```

| 方法 | 可重试的 code | 为什么安全 |
|---|---|---|
| `GetWallet` / `GetBalance` | `UNAVAILABLE` | **读**，重试任意次都无害 |
| `Transfer` | `UNAVAILABLE` | 消息**没到**服务端，钱没动 |
| `Transfer` | `ABORTED` | 第一个请求**还在跑**，重试会拿到 409/重放 |
| 任何动钱但**没 key** 的方法 | —— | **永远不重试** |

💡 `retryThrottling` 是**客户端侧的熔断**，而且它的存在理由很硬：**重试是放大器**。下游挂了 → 每个调用重试 3 次 → 下游收到 3 倍流量 → 更久才能恢复。这和 EP06 的 jitter、EP13 的 backoff 是同一族手段：**给"重试"本身设预算。**

> `[6:44:56]` the client embeds the generated client, so call us get every RPC with their real types, one client per process is the rule, it holds a single HTTP2 connection per wallet instance,

**译文**：客户端内嵌生成的 client，所以调用方拿到每个 RPC 和它们的真实类型。**一个进程一个 client 是规则**：它对每个 wallet 实例持有一条 HTTP/2 连接。

💡 "一个进程一个 client"不是风格建议，是**连接复用**：`grpc.NewClient` 内部维护 subconn 池，`round_robin` 在池上分发。**每个请求建一个 client = 每个请求一次 TCP + HTTP/2 握手**，而且 `round_robin` 也失去意义（每次都重新解析、重新连）。

💡 三个关于启动顺序的性质，值得单独记：

| 性质 | 好处 |
|---|---|
| `NewClient` 是懒的，第一次调用才连 | **wallet 不在线时，调用方也能启动**——不用在 main 里写"等 wallet 起来"的重试循环 |
| 自动重连 | 部署、扩缩容、滚动重启都**不需要调用方做任何事** |
| `opts ...grpc.DialOption` 放最后 | 测试可以换成 `bufconn` 的 dialer（§14），生产不变 |

⚠️ 相反，**deadline 是必须的**：懒连接意味着"连不上"不会在启动时报错，只会在第一次调用时变成 `UNAVAILABLE`。**没有 deadline 的话，这个等待可能是无限的。**

---

## 13. 一个进程，两个门，一套关闭顺序

`cmd/wallet/main.go` 里，gRPC server 就在 HTTP server 下面，中间隔了不到 20 行：

```go
public := healthpb.Health_ServiceDesc.ServiceName
grpcSrv := grpcx.NewServer(logger, verifier.UnaryInterceptor(public))
walletv1.RegisterWalletServiceServer(grpcSrv, wallet.NewGRPCServer(svc, keys))
healthSrv := health.NewServer()
healthpb.RegisterHealthServer(grpcSrv, healthSrv)
if cfg.Env == "development" {
	reflection.Register(grpcSrv)
}

lis, err := net.Listen("tcp", cfg.GRPCAddr)   // ← 在 goroutine 外面
if err != nil {
	logger.Error("grpc listen", "err", err)
	os.Exit(1)
}
go func() {
	if err := grpcSrv.Serve(lis); err != nil { ... }
}()
```

> `[6:40:20]` ... we listen first outside the groutine, so a port that's taken stops the service at startup with a clear error, then serve in its own groutine,

**译文**：……我们**先在 goroutine 外面 listen**，这样端口被占用时服务会在启动阶段带着一个清晰的错误停下来；然后在自己的 goroutine 里 serve。

💡 这是"**启动期的错误要在启动期失败**"的一个具体写法。如果 `net.Listen` 在 goroutine 里，端口冲突就变成一条后台日志 + 一个看似健康的进程——**K8s 会认为它起来了，然后所有请求 502。** 同理 `Serve` 的错误在 goroutine 里也不该被忽略：serve 只在 server 停止后返回，所以那里的 error **真的是故障**。

> `[6:40:56]` so load balancer stops sending new calls, then both servers drain at the same time, under one deadline, with go 125's weight group go, save, the mech file,

**译文**：……于是负载均衡器停止发送新调用；然后**两个 server 在同一个 deadline 下同时 drain**，用 Go 1.25 的 `WaitGroup.Go`。保存，改 Makefile。

```go
healthSrv.Shutdown()                         // ① 先让健康检查失败
var wg sync.WaitGroup
wg.Go(func() { srv.Shutdown(shutdownCtx) })  // ② HTTP drain
wg.Go(func() { grpcx.Shutdown(shutdownCtx, grpcSrv) }) // ③ gRPC drain
wg.Wait()
pool.Close()                                 // ④ 数据库最后关
```

> `[6:38:19]` ... it needs one more gRPCx helper, shutdown, gRPC's graceful stop waits for every running call to finish, but it takes no deadline,

**译文**：……它还需要一个 grpcx 的 helper：`Shutdown`。gRPC 的 graceful stop 会等每个正在跑的调用结束，**但它不接受 deadline**。

```go
func Shutdown(ctx context.Context, s *grpc.Server) {
	done := make(chan struct{})
	go func() { s.GracefulStop(); close(done) }()
	select {
	case <-done:
	case <-ctx.Done():
		s.Stop()
	}
}
```

💡 为什么不直接用 `GracefulStop()`：**它是一个没有上限的等待**。一个卡在数据库上的调用能让部署永远不完成，然后 K8s 在 30 秒后 SIGKILL——**结果和直接 `Stop()` 一样，只是多等了 30 秒，还多了一堆"优雅关闭超时"的日志**。包一层之后：**优雅有上限，超了就硬停。**

| 顺序 | 动作 | 为什么在这个位置 |
|---|---|---|
| 1 | `healthSrv.Shutdown()` → NOT_SERVING | **先让 LB 停止转发**，否则新请求会进来然后被 drain 拒绝 |
| 2 | HTTP `Shutdown(ctx)` | 停止接受新连接，等手上的请求 |
| 3 | gRPC `GracefulStop`（带 deadline） | 同上，但需要自己加 deadline |
| 4 | `pool.Close()` | **最后**：还在收尾的请求仍然需要数据库 |

💡 注意这里"两个门"的真实好处：**同一份 service、同一个连接池、同一套日志，但两个端口**。于是 gateway 的 REST 流量和内部 gRPC 流量可以有不同的防火墙规则、不同的 LB、不同的限流——**而不需要拆成两个服务**。

---

## 14. 测试：bufconn 不是 mock

> `[6:50:26]` these aren't mocks, the bytes go through gRPC's real http to transport, the real interceptors and the real service just not through the kernels network stack, you can see the off interceptor refusing the token that wasn't one,

**译文**：**这些不是 mock**：字节走的是 gRPC 真实的 HTTP/2 传输、真实的拦截器、真实的 service——**只是不经过内核的网络栈**。你能看到 auth 拦截器拒绝那个不是 token 的东西。

```go
srv := grpcx.NewServer(slog.New(slog.DiscardHandler),
	authn.NewVerifier(pub).UnaryInterceptor(healthpb.Health_ServiceDesc.ServiceName))
walletv1.RegisterWalletServiceServer(srv, wallet.NewGRPCServer(svc, idempotency.NewStore(pool, nil)))
lis := bufconn.Listen(1 << 20)
go srv.Serve(lis)
t.Cleanup(srv.Stop)

dial := grpc.WithContextDialer(func(ctx context.Context, _ string) (net.Conn, error) {
	return lis.DialContext(ctx)
})
client, err := walletclient.New("passthrough:///bufconn", 5*time.Second, dial)
```

💡 `bufconn` 是一个**内存里的 `net.Listener`**，只替换了"网络"这一层。所以测试里跑的是：

| 组件 | 测试里 |
|---|---|
| gRPC 编解码、HTTP/2 帧 | **真的** |
| 拦截器链（request id / log / recover / errors / auth） | **真的** |
| service 层、Postgres 事务、行锁 | **真的** |
| `net.Listen` / TCP / 内核 | **换成内存 pipe** |

> `[6:50:48]` and the whole suite under the race detector, the gRPC server runs every call on its own go routine, so if our interceptor shared anything by accident, this is where we'd find out,

**译文**：整套测试在 race detector 下跑。**gRPC server 每个调用都在自己的 goroutine 上**，所以如果我们的拦截器不小心共享了什么，这里就会发现。

💡 两个测试上的决定值得抄：

1. **借 auth 的 signer 签 token**，而不是伪造一个。原话：*fine in a test, and the wallet itself never imports auth*——**依赖方向是 `wallet_test` 依赖 `auth`，不是 `wallet` 依赖 `auth`**。生产里 wallet 只认公钥，连 auth 的包都不 import。
2. **`expect(t, name, err, code, detail)` 检查 details**，不只是 code。因为 `insufficient_funds` 这个 reason 是**调用方要 branch 的东西**——只测 code 等于没测契约里最重要的那一半。

测试跑起来是**十分之一秒**（`[6:50:10]`），因为没有任何真实端口、没有任何 sleep。**"真实的组件 + 假的网络"比"假的组件 + 真实的网络"既快又可信。**

---

## 15. 现场演示：反射、金额字符串、幂等、以及那个 2 秒

### grpcurl 通过 reflection 发现 API

demo 里没有 proto 文件，也没有文档站，只有反射：

```bash
$ grpcurl -plaintext localhost:9081 list
grpc.health.v1.Health
grpc.reflection.v1.ServerReflection
grpc.reflection.v1alpha.ServerReflection
wallet.v1.WalletService

$ grpcurl -plaintext localhost:9081 describe wallet.v1.WalletService
$ grpcurl -plaintext localhost:9081 describe wallet.v1.TransferRequest
```

`describe` 直接从**服务器**上读出 `TransferRequest` 的字段编号和类型。**工具问服务器，而不是问一个可能过期的文件。**

💡 代价也在同一段里说了：reflection *hands out your whole schema*，所以生产关掉。**"方便"和"信息泄露"在这里是同义词，区别只在环境。** 开发环境里它是省掉一份文档的捷径，生产环境里它是一份免费送给扫描器的 API 清单。

### 两个 JSON 细节：camelCase 和 int64 是字符串

> `[6:53:25]` notice two things about gRPC call's JSON, the field names are in camera case, which is protobuf's JSON mapping, and amount minor is a string, because JSON numbers in JavaScript can't hold every int 64,

**译文**：注意 grpcurl 的 JSON 有两件事：字段名是 **camelCase**，这是 protobuf 的 JSON 映射；而 `amountMinor` 是一个**字符串**，因为 JavaScript 的 JSON 数字装不下所有 int64。

💡 `int64` 在 proto3 的 JSON 映射里是 **string**。这不是 grpcurl 的怪癖，是规范：`Number.MAX_SAFE_INTEGER` 是 2^53-1，而 int64 能到 2^63-1。**如果金额被当成 JSON number 解析，超过 9 千万亿分（约 90 万亿元）就会静默丢精度。** 对支付系统来说，"不会发生的数字"正是最该防的数字。

### 幂等：一次重放

他先做一笔 \$15 的转账，带幂等 key `order-1001`，看到 transaction id 和两个钱包。然后"假装 billing 服务没收到这个响应"，用**完全相同的请求**重试，只是换了一个 request id：

```bash
$ grpcurl -plaintext -H 'authorization: Bearer <token>' \
    -H 'x-request-id: retry-from-billing' \
    -d '{"idempotencyKey":"order-1001", ...}' localhost:9081 wallet.v1.WalletService/Transfer
```

只打印响应头，会看到两行：

```
idempotent-replayed: true
x-request-id: retry-from-billing
```

💡 "一毫秒"就是"这是重放"的证据：**没有转账、没有行锁、没有写库**，只是从幂等表里读回一段 protobuf。日志里 `idempotent-replayed` + 同一个 request id + 一毫秒，三件事互相印证。原文里他说，这正是 EP12 transfer 服务重试 saga 的某一步时会发生的那段对话。

### deadline：2 秒，不是 8 秒

> `[6:56:06]` a transfer locks both wallets, so it has to wait, deadline exceeded, after 2 seconds, and not after 8, and in the wallet's log, the transfer ended after 2 seconds as well,

**译文**：一笔转账会锁住两个钱包，所以它必须等。**DEADLINE_EXCEEDED，2 秒后，不是 8 秒后**；而在 wallet 的日志里，这笔转账也在 2 秒后结束了。

> `[6:56:25]` the deadline travelled with the call, when it passed, gRPC cancelled the handlers context, and pgx cancelled the query that was waiting for the lock, the wallet didn't wait 6 more seconds for a caller who was gone,

**译文**：**deadline 跟着调用一起旅行了。** 它到期时，gRPC 取消了 handler 的 context，pgx 取消了那条正在等锁的查询——**wallet 没有为一个已经离开的调用方再等 6 秒**。

💡 这个演示的装置值得复述，因为它把"没有 deadline 会怎样"变得可测量：

```
终端 4：psql  BEGIN; SELECT ... FROM wallets WHERE ... FOR UPDATE;  然后 sleep 8 秒
终端 1：grpcurl --max-time 2 转账
结果：  客户端 2 秒超时；服务端日志 2 秒结束；pgx 的 query 被 cancel
```

如果没有传播：客户端 2 秒走人，wallet **继续等 6 秒**，占着一条连接和一个事务；客户端重试，**再开一条**。在负载下，这就是 EP06 里说的"慢数据库变成故障"的起点。

> `[6:56:47]` and because that attempt failed, the idempotency store released the key, the lock is gone by now, so the caller retries with the same key, order 1002, and it goes through,

**译文**：因为那次尝试失败了，**幂等存储释放了那个 key**；锁现在已经没了，于是调用方用同样的 key 重试——order 1002——**它通过了**。

💡 这是 EP07 `release` 的现场验证：**超时不是"烧掉 key"，因为什么都没发生。** 如果那次失败把 key 标记成 completed（或一直 in progress），调用方就只能换 key，而那意味着**一个原本可以安全重试的请求，变成了一次新的、可能重复的转账。**

---

## 16. buf breaking：一个"无害"的重命名

> `[6:58:30]` same number, same type, so the binary encoding doesn't even change, harmless, buff breaking compares the contract with the last commit, two breaking changes, the field's name, which every caller's generated code uses,

**译文**：同样的编号、同样的类型，**所以二进制编码甚至不会变——看起来无害**。buf breaking 把契约和上一次提交比较：两个破坏性改动——**字段名，每个调用方的生成代码都在用它**……

> `[6:58:49]` and its JSON name, which gRPC call, and every JSON client use, in CI, this check runs against the main branch on every pull request, and stops the change before it ships,

**译文**：……**以及它的 JSON 名**，grpcurl 和每个 JSON 客户端都在用。在 CI 里，这个检查对 main 分支跑，每个 pull request 都跑，**在改动发布之前拦住它**。

💡 这个演示是整集的收尾论证。把 `amount_minor` 改名成 `amount_cents`：

| 层面 | 会不会坏 |
|---|---|
| 二进制线格式 | **不变**（编号 1，int64） |
| Go 生成代码 | **坏**：`GetAmountMinor()` 没了 |
| JSON（grpcurl / 网关） | **坏**：`amountMinor` → `amountCents` |
| 老客户端连新服务端 | 二进制层面能跑，但**源码编不过** |

**所以"兼容"有三个层面，而人们说的"兼容"通常只指第一个。** 二进制兼容不代表 API 兼容——这正是 buf 的 `breaking: FILE` 规则要抓的东西。

💡 反过来也值得注意：**加一个字段时 buf breaking 一声不吭。** 这就是"规则只在真的破坏时才说话"——如果一个检查对无害改动也报警，人们就会开始忽略它。

---

## 17. 这一集留下的洞

他自己没列清单，但从代码里能数出来：

| 洞 | 现在的状态 | 什么时候补 |
|---|---|---|
| **明文 gRPC** | `insecure.NewCredentials()` | EP21 mTLS |
| **没有授权**（只有认证） | 任何有效 token 能读任何 wallet | EP10 gateway（"这个 wallet 是不是你的"） |
| **reflection 只在 dev** | `if cfg.Env == "development"` | 就这样，生产用 proto 文件 |
| **调用方只有测试** | `walletclient` 还没有生产用户 | EP10 gateway 是第一个 |
| **没有服务端限流** | 只有客户端 `retryThrottling` | EP10（token bucket in Redis） |
| **gRPC 端口暴露范围** | 靠 compose 网络 | EP23 K8s NetworkPolicy |
| **proto 多版本共存未演练** | 只有 v1 | 需要时（也是"演练过才算会"） |

⚠️ 两个值得单独强调：

1. **认证 ≠ 授权。** 这一集让"每个 RPC 都知道是谁在调用"，但 `GetBalance(wallet_id)` 不检查这个 wallet 是不是**调用者**的。**任何拿到合法 token 的服务都能读任何人的余额。** 这不是 bug——是必须在 gateway/服务层补的下一步，而 §9 那句 "check that a wallet belongs to the user who's asking" 就是它。
2. **明文只在内网成立。** 和 EP13 的 `/internal` 一样，这是**明确标注的技术债**。区别是：gRPC 端口一旦被暴露到集群外，任何能连上的人都能伪装成任何服务——因为没有任何东西证明"你是 wallet"。

💡 还有一个设计上的不对称，值得记在你的架构文档里：**HTTP 门有 gateway 挡在前面，gRPC 门没有。** 所以 gRPC 侧的安全必须**默认拒绝**（§8 的白名单），而不是"等 gateway 来保护"。

---

## 18. 一页总结

### 本集建立的六条规则

| # | 规则 | 为什么 |
|---|---|---|
| 1 | **契约是 proto，生成代码进 git** | 编译器和 review 一起守契约；没装 buf 也能构建 |
| 2 | **service 层是唯一的规则所在地** | 两个门只翻译；规则不会分叉 |
| 3 | **错误码是 API，message 不是** | 客户端只凭 code 决定重试 |
| 4 | **拦截器顺序 = 设计** | request id 最外层、log 在 recover 外、errors 在内 |
| 5 | **deadline 是协议的，不是约定的** | 一路传到 pgx，取消等锁的查询 |
| 6 | **只在重试安全的地方重试** | `UNAVAILABLE` 安全；动钱没 key 永不重试 |

### 两个"不变量"的对照

```
EP07 幂等：  同一个 key 的两次请求 → 只生效一次
EP09 超时：  一个请求只有一份预算 → 每一跳都从里面花
```

> 这两个东西在 §15 的演示里合流了：**一次被 deadline 取消的转账，通过 `release` 把 key 还了回去，于是重试是安全的。** 如果 EP07 的 release 写错了，EP09 的这个演示就会变成"超时后永远转不了账"。

### 值得背下来的两句

> `[6:44:18]` **"that's the difference between a retry and a double charge."**
> **译文**：这就是"一次重试"和"一次双重扣款"的区别。

> `[7:00:34]` **"a request has one budget, and every half spends from it."**
> **译文**：一个请求只有一份预算，每一跳都从里面花。（"half" 是转录听错的 "hop"。）

### 与前后集的关系

```
EP08  auth     : 我们知道是谁在调用
EP09  gRPC     : 服务之间能说话，而且带着同一个 deadline 和 request id
EP10  gateway  : 外面的人终于能进来——走 REST，内部走今天这个 client
```

**EP09 没有改变任何业务规则**——它改变的是"规则被谁执行、错误长什么样、超时怎么传播"。

---

## 19. 自测题

1. 为什么"public API 用 gRPC"通常是个坏主意？说出两个具体原因。
2. `buf.gen.yaml` 里 `clean: true` 和 `managed.enabled` 各防的是哪种坏结果？
3. proto3 里"零和缺失一样"对哪些字段成立、对哪些不成立？`TransferRequest.amount` 是哪一种？
4. 为什么 `GetBalance` 不该直接 `returns (Money)`？这和"给 message 加字段"有什么关系？
5. `UnimplementedWalletServiceServer` 的存在，让"proto 加一个 RPC"变成了什么？代价是什么？
6. `INVALID_ARGUMENT` 和 `FAILED_PRECONDITION` 的界线是什么？用一句话说清。
7. 为什么 `ErrKeyReused` 和 `ErrInProgress` 要映射成不同的 code？这直接影响了客户端的哪个配置？
8. 拦截器链为什么把 `Log` 放在 `Recover` 外面、`Errors` 放在 `authn` 外面？
9. 为什么 request id 的 context key 要保持私有？私有之后 gRPC 复用只需要加什么？
10. 一个动钱的方法没有幂等 key，却出现在 `retryableStatusCodes` 里，会发生什么？
11. `deadline` interceptor 用 `WithTimeout(ctx, d)`，为什么它不会**延长**上游给的 deadline？
12. 优雅关闭为什么必须先 `healthSrv.Shutdown()`？如果顺序反过来会怎样？
13. `bufconn` 替换了哪一层？为什么这比 mock 掉 service 更有价值？
14. 为什么把 `amount_minor` 改名成 `amount_cents` 是 breaking，尽管二进制完全不变？

---

## 20. 下一集

> `[7:00:53]` our services can talk now, but nobody outside can reach them properly yet, next time we build the API gateway, one front door that routes requests, verifies tokens at the edge,
> `[7:01:11]` rate limits with a token bucket in Redis, and all scores and timeouts, and calls the wallet over gRPC with the client we wrote today,

**译文**：我们的服务现在能互相说话了，但外面的人还不能好好地够到它们。下一次我们建 API gateway——**一扇前门**，路由请求、在边缘验证 token；用 Redis 里的 token bucket 做限流，还有……和超时；并且**用我们今天写的 client 通过 gRPC 调用 wallet**。

⚠️ "all scores and timeouts" 听着像 "circuit breakers and timeouts"（熔断与超时），但这句转录用词不可靠，按大意读。

💡 EP10 会同时用上这一集的两个产物：**gateway 是 `walletclient` 的第一个生产用户**，也是**第一个需要在 HTTP 和 gRPC 之间搬运 deadline / request id 的地方**。如果今天的传播做对了，gateway 只需要"接住 HTTP 的 deadline，用同一个 ctx 去调 gRPC"——**不需要写任何新的超时逻辑**。

> 这也是为什么这一集值得 52 分钟：**它没有加功能，它加的是"请求的身份"（谁）、"请求的预算"（多久）、"请求的因果"（哪个 id）。** 后面所有服务都靠这三样东西协作。
