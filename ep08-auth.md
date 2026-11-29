# EP08 讲义：The Auth Service（第一个"谁在调用"的答案）

- **视频** `5:15:08 – 6:08:47`（53 分）｜分支 `ep08` ｜ diff：`+1478 / -12`（28 个文件）
- **转录** `media/ep08.txt`（191 句，5,987 词）
- 时间戳是视频绝对时间

一句话：**上一集说"每个 caller 都是 anonymous"，这一集建一个服务，让 caller 第一次有名字——顺便把密码、令牌、轮换这三件最容易做错的事一次做对。**

> 这是全课程第一个**新服务**，也是第一次出现"**一个决定同时是安全决定和性能决定**"。
>
> 而且它有一个罕见的性质：**这一集的代码里几乎没有新架构**。`config`、`logging`、`httpx`、`postgres`、`apperr` 全部是 EP04 以来长出来的平台层，`main.go` 是 `cmd/wallet/main.go` 复制过来改中间一段。作者自己说得很直白：真正写的是 auth 的业务逻辑。

```
git diff --stat upstream/ep07 upstream/ep08 | tail -3
 28 files changed, 1478 insertions(+), 12 deletions(-)
```

💡 那个 `-12` 里，有 8 行是 `go.mod`/`go.sum` 的依赖调整，剩下 4 行是 `Makefile` 和 `sqlc.yaml` 的原地修改。**没有任何一行是"改错的旧代码"。** 和 EP13 一样，这是一个纯增量的集——因为它建的是一个**不在钱那条线上**的服务。

---

## 0. 上一集留下的洞

> `[5:15:22]` But I ended with an uncomfortable truth, **every caller is anonymous, and anyone can move anyone's money.**

**译文**：但我留下了一个让人不舒服的真相：**每个调用方都是匿名的，而任何人都能动任何人的钱。**

> `[5:15:29]` Today we fixed the **first half** of that, we built our second service, the off-service, user's passwords hash the right way, short-lived access tokens, and refresh tokens that catch a fifth.

**译文**：今天我们修掉它的**前半部分**：我们建第二个服务 auth，密码用正确的方式哈希，短命的访问令牌，以及能抓住小偷的 refresh token。

⚠️ 转录把 `auth` 全听成了 `off`（"off-service"、"off database"、"off end"）。这不是笔误，是 whisper 对 `auth` 这个词的系统性误听。**下面所有 `off` 都读作 `auth`，`off-end` 读作 `authn`，`off db` 读作 `authdb`。** 同理还有一批词，我列在这张表里，省得每次都要停下来想：

| 转录里的样子 | 实际是 | 出现处 |
|---|---|---|
| `off` / `off-service` / `off db` | `auth` / auth 服务 / `authdb` | 全集 |
| `off end` / `off n` / `off-end` | `authn`（authentication 包） | `[5:34:53]` 起 |
| `sit text` | `citext` | `[5:19:04]` |
| `shr 256` / `she 256` / `sahe256` | SHA-256 | `[5:24:01]` |
| `825519` / `ed25.519` / `add 25.5.19` | Ed25519 | `[5:31:35]` |
| `arg none` | `alg: none` | `[5:32:08]` |
| `fifth` | thief（小偷） | `[5:47:15]` 起 |
| `color` | caller | `[5:56:58]` |
| `BOT` / `a Linux` | bottleneck（瓶颈） | `[5:17:52]` |
| `keeper` | key pair（密钥对） | `[5:57:49]` |
| `thou art` / `art` | logout | `[5:49:56]` |
| `the crypt` | bcrypt | `[5:24:17]` |
| `wasps` | OWASP | `[5:24:50]` |
| `apahr` / `apair` / `epa` | `apperr` | `[5:42:11]` |
| `differ` / `sub` | `defer` | `[5:48:22]` |
| `t.helper` | `t.Helper` | `[5:58:28]` |
| `mech file` / `git studies` | Makefile / `git status` | `[6:06:15]` |
| `product contracts managed with buff` | protobuf（EP09 预告） | `[6:08:16]` |

💡 这张表值得留着：**这是一个技术转录的典型失真谱**——专有名词（citext、Ed25519、argon2id）几乎必错，而普通英文（"the private key never leaves the service"）几乎全对。所以读转录的正确姿势是：**语义信它，名词查代码。**

---

## 1. 设计先行：两个令牌，互为反面

这一集罕见地**先讲设计再写代码**。理由是：认证的每一个选择都是**权衡**，而权衡不能边写边想。

> `[5:16:40]` **before any code the design**, after a login a client gets **two tokens and their opposites**, the access token is a JWT, a set of claims, like the user's id,

**译文**：**在写任何代码之前先说设计**。登录之后客户端拿到**两个令牌，而它们互为反面**。access token 是一个 JWT，一组 claim，比如用户 id。

> `[5:16:53]` signed by us, **anyone can read it, nobody can change it**, the refresh token is **just 32 random bytes**, the access token leaves 15 minutes, the refresh token leaves 30 days,

**译文**：由我们签名，**任何人都能读它，但没人能改它**。refresh token **只是 32 个随机字节**。access token 活 15 分钟，refresh token 活 30 天。

💡 "**anyone can read it, nobody can change it**" —— 一句话定义了 JWT 的安全模型。JWT **不是加密，是签名**。所以 claim 里放用户 id、过期时间、令牌 id 都行，放密码、放内部权限表就完蛋。

> `[5:17:22]` a service checks an access token by **verifying its signature locally**, without a database or a network call, a refresh token is **checked against the off database**, and thus the tradeoff,

**译文**：一个服务检查 access token 的方式是**在本地验证签名**，不需要数据库、不需要网络调用；而 refresh token 是**拿到 auth 的数据库里查的**。于是就有了这个权衡。

### 一张表看清"互为反面"

| | access token | refresh token |
|---|---|---|
| 形式 | JWT（签名，不加密） | 32 字节随机串，不透明 |
| 有效期 | **15 分钟** | **30 天**，每次使用都续 |
| 谁验证 | **任何服务，本地验签** | 只有 auth 服务，查数据库 |
| 需要网络？ | ❌ | ✅ |
| 能撤销吗 | **不能**（到期才算） | **能，立刻** |
| 发给谁 | 每个服务的每个请求 | **只发给 auth 服务** |
| 数据库压力 | 0 | 每用户每 15 分钟 1 次 |

> `[5:17:36]` an access token can be taken back, it's valid until it expires, a refresh token can be revoked at once, so **why not one long-lived JWT, because a stolen one would work for a month**,

**译文**：access token 收不回来，它一直有效到过期；refresh token 可以立刻撤销。那**为什么不用一个长效 JWT？因为一个被偷的 JWT 能用一个月。**

⚠️ 这句转录漏了一个否定词：原文意思是"access token **不能**被收回"（`can't be taken back`），代码注释写得很清楚：`Nothing can take an access token back before it expires.`。**这是本集最重要的一条性质**，别被转录带反了。

> `[5:17:52]` and nothing could stop it, and **why not classic sessions in a database**, because then every request, on every service would first ask the off service, and **it would become the BOT,**

**译文**：而且没什么能阻止它。那**为什么不用经典的数据库 session？** 因为那样每个请求、每个服务都要先去问 auth 服务，**它就会变成瓶颈**。

> `[5:18:06]` **a Linux of the whole system**, with both, **the hot path checks a signature**, and the database only sees one refresh per user, every 15 minutes, here's the project,

**译文**：**整个系统的瓶颈**。两个都用上之后，**热路径只验一个签名**，而数据库每用户每 15 分钟才见一次 refresh。

💡 这两句是**全集的结构性论证**，值得单独画出来：

```
只用长效 JWT：     安全性 = 令牌寿命       → 被偷一次，坏一个月
只用 DB session：  每个请求 → 查库         → auth 成为全系统单点
两个都用：         热路径 = 验签（0 IO）    → 库只承担 1/15min 的刷新
                   撤销 = 删 refresh 家族
```

**"两个令牌"不是为了多一个概念，而是为了把"验证"和"撤销"这两件互相冲突的事分开。** 凡是既要快又要能撤销的系统，最后都会走到这个结构上（OAuth2 只是给它起了名字）。

---

## 2. 新服务、新库，以及 `citext` 这个便宜的选择

> `[5:18:34]` the init script from episode 2, **creates one per service, each service owns its data, and no other service may read its tables**, and the make file has had a service variable since episode 2,

**译文**：EP02 的初始化脚本**给每个服务建一个库，每个服务拥有自己的数据，别的服务不许读它的表**。而 Makefile 从 EP02 起就有一个 `service` 变量。

💡 这是 EP02 埋的伏笔第一次被用上：`make migrate new service=auth name=users` 直接就在 `db/auth/migrations/` 下建目录。**平台层的价值不在"少写代码"，在于"下一个服务不需要重新发明一遍约定"。**

> `[5:19:04]` **sit text, case insensitive text**, emails aren't case sensitive in practice, so **a list with a capital A must be the same account**, and the unique constraint has to know it,

**译文**：**citext，大小写不敏感的文本**。邮箱在实践中不分大小写，所以 **`Alice` 带一个大写 A 必须是同一个账户**，而唯一约束必须知道这件事。

> `[5:19:18]` the alternative is **a unique index on lower of email**, but then **every query must remember to lower case 2**, with sit text, the column type does it for us,

**译文**：替代方案是**在 `lower(email)` 上建唯一索引**，但那样**每个查询都得记着转小写**。用 citext，列类型替我们做了。

💡 这个选择的真正价值在**失败模式**上：

| 方案 | 忘记转小写时会发生什么 |
|---|---|
| `lower(email)` 唯一索引 | `GetUserByEmail('Alice@…')` **查不到人** → 登录失败，但注册又说邮箱已占用 |
| `citext` 列 | 不可能忘记，**类型自带语义** |

**把一条"必须记住的规则"变成一个"无法违反的类型"**，这是这一集反复出现的模式（后面 PHC 字符串、`no json tags`、TTL 校验都是同一个思路）。

```sql
-- db/auth/migrations/000001_users.up.sql
CREATE EXTENSION IF NOT EXISTS citext;

CREATE TABLE users (
    id            uuid        PRIMARY KEY DEFAULT gen_random_uuid(),
    email         citext      NOT NULL UNIQUE CHECK (length(email) <= 254),
    password_hash text        NOT NULL,
    created_at    timestamptz NOT NULL DEFAULT now()
);
```

💡 `254` 不是随便取的：RFC 5321 的 path 上限。**而且它是数据库约束，不是应用校验**——应用校验可以绕过（比如直接改库、或者未来的另一个写入口），CHECK 不能。

**为什么 uuid 由 Postgres 生成而不是应用生成？** 因为 `gen_random_uuid()` 在 `INSERT` 那一刻求值，**不需要一次往返**，也不用担心应用服务器的随机源。这和 EP05 用 `RETURNING *` 拿回整行是同一个顺手：**让数据库把它唯一擅长的部分做完。**

---

## 3. `refresh_tokens`：三列决定这一集的安全

> `[5:20:16]` only its **sha-256**, **if this table ever leaks, from a backup or a bad query, it contains no working tokens**, it's unique, which also gives us the index we look tokens up by,

**译文**：只存它的 **SHA-256**。**如果这张表泄露了——从备份、或者一次错误的查询——它里面没有任何能用的令牌。** 它还是唯一的，这顺便给了我们按它查令牌的索引。

💡 **"令牌和密码用不同的哈希"** 是这一集最容易被抄错的地方。作者专门解释了：

> `[5:45:34]` a refresh token is **32 random bytes**, base 64, urls save, and hash token is sahe256, **why not argon2 here too, a password is guessable, a human chose it,**

**译文**：refresh token 是 **32 个随机字节**，base64url 编码；`hashToken` 用 SHA-256。**这里为什么不用 argon2？因为密码是可猜的——那是人选的。**

> `[5:45:51]` **256 random bits aren't**, so a first hash is enough, and **it lets us look the token up by its hash, with an index**, save, back in service.go,

**译文**：**而 256 个随机位不可猜**，所以一次哈希就够了。而且**它让我们能按哈希查令牌，走索引**。

| | 密码 | refresh token |
|---|---|---|
| 熵 | 低（人选，`Password1!`） | **256 位真随机** |
| 攻击方式 | 字典 / 暴力 | 只能穷举 2²⁵⁶ |
| 该用什么 | **慢哈希**（argon2id，~50ms） | 快哈希（SHA-256） |
| 能按哈希查吗 | 不能（每次 salt 不同） | **能，而且是主查询路径** |

💡 关键在最后一行：**argon2 带随机 salt，所以同一个密码两次哈希结果不同——你就没法用哈希做查询条件。** refresh token 必须"给一个串，查一行"，所以它只能用**确定性哈希**。这不是为了快，是为了**可查**。

```sql
-- db/auth/migrations/000002_refresh_tokens.up.sql
CREATE TABLE refresh_tokens (
    id         uuid        PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id    uuid        NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    token_hash bytea       NOT NULL UNIQUE,
    family_id  uuid        NOT NULL,
    parent_id  uuid        REFERENCES refresh_tokens (id) ON DELETE CASCADE,
    rotated_at timestamptz,
    revoked_at timestamptz,
    expires_at timestamptz NOT NULL,
    created_at timestamptz NOT NULL DEFAULT now()
);
```

> `[5:21:10]` and **because PostgreSQL doesn't index foreign keys by itself**, so deleting a user would otherwise scan the whole table, save, the down migration, and then make migrate up,

**译文**：而且**因为 PostgreSQL 不会自动给外键建索引**，否则删一个用户就要全表扫描。

💡 这是 Postgres 的一个**经典坑**，而且它的表现形式很阴险：`ON DELETE CASCADE` 能工作，只是**每次都全表扫描**。表小的时候完全看不出来，等它大到几百万行时，一次"删用户"会把数据库按住几十秒。**外键不会自动建索引——这句话值得写进任何 Postgres 项目的 checklist。**

### 家族的形状

```
login ──► r1 (family=F, parent=NULL)
            │ refresh
            ▼
          r2 (family=F, parent=r1, r1.rotated_at=now())
            │ refresh
            ▼
          r3 (family=F, parent=r2, r2.rotated_at=now())

任一支被复用 ──► UPDATE refresh_tokens SET revoked_at=now() WHERE family_id=F
```

---

## 4. sqlc 的第二个 block：一个 YAML anchor，和一次故意的省略

sqlc 的配置是**一个配置文件、多个 block**，每个 block 对应一组 schema + queries + 输出包。所以 auth 的处理是"再加一块"，而 UUID 和时间戳的类型覆盖两边都要用——于是有了 YAML 的 anchor/alias：

```yaml
sql:
  - engine: postgresql
    schema: db/wallet/migrations
    queries: db/wallet/queries
    gen:
      go:
        package: walletdb
        out: internal/wallet/walletdb
        emit_json_tags: true
        overrides: &overrides          # ← anchor
          ...
  - engine: postgresql
    schema: db/auth/migrations
    queries: db/auth/queries
    gen:
      go:
        package: authdb
        out: internal/auth/authdb
        overrides: *overrides          # ← alias
```

> `[5:22:02]` its migrations as the schema, its own queries, and a package called off db, **one difference from the wallet, no json tags**, the user model contains the password hash,

**译文**：它的 migrations 当 schema，它自己的 queries，包名叫 `authdb`。**和 wallet 有一个区别：不生成 json tags**——user 模型里有密码哈希。

> `[5:22:15]` and **the model without json tags is one less invitation to ever encode it into a response**, save, the queries for users, create, returning the whole row, get by id,

**译文**：而**没有 json tags 的模型，就少了一次被编码进响应的邀请**。

💡 这句话的分量比它听起来大。`authdb.User` 里躺着 `PasswordHash`。如果它带 `json:"password_hash"`，那么某天有人写 `httpx.WriteJSON(w, r, 200, user)`，**密码哈希就上了公网**，而且**代码评审时看不出错**（那只是一次正常的序列化）。

作者的三层防御，一层比一层硬：

| 层 | 手段 | 防什么 |
|---|---|---|
| 1 | sqlc 不生成 json tag | 编码时字段是 `PasswordHash`，**明显不对劲** |
| 2 | `auth.User` 域类型**根本没有这个字段** | 想泄露也拿不到 |
| 3 | `authdb` 只在 `internal/auth` 里被 import | 边界清楚 |

**"少一个 tag"是这三层里最便宜的一层，但它也是最有效的**——因为它作用在**最容易犯错的那一步**（写 handler 的时候）。

---

## 5. 密码：为什么 SHA-256 是错的，bcrypt 也不够

> `[5:24:01]` hash, but not just any hash, **shr 256 is built to be fast, and fast is exactly wrong here**, a single GPU computes **billions of them per second**,

**译文**：哈希，但不是随便哪种哈希。**SHA-256 是为快而设计的，而"快"在这里恰好是错的**——一块 GPU 每秒能算几十亿个。

> `[5:24:17]` so **a leaked table of shr 256 hashes falls to a dictionary attack in hours**, the crypt is slow on purpose, with a tunable cost, it's fine, and still everywhere,

**译文**：所以**一张泄露的 SHA-256 哈希表，几个小时就会被字典攻击打穿**。bcrypt 是故意慢的，成本可调，它没问题，而且仍然到处都是。

> `[5:24:34]` but **it only uses four kilobytes of memory, which GPUs handle well**, and **only the first 72 bytes of a password count**, argon2id won the password hashing competition,

**译文**：但它**只用 4 KB 内存，而 GPU 很擅长这个**；而且**只有密码的前 72 个字节算数**。argon2id 赢得了密码哈希竞赛。

💡 两个具体的坑，都是"能背下来就少踩一次"的类型：

1. **bcrypt 的 72 字节截断**：一个 100 字符的密码，第 73 个字符之后**完全不起作用**。用户以为自己在用长密码，实际上不是。
2. **bcrypt 的 4 KB 内存**：GPU 的并行度不受限，所以"慢"只慢在算力上，而算力是最便宜的。

> `[5:24:50]` it's **standardized as RFC 9106**, and **it's all wasps first choice**, its memory hard, **with our settings every single guess needs 64 megabytes**, which is what makes GPU farms extensive,

**译文**：它被**标准化为 RFC 9106**，是**OWASP 的首选**。它是内存硬的：**用我们的参数，每一次猜测都需要 64 MB 内存**——这正是让 GPU 农场变得昂贵的原因。

💡 **"memory hard"** 是关键词。GPU 有几千个核，但显存带宽和容量是有限的。**64 MB × 几千并发 = 几百 GB**，攻击者要么买天价显卡，要么把并发降到个位数。**argon2id 不是让单次更慢，是让"并行猜"这件事不划算。**

### 参数与 PHC：让未来的你可以升级

```go
// internal/auth/password.go
type Params struct {
	Memory  uint32 // KiB
	Time    uint32 // passes over the memory
	Threads uint8
}

// RFC 9106's second recommendation: 64 MiB, three passes, four lanes.
var DefaultParams = Params{Memory: 64 * 1024, Time: 3, Threads: 4}
```

> `[5:25:08]` the result is stored in **the phc string format, the algorithm, the version, the parameters, the salt, and the hash in one column**, so when hardware gets faster,

**译文**：结果以 **PHC 字符串格式**存储：算法、版本、参数、salt、哈希，**全在一列里**。所以当硬件变快时……

> `[5:25:24]` **we raise the parameters, and old hashes still verify with the parameters they carry**, and every password gets its own random salt, so **two users with the same password get different hashes**,

**译文**：**我们调高参数，而旧哈希仍然用它自己携带的参数验证。** 每个密码有自己的随机 salt，所以**两个用同一个密码的用户得到不同的哈希**。

```
$argon2id$v=19$m=65536,t=3,p=4$<salt-b64>$<hash-b64>
   ↑        ↑    ↑        ↑        ↑           ↑
 算法     版本  64MiB   3 趟   16 字节 salt   32 字节哈希
```

💡 **PHC 字符串是"自描述"的**，这一点比它看起来重要得多：

| 设计 | 升级参数时会发生什么 |
|---|---|
| 参数存在配置文件里 | 改了配置，**所有旧密码全部验不过** → 要么全员重置，要么永远不能升级 |
| 参数存在每行哈希里（PHC） | 新密码用新参数，旧密码继续用旧参数；**用户下次登录时静默重哈希即可** |

**这是"把版本信息放进数据里"的通用模式**，和 EP05 的 `CHECK` 约束、EP07 的 `fingerprint` 是同一类手法：**让数据自己说清它是怎么来的。**

---

## 6. 一个信号量，和一次 6 GB 的事故预演

> `[5:26:54]` a semaphore, **every hash holds 64 megabytes while it runs, so 100 logins at once would want 6 gigabytes**, with **one slot per CPU**, a burst of login queues up here,

**译文**：一个信号量。**每次哈希在运行期间占住 64 MB，所以 100 个并发登录会想要 6 GB 内存。** 每个 CPU 一个槽位，突然涌来的登录会在这里排队。

```go
// hashSlots limits how many hashes run at once. Each one holds 64 MiB, so a
// burst of logins waits here, instead of running us out of memory.
var hashSlots = make(chan struct{}, runtime.GOMAXPROCS(0))

func derive(ctx context.Context, password string, salt []byte, p Params, n uint32) ([]byte, error) {
	select {
	case hashSlots <- struct{}{}:
		defer func() { <-hashSlots }()
	case <-ctx.Done():
		return nil, ctx.Err()
	}
	return argon2.IDKey([]byte(password), salt, p.Time, p.Memory, p.Threads, n), nil
}
```

💡 这一段里有**三个独立的好决定**：

1. **信号量而不是 `errgroup` 限流**：channel 容量 = `GOMAXPROCS`，哈希本来就是 CPU 密集的，超过核数没有收益，只会抢内存。
2. **`select` 里带 `ctx.Done()`**：客户端挂断时**释放排队位置**。否则一个慢客户端能占着队列名额直到超时——这是"队列型限流"的经典漏洞。
3. **`defer` 释放槽位**：panic 也能释放。

⚠️ 一个诚实的观察：`GOMAXPROCS` 个槽位 × 64 MB = 在 8 核机器上**固定 512 MB 峰值**。这个数字应该和容器的 memory limit 对得上。**如果你把 memory limit 设成 256 MB，这个服务会在第一次并发登录高峰时被 OOM kill，而信号量看起来"明明生效了"。**

---

## 7. 常量时间比较：60 毫秒里也不能泄露信息

> `[5:28:04]` and **compares the two hashes in constant time**, a normal comparison **stops at the first different byte, so its duration leaks how many bytes matched**, subtle dot constant time,

**译文**：然后**用常量时间比较两个哈希**。普通的比较**在第一个不同的字节就停下，所以它的耗时泄露了有多少字节是匹配的**。

```go
return subtle.ConstantTimeCompare(key, other) == 1, nil
```

💡 这里有一个**层次感**，值得说清：对**哈希**做常量时间比较是必须的（否则攻击者能一个字节一个字节地试出哈希），但对**密码**做常量时间比较其实收益很小——因为 argon2 本身要 50 毫秒，那点差异淹没在噪声里。

**那为什么还写？** 因为**它免费，而且它防止未来的优化把它变回漏洞**。作者在这类地方的原则很一致：**安全属性要么是结构性的，要么是显式的；不要留给"现在恰好没问题"。**

### `decodeHash`：不信任数据库里的字符串

> `[5:28:40]` and the code hash **splits the string on dollar signs, checks the algorithm and version**, and passes the rest, **anything unexpected is a malformed hash, we never trust a stored string blindly**,

**译文**：`decodeHash` **按 `$` 切分字符串，检查算法和版本**，然后把剩下的部分解析出来。**任何意外都是 malformed hash——我们从不盲目相信一个存着的字符串。**

> `[5:28:58]` **a value truncated by a bad migration should fail loudly, instead of quietly never matching**, the named results in its signature keep the many early returns short, save,

**译文**：**一个被错误迁移截断的值应该大声失败，而不是安静地永远匹配不上。**

💡 "安静地永远匹配不上"是什么体验：**用户输对了密码，登录失败，没有日志，没有错误码，只有客服工单。** 而"大声失败"是 `malformed password hash` + 500 + 一条能搜到的日志。

**这是可观测性问题和正确性问题的交界处**，也是这门课反复出现的价值观：**错误要往"显眼"的方向设计，不是往"优雅"的方向设计。**

---

## 8. JWT：为什么不许令牌自己选算法

> `[5:30:57]` when it was issued, when it expires, and a unique token id, and a signature over the first two parts, **encode not encrypted, anyone holding a token can read every claim**,

**译文**：什么时候签发的、什么时候过期、以及一个唯一的令牌 id；然后是对前两部分的签名。**是编码不是加密——任何拿着令牌的人都能读到每一条 claim。**

```
header.claims.signature
  │      │        └─ Ed25519(header + "." + claims)
  │      └─ iss / sub / aud / iat / exp / jti
  └─ {"alg":"EdDSA","kid":"<8 字节 SHA-256 的 base64url>"}
```

> `[5:31:15]` so **we never put anything secret in them**, **the most common way to sign them is HS256 with one shared secret, but then every service that can verify a token can also create one**,

**译文**：所以我们**绝不在里面放任何秘密**。**最常见的签名方式是 HS256 加一个共享密钥，但那样每个能验证令牌的服务，也都能签发令牌。**

> `[5:31:35]` the wallet, the gateway, **everything that ever gets that secret, could mint a token for any user**, so we use eddsa, with an 825519 keeper, **the private key signs**,

**译文**：wallet、gateway、**每一个拿到过那个密钥的东西，都能给任何用户伪造一个令牌**。所以我们用 EdDSA，配一对 Ed25519 密钥：**私钥签名**。

| | HS256（对称） | EdDSA / Ed25519（非对称） |
|---|---|---|
| 验证者需要 | **能签发的密钥** | 只能验证的公钥 |
| 一个服务被攻破 | **全系统可伪造令牌** | 只能验证，不能签发 |
| 密钥分发 | 发给 N 个服务，N 份风险 | 公钥可以公开发布 |
| 轮换 | 所有服务同时换 | 新旧公钥并存即可 |

💡 **"verifier 手里有签发能力"是这一类设计里最深的坑**，因为它在小系统里看起来完全无害（"反正都是我们自己的服务"）。但它把**信任边界从"一个服务"扩散到"N 个服务"**。EP10 里网关会验令牌——到那时这个区别就是"网关被攻破"和"全公司被攻破"的区别。

> `[5:32:08]` and it has **no parameters to get wrong**, and one rule will enforce in code, **never let the token's header choose the algorithm**, famous attacks send arg none,

**译文**：而且它**没有参数可以搞错**。还有一条规则要在代码里强制：**永远不要让令牌的 header 来选择算法**。著名的攻击会发 `alg: none`。

> `[5:32:24]` or HS256, **with the public key used as the secret**, first keys, **a private key is a secret, so it never goes in git, not even a development one**,

**译文**：或者发 HS256，**把公钥当作共享密钥**。先记第一条：**私钥是秘密，所以它永远不进 git，开发用的也不行。**

💡 两种经典算法混淆攻击，值得背下来：

```
① alg: none        → 签名字段留空，库如果信 header 就"验证通过"
② alg: HS256       → 攻击者把公钥内容当 HMAC 密钥签名；
                     库如果用"公钥"当共享密钥验证，就通过了
```

**防御只有一句**：验证时**由 verifier 指定允许的算法**，header 里的 `alg` 只用来做一致性检查，绝不参与决策。

```go
parser: jwt.NewParser(
	jwt.WithValidMethods([]string{jwt.SigningMethodEdDSA.Alg()}), // 只接受 EdDSA
	jwt.WithIssuer(Issuer),
	jwt.WithAudience(Audience),
	jwt.WithExpirationRequired(),
	jwt.WithIssuedAt(),
	jwt.WithLeeway(30*time.Second),
),
```

> `[5:35:55]` and the key id says which one to use, the verifier holds the public key, its id, and a parser configured once, **with valid methods, only add the sa is accepted**,

**译文**：而 key id 说明该用哪一把。verifier 持有公钥、它的 id，和一个只配置一次的 parser，**里面限定有效算法：只接受 EdDSA**。

> `[5:36:13]` **whatever the header claims**, the issuer and audience must match, **an expiry is required, since a JWT without one would be valid forever**, issued at may not be in the future,

**译文**：**不管 header 声称什么**，issuer 和 audience 必须匹配；**必须有过期时间，因为没有过期时间的 JWT 会永远有效**；`iat` 不能在未来。

💡 `WithExpirationRequired()` 这一个选项，防的是一整类真实事故：某个库默认 `exp` 可选，于是某个内部工具签出的令牌**永不过期**。三年后它出现在一份泄露的日志里，而没人能撤销它。

**默认值不等于安全值。** 这些 `With*` 选项的存在本身就在说：**JWT 库的默认行为不足以支撑"认证"这件事**，你必须一个一个显式选。

> `[5:36:31]` and **30 seconds of leeway, because server clocks drift**, verify passes the token into the registered claims, **the key function checks the key id before handing over our public key**,

**译文**：还有 **30 秒的宽容时间，因为服务器时钟会漂移**。verify 把令牌解析进 registered claims，**key function 在交出公钥之前先检查 key id**。

> `[5:36:48]` and if failure becomes **error invalid token, with the library's reason attached for the logs**, finally **the subject must be a uuid**, the user's id, the 2%w verbs wrap both errors,

**译文**：失败则变成 `ErrInvalidToken`，**把库给的原因附在后面，留给日志**。最后 **subject 必须是一个 uuid**——用户 id。两个 `%w` 把错误都包起来。

💡 注意这个错误处理的**双层结构**：

```go
return uuid.Nil, fmt.Errorf("%w: %w", ErrInvalidToken, err)
//                  ↑ 给调用方            ↑ 给日志
```

外层 `ErrInvalidToken` 让 `errors.Is` 能匹配（客户端只听到"令牌无效"），内层带着 `token is expired` / `signature is invalid` 这样的细节（**只进日志**）。**同一个 error 值，两个受众，两种信息量。** 这是本集最优雅的一处 Go 技巧，也是 EP04 错误分层思想的延续。

---

## 9. 密钥：一个 `make` 目标，和一句"人们总把开发配置抄进生产"

> `[5:32:41]` **people copy development setups into production all the time**, in the gitignore, **secrets, slash**, and a makefile target, **make keys, so every developer creates their own**, it refuses to overwrite an existing key,

**译文**：**人们总是把开发环境的配置抄进生产。** 所以 `.gitignore` 里加 `secrets/`，再加一个 Makefile 目标 **`make keys`，让每个开发者生成自己的密钥**。它拒绝覆盖已经存在的密钥。

```makefile
keys:
	@mkdir -p secrets
	@test ! -e secrets/auth_ed25519.pem || (echo "secrets/auth_ed25519.pem exists, keeping it" && exit 1)
	@umask 077 && openssl genpkey -algorithm ed25519 -out secrets/auth_ed25519.pem
	@openssl pkey -in secrets/auth_ed25519.pem -pubout -out secrets/auth_ed25519.pub.pem
	@ls -l secrets
```

> `[5:33:00]` open sslgenp key makes an ed25519 private key, **with a umask that makes the file readable only by us**, then open sslp key extracts the public key, which other services will get later,

**译文**：`openssl genpkey` 生成一个 Ed25519 私钥，**用一个 umask 让文件只有自己能读**；然后 `openssl pkey` 抽出公钥，以后给别的服务用。

💡 三个细节，每个都有理由：

| 细节 | 防的是什么 |
|---|---|
| `test ! -e ... \|\| exit 1` | **重跑 `make keys` 会悄悄换掉密钥**，让所有已发令牌失效 |
| `umask 077` | 生成的文件默认 `0644`，同一台机器上**任何用户都能读私钥** |
| `secrets/` 在 `.gitignore` | `git add .` 是最常见的泄露方式 |

💡 **"从文件读"这个选择本身也是设计**：它让开发环境（`secrets/*.pem`）和生产（secret manager 挂载的 `/run/secrets/...`）走**完全相同的代码路径**。如果在开发里读环境变量、生产里读文件，那么"读文件的代码"在开发环境从来没被执行过——**这是最典型的"只在生产出错"的 bug 形态**。

`main.go` 里对应的一行，也是这一集少见的"硬失败"：

```go
key, err := auth.ReadPrivateKey(cfg.PrivateKeyFile)
if err != nil {
	logger.Error("read signing key", "err", err)
	os.Exit(1)
}
```

> `[5:39:41]` **every error names the file**, because **at 3 in the morning, an error that doesn't say which file wastes 10 minutes**, save, or a test that attacks it,

**译文**：**每个错误都带上文件名**。因为**凌晨三点，一个不说是哪个文件的错误，会浪费你十分钟。**

💡 `ReadPrivateKey` 里每一个 `return` 都带 `path`：`%s: no PEM private key`、`%s: %w`、`%s: a %T, not an Ed25519 key`。**这是"给未来的自己写代码"最具体的一次。**

还有一个坑它顺手堵了：PKCS#8 是一个**能装任何私钥**的容器，所以读完必须断言类型。否则一把 RSA 密钥会让 `Signer` 在**签第一个令牌时**才炸，而不是在启动时。

---

## 10. `authn` 放 platform：为什么 verifier 不属于 auth

> `[5:34:53]` the gateway and the wallet will need it, and **they must never import the off-services code**, so it goes in platform as off-end, short for authentication, **the package comment states the idea**,

**译文**：gateway 和 wallet 都会需要它，而**它们绝不能 import auth 服务的代码**。所以它放在 platform 里，叫 `authn`（authentication 的缩写）。**包的注释把这个想法写清楚了。**

> `[5:34:17]` in epa, **error unauthenticated**, for a caller who didn't prove who they are, a wrong password, or a token that's missing, invalid, expired, or revoked, **in httpx, classify mapsit to a 401**,

**译文**：`apperr` 里加一个 **`ErrUnauthenticated`**，代表调用方没有证明自己是谁：密码错了，或者令牌缺失、无效、过期、被撤销。**`httpx.classify` 把它映射成 401。**

```go
// internal/platform/apperr/apperr.go
ErrUnauthenticated = errors.New("unauthenticated")

// internal/platform/httpx/errors.go
case errors.Is(err, apperr.ErrUnauthenticated):
	return http.StatusUnauthorized, "unauthenticated"
```

> `[5:34:35]` with the code unauthenticated, and **its test table gets a row**, **every service now speaks 401, the same way**, save both, now the verifier, **it doesn't belong to the off-service**,

**译文**：code 是 `unauthenticated`，**它的测试表加一行**。**现在每个服务都用同样的方式说 401。** 两个都保存。现在说 verifier——**它不属于 auth 服务**。

💡 这段是 EP04 那个"平台层"决定第一次**在架构层面收利息**：

```
               ┌─────────────── platform ───────────────┐
               │ apperr：ErrUnauthenticated             │
               │ httpx：classify → 401 + code           │
               │ authn：Verifier + Require + UserID      │
               └────────────────┬───────────────────────┘
                                │ import（单向）
        ┌───────────┬───────────┼───────────┬───────────┐
      auth        wallet      gateway     （未来）    （未来）
       │ 签发        │ 验证       │ 验证
       └── 私钥 ─────┘           └── 公钥 ──┘
```

**依赖方向是关键**：wallet 依赖 platform，platform 里的 `authn` **不依赖** auth 服务。所以 wallet 能验证 auth 签的令牌，而**两个服务之间没有任何代码依赖**。这和 EP13 的 notification"读别人的事件但 import 不了别人的代码"是同一个架构约束。

> `[5:35:11]` **verify with the public key alone, without calling anyone**, **the issuer and the audience are constants shared by the signer and every verifier**, and two errors, a missing token and an invalid key id names a public key,

**译文**：**只用公钥验证，不调用任何人**。**issuer 和 audience 是常量，签名者和每个验证者共用**。还有两个错误：缺失令牌，和一个 "invalid key id"。

> `[5:35:33]` **by the first 8 bytes of its ha256**, **the signer puts it in every token's header**, today there's one key, but **when we rotate keys, verifiers will accept the old and the new one for a while**,

**译文**：**用公钥 SHA-256 的前 8 个字节**。**签名者把它放进每个令牌的 header**。今天只有一把密钥，但**当我们轮换密钥时，验证者会在一段时间内同时接受新旧两把**。

```go
func KeyID(key ed25519.PublicKey) string {
	sum := sha256.Sum256(key)
	return base64.RawURLEncoding.EncodeToString(sum[:8])
}
```

💡 `kid` 是**为轮换准备的**，虽然今天只有一把密钥。这是"**为了未来的运维动作，今天先留一个字段**"的典型——如果今天不写 `kid`，那么第一次轮换密钥就会变成一次**全系统同时上线**（签发方和验证方必须同时切换），那是最难做的发布。

**"8 字节"是个好数字**：64 位，碰撞概率可以忽略，base64 之后 11 个字符，header 不至于变大。而且它**从公钥派生**，不是随便起的名字——**不可能出现"kid 一样但密钥不同"的情况**。

---

## 11. `Require`：401 的两个头，和一条"原因只进日志"

> `[5:37:22]` without one, **a 401 with a www authenticate header, which the HTTP spec requires on every 401**, with a token, we verify it, **if that fails, the client hears only that the token is no good**,

**译文**：没有令牌，就返回 **401 加一个 `WWW-Authenticate` 头——HTTP 规范要求每个 401 都带它**。有令牌就验证；**验证失败时，客户端只听到"令牌不行"**。

```go
scheme, token, _ := strings.Cut(r.Header.Get("Authorization"), " ")
if !strings.EqualFold(scheme, "Bearer") || token == "" {
	w.Header().Set("WWW-Authenticate", "Bearer")
	httpx.Error(w, r, ErrMissingToken)
	return
}
id, err := v.Verify(token)
if err != nil {
	// The client only learns that the token is no good. The log says why.
	slog.InfoContext(r.Context(), "access token refused", "err", err)
	w.Header().Set("WWW-Authenticate", `Bearer error="invalid_token"`)
	httpx.Error(w, r, ErrInvalidToken)
	return
}
```

> `[5:37:43]` and **the reason goes to our logs at info level**, **expire tokens are normal, so this isn't an error**, otherwise **the user's id goes into the context, and into the log attributes**,

**译文**：而**原因进我们的日志，级别是 info**。**令牌过期是正常现象，所以这不是 error。** 否则（验证通过时）用户 id 进 context，**也进日志属性**。

💡 三个细节，每个都能单独讲：

1. **`strings.Cut` 而不是 `strings.Split`**：令牌里不会有空格（base64url），用 `Cut` 只切第一个空格，语义更准。
2. **`EqualFold`**：`Bearer` / `bearer` / `BEARER` 都该接受（RFC 7235 说 scheme 大小写不敏感）。**很多实现只认 `Bearer`，然后在某个客户端上神秘失败。**
3. **`slog.InfoContext` 而不是 `ErrorContext`**：过期令牌是**日常**，不是故障。把它记成 error 会让 error 日志失去意义——**这是 EP04 那条"日志级别是语义，不是心情"的具体应用**。

> `[5:38:02]` so **every line logged for this request says who made it**, user id reads it back, save, **in the off service, though the off service can verify its own tokens too**,

**译文**：这样**这个请求的每一行日志都会说清是谁发的**。`UserID` 把它读回来。保存在 auth 服务里——**虽然 auth 服务也能验证自己的令牌**。

💡 注意 `context.WithValue` 和 `logging.With` 是**同时**做的：

```go
ctx := context.WithValue(r.Context(), userIDKey{}, id)
ctx = logging.With(ctx, slog.String("user_id", id.String()))
```

一个给业务代码用（`authn.UserID`），一个给日志用。**而且 `user_id` 一旦进了 logger 的 context，这个请求后面所有日志都自动带上它**——包括 handler 里的、service 里的、甚至数据库错误日志里的。

**这就是 EP04 那条"request id 自动出现在每一行"的第二个用户。** 一旦你有了这个机制，加"谁在调用"是零成本的；没有这个机制，你就得在每个 `slog.Info` 里手写 `"user_id", id`，然后忘掉三个。

---

## 12. `Issue`：把 `now` 变成参数，是一件测试基础设施

> `[5:38:40]` issue builds the registered claims, our issuer, **the user id as the subject**, the audience, issued add expiry, and **a fresh uuid as the token id, so a token can be found in logs and audits**,

**译文**：`Issue` 构造 registered claims：我们的 issuer、**用户 id 作为 subject**、audience、`iat`、`exp`，以及**一个全新的 uuid 作为令牌 id——这样一个令牌能在日志和审计里被找到**。

> `[5:39:01]` it signs with add dsa with the key id in the header, **notice it takes the current time as an argument, that's what lets a test create a token that already expired without sleeping for 15 minutes**,

**译文**：它用 EdDSA 签名，把 key id 放进 header。**注意它把当前时间当作参数传进来——正因如此，测试才能造一个已经过期的令牌，而不需要真的睡 15 分钟。**

```go
func (s *Signer) Issue(userID uuid.UUID, now time.Time) (string, error) {
	claims := jwt.RegisteredClaims{
		Issuer:    authn.Issuer,
		Subject:   userID.String(),
		Audience:  jwt.ClaimStrings{authn.Audience},
		IssuedAt:  jwt.NewNumericDate(now),
		ExpiresAt: jwt.NewNumericDate(now.Add(s.ttl)),
		ID:        uuid.NewString(),
	}
	...
}
```

💡 **"把时间作为参数"是这一集里最小的一个决定，也是最容易被跳过的。** 如果不这么做，测试过期的唯一办法是：

```go
time.Sleep(15 * time.Minute)   // 没人会这么写
// 或者：让 TTL 可注入，然后造一个 ttl = -20min 的 signer（更糟：生产代码里多一条路径）
```

有了 `now` 参数，测试里就是一行：

```go
{"expired", issue(signer, user, now.Add(-20*time.Minute)), false},
```

**这是"可测试性不是事后加的，是设计的一部分"最干净的例证。** 而且它没有牺牲任何东西——生产路径就是 `s.Issue(userID, time.Now())`。

`jti`（令牌 id）的作用也在同一句话里说清了：**日志和审计**。当你需要回答"这个令牌是什么时候、被谁签发的"，`jti` 是唯一的钩子。**它今天没用，但它让未来能回答一个今天想不到的问题。**

---

## 13. 登录不泄露"谁有账号"：三条路径，一个答案

> `[5:44:39]` login looks the user up by email, **if there's no such user, we still verify the password, against that throw away hash**, and **return the same error as for a wrong password**,

**译文**：登录按邮箱查用户。**如果没有这个用户，我们仍然拿那个一次性的哈希去验证密码**，然后**返回和密码错误完全相同的错误**。

```go
u, err := s.q.GetUserByEmail(ctx, strings.TrimSpace(email))
if errors.Is(err, pgx.ErrNoRows) {
	// Hash anyway, so this takes as long as a wrong password does.
	VerifyPassword(ctx, password, s.dummyHash)
	return Tokens{}, ErrInvalidCredentials
}
```

> `[5:44:58]` **without that line, an unknown email would answer in 1 millisecond, and a wrong password in 60**, and **an attacker could test a list of emails to find our customers**,

**译文**：**没有那一行，未知邮箱会在 1 毫秒内回答，而密码错误要 60 毫秒**，攻击者就能拿一份邮箱列表来测出我们的客户有哪些。

💡 这就是那个 `dummyHash` 的用途，也是 `NewService` 里那行看起来奇怪的代码：

```go
// What Login checks a password against when the email isn't registered.
// Its password is random, and thrown away.
dummy, _ := HashPassword(context.Background(), rand.Text())
```

**随机密码意味着没有任何输入能匹配它，所以 `VerifyPassword` 必然返回 false——但它必然花掉 50 毫秒。** 一个字段，防住了一整类"用户枚举"攻击。

### 一个诚实的承认：注册那边藏不住

> `[5:44:01]` all problems come back at once as **a validation error** like in the wallet, and insert, **a unique violation means the email is taken, a 409**, **yes that tells someone the email has an account**,

**译文**：所有问题一次性以**校验错误**返回，和 wallet 一样。然后插入——**唯一约束冲突意味着邮箱被占了，409。是的，这告诉了别人这个邮箱有账号。**

> `[5:44:22]` **registration can't fully hide it, short of an email verification flow**, what we can do is **make login reveal nothing, and rate limit both at the gateway, in episode 10**,

**译文**：**注册没法完全藏住这件事，除非上邮箱验证流程。** 我们能做的是**让登录什么都不泄露，并在网关对两者做限流——第十集。**

💡 **这是一段"承认不完美"的讲解**，也是这一集可信度最高的地方。他明确列出：

| 端点 | 会泄露吗 | 缓解 |
|---|---|---|
| `POST /register` | **会**（409 = 邮箱已注册） | 需要邮箱验证流程才能解决，**这一集不做** |
| `POST /login` | **不会**（同错同时间） | `dummyHash` |
| 两者 | 可以爆破 | **EP10 网关限流** |

**很多教程会假装注册也不泄露。** 承认这一点，比假装解决了更有价值——因为它把"还剩什么洞、靠什么补、在哪一集补"写清楚了。

### 密码规则：为什么是"12 到 128 个字符"

> `[5:43:41]` and fit the column, **the password must be 12 to 128 characters**, **current NIST guidance says length is what matters**, and **rules like one digit and one symbol mostly produce passwords like password one exclamation mark**,

**译文**：还要能塞进这一列。**密码必须 12 到 128 个字符**。**现行 NIST 指南说长度才是关键**，而**"要有一个数字一个符号"这类规则，大多只会产出 `password1!` 这样的密码**。

💡 这是把一条"合规直觉"换成一条"实测结论"：

| 规则 | 真实效果 |
|---|---|
| 至少 1 数字 + 1 符号 | 用户在 `password` 后面加 `1!`，**熵几乎没增加** |
| **长**（12+） | 每个字符都真的增加熵 |
| 上限 128 | 防 DoS（argon2 的输入长度会影响耗时） |

`utf8.RuneCountInString` 而不是 `len`：**中文密码按字符数，不是字节数。** 一个 12 个汉字的密码是 36 字节——用 `len` 会误判。

还有那个"所有错误一次返回"的 `ValidationError`：邮箱格式错 **和** 密码太短，一次全给。这是 EP05 就定下的规矩（`v.Add` 累积，`v.Err()` 一次性返回），auth 直接复用。**用户不需要修一个、提交、再发现另一个。**

<!--PART2-->

## 14. 本集的心脏：refresh 轮换与复用检测

> `[5:46:41]` save, **now the heart of the episode refresh**, **a refresh token leaves for weeks, on phones, and in browsers, so assume one will be stolen eventually**, **rotation limits the damage**,

**译文**：保存。**现在说本集的核心：refresh。** **一个 refresh token 在手机上、浏览器里活好几周，所以假设它最终一定会被偷。轮换限制损害的上限。**

💡 "**assume one will be stolen eventually**" —— 这句话是整个设计的起点。不是"如果被偷"，是"**当它被偷**"。这个前提一换，问题就变了：

| 前提 | 你会设计什么 |
|---|---|
| "令牌不会被偷" | 长效令牌，越省事越好 |
| **"令牌终将被偷"** | **短效 + 轮换 + 检测到复用就全撤销** |

> `[5:46:59]` our login starts our family, and issues r1, **refreshing with r1 returns r2, and r1 is retired**, then r2 is traded for r3, **each token works exactly once**,

**译文**：我们的登录开启一个家族，发出 r1。**用 r1 刷新返回 r2，而 r1 退役**；然后 r2 换成 r3。**每个令牌只能用一次。**

> `[5:47:15]` now suppose someone copied r1, they try it, **r1 was already rotated, so either the fifth or the real app is replaying an old token**, and **that's reused**,

**译文**：现在假设有人复制了 r1，他拿去用。**r1 已经被轮换过，所以要么是小偷、要么是真 app 在重放一个旧令牌**——**这就是复用**。

> `[5:47:31]` **we revoke the entire family**, r1, r2, and r3, **the real user is logged out, and logs in again with their password, which the fifth doesn't have**, the stolen copy is worthless,

**译文**：**我们撤销整个家族**——r1、r2、r3。**真用户被登出，然后用密码重新登录——而小偷没有密码。** 被偷的那份拷贝变得一文不值。

> `[5:47:50]` **why punish the real user too, because we can't tell them apart**, maybe the fifth refreshed first, and the replay is the real app, **but only that family**,

**译文**：**为什么要连真用户一起惩罚？因为我们分不清他们。** 也许小偷先刷新了，而重放的是真 app。**但只限那一个家族。**

> `[5:48:06]` **the same user's laptop, logged in separately, keeps working**, this is what the OAuth security one must happen together, with sqlcs with tx, the queries run inside it,

**译文**：**同一个用户的笔记本，另外登录的那次，继续正常工作。** 这就是 OAuth 安全最佳实践里"必须一起发生"的那件事：用 sqlc 的 `WithTx`，让这些查询都跑在同一个事务里。

💡 这三句是**本集最需要理解的一段推理**。把"撤销家族"这个决定拆开看：

```
攻击者的处境：
  偷到 r1 → 用 r1 → r1 已 rotated → 家族全灭 → 他手里的 r1/r2 全废 → 他没有密码 → 出局

真用户的处境：
  r2 突然失效 → 必须重新输密码 → 麻烦一次 → 然后安全

攻击者的"隐藏"选项：
  如果他偷到的是"当前"令牌怎么办？→ 那真用户下次刷新会失败（他的令牌已被用掉）
                                  → 一样触发复用检测 → 一样全灭
```

**关键洞察：轮换让"偷"这个动作无法隐藏。** 不管小偷什么时候动手，**总有一个人会用到已经用过的令牌**，而那一下就会被抓住。**这不是"检测盗窃"，这是"让盗窃必然留下痕迹"。**

### 事务边界：那个 `defer` 的坑

> `[5:48:22]` then we look the token up by its hash, **with the row lock**, a token we don't know is an invalid refresh token, **notice the differ, if anything below returns early**,

**译文**：然后按哈希查这个令牌，**带行锁**。不认识的令牌就是 `ErrInvalidRefreshToken`。**注意这个 `defer`：如果下面任何一步提前返回……**

> `[5:48:40]` **the transaction rolls back, and nothing is half even though we're about to return an error**, **that's easy to get wrong, return early with a deferred rollback, and the revocation silently never happens**,

**译文**：**事务回滚，什么都不会处于半完成状态——即使我们接下来要返回一个错误。** **这一点很容易搞错：用 deferred rollback 提前返回，于是那个撤销就悄悄地从未发生。**

```go
tx, err := s.pool.Begin(ctx)
if err != nil { return Tokens{}, fmt.Errorf("begin: %w", err) }
defer tx.Rollback(ctx)        // ← 这里
q := s.q.WithTx(tx)

old, err := q.GetRefreshTokenForUpdate(ctx, hashToken(token))
...
case old.RotatedAt.Valid:
	// Reuse. Revoke the family, and commit that, even though we fail.
	n, err := q.RevokeFamily(ctx, old.FamilyID)
	if err != nil { return Tokens{}, fmt.Errorf("revoke family: %w", err) }
	if err := tx.Commit(ctx); err != nil { return Tokens{}, fmt.Errorf("commit: %w", err) }
	...
	return Tokens{}, ErrInvalidRefreshToken
```

💡 **这是全集最阴险的一个 bug，而且它只在"失败路径"上出现**：

```
朴素写法：
  defer tx.Rollback()
  if reuse { q.RevokeFamily(); return ErrInvalidRefreshToken }   ← 撤销被回滚了！

实际写法：
  defer tx.Rollback()
  if reuse { q.RevokeFamily(); tx.Commit(); return ErrInvalidRefreshToken }
                                    ↑ 显式提交，覆盖 defer 的回滚
```

**"我返回了一个错误"和"我什么都没做"是两件事。** 这里的语义是：**"这次请求失败了，但我确实撤销了一个家族"**。所以必须**在返回错误之前 commit**。

而 `defer tx.Rollback(ctx)` 在 commit 之后调用是**无害的**（pgx 返回 `ErrTxClosed`，被忽略）——这就是为什么这个模式安全。

### 行锁：两个并发 refresh 轮流

> `[5:22:41]` which locks the row until our transaction ends, **that lock is what makes two refreshes with the same token take turns**, rotate marks a token as exchanged, revoke femil,

**译文**：它锁住这一行直到我们的事务结束——**这把锁正是让两个用同一令牌的刷新轮流进行的原因**。`rotate` 把一个令牌标记为已交换；`revokeFamily`……

```sql
-- name: GetRefreshTokenForUpdate :one
-- Locks the token's row: two refreshes with the same token take turns.
SELECT * FROM refresh_tokens
WHERE token_hash = $1
FOR UPDATE;
```

💡 和 EP06 的转账行锁是**同一个原语，不同的目的**：

| | EP06 转账 | EP08 refresh |
|---|---|---|
| 锁什么 | 两个钱包行 | 一个令牌行 |
| 防什么 | 并发透支 | **并发刷新被误判成复用** |
| 不加会怎样 | 余额算错 | **两个合法请求同时刷新 → 一个 rotated → 另一个看起来像复用 → 无辜登出** |

**没有这把锁，"复用检测"会变成"并发检测"**：两个标签页同时刷新，第二个会看到第一个刚写的 `rotated_at`，然后**把整个家族撤销掉**。用户莫名其妙被登出。

> `[5:49:34]` if two requests refresh **has a cost worth knowing**, **two browser tabs refreshing at the same moment look exactly like reuse, and log the user out**, some systems allow **a grace period of a few seconds** for that,

**译文**：如果两个请求同时刷新，**有一个值得知道的代价**：**两个浏览器标签页同时刷新，看起来和复用一模一样，会把用户登出。** 有些系统为此允许**几秒钟的宽限期**。

> `[5:49:56]` **clients can also avoid it by sharing one refresh at a time**, which stays strict, **which is the safe default**, thou art revokes the family of the token it's given,

**译文**：**客户端也可以通过"同一时刻只共享一个刷新"来避免它**，那样就保持严格——**而严格是安全的默认值**。

💡 这是本集**唯一一个被明确承认的"我们的设计有代价"**的地方，而且他给了三条出路：

| 方案 | 代价 |
|---|---|
| **保持严格**（他选的） | 多标签页用户偶尔被登出 |
| 几秒宽限期 | 攻击者也有了"几秒的窗口" |
| 客户端串行化刷新 | 需要客户端配合，但最干净 |

**"safe default"这三个字很关键**：宽限期是**放松安全来换体验**，所以它不能是默认值。**默认必须选严格的那一侧，把放松留给明确需要的人。**

---

## 15. logout，以及那个"诚实的代价"

> `[5:50:13]` **an unknown token isn't an error, either way, that session is over**, and **we don't confirm which tokens exist**, notice the honest comment, **access tokens already issued keep working until they expire**,

**译文**：**不认识的令牌不是错误——不管怎样，那个会话都结束了**，而且**我们不确认哪些令牌存在**。注意那条诚实的注释：**已经发出的 access token 会一直有效到过期。**

```go
// Logout ends the session that token belongs to, by revoking its family. An
// unknown token is not an error: the session is over either way. Access
// tokens already issued keep working until they expire.
func (s *Service) Logout(ctx context.Context, token string) error {
	if _, err := s.q.RevokeFamilyOf(ctx, hashToken(token)); err != nil {
		return fmt.Errorf("revoke family: %w", err)
	}
	return nil
}
```

💡 `logout` 返回 `nil` 而不是"令牌不存在"，这里有**两个独立的理由**：

1. **幂等**：登出两次都返回 204（演示里验证了 `[6:05:23]`）。
2. **不泄露**：如果未知令牌返回 404，那它就成了一个"令牌是否存在"的探测接口——和登录枚举是同一类问题。

### 演示里最诚实的一段

> `[6:05:41]` log out is idempotent, but **here's the honest part, the very first access token, from a family that was revoked a minute ago, still works, its signature is valid**,

**译文**：登出是幂等的。但**这里是诚实的那部分：第一个 access token——来自一个一分钟前已被撤销的家族——仍然能用。它的签名是有效的。**

> `[6:05:58]` and **it hasn't expired, that's the trade-off we chose, bounded by 15 minutes**, if you ever need instant revocation, **verifiers can check the token id against a short deny list**,

**译文**：而且**它还没过期。这就是我们选择的权衡，上限是 15 分钟**。如果你需要即时撤销，**验证者可以拿令牌 id 去查一个短的拒绝列表**。

> `[6:06:15]` **at the cost of a lookup per request**, let's stop the service, git studies, the git ignore, and the mech file, go.mod, and go.sum, apair, and httpx with its test,

**译文**：**代价是每个请求多一次查询。**

💡 这是**整集最有教育意义的一次演示**：他刚刚演示了"登出之后 refresh 失败"，然后**主动指出"但那个 access token 还能用"**，并且**当场用它**（虽然视频里是在讲解，不是真调用）。

**为什么这个坦诚很重要？** 因为如果不说，观众会以为"logout = 立刻失效"，然后在生产里遇到"用户点了退出，但另一个标签页还能操作 15 分钟"的工单，然后**以为是自己写错了**。

| 想要 | 代价 | 什么时候值得 |
|---|---|---|
| 15 分钟窗口（当前） | 登出后最多 15 分钟残留 | 绝大多数系统 |
| 拒绝列表（jti 黑名单） | **每个请求一次查询** | 金融、管理后台、被封禁用户 |
| 把 TTL 降到 1 分钟 | 刷新频率 15 倍，auth 负载上升 | 高安全 + 能接受负载 |

**注意第三行是被 `config.go` 硬性限制住的**——`AUTH_ACCESS_TOKEN_TTL` 必须在 `1m` 到 `1h` 之间。**这个约束本身就是"权衡只能在这个区间里调"的编码。**

---

## 16. 平台层的回报：`main.go` 是复制过来的

> `[5:54:24]` **same logs, same errors, same shutdown**, in fact **the off service's main is the wallets, with a different middle**, so let's copy both files, replacing wallet with off,

**译文**：**同样的日志、同样的错误、同样的关闭流程**。事实上**auth 服务的 `main` 就是 wallet 的 `main`，只换了中间一段**。所以我们直接复制两个文件，把 wallet 换成 auth。

> `[5:54:04]` plus a config and a main, and **off end joins the platform today**, for the gateway and the wallet, **the real win isn't fewer lines, it's that every service behaves the same in production**,

**译文**：再加一个 config 和一个 main。而且 **`authn` 今天加入平台层**，为 gateway 和 wallet 服务。**真正的收益不是代码行数更少，而是每个服务在生产里行为一致。**

💡 "**the real win isn't fewer lines**" 这句话值得单独抄下来。因为"复用代码"通常被当作省工作量的手段，但这里的价值在**运维一致性**：

```
新服务上线时，你不需要重新决定：
  · 日志格式（text / json，按 APP_ENV 切）
  · request id 怎么生成、怎么进日志
  · panic 怎么恢复
  · 优雅关闭等多久
  · 错误怎么变成状态码
  · 连接池怎么配、怎么关
```

**六个已经被回答过的问题，第六次不需要再回答。** 这就是为什么 EP04 花整整一集建平台层是划算的——它的回报在这一集才开始显形。

### 配置校验：把安全约束写进启动

> `[5:54:57]` 15 minutes by default, and the refresh token TTL, 40 days, and **two checks, an access token can't be taken back, so its lifetime must be between one minute and one hour**,

**译文**：默认 15 分钟；refresh token 的 TTL，30 天。还有**两个检查：access token 收不回来，所以它的寿命必须在 1 分钟到 1 小时之间**。

⚠️ 转录说 "40 days"，代码是 `30 * 24 * time.Hour`。这是 whisper 把 "thirty" 听成 "forty"，**以代码为准**。

> `[5:55:16]` and **someone setting it to a week gets an error at startup, not acquired security hole**, and **the refresh token must outlive it**, save, in main.go the off end import replaces idempotency,

**译文**：**如果有人把它设成一周，他会在启动时得到一个错误，而不是在半夜发现一个安全漏洞。** 而且 **refresh token 必须比它活得久。**

```go
// Nothing can take an access token back before it expires, so it must be short-lived.
if c.AccessTTL < time.Minute || c.AccessTTL > time.Hour {
	env.Invalid("AUTH_ACCESS_TOKEN_TTL", "must be between 1m and 1h")
}
if c.RefreshTTL <= c.AccessTTL {
	env.Invalid("AUTH_REFRESH_TOKEN_TTL", "must be longer than AUTH_ACCESS_TOKEN_TTL")
}
```

💡 **"an error at startup, not a security hole at 3 a.m."** —— 这句话是这门课的一条核心价值观，而且它和 EP07 那条"常量不是配置"是**同一条原则的两种用法**：

| EP07 | EP08 |
|---|---|
| 租约、TTL **不做成配置** | TTL **做成配置，但加范围校验** |
| 理由：契约不该按环境漂移 | 理由：这个值必须可调（业务会变） |

**两者不矛盾**：EP07 的那些值是"协议的一部分"，改了就是另一个协议；而 access TTL 是"安全预算"，不同产品需要不同的值——**但它有一个不可越过的上限，那个上限由"不能撤销"这个性质决定。**

`env.Invalid` 而不是直接 `return err`：这延续了 EP04 的"一次性报出所有配置问题"。**部署时看到 1 个错误还是 5 个错误，决定了你要重试几次。**

> `[5:55:50]` **which is handy when you're checking which key a server is using, never the key itself**, the wiring, the service gets the pull, the signer and the refresh TTL,

**译文**：**当你检查一台服务器在用哪把密钥时，这很方便——永远不会打出密钥本身。**

💡 `logger.Info("signing key loaded", "kid", authn.KeyID(signer.PublicKey()))` —— **日志里打的是 `kid`，不是密钥。** 这是一条纪律，不是一个顺手的选择：日志会被采集、会被转发、会被贴在工单里。**任何进了日志的东西都该被当作公开的。**

---

## 17. 测试：9 行"真实攻击"表

> `[5:40:31]` any key, any edit to the claims, **but with our key id in the header, so the verifier can't reject it just for that**, **we want each forjari to get past the cheap checks and be caught by the one that matters**,

**译文**：任何密钥、对 claims 的任何修改，**但 header 里放的是我们的 key id——这样验证者就不能只因为 kid 不对就拒掉它**。**我们要让每一个伪造都通过那些便宜检查，然后被真正重要的那一道抓住。**

💡 **这一句是整个测试设计的方法论**，值得单独讲：

如果伪造的令牌 `kid` 是错的，验证者会在**第一步（key function）**就拒掉它——**测试通过了，但它什么都没证明**。那个测试只证明了"kid 检查有效"。

所以他**故意把正确的 kid 放进伪造令牌的 header**，逼着验证走到**签名验证**那一步。这才是被测的代码。

```go
forge := func(method jwt.SigningMethod, key any, edit func(*jwt.RegisteredClaims)) string {
	claims := jwt.RegisteredClaims{ ... }
	if edit != nil { edit(&claims) }
	token := jwt.NewWithClaims(method, claims)
	token.Header["kid"] = authn.KeyID(pub)   // ← 正确的 kid
	s, err := token.SignedString(key)        // ← 错误的密钥/算法
	...
}
```

> `[5:41:12]` signed with another key, arg none, hs256 with our public key as the secret, another audience, no expiry at all, and garbage, **each of these is a real attack or a real bug that some JWT library somewhere has accepted at some point**,

**译文**：用另一把密钥签、`alg: none`、把我们的公钥当密钥的 HS256、换一个 audience、完全没有过期时间、以及一串垃圾。**这里每一行都是某个 JWT 库在某个时刻真的接受过的真实攻击或真实 bug。**

```go
tests := []struct{ name, token string; ok bool }{
	{"valid", valid, true},
	{"expired", issue(signer, user, now.Add(-20*time.Minute)), false},
	{"claims swapped", swapped, false},
	{"signed with another key", forge(jwt.SigningMethodEdDSA, otherKey, nil), false},
	{"alg none", forge(jwt.SigningMethodNone, jwt.UnsafeAllowNoneSignatureType, nil), false},
	{"HS256, public key as secret", forge(jwt.SigningMethodHS256, []byte(pub), nil), false},
	{"other audience", forge(...), false},
	{"no expiry", forge(...), false},
	{"not a JWT", "hello", false},
}
```

💡 这张表的设计有个名字：**"已知攻击语料库"**。它不是"测我的代码有没有 bug"，而是"**测我的代码有没有重犯历史上的每一个错**"。

而 `swapped` 那一行更妙：

```go
// Another user's header and claims, with the valid token's signature.
other := strings.Split(issue(signer, uuid.New(), now), ".")
swapped := other[0] + "." + other[1] + "." + strings.Split(valid, ".")[2]
```

**它把别人的 header+claims 和我们的签名拼在一起**——这是"签名覆盖了哪些字节"的直接检验。如果签名只覆盖了部分内容，这个令牌就能通过。

### 服务层测试：测行为，不测数据库

> `[5:59:46]` and test refresh reuse **the attack itself**, the same user logs in twice, **one session token gets stolen, the other is their laptop**, the real client refreshes and gets a current token,

**译文**：而 `TestRefreshReuse` 测的是**攻击本身**：同一个用户登录两次，**一个会话的令牌被偷，另一个是他的笔记本**。真客户端刷新，拿到一个当前令牌。

> `[6:00:05]` then **the fifth replace the stolen one and must be refused**, now the important part, **the current token which the real client holds must be dead too, because the whole family was revoked**,

**译文**：然后**小偷重放那个被偷的令牌，必须被拒绝**。现在说重要的部分：**真客户端手里的当前令牌也必须死掉，因为整个家族被撤销了。**

> `[6:00:24]` and **the laptop's session must still work**, save and run the service tests, verbose, allgreen, against a real postgres, and **look at the warning in the middle, refresh token reused**,

**译文**：而**笔记本那个会话必须仍然可用**。保存，跑服务测试，verbose，全绿，对着真实的 Postgres。**看中间那条警告：refresh token reused。**

```go
// 真客户端刷新 → 当前令牌
current, err := svc.Refresh(t.Context(), stolen.Refresh)
// 小偷偷到的旧令牌被重放 → 拒绝
if _, err := svc.Refresh(t.Context(), stolen.Refresh); !errors.Is(err, auth.ErrInvalidRefreshToken) {
	t.Fatalf("reused token: err = %v, want ErrInvalidRefreshToken", err)
}
// 家族全灭：当前令牌也死了
if _, err := svc.Refresh(t.Context(), current.Refresh); !errors.Is(err, auth.ErrInvalidRefreshToken) {
	t.Errorf("current token after reuse: err = %v, want ErrInvalidRefreshToken", err)
}
// 但只有那一个家族：笔记本没事
if _, err := svc.Refresh(t.Context(), laptop.Refresh); err != nil {
	t.Errorf("other session: %v", err)
}
```

💡 四个断言，**缺一个这个测试就不成立**：

| 断言 | 少了它会怎样 |
|---|---|
| 旧令牌被拒 | 检测根本没触发 |
| **当前令牌也死** | 只撤销了那一个令牌，**攻击者手里的拷贝还能用** |
| **笔记本仍可用** | 撤销范围写错（`revoke all user tokens`），**用户所有设备被踢** |
| 日志出现警告 | 检测发生了，但**没人知道** |

**第三个断言尤其值钱**：它排除了"一把梭全撤销"这个看起来能通过前两个断言的错误实现。**好测试的标志就是它能否决一个看似合理的错误答案。**

💡 **`-race` 下全绿**这个细节值得停一下。这一集里有两处并发：

1. `hashSlots` 这个 channel 信号量
2. 并行测试（`t.Parallel()` + 通过 `AUTH_TEST_DATABASE_URL` 连同一个库）

第二点尤其需要设计：`newUser` 用 `uuid.NewString() + "@example.com"` 生成邮箱，**所以并行测试永远不会撞邮箱**。如果用的是 `alice@example.com`，`t.Parallel()` 会直接变成"随机失败的测试套件"。

**测试里"随机化标识"不是图省事，是并行的前提。**

> `[5:58:08]` so **the tests never need the files in secrets**, **a keeper takes microseconds to make, so there's no reason to share one between tests**, two helpers, new user registers a user with a random email,

**译文**：所以**测试永远不需要 `secrets/` 里的文件**。**生成一对密钥只要几微秒，没有理由在测试之间共享一对。** 两个 helper：`newUser` 注册一个随机邮箱的用户。

💡 `ed25519.GenerateKey(nil)` 在测试里的三个好处：

1. **不需要文件** → 测试可以在任何机器上跑，不需要 `make keys`
2. **不共享密钥** → 测试之间没有隐藏耦合
3. **`t.Cleanup(pool.Close)`** → 每个测试一个池，测完就关

**"几微秒，所以没理由共享"** —— 这是一个很好的判断标准：**共享状态的成本不是创建成本，是耦合成本。**

---

## 18. 现场演示：从注册到抓住小偷

这一集的演示是一条完整的叙事线，而且是全集信息密度最高的部分。

### ① 注册：没有密码哈希出现在响应里

> `[6:00:57]` everything passes, **the hashing semaphore, the parallel tests, the pool, no races**, and a new user ID, and her email, **no password, and no hash**, she tries again with her email in different capitals,

**译文**：全部通过：**哈希信号量、并行测试、连接池，没有竞态。** 一个新的 user ID 和她的邮箱——**没有密码，也没有哈希**。她用不同大小写的邮箱又试了一次。

💡 这就是 §4 那三层防御的现场验证。`userResponse` 是**独立的 DTO**：

```go
type userResponse struct {
	ID        uuid.UUID `json:"id"`
	Email     string    `json:"email"`
	CreatedAt time.Time `json:"created_at"`
}
```

**不是 `authdb.User` 加 `json:"-"`，是一个只有三个字段的新类型。** "默认安全"的意思是：**要泄露得主动加一行代码，而不是主动删一行。**

### ② 邮箱大小写：`409` 和同一个账号

他先用同一个邮箱大写形式再注册一次，拿到 `409 conflict`，错误码是 `conflict`，而**不是**一个新建的用户。这就是 `citext` 在**线上行为**里的验证——不是看 SQL 定义，是看第二个请求的结果。同一个请求里，如果邮箱格式错**并且**密码太短，`ValidationError` 会**一次返回两个字段的问题**：

```json
{"error":{"code":"invalid_input","fields":{"email":"must be an email address…","password":"must be 12 to 128 characters long"}}}
```

### ③ 枚举测试：状态码相同，时间也相同

> `[6:01:50]` **whether the account exists the small differences are noise, and they don't follow the account**, **an attacker learns nothing about who has an account**, the real login, I keep the response in a variable and print it,

**译文**：**账号是否存在——那些小差异是噪声，而且不跟着账号走。攻击者学不到任何关于"谁有账号"的信息。** 真正的登录：我把响应存进一个变量然后打印出来。

💡 **"alternating"（交替）这个细节很关键**：如果先测 50 次 Alice 再测 50 次 Mallory，那么**任何随时间变化的因素**（数据库缓存变热、连接池建好、CPU 频率）都会被误读成"账号差异"。**交替发送把这类系统漂移变成了两个样本共同的噪声。**

**这是一个测量方法论，不只是测试技巧。**

### ④ 解一个 JWT：claims 是公开的

> `[6:02:12]` **an access token token type bearer expires in 900 seconds, which is 15 minutes**, and a refresh token, **43 characters of randomness**, let's split the two tokens into variables,

**译文**：**一个 access token、`token_type: bearer`、`expires_in: 900` 秒——也就是 15 分钟**；一个 refresh token，**43 个字符的随机串**。我们把两个令牌拆进变量。

💡 两个数字值得对一下：

- `900` 秒 = 15 分钟 = `config` 的默认 `AUTH_ACCESS_TOKEN_TTL`
- `43` 字符 = 32 字节的 base64url（无 padding：`ceil(32/3)*4 - 1 = 43`）

**这两个数字都不是"差不多"，它们是从两个不同的地方精确推出来的。** 演示里出现精确数字时，通常说明它是被算出来的，不是被凑出来的。

> `[6:02:45]` issued add, and the token id, **which is why nothing secret ever goes in there**, now a protected endpoint, me with the access token in the offer decision header Alice,

**译文**：`iat`，还有令牌 id。**这就是为什么里面永远不放任何秘密。** 现在是一个受保护的端点：`me`，把 access token 放在 Authorization 头里。

💡 现场 `base64 -d | jq` 是**最有说服力的一次演示**：观众亲眼看到 claims 明文可读，从此不会再把 JWT 当加密用。**"encode not encrypted" 这句话，看一遍胜过读十遍。**

### ⑤ `me`：不碰磁盘，不碰数据库

带令牌请求 `GET /v1/auth/me`，服务端做的事情是：读 header → 内存里验签 → 从 context 取用户 id → 查一次库拿邮箱 → 返回。**没有读私钥文件。**

💡 这是 §1 那个设计承诺的兑现：**热路径不查库**。`me` 确实查了一次库（拿用户信息），但**认证本身**（"这个请求是谁发的"）**只用了内存里的公钥和一次签名验证**。

### ⑥ 篡改令牌：改 6 个字符

他把令牌签名段的**最后 6 个字符换成 6 个 `a`**，再请求一次 `me`。客户端拿到的是 `401 invalid or expired access token`——**注意这个措辞：它没说"签名坏了"，只说"令牌没用"**。

> `[6:03:37]` **the services log says why, the signature is invalid**, 15 minutes later Alice's app refreshes, with r1, it gets a new pair, and I keep the new refresh token as r2,

**译文**：**服务日志说了原因：签名无效。** 15 分钟后 Alice 的 app 用 r1 刷新，拿到一对新的，我把新的 refresh token 记作 r2。

💡 **客户端看到 "invalid or expired"，日志里看到 "signature is invalid"** —— §8 那个双层 `%w` 的现场验证。**同一次失败，两种受众，两种信息量。**

### ⑦ 偷令牌：现场抓住

> `[6:03:55]` two different tokens, **r1 has been rotated**, but suppose **malware on Alice's phone** and in the services log, a warning, **refresh token reused, family revoked**, with Alice's user id,

**译文**：两个不同的令牌，**r1 已经被轮换**。但假设 **Alice 手机上装了恶意软件**——服务日志里出现一条警告：**refresh token reused, family revoked**，带着 Alice 的用户 id。

> `[6:04:11]` the family, and **two tokens revoked, r1 and r2, so r2, the token Alice's real app holds right now, is dead too**, Alice will have to log in again,

**译文**：家族，以及**两个令牌被撤销：r1 和 r2。所以 r2——Alice 真 app 此刻正持有的那个——也死了。Alice 必须重新登录。**

> `[6:04:48]` both revoked, and **the token hash column holds she 256 hashes, not the tokens we handed out**, **even someone with read access to this database can't log in as Alice**,

**译文**：两个都被撤销。**`token_hash` 列里存的是 SHA-256 哈希，不是我们发出去的那些令牌。** **即使有人能读这个数据库，他也无法以 Alice 的身份登录。**

💡 这是全集**证据链最完整的一次演示**，五层递进：

```
① 日志：refresh token reused, family revoked（检测发生了）
② 数据库：两行 revoked_at 非空（撤销落库了）
③ r2 失效（真用户被登出，损失有限）
④ 攻击者没有密码（无法恢复）
⑤ 库里只有哈希（即使有读权限也没用）
```

**每一层都是可独立检验的。** 这就是"安全功能"和"安全演示"的区别：**功能只需要说"我挡住了"，演示要能指着五样东西说"每一处都对得上"。**

💡 他当场把 PHC 字符串**逐段读出来**，和 §5 那张图一一对应。**这种"数据结构和它的语义对得上"的现场验证，比任何架构图都有说服力。**

---

## 19. 他明确留下的洞：caller 还是 `anonymous`

> `[5:56:58]` and vet everything, **one thing we deliberately didn't touch today, the wallet**, **its color function still says anonymous, so idempotency keys are still scoped to one shared color**,

**译文**：然后 vet 所有东西。**有一件事我们今天故意没碰：wallet。它的 `caller` 函数还是返回 `"anonymous"`，所以幂等键仍然被圈在一个共享的 caller 里。**

> `[5:57:14]` that changes in **episode 10**, when **the gateway verifies tokens at the edge**, the wallet will **wrap its routes in off ends required as a second line of defense**,

**译文**：这在**第十集**会变：当**网关在边缘验证令牌**时，wallet 会**把它的路由包进 `authn.Require`，作为第二道防线**。

> `[5:57:31]` and **color will return the user's id from the context**, the pieces it needs, the verifier and user id now exist, integration tests for the service, against the real off database,

**译文**：而 **`caller` 会从 context 里返回用户 id**。它需要的零件——verifier 和 `UserID`——现在已经存在了。然后是服务的集成测试，对着真实的 auth 库。

💡 这一集**做完了一半**，而且作者把另一半的接口**今天就准备好了**：

```
EP07 留下的两个洞：
  ① 任何人在调 API            → EP10 网关验令牌
  ② 幂等作用域全是 anonymous   → EP10 caller() 从 context 取 user id

EP08 提供的零件：
  · authn.Verifier   （一个只靠公钥验签的东西）
  · authn.Require    （一个能包住任何 handler 的中间件）
  · authn.UserID     （一个从 context 取用户 id 的函数）
```

**洞没补，但补它需要的每一块砖都已经烧好了。** 这是一个很好的"分层交付"示范：**一集只做一层，但这一层要交付完整的、可被下一层使用的接口。**

⚠️ 所以现在这个系统仍然是：**auth 服务能告诉你"你是谁"，但没有任何服务在问。** wallet 的 `POST /v1/transfers` 依然无鉴权。**EP10 之前，整个系统不能上公网。**

---

## 20. 我的补注

### ① `refresh_tokens` 没有 `CHECK` 约束，而 EP07 有

EP07 的 `idempotency_keys` 有一条很漂亮的约束：

```sql
CHECK ((status = 'completed') = (response_code IS NOT NULL))
```

但 `refresh_tokens` **一条 `CHECK` 都没有**。可以加的至少有：

```sql
CHECK (revoked_at IS NULL OR revoked_at >= created_at)
CHECK (rotated_at IS NULL OR revoked_at IS NULL OR rotated_at <= revoked_at)
CHECK (expires_at > created_at)
```

**为什么没加？** 我猜是因为**这几个字段的合法状态组合太多**（未轮换未撤销 / 已轮换未撤销 / 未轮换已撤销 / 都发生），而 `CHECK` 一旦写错就会在**生产写入时**炸——比 EP07 那个二值约束风险高得多。

💡 但有一条**几乎零风险、收益明确**的：

```sql
CHECK (expires_at > created_at)
```

它防的是"迁移时算错了 TTL"，而 §5 的 `decodeHash` 已经证明作者**在意"被错误迁移破坏的数据"**。**这里是一个可以更严格却没严格的地方。**

### ② `RevokeFamilyOf` 的子查询有 TOCTOU 风险吗

```sql
-- name: RevokeFamilyOf :execrows
UPDATE refresh_tokens SET revoked_at = now()
WHERE revoked_at IS NULL
  AND family_id = (SELECT t.family_id FROM refresh_tokens t WHERE t.token_hash = $1);
```

`logout` 走的是 `RevokeFamilyOf`——**没有 `FOR UPDATE`，也没有事务**。

风险场景：logout 的这条 `UPDATE` 和一次 `Refresh` 并发。`Refresh` 里是 `SELECT ... FOR UPDATE` 拿到行锁 → 检查 `revoked_at` → `Rotate` → `CreateRefreshToken` → commit。

如果 logout 的 `UPDATE` 在 `Refresh` 读之后、写之前执行，它会**阻塞在那把行锁上**，等 `Refresh` 提交后才执行——**结果是正确的**（新令牌也被撤销，因为 `family_id` 相同，且 `UPDATE` 会重新求值）。

反过来，如果 `Refresh` 在 logout 之后才拿到锁，它会读到 `revoked_at` 非空 → 返回 `ErrInvalidRefreshToken`。**也正确。**

💡 所以这里**恰好是安全的**，依赖的是 Postgres 的 `READ COMMITTED` 下 `UPDATE` 会重新检查 `WHERE`（EvalPlanQual）。**但它是"恰好安全"，不是"显然安全"**——因为 logout 没走事务、也没有注释说明这个推理。**如果哪天有人把 `RevokeFamilyOf` 改成先 `SELECT` 再 `UPDATE`，这把锁就没了。**

**这一集最值得抄走的工程习惯，是 EP07 里那些注释："the caller commits it, the caller retries it"。这里缺一句同样的注释。**

### ③ ECDSA/EdDSA 的 `kid` 与"多把公钥"

`Verifier` 只持**一把**公钥，`kid` 对不上就拒。作者说"轮换时会同时接受新旧"，但**代码里没有实现**：

```go
type Verifier struct {
	key    ed25519.PublicKey
	keyID  string
	parser *jwt.Parser
}
```

要真轮换，需要 `map[string]ed25519.PublicKey`。**这是"为一个未来动作预留了字段，但没预留结构"**——一半的准备。

💡 这不算错（YAGNI），但值得知道：**`kid` 存在，让"将来加轮换"不需要改令牌格式；但"将来加轮换"本身还是要改 `Verifier`。** 真正省掉的成本是**已发出的令牌不需要重签**——这一点其实很重要，因为 access token 只活 15 分钟，重签的成本本来也低。**所以 `kid` 在这里更像一个"便宜的保险"。**

### ④ `hashSlots` 的容量是 `GOMAXPROCS`，但它限制的是内存不是 CPU

```go
var hashSlots = make(chan struct{}, runtime.GOMAXPROCS(0))
```

`GOMAXPROCS` 是**并行 Go 代码的线程数**，默认等于 CPU 核数。用它当"同时进行的哈希数"是合理的（argon2 本身也用 `Threads=4` 并行），但它和**内存上限**的关系是间接的：

```
峰值哈希内存 ≈ GOMAXPROCS × 64 MiB
```

8 核 → 512 MiB 固定峰值；32 核 → 2 GiB。**在容器里 `GOMAXPROCS` 默认不感知 cgroup 限制**（Go 1.25 之前），所以一个 32 核的宿主机上跑一个 512 MiB 限制的容器，这个数字会**严重超配**。

💡 更稳的写法是把容量做成配置，或者用 `automaxprocs` 让 `GOMAXPROCS` 跟随 cgroup。**这是"照着核数设并发"的经典陷阱：核数不等于你被允许用的内存。**

### ⑤ 为什么 `Register` 的校验在哈希之前

```go
if err := v.Err(); err != nil { return User{}, err }   // 先校验
hash, err := HashPassword(ctx, password)              // 后哈希
```

顺序不能反：**哈希要 50 毫秒，而且占一个信号量槽位。** 如果先哈希再校验，一个只会发垃圾请求的攻击者就能用**无效请求**把信号量占满——**这是一种不需要认证的 DoS。**

**"校验先于昂贵操作"是一条通用规则**，但它在有信号量的系统里从"性能优化"升级成了"可用性要求"。

### ⑥ `me` 端点是唯一查库的认证路径

```
POST /login   → 查库（必须）
POST /refresh → 查库 + 行锁
POST /logout  → 查库
GET  /me      → 验签（0 IO）+ 查库（拿用户信息）
```

**`me` 本来可以不查库**——JWT 里已经有 `sub`（用户 id）。但它查了，因为它要返回**邮箱和 `created_at`**，而那些不在 claim 里。

💡 这是一个**正确的取舍**：claim 里只放"认证需要的东西"（id、过期、iss、aud），**不放"业务想展示的东西"**。理由：claim 是**任何持有令牌的人**都能读的，而且是**签发后不能改**的。把邮箱塞进 claim 会让"用户改邮箱"这件事变成"等 15 分钟"。

**"认证令牌不是用户档案"** —— 这条边界值得写下来。

---

## 21. 演进图：auth 在系统里的位置

```
EP04–EP07                          EP08                          EP10（预告）
────────────────────────────────────────────────────────────────────────────
platform/                          platform/
  apperr                             apperr + ErrUnauthenticated
  httpx                              httpx + 401
  logging                            logging（user_id 进 ctx）
  postgres                           postgres
                                     authn ←── 新包，只依赖公钥
                                       │
wallet ── caller() = "anonymous"      │              wallet ── caller() = UserID(ctx)
  └ idempotency scope = anonymous     │                └ Require 作为第二道防线
                                      ▼
                              ┌── auth 服务 :8082 ──┐
                              │  users             │
                              │  refresh_tokens    │
                              │  私钥（签名）        │
                              └────────────────────┘
                                      │ 公钥
                                      ▼
                               gateway（EP10）验签在边缘
```

**四条依赖，全部单向**：

| 从 | 到 | 允许吗 |
|---|---|---|
| auth | platform | ✅ |
| wallet | platform/authn | ✅ |
| wallet | auth | ❌ **永远不行** |
| auth | wallet | ❌ |

💡 最后一行是这一集**架构上最重要的一句话**：`authn` 放在 platform 而不是 `internal/auth`，**唯一理由就是"别人要能用，但不能 import 我"**。如果放在 `internal/auth` 里，wallet 要么复制一份验签代码（然后两份漂移），要么 import auth（然后两个服务在代码层面焊死）。

**"这个包该放哪"的答案，往往不是"它逻辑上属于谁"，而是"谁需要用它，以及它不该依赖谁"。**

---

## 22. 自测题

1. 为什么"一个长效 JWT"不行？为什么"纯数据库 session"也不行？两个理由分别是什么？
2. 为什么 access token 的 TTL 被限制在 `1m`–`1h`？如果把上限去掉，会出什么事？
3. `citext` 相比 `lower(email)` 唯一索引，真正的优势是什么？（提示：不是性能）
4. 为什么 refresh token 用 SHA-256 而密码用 argon2id？如果反过来会怎样？
5. PHC 字符串里为什么要带参数？如果参数存在配置文件里，升级参数时会怎样？
6. `hashSlots` 的 `select` 里为什么要有 `ctx.Done()` 分支？去掉会发生什么？
7. HS256 和 EdDSA 的区别，为什么说"HS256 让每个验证者都成了签发者"？
8. `alg: none` 和"用公钥当 HMAC 密钥"这两个攻击的共同点是什么？防御它们的**一句话规则**是什么？
9. `Issue` 为什么把 `now` 作为参数？除了测试，还有什么好处？
10. `dummyHash` 防的是什么攻击？为什么它的密码要是随机的？
11. 为什么注册会泄露"邮箱已存在"而登录不会？这个不对称是疏忽还是取舍？
12. refresh 复用检测里，为什么必须撤销**整个家族**而不是只撤销被复用的那个令牌？
13. 如果 `Refresh` 里没有 `SELECT ... FOR UPDATE`，两个标签页同时刷新会发生什么？
14. 复用检测的代码里，为什么要在 `return ErrInvalidRefreshToken` **之前** `tx.Commit()`？只用 `defer tx.Rollback()` 会怎样？
15. `TestRefreshReuse` 的四个断言分别否决了哪种错误实现？特别是"笔记本仍可用"那一条。
16. 为什么造假令牌时要把**正确的 `kid`** 放进 header？
17. 为什么 `authn` 放在 `platform` 而不是 `internal/auth`？如果放错，EP10 会遇到什么问题？
18. logout 之后那个 access token 还能用多久？要彻底解决需要付出什么代价？
19. 为什么 `userResponse` 是一个独立类型，而不是给 `authdb.User` 加 `json:"-"`？
20. 这一集结束时，系统还缺哪两块才敢上公网？
