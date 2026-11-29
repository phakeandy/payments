# EP23 讲义：Kubernetes（六个服务离开 Docker Compose）

- **视频** `18:13:52 – 18:59:46`（45 分）｜分支 `ep23` ｜ diff：`+584 / -0`（16 个文件）
- **转录** `media/ep23.txt`（186 句，5,291 词）
- 时间戳是视频绝对时间
- 区间取自 `tools/episodes.tsv`（`18:13:52 – 18:59:46`）；转录首句 `[18:13:52]`、末句 `[18:59:39]`，两端都对得上

一句话：**这一集一行业务逻辑都没写，只换了一个运行环境——而这次换环境之所以能成功，全靠 EP16 那五张答卷（`/healthz`、`/readyz`、SIGTERM drain、`-migrate`、`-X main.version`）早就答完了。**

> 这一集真正的技术高潮不是 Helm，也不是 HPA，而是**六行补丁**：给 gRPC server 加 `MaxConnectionAge: 30s`。没有它，自动扩容出来的 wallet pod 会一直 ready 而空闲，扩容变成一个自我欺骗的仪表盘。

> 最诚实的一句是 `[18:33:17]` 的自嘲：**startup probe 正是 EP16 说"我们不需要"的那个东西**。同一段代码，换一个运行环境就需要不同的保护。

```
git diff --stat origin/ep22..origin/ep23 | tail -1
 16 files changed, 584 insertions(+)
```

16 个文件，**没有一个在钱那条线上**：

| 目录 | 文件 | 作用 |
|---|---|---|
| `deploy/kind/` | `cluster.yaml`、`infra.yaml` | 笔记本上的三节点集群、集群内基础设施 |
| `deploy/helm/payments/` | `Chart.yaml`、`values.yaml`、`values-kind.yaml`、5 个模板 | 一张 chart 管六个服务 |
| `internal/` | `grpcx/interceptors.go`、`natsx/natsx.go`、`notification/consume.go`、`webhook/fanout.go` | 连接老化 + 等 stream |
| 根目录 | `Makefile` | `k8s-secrets`、`images`、`deploy` |

---

## 0. 路线图

> `[18:14:08]` Today, our **six services** leave Docker Compose and move into Kubernetes with **rolling updates that drop nothing** and a wallet that scares itself.

> **译文**：今天，我们的六个服务离开 Docker Compose，搬进 Kubernetes——滚动发布一个请求都不丢，还有一个会自己吓自己的钱包。

> `[18:14:45]` And **autoscaling**, which turns out to need **a change in our gRPC server**.

> **译文**：还有自动扩容——结果它需要我们先改 gRPC server。

💡 `which turns out to need` 这半句是全集的伏笔。**自动扩容不是纯运维配置**：副本数变了，但调用方不知道有新副本，扩容就白扩。**这一集唯一一处应用代码性质的改动，就是为这件事的。**

---

## 1. 为什么 Kubernetes，以及什么时候别碰

> `[18:14:50]` **Compose has served us well**, but it runs containers on one machine, and that machine is a **single point of failure**.

> **译文**：**Compose 一直很好用，但它在一台机器上跑容器，而那台机器是一个单点故障。**

> `[18:14:58]` Kubernetes takes a different approach, **we declare what we want**, and controllers **keep the cluster that way**, all the time.

> **译文**：**Kubernetes 走另一条路：我们声明想要什么，控制器就一直让集群保持那个样子。**

💡 `all the time` 是重点。Compose 的 `restart: unless-stopped` 也"一直"，但它只在一台机器上做，而且只知道"容器退出了要重启"。**Kubernetes 的循环比较的是"声明"和"现状"，所以它能修的东西多得多：节点没了、副本少了、配置变了。**

> `[18:15:17]` It rolls out new versions **one pod at a time**, and only as fast as the new pods **become ready**.

> **译文**：**它一次一个 pod 地发布新版本，而且速度只取决于新 pod 什么时候变 ready。**

💡 这一句就是滚动更新的全部定义：**速度由 readiness 决定，不由时钟决定**——直接接上 EP16 的 `/readyz`。

> `[18:15:46]` A small team with **one service on one machine** **doesn't need any of this**.

> **译文**：**一个小团队，一个服务，一台机器——完全不需要这些东西。**

> `[18:15:59]` We have six services, a **database each**, and money that must keep moving during deploys, so for us, it **earns its keep**.

> **译文**：**我们有六个服务、每个一个数据库，还有"发布期间钱必须继续走"这个要求，所以对我们来说，它值这个价。**

> `[18:16:21]` We're learning Kubernetes because it's what **most payment companies end up running**, and because everything we've built, the probes, the draining, the config from the environment, is **exactly what it expects**.

> **译文**：我们学 Kubernetes，是因为**大多数支付公司最后都在跑它**，也因为**我们建起来的每一样东西——探针、drain、从环境变量来的配置——正是它所期望的。**

💡 这是这一集的**合法性论证**：不是"Kubernetes 很酷"，而是"**过去 22 集做的东西恰好就是它要的接口**"。所以 diff 只有 584 行，其中 500 行是 YAML。

中间档他也点了名（`[18:16:07]` 的 Cloud Run / ECS on Fargate / Fly.io），并说 **many companies should stop there**——**少见的"劝你别用"**。

| 判据 | 一台机器够 | 需要编排器 |
|---|---|---|
| 服务数 | 1–2 | 6+ |
| 发布时能停机吗 | 能 | **不能（钱在流）** |
| 机器挂了怎么办 | 重启机器 | **pod 在别处起来** |
| 谁运维控制面 | — | 自己或云厂商 |

---

## 2. 九个对象：全是"我想要什么"的记录

> `[18:16:43]` pods are **replaced, never repaired**, a deployment says keep end pods of this template running, and **how to roll out a new one**.

> **译文**：**pod 是被替换的，从来不被修理**。deployment 说"让这个模板的 N 个 pod 一直跑着"，以及"怎么发布一个新的"。

💡 **"replaced, never repaired"（被替换，不被修理）** 是理解 Kubernetes 的第一句话，也是它和"登到服务器上修一下"的分界线。`keep end pods` 是 `keep N pods` 的误听——`N` 被念成了 `end`。

> `[18:16:51]` A service is a **stable name and address** in front of a changing set of pods, which it **finds by their labels**. Config maps and secrets hold settings and credentials as environment variables or as files. A stateful set gives pods a stable name,

> **译文**：**service 是挡在一组不断变化的 pod 前面的、稳定的名字和地址**，它靠 label 找到这些 pod。

| 对象 | 一句话 | 这一集里谁用它 |
|---|---|---|
| **Pod** | 一个或多个容器，一个 IP；**被替换，不被修理** | 由 Deployment 生成 |
| **Deployment** | 保持 N 个副本，管滚动发布 | 六个服务各一个 |
| **Service** | 稳定名字 + 地址，按 label 选 pod | 六个 + `wallet-grpc` + `gateway-public` |
| **ConfigMap** | 配置，环境变量或文件 | 每个服务一个，另加 `postgres-init` |
| **Secret** | 凭据，base64 编码（**不是加密**） | 13 个 |
| **StatefulSet** | 稳定名字 + 自己的盘 | `postgres`、`nats` |
| **HPA** | 按 CPU 扩缩副本 | 只有 `wallet` |
| **PDB** | 自愿中断时最多掉几个 | 六个都有 |
| **NetworkPolicy** | 谁能连谁 | `infra` 一个 |

💡 表里**没有 Ingress、没有 Job、没有 CronJob**。这一集刻意只用最小集合：**能讲清"钱在滚动发布里不丢"就够了**——Ingress 在 §20 被明确列为"生产才需要"。

---

## 3. kind：一台笔记本上的三节点集群

先要停掉 compose 的基础设施，否则两份 Postgres 会在内存上打架。然后两个工具：kind 和 Helm。kind 把每个节点做成一个 Docker 容器，跑着和真节点一样的 kubelet 与容器运行时。

> `[18:18:10]` and **CI can run it too**. MiniCube, K3D, and Docker Desktop's built-in cluster work as well. The point is **a real, multi-node cluster, not a simulation**. It's config in deploy slash kind slash cluster dot yml. One control plane,

> **译文**：**CI 也能跑它。** minikube、k3d、Docker Desktop 自带的集群也行。**重点是一个真的、多节点的集群，不是模拟。**

💡 "**not a simulation**" 是选 kind 的全部理由：`kubectl` 的 API 是真的，调度是真的，`NetworkPolicy` 是真的被网络插件执行的——**所以后面"删 pod"、"断网络"的演示才有意义。**

```yaml
# deploy/kind/cluster.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: payments
nodes:
  - role: control-plane
    # The gateway's NodePort, on this machine's port 8080, for this machine
    # only. In a cloud, a load balancer does this job.
    extraPortMappings:
      - containerPort: 30080
        hostPort: 8080
        listenAddress: 127.0.0.1
  # Two workers, so replicas can spread out, and a node can go away.
  - role: worker
  - role: worker
```

> `[18:18:31]` The control plane container's **port 3080** appears on this machine's port 8080, **on localhost only**. That's where we'll put the gateways node port.

> **译文**：**控制面容器的 30080 端口出现在这台机器的 8080 端口上，只监听 localhost。** 我们的网关 NodePort 就放在那儿。

💡 转录把 `30080` 念成了 `3080`。**看 YAML 就知道是 30080**：NodePort 的范围是 30000–32767，**3080 根本不在里面**。而 `listenAddress: 127.0.0.1` 是个安全细节——**这个支付系统默认不对局域网暴露。**

创建集群会起三个容器、引导控制面、装网络插件和存储 provisioner。控制面里有 API server、etcd（转录成 `HCD`）、scheduler、controller manager。

> `[18:19:39]` and **fix the difference**. On every node, the kubelet starts the pods it's given, and reports back that loop desired state against actual state forever **is the whole idea**.

> **译文**：然后**修掉这个差**。在每个节点上，kubelet 启动分给它的 pod 并回报。**"期望状态对实际状态，永远循环"——这就是全部思想。**

💡 这半句是**整集唯一一句可以当定义用的话**：它同时解释了自愈、滚动更新、HPA 和 PDB——**它们都是同一个循环的不同输入。**

---

## 4. namespace、ConfigMap、Secret

> `[18:20:04]` Everything of ours goes in a **namespace called payments**. It keeps our objects apart from the systems, and in a shared cluster, it's where **permissions and quarters are attached**.

> **译文**：**我们的东西全部放进一个叫 payments 的 namespace。** 它把我们的对象和系统对象分开；而在共享集群里，**权限和配额是挂在它上面的。**

💡 `quarters` = **quotas**（ResourceQuota）。这一句点出 namespace 的三重身份：**命名空间、权限边界、配额边界。**

> `[18:20:31]` find to put in our chart, secrets hold keys, certificates and passwords, and a warning that surprises people, a secret's values are **base64**, which is **an encoding, not encryption**. What protects a secret is who may read it,

> **译文**：**Secret 放密钥、证书和密码**。还有一个让人吃惊的警告：**Secret 的值是 base64——那是一种编码，不是加密。**

💡 `find to read` 大概是 **`fine to read`**。而这句话值得贴在每个用 Secret 的人桌上：`echo <value> | base64 -d` 就能还原，**所以 Secret 的安全性 100% 来自"谁能读它"。**

> `[18:20:57]` And they never go in git, not in the chart, and not in a values file. **Base64 in a repository** is **a leak with extra steps**. In production,

> **译文**：而且**它们永远不进 git**——不进 chart，也不进 values 文件。**仓库里的 base64 就是"多绕了几步的泄漏"。**

💡 这是 EP16 §10 那个私钥事故的直接回声：**那次是私钥被烤进镜像层，这次是私钥被 base64 进 git——两次都是"看起来藏起来了"。** 真正的防线是 RBAC、etcd 静态加密、以及只把 Secret 挂进需要它的 pod。

### 4.1 `create --dry-run | apply`：一行，幂等

```make
# Create, then apply: the same line creates an object the first time, and
# updates it every time after.
KUBE_APPLY := --dry-run=client -o yaml | kubectl apply -f -

.PHONY: k8s-secrets
k8s-secrets:
	@kubectl create secret generic postgres --from-literal=password=payments $(KUBE_APPLY)
	@kubectl create secret generic auth-private-key \
		--from-file=private.pem=secrets/auth_ed25519.pem $(KUBE_APPLY)
	@kubectl create secret generic auth-public-key \
		--from-file=public.pem=secrets/auth_ed25519.pub.pem $(KUBE_APPLY)
	@for s in gateway wallet auth transfer notification; do \
		kubectl create secret generic $$s-tls --from-file=secrets/tls/$$s $(KUBE_APPLY); \
	done
	@for s in wallet auth transfer notification webhook; do \
		kubectl create secret generic $$s-db \
			--from-literal=url=postgres://$${s}_app:$${s}_app@postgres:5432/$$s?sslmode=disable \
			--from-literal=owner-url=postgres://$${s}_owner:$${s}_owner@postgres:5432/$$s?sslmode=disable \
			$(KUBE_APPLY); \
	done
```

💡 **`$(KUBE_APPLY)` 是整个 Makefile 最优雅的一处复用**：它让"幂等"变成一条命令的属性，而不是每个调用者要记住的事。**九行 secret，一条幂等规则。**

> `[18:22:17]` **13 secrets**, ubicontrol get secrets lists their names, types, and how many keys each holds, and **never their values**, notice we never print one, a secret dumped as yaml in a terminal,

> **译文**：**13 个 secret**。`kubectl get secrets` 列出它们的**名字、类型、每个有几个 key——从不列值**。注意我们一个都没打印过。

数一下这 13 个，每一类都有理由：

| 类别 | 数量 | 为什么 |
|---|---|---|
| `postgres` 超级用户密码 | 1 | StatefulSet 的 `POSTGRES_PASSWORD` |
| `auth-private-key` / `auth-public-key` | 2 | **分开**：只有 auth 挂私钥，其它五个挂公钥 |
| `<svc>-tls`（gateway/wallet/auth/transfer/notification） | 5 | EP21 的 mTLS，每个服务一套 |
| `<svc>-db`（wallet/auth/transfer/notification/webhook） | 5 | 两个 key：`url`（app）和 `owner-url`（迁移） |

> 1 + 2 + 5 + 5 = **13**。

**app / owner 分开**是 EP16 迁移纪律的延续，但这里多了一个后果：**owner 的凭据只挂在 initContainer 上**（§7.5），**服务容器永远拿不到 schema 的写权限。**

> `[18:22:52]` in Kubernetes, a **service named wallet** is reachable as wallet in its namespace, as long as our services are called exactly what our services are called, **the same certificates just work**. Now the infrastructure,

> **译文**：**在 Kubernetes 里，一个叫 wallet 的 service 在它的 namespace 里就能用 `wallet` 访问到**——只要我们的服务名和证书里的名字一一对应，**同一套证书直接就能用。**

💡 这是整集**最省事的一处**，但不是运气：

```
EP21 的 CA：  每个服务的证书里写着它的名字（wallet、transfer……）
compose：     服务名 = DNS 名（wallet）
Kubernetes：  Service 名 = DNS 名（wallet）
              ↓
        证书里的 SAN 在两个环境都成立 → 零改动迁移
```

**如果当初证书是按 IP 签的，这一集就得多写一整节。**

---

## 5. 基础设施：StatefulSet、PVC 和"跑数据库是一份工作"

> `[18:23:10]` our services are stateless, but **Postgres and NATS are not**, and pods are catalytic, **replaced at any time**. A stateful set gives a pod a stable name, Postgres-0,

> **译文**：**我们的服务是无状态的，但 Postgres 和 NATS 不是；而 pod 是"牲口"，随时会被替换。**

💡 `catalytic` 是 **`cattle`**（牲口，对应 pets）的误听——和 §2 的 "replaced, never repaired" 是同一个比喻。StatefulSet 给 pod 一个稳定名字（`postgres-0`）和**每次回来都一样的盘**（PVC，2 GiB）。

> `[18:24:13]` **running a database well in Kubernetes is a job, not a manifest**, deploy slash kind slash infra dot yaml, Postgres first, a stateful set with one replica, the same image as compose,

> **译文**：**在 Kubernetes 里把数据库跑好是一份工作，不是一个 manifest。**

💡 这是对"Kubernetes 什么都能跑"的直接反驳：**能跑 ≠ 跑得好**。备份、故障切换、升级、调参，每一样都是单独的工程——**所以生产里用托管服务或 operator（CloudNativePG），笔记本上用单副本。**

```yaml
# deploy/kind/infra.yaml 里 Postgres 的关键几行
        - name: postgres
          image: postgres:17-alpine
          # Room for every pool, plus the extra pods of a rolling update.
          args: ["-c", "max_connections=200", "-c", "shared_preload_libraries=pg_stat_statements"]
          readinessProbe:
            exec: {command: ["pg_isready", "-U", "payments", "-h", "127.0.0.1"]}
            periodSeconds: 5
  volumeClaimTemplates:
    - metadata: {name: data}
      spec:
        accessModes: [ReadWriteOnce]
        resources: {requests: {storage: 2Gi}}
```

> `[18:24:30]` and **room for 200 connections**, our pods can add up to more than a hundred, and a rolling update briefly runs extra pods, **each with a pull of its own**,

> **译文**：**留出 200 个连接**——我们的 pod 加起来能超过一百个，而且滚动更新期间会短暂多跑几个 pod，**每个都有自己的连接池**。

💡 这是**容量算法而不是拍脑袋**：六个服务 × 2 副本 × 每副本池上限（EP22 定过）+ 滚动更新的额外 pod > 100，所以 `max_connections=200`。`pull` 是 **`pool`**。**和 EP16 §7 "位置比数值重要"是同型推理：不是"200 够大"，而是"200 = 峰值 pod 数 × 池上限 + 余量"。**

> `[18:25:17]` so **a plain deployment, with no disk**, NATS as a stateful set, with JetStream storing its streams on a claim of its own, and **ready only once JetStream is**,

> **译文**：**所以它只是一个普通 Deployment，没有盘**。NATS 是 StatefulSet，JetStream 把 stream 存在它自己的 claim 上，**而且只有 JetStream 就绪了它才 ready**。

**"这个组件丢了能不能接受"决定了它有没有盘：**

| | Redis | NATS |
|---|---|---|
| 类型 | **Deployment** | **StatefulSet** |
| 有盘吗 | **没有** | **有（1 GiB）** |
| 丢了会怎样 | 缓存重建、限流计数重来（**EP07：缓存允许失败**） | **JetStream 的 stream 没了 → 事件丢失** |
| readiness | 什么都没配 | `/healthz?js-enabled-only=true` |

Redis 丢了只是变慢，NATS 丢了是**丢钱的通知**——所以一个无盘、一个带盘。

---

## 6. 一张 chart，六个服务

> `[18:26:26]` **customize is plain YAML** plus patches per environment, and it's built into kubectl control, but we drive **six nearly identical deployments**, Helm renders go templates from values, so our six services,

> **译文**：**Kustomize 是纯 YAML 加按环境的 patch，而且内建在 `kubectl` 里；但我们要驱动六个几乎一模一样的 deployment。**

> `[18:26:43]` which all have the same shape, **become one template and a loop**, Helm also tracks releases, install upgrade, history and rollback, so we always know what's deployed, and **what was there before**,

> **译文**：**它们形状完全一样——变成了一个模板加一个循环**。Helm 还跟踪 release：install、upgrade、history、rollback，**所以我们永远知道现在部署的是什么，以及之前是什么。**

💡 `customize` = **Kustomize**。分工不是审美问题：

| | Kustomize | Helm（选的） |
|---|---|---|
| 复用机制 | **patch**（覆盖） | **模板 + values**（生成） |
| 六个同形服务 | 六份 base + patch | **一个 range 循环** |
| 发布历史 | **没有** | **release + revision** |
| 回滚 | apply 回旧版本 | **`helm rollback`** |

**决定性的是最后一行**——§16 演示坏部署回滚时，`helm rollback` 是唯一能连 ConfigMap 一起退的工具。

> `[18:27:00]` **one values file** says what's true everywhere, and a small file per environment says only what's different, and our warning templates are code, **keep them boring, link them**,

> **译文**：**一个 values 文件说"到处都成立的事"，每个环境一个小文件只说"不一样的事"。** 我们的模板**是代码——让它无聊，lint 它**。

💡 `our warning templates` 里 `warning` 是 `our` 的复读。三条忠告**每一条都对应这一集的一个实践**：keep them boring（模板里只有 `range` + `include`）、lint them（`helm lint`）、read what they produce（`helm template`，不需要集群）。

> `[18:27:31]` that's all a chart needs to be a chart, values dot YAML, the image, our repository, and **a tag which is required and never latest**, with latest two nodes can run **two different builds under one name**,

> **译文**：**一个必填、且永远不是 `latest` 的 tag**——用 `latest`，**两个节点可能在同一名字下跑两个不同的构建**，而且没人说得出线上跑的是哪个版本。

```yaml
# deploy/helm/payments/values.yaml
image:
  repository: payments
  tag: ""  # the version to run: required, and never latest
  pullPolicy: IfNotPresent

env:
  APP_ENV: production
  LOG_FORMAT: json

# How long a stopping pod keeps serving after its readiness fails.
drainDelay: 5s
```

> `[18:28:39]` that production will correct, **requests are what the scheduler reserves** for a pod, and what the autoscaler measures against, **the memory limit is a hard ceiling**, past it,

> **译文**：**requests 是调度器为 pod 预留的量，也是自动扩缩器衡量的基准**；**memory limit 是一道硬天花板**，超过它——

> `[18:28:54]` **the kernel kills the container**, and no CPU limit, on purpose, a CPU limit for TLS are busy service **even when the node is idle**, the wallet with its gRPC port,

> **译文**：**内核杀掉这个容器。而 CPU 故意不设 limit：CPU limit 会限流一个繁忙的服务，即使节点是空闲的。**

💡 `TLS are busy` = **"throttles a busy"**。机制值得展开：

```
memory limit → 超过 = OOMKilled（二值，硬）
CPU limit    → 超过 = 被 cgroup 限流（CFS quota，按 100ms 周期切片）
               → 即使节点还有 90% 空闲，这个 pod 也在等下一个周期
```

**所以延迟敏感的服务被 throttling 的症状是 p99 莫名变差，而 CPU 利用率看起来不高。**

| 字段 | 谁在用 | 超了会怎样 | 这一集的设置 |
|---|---|---|---|
| `requests.cpu` | **调度器**挑节点；**HPA** 算百分比 | Pending | wallet 50m，gateway 25m |
| `requests.memory` | 调度器 | Pending | 32Mi，auth 128Mi |
| `limits.memory` | **内核** | **OOMKilled** | 全部 256Mi |
| `limits.cpu` | **cgroup** | **被限流**（不是被杀） | **故意不设** |

环境变量的部分值得单看一眼——这是 EP16 结尾"按名字启动、按名字连接"的落地：

```yaml
    env:
      GATEWAY_WALLET_ADDR: dns:///wallet-grpc:9081   # ← 注意 -grpc
      GATEWAY_WALLET_URL: http://wallet:8081
      GATEWAY_AUTH_URL: http://auth:8082
      GATEWAY_TRANSFER_URL: http://transfer:8083
```

**`dns:///` 三个斜杠还在，但 `wallet:9081` 变成了 `wallet-grpc:9081`**——因为 gRPC 需要 headless service（§9）。**整个迁移里唯一变化的地址，变的是"哪个 service"，不是"哪个主机"。**

---

## 7. 模板逐段读

### 7.1 `_helpers.tpl`：三个具名片段

```yaml
{{/* The labels that find a service's pods: its name, in this release. */}}
{{- define "payments.selector" -}}
app.kubernetes.io/name: {{ .name }}
app.kubernetes.io/instance: {{ .root.Release.Name }}
{{- end -}}

{{/* Every object's labels: the selector's, and what made it. */}}
{{- define "payments.labels" -}}
{{ include "payments.selector" . }}
app.kubernetes.io/part-of: payments
app.kubernetes.io/version: {{ .root.Values.image.tag | quote }}
app.kubernetes.io/managed-by: {{ .root.Release.Service }}
{{- end -}}

{{/* A service's environment: everyone's, then its own, which wins. */}}
{{- define "payments.env" -}}
{{ upper .name }}_DRAIN_DELAY: {{ .root.Values.drainDelay | quote }}
{{- range $key, $value := merge (dict) .svc.env .root.Values.env }}
{{ $key }}: {{ $value | quote }}
{{- end }}
{{- end -}}
```

| 片段 | 被谁用 | 关键点 |
|---|---|---|
| `payments.selector` | Service 和 Deployment 的 `selector` | **只放身份**：名字 + release |
| `payments.labels` | 每个对象的 `metadata.labels` | selector + 元信息：part-of、version、managed-by |
| `payments.env` | ConfigMap 的 `data`、Pod 的 checksum | 先 drain，再合并 |

💡 **为什么 selector 和 labels 要分成两个**：`Deployment.spec.selector` 是**不可变**的。如果 selector 里塞了 `version`，**每次升级 tag 都会让 `helm upgrade` 报 "field is immutable"**——所以 version 只能出现在 labels 里。**这是 Helm chart 最常见的坑之一，这里靠分层避开了。**

💡 `merge (dict)` 里的那个空 `(dict)` 不是装饰：`merge` 会改它的第一个参数，**传空 dict 是为了不污染 `.root.Values.env`**——否则第一个服务渲染时就把全局 env 改掉了。**这是 Helm 模板里最隐蔽的一类 bug：渲染顺序依赖。**

### 7.2 `deployment.yaml`：滚动策略与 checksum

```yaml
spec:
  {{- if not $svc.autoscaling }}
  replicas: {{ $svc.replicas }}
  {{- end }}
  # One new pod at a time, and an old one goes only once a new one is ready.
  strategy:
    rollingUpdate: {maxSurge: 1, maxUnavailable: 0}
```

> `[18:30:50]` deployment dot yaml, the same loop, **the tag is required, M fails right here** without one, a deployment named after the service, with its replicas, **unless an autoscaler owns them**,

> **译文**：**tag 是必填的——没有它，Helm 就死在这一行**。一个以服务命名的 Deployment，带它的副本数——**除非自动扩缩器拥有它们**。

💡 `M fails right here` = **"Helm fails right here"**。`required "set image.tag"` 就是 §6 那条"tag 必填"的实现：**没有 tag，渲染直接失败，而不是悄悄用 `latest`。**

而 `{{- if not $svc.autoscaling }}` 把 replicas 的**所有权**从 chart 移交给 HPA。没有它，每次 `helm upgrade` 都会把副本数改回 2——**§17 会专门讲这个交接的坑。**

> `[18:31:06]` in the rollout strategy, **one extra port at a time**, and never fewer ready pods than we asked for, **a checksum of the environment goes on the port template**,

> **译文**：滚动策略里，**一次只多一个 pod，而且 ready 的 pod 永远不少于我们要求的数量**；**环境变量的校验和放在 pod 模板上**。

💡 `one extra port` = **`one extra pod`**（`maxSurge: 1`），`the port template` = **`the pod template`**。两个设置是一对：

```
maxSurge: 1        → 最多 3 个 pod（2 副本时），多出来的先起
maxUnavailable: 0  → 任何时刻 ready 的不少于 2
                     ↓
        新 pod 不 ready，旧 pod 一个都不许走
        → 容量永远不会低于声明值
```

```yaml
    metadata:
      annotations:
        # A changed ConfigMap alone restarts nothing: this changes with it.
        checksum/env: {{ include "payments.env" $ctx | sha256sum }}
```

> `[18:31:22]` because **a changed config map alone restarts nothing**, this way a config change is a rollout, like any other, the pod, 30 seconds to stop, **no kubernetes api token**,

> **译文**：**因为光改 ConfigMap 不会重启任何东西；这样一来，一次配置变更就是一次滚动发布，和别的发布一样。** pod 层面：**30 秒停机时间、不要 Kubernetes API token**。

💡 **`checksum/env` 是这一集最重要的一个"补丁式设计"**：

```
Kubernetes 的重启触发条件：pod 模板变了
ConfigMap 变了 → pod 模板没变 → 什么都不发生（旧进程继续用旧环境变量）
                 ↓
      把 ConfigMap 的内容哈希进 pod 模板的 annotation
                 ↓
      ConfigMap 变 → 哈希变 → 模板变 → 滚动发布
```

**没有这三行，改一个环境变量需要人工 `kubectl rollout restart`——而人工步骤在凌晨三点一定会被忘掉。** 它也是 §16 那个坏部署能被回滚的前提。

💡 `automountServiceAccountToken: false` 是一句"我们不需要"的声明。默认值是 `true`：每个 pod 里都有一份能跟 API server 说话的 JWT。**我们的服务只连 Postgres、Redis、NATS，所以那个 token 是纯粹的额外风险**（EP21 的攻击面思维）。

> `[18:31:53]` and our **topology spread**, replicas on different nodes when there's room, so one node going down takes one replica, not both, migrations, **the way episode 16 promised**, and init container,

> **译文**：**还有拓扑铺开：节点上放得下时，副本放在不同节点，这样一台机器挂掉只带走一个副本，而不是两个。** 迁移——EP16 承诺的那个方式——作为一个 init container。

💡 `whenUnsatisfiable: ScheduleAnyway` 是个温和的选择：**保证"尽量"，而不是"必须"**。换成 `DoNotSchedule`，第三个副本（超过节点数时）会**永远 Pending**——**在 3 节点集群上跑 4 副本，强约束会卡死扩容。**

### 7.3 initContainer：迁移一次，在 owner 身份下

```yaml
      {{- if $svc.database }}
      # The migrations, as the owner, before the new version starts.
      initContainers:
        - name: migrate
          image: {{ $image }}
          args: ["-migrate"]
          envFrom: [{configMapRef: {name: {{ $name }}}}]
          env:
            - name: {{ upper $name }}_DATABASE_URL
              valueFrom: {secretKeyRef: {name: {{ $svc.database }}, key: owner-url}}
      {{- end }}
```

> `[18:32:25]` **it runs once per new pod**, and golong migrate's advisory lock means only one applies anything, the owner's credentials live only in this container, and **its security context is the same as the services**,

> **译文**：**它每个新 pod 跑一次，而 golang-migrate 的 advisory lock 保证只有一个真的改了什么**。**owner 的凭据只活在这个容器里**，它的 security context 和服务容器一样。

💡 这是 EP16 §5 三种迁移方案的最终形态，同时满足三条看似矛盾的要求：

| 要求 | 怎么满足 |
|---|---|
| 迁移必须在**新代码开始服务之前**完成 | **initContainer**：跑完才启动主容器 |
| 迁移**每个新版本只该生效一次** | `-migrate` 幂等 + **advisory lock** |
| 迁移**不能拖垮可用性** | 它在新 pod 的 init 阶段，旧 pod 还在服务 |

**而 EP16 明明把"每个实例启动时迁移"判为错误**——同样是"每个新 pod 都跑一次"，为什么这次对？

**因为滚动更新不是同时起 10 个，而是 `maxSurge: 1`，一次一个。** 第 N 个新 pod 的 init 慢，只影响它自己；旧 pod 还在 serving。**同一个动作，在"同时"和"逐个"下后果完全不同**——这是 EP16 那条结论的精确化，不是推翻。

> `[18:33:00]` **through the downward api**, goes garbage collector, works harder as the hip nears it, instead of the canal **killing us for crossing it**, then the probes now doing their real job,

> **译文**：**通过 downward API 拿到。Go 的垃圾回收器在堆接近它的时候会更努力，而不是让内核因为我们越线把进程杀掉。**

```yaml
            # Go's garbage collector works harder near the limit, before the
            # kernel kills us for crossing it.
            - name: GOMEMLIMIT
              valueFrom: {resourceFieldRef: {resource: limits.memory}}
```

💡 `the hip` = **`the heap`**，`the canal` = **`the kernel`**。**这是 Go 服务上 Kubernetes 最划算的一个配置**：

```
memory limit = 256Mi
没有 GOMEMLIMIT：Go 按"机器内存"定 GC 目标 → 堆一直长
                 → 撞 cgroup 硬限 → OOMKilled（无预兆、无优雅关闭）
有 GOMEMLIMIT：接近时提高 GC 频率 → 用 CPU 换内存
                 → 大概率不 OOM；真到极限也是自己先慢下来
```

**`resourceFieldRef` 而不是写死 `256Mi`** 才是关键：**limit 改了，GOMEMLIMIT 自动跟着改**，两处数字不一致的经典故障被消灭了。

### 7.4 三个探针（探针 + 调度对照表）

> `[18:33:17]` **liveness on slash health z**, fail three times, and the cube let restarts the container, readiness on slash ready z, fail, and the pod leaves its services, and the startup probe **that episode 16 said we didn't need**,

> **译文**：**liveness 打 `/healthz`，失败三次，kubelet 重启容器**；**readiness 打 `/readyz`，失败，pod 就从它的 service 里被摘掉**；还有**那个 EP16 说我们不需要的 startup probe**。

> `[18:33:37]` in kubernetes, our services **may wait for each other** when they start, so they get a minute **before liveness begins**, then a read-only root file system, no privilege escalation,

> **译文**：**在 Kubernetes 里，我们的服务启动时可能互相等待，所以给它们一分钟，之后 liveness 才开始。**

💡 **这是全集最诚实的一次自我修正**。EP16 的原话是"服务启动是毫秒级，两个探针就够了"——**在 compose 里成立**（`depends_on: service_healthy` 保证了顺序）。**在 Kubernetes 里不成立**：没有启动顺序，wallet 可能要等 Postgres，notification 要等 NATS 的 stream（§11）。**等待可以超过 liveness 的容忍度，于是需要 startup probe 兜住那一段。**

```yaml
          startupProbe:
            httpGet: {path: /healthz, port: {{ $svc.probePort | default "http" }}}
            periodSeconds: 2
            failureThreshold: 30
          livenessProbe:
            httpGet: {path: /healthz, port: {{ $svc.probePort | default "http" }}}
            periodSeconds: 10
          readinessProbe:
            httpGet: {path: /readyz, port: {{ $svc.probePort | default "http" }}}
            periodSeconds: 5
```

**三个探针 + 三个调度旋钮，一张表对照：**

| 名字 | 问的问题 | 频率 / 阈值 | 失败后果 | 谁实现的 |
|---|---|---|---|---|
| **startupProbe** | 启动完了吗 | 2s × 30 = **60s 预算** | 继续等；超了才重启 | EP16 的 `/healthz` |
| **livenessProbe** | 进程卡死了吗 | 每 10s，**3 次** | **kubelet 重启容器** | EP16 的 `/healthz`（**什么都不查**） |
| **readinessProbe** | 现在能干活吗 | 每 5s | **从 Service 的 endpoint 摘掉** | EP16 的 `/readyz`（查 Postgres/NATS） |
| **requests** | 需要多少 | 调度时一次性 | **Pending**（没节点放得下） | `values.yaml` 的 `resources` |
| **limits.memory** | 最多能用多少 | 每 100ms 由内核看 | **OOMKilled** | 同上（全 256Mi） |
| **topologySpread** | 副本放哪 | 调度时 | `ScheduleAnyway`：**尽量**分开 | 模板里的约束 |

💡 **探针和调度的分工，一句话**：**探针管"时间"，调度管"空间"。** 探针决定"什么时候让它接活/让它死"，调度决定"把它放在哪台机器上"。**两者唯一的交点是 `requests`——它既是调度依据，又是 HPA 的百分比基准。**

> `[18:33:53]` no linux capabilities, and **the secrets as files read-only**, why five seconds of drain, and 30 of grace, here's how a port stops, the moment it's deleted, **it's marked terminating**,

> **译文**：**没有任何 Linux capability，secret 以只读文件挂载。** 为什么是 5 秒 drain、30 秒 grace？**下面是 pod 怎么停下来的：它被删除的那一刻，就被标记为 terminating。**

💡 `a port stops` = **`a pod stops`**（这一集里 `pod` 被念成 `port` 反复出现）。而 `readOnlyRootFilesystem: true` 之所以能成立，是 EP16 §16 那条纪律的回报：**服务只写 Postgres 和 NATS，日志走 stdout。**

---

## 8. 5 秒 drain + 30 秒 grace：一次停机的完整时间轴

> `[18:34:27]` and **keep serving, for the drain delay**, requests that still arrive, from a node that hasn't heard yet, are answered, then the servers shut down gracefully, **no new connections**,

> **译文**：**并在 drain 延迟期间继续服务——那些还没听到消息的节点转发过来的请求，仍然会被回答**。然后服务器优雅关闭，不再接受新连接。

> `[18:34:43]` and **requests in flight get 10 seconds** to finish, the grace period 30 seconds is the hard deadline, then seek kill, drain plus shutdown **must fit inside it**,

> **译文**：**在途请求有 10 秒完成；30 秒的 grace period 是硬截止，之后是 SIGKILL**。**drain 加 shutdown 必须装得进去。**

> `[18:34:58]` **with room to spare**, programs that stop the moment they get sick term, need a pre-stop hook that sleeps first, hours have drained by themselves **since episode 16**,

> **译文**：**而且要留有余量。那些一收到 SIGTERM 就立刻停的程序，需要 sleep 一下的 preStop hook**——**我们从 EP16 起就已经自己 drain 了。**

💡 `hours have drained by themselves` = **"ours have drained by themselves"**。这是 EP16 §7 的回报：**`DrainDelay` 从 EP16 就写进了代码**，所以这一集**不需要 preStop hook**——大多数团队会在这里加 `preStop: sleep 5`，而我们已经有更好的东西（先让 readiness 失败，再等）。

```
t=0       删除 pod，标记 terminating，从 endpoint 摘除（异步传播）
          │  同时：SIGTERM
t=0..5s   │  readiness 立刻 503，但**继续服务**
          │  ← 覆盖"某些节点还没收到摘除通知"的窗口
t=5s      └─ srv.Shutdown(10s)：不再接新连接，在途请求继续
t=5..15s     在途请求排空（EP12 的 saga 请求可能还在跑）
t=15s        连接关闭，进程退出
          ┌──────────────────────────────────────┐
          │ terminationGracePeriodSeconds = 30   │  ← 硬截止
          └──────────────────────────────────────┘
t=30s     如果还没退：SIGKILL

余量 = 30 - (5 + 10) = 15 秒
```

💡 模板的注释写的是 "Drain delay, then ten seconds to finish: well within thirty."——**注释里带着算式**，这是最值得学的一种注释：**它让下一个人知道 30 是怎么来的，而不是"当时试出来 30 能过"。**

| 数字 | 来自哪 | 为什么是这个值 |
|---|---|---|
| `drainDelay: 5s` | `values.yaml`（EP16 就是配置项） | 覆盖 kube-proxy/Ingress 摘除 endpoint 的传播延迟 |
| 在途排空 `10s` | 服务代码里的 `ShutdownTimeout` | EP12 的 saga 请求的正常耗时 |
| `terminationGracePeriodSeconds: 30` | 模板 | 5 + 10 + **15 秒余量** |

⚠️ **反例**：如果把 drain 从 shutdown 里扣（"总共 10 秒，drain 占 5 秒，剩 5 秒排空"），并发一高就会切在途请求。EP16 §7 已经画过这个错误，这里只是换成 Kubernetes 的数字。

---

## 9. Service、headless、NodePort

> `[18:35:29]` and why the certificates match, one service needs more effort, the wallets gRPC, a normal service has **one virtual IP**, and the node balances connections, not requests, gRPC sends every call over **one long-lived HTTP to connection**,

> **译文**：**普通 Service 有一个虚拟 IP，而节点是按连接做负载均衡的，不是按请求**；**gRPC 把每一次调用都放在一条长命的 HTTP/2 连接上**。

> `[18:35:50]` so **all of our gateway's calls would land on one wallet pod**, however many there are, a headless service has no virtual IP, **DNS answers with the address of every ready pod**,

> **译文**：**所以我们网关的所有调用都会落到同一个 wallet pod 上，不管有多少个副本**。**headless Service 没有虚拟 IP，DNS 直接回答每个 ready pod 的地址。**

💡 **这是整集最容易被忽略、后果最严重的一个知识点**：

```
普通 Service（ClusterIP）：
  gateway ──TCP──> 10.96.0.12:9081（虚拟 IP）
                     │  iptables/IPVS 在连接建立那一刻选定一个 pod
                     └──> wallet-1        ← 之后再也不变
  结果：2 个副本，gateway 的全部 gRPC 调用都去了 wallet-1

headless Service（clusterIP: None）：
  gateway ──DNS──> [wallet-1, wallet-2, wallet-3] 的地址
          └── 对每个地址建一条连接（EP09 的 round_robin）
  结果：调用轮转
```

**kube-proxy 做不到按请求均衡 gRPC**：它在 L4，**只看得见 TCP 连接，看不见 HTTP/2 的 stream**。一条连接活几小时，它就只有一个决策点。**这是协议层的事实，不是实现缺陷。**

```yaml
{{- if $svc.ports.grpc }}
---
# Headless: DNS answers with every ready pod's address, so gRPC clients can
# spread their calls over all of them themselves.
apiVersion: v1
kind: Service
metadata:
  name: {{ $name }}-grpc
spec:
  clusterIP: None
{{- end }}
```

EP09 的 `dns:///` + round robin 让客户端对每个地址建一条连接、轮流用。**但它漏掉"后来才出现的 pod"**——客户端只有重新解析名字才会发现。**这条缺口就是 §14 那个 30 秒补丁要补的。**

另一条路是服务网格（Linkerd/Istio）：sidecar 逐请求均衡，**同样的结果，更多的活动部件**。这里选了便宜的那条。

> `[18:37:00]` one port, **port 80 to its HTTP port**, and nothing else, metrics and the profiler's internal port stay inside cluster, with a node port, **it takes the port we chose**,

> **译文**：**一个端口：80 到它的 HTTP 端口，别的都没有**。**metrics 和 profiler 的内部端口留在集群里面**。用 NodePort 时，它用我们挑的那个端口。

| gateway 端口 | 谁能访问 | 里面有什么 |
|---|---|---|
| `http: 8080` | **公网（经 30080）** | 业务 API |
| `metrics: 9080` | **仅集群内** | `/metrics`、`/healthz`、`/readyz` |
| `internal: 9088` | **仅集群内** | pprof（EP22 的 profiler） |

💡 **探针放在 9080 而不是 8080** 是 EP16 §6 的决定（"探针属于运维面"），在这里变成了网络策略上的事实：**公网端口上根本没有 `/healthz`。**

---

## 10. PodDisruptionBudget：自愿中断的预算

```yaml
{{- range $name, $svc := .Values.services }}
---
# Voluntary disruptions, like draining a node for an upgrade, take one pod at a
# time: the others keep serving.
apiVersion: policy/v1
kind: PodDisruptionBudget
spec:
  maxUnavailable: 1
  selector:
    matchLabels: {{- include "payments.selector" $ctx | nindent 6 }}
{{- end }}
```

> `[18:37:16]` and pdb.yaml, **a port disruption budget** for each service, voluntary disruptions, like draining a node for an upgrade, may take at most one pod at a time, **with two replicas**,

> **译文**：**每个服务一个 PodDisruptionBudget：自愿中断（比如为了升级而 drain 一个节点）一次最多带走一个 pod**。两个副本时，

> `[18:37:32]` **one always keeps serving**, a crash isn't voluntary, and a budget can't stop it, but **most downtime in a cluster is maintenance**, and discovers it, Helm link checks the chat renders,

> **译文**：**总有一个还在服务。崩溃不是自愿中断，预算拦不住它**——但**集群里的大部分停机是维护**。

💡 `a port disruption budget` = **PodDisruptionBudget**（`pod` → `port` 又一次）。这里的区分值得单独记住：

| 中断类型 | 例子 | PDB 管吗 |
|---|---|---|
| **自愿** | `kubectl drain` 节点、集群升级、缩容 | ✅ `maxUnavailable: 1` |
| **非自愿** | 进程崩溃、OOMKilled、节点断电 | ❌ 管不着 |

**两个机制互补，缺一不可**：`topologySpread` 让"一个节点挂掉"只损失一个副本（**防非自愿**）；`PDB` 让"主动 drain 节点"一个个来（**防自愿**）。`kubectl drain` 会尊重 PDB：驱逐一个、等新的 ready、再驱逐下一个。

---

## 11. 启动顺序：Compose 的 `depends_on` 没有了

> `[18:38:04]` cluster IP none, its labels, and the gRPC port by name, **one thing Compose did for us that Kubernetes won't, depends on**, the notification and webhook services consume streams,

> **译文**：**有一件 Compose 替我们做了、而 Kubernetes 不会做的事：`depends_on`。** notification 和 webhook 消费的 stream，是 wallet 和 transfer 启动时创建的。**在 Compose 里它们启动得更晚；在 Kubernetes 里所有东西同时启动。而一个找不到 stream 的消费者会退出。**

> `[18:38:52]` and while it doesn't exist yet, **logs that it's waiting**, and tries again every second, until it appears, or until the context is done, which is sigterm, **any other error goes back to the caller**,

> **译文**：**如果它还不存在，就记一条"在等"的日志，每秒再试一次，直到它出现——或者直到 context 结束（也就是 SIGTERM）**。**其它任何错误都返回给调用方。**

💡 `nesks` = **natsx**。这段同时是**可用性问题**和**日志噪音问题**：

```
没有 WaitForStream：
  notification 启动 → CreateOrUpdateConsumer → stream 不存在 → 报错退出
  → Kubernetes 重启它（backoff 10s, 20s, 40s...）
  → CrashLoopBackOff：pod 是 Error，事件里全是 warning
  → 集群看起来像坏了，而实际上只是在等一个 stream

有 WaitForStream：
  每秒查一次 → 记一条 "waiting for stream" → stream 出现立刻继续
  → 一次重启都没有
```

```go
// internal/platform/natsx/natsx.go
func WaitForStream(ctx context.Context, js jetstream.JetStream, name string) error {
	for {
		_, err := js.Stream(ctx, name)
		if !errors.Is(err, jetstream.ErrStreamNotFound) {
			return err
		}
		slog.InfoContext(ctx, "waiting for stream", "stream", name)
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-time.After(time.Second):
		}
	}
}
```

> `[18:39:29]` **instead of assuming an order** that nothing guarantees, now images, in production, ci pushes them to a registry, and nodes pull them, here kind **loads them straight into its nodes**,

> **译文**：**而不是去假设一个没有任何东西保证的顺序。**

💡 `instead of assuming an order that nothing guarantees` 是这一节的定论，**而且它精确区分了三种"依赖"**（EP16 §16 那张表的 Kubernetes 版本）：

| 依赖 | 在 compose 里 | 在 Kubernetes 里 |
|---|---|---|
| **真实依赖**（stream 必须先存在） | `depends_on: service_healthy` | **代码里等**（`WaitForStream`） |
| **启动顺序**（gateway 在 NATS 之后） | `depends_on` | **不存在这个概念**，靠重试 |
| **运行时可用性**（任何一个随时消失） | readiness | **readiness**（不变） |

💡 那个 `if !errors.Is(err, jetstream.ErrStreamNotFound)` 有三个字的分量。写成 `if err != nil { 重试 }`，**一次 NATS 认证失败会变成每秒一次的无限循环，日志里全是 "waiting for stream"**——**错误被伪装成了等待。** 只有"可恢复的、预期内的"错误才允许重试；把其它错误透传上去，是重试逻辑最重要的那一行（EP04 的错误分层）。

---

## 12. 镜像、`kind load` 和三条 make 目标

> `[18:39:45]` **so there's no registry at all**, two more makefile targets, the tag by default git describe, the commit we built from, and the list of services, make images builds each one with **episode 16's docker file**,

> **译文**：**所以根本没有 registry。再加两个 makefile 目标。** tag 默认是 `git describe`——我们构建自的那个 commit；还有服务列表。**`make images` 用 EP16 的 Dockerfile 一个一个构建。**

> `[18:40:04]` and upgrades every time after, with the kind values and the tag, **dash dash wait**, returns only once every pod is ready, **we tag this build v1, by hand**,

> **译文**：**带上 kind 的 values 和那个 tag，`--wait` 只在每个 pod 都 ready 之后才返回。我们手动把这个构建标成 `v1`。**

```make
# An image's tag says what's in it: never latest. kind loads our images
# straight into its nodes, so there's no registry to push them to.
TAG ?= $(shell git describe --always --dirty)
SERVICES := gateway wallet auth transfer notification webhook

images:
	@for s in $(SERVICES); do \
		docker build -q --build-arg SERVICE=$$s --build-arg VERSION=$(TAG) -t payments/$$s:$(TAG) . \
			|| exit 1; \
	done
	@kind load docker-image --name payments $(SERVICES:%=payments/%:$(TAG))

# Our chart, at TAG: installed the first time, upgraded every time after.
deploy:
	@helm upgrade --install payments deploy/helm/payments \
		-f deploy/helm/payments/values-kind.yaml --set image.tag=$(TAG) --wait --timeout 5m
```

| 细节 | 为什么 |
|---|---|
| `TAG ?= git describe --always --dirty` | **tag 就是 commit**；`--dirty` 让"没提交就构建"留下痕迹 |
| `kind load docker-image` | **没有 registry**：镜像从 Docker daemon 直接进节点 |
| `--build-arg SERVICE=$$s` | **EP16 的 Dockerfile 一行不改**，一个文件构建六个服务 |
| `helm upgrade --install` | **一条命令兼顾首次安装和后续升级** |

💡 `--set image.tag=$(TAG)` 而不是往 values 里写：**tag 是每次构建的输入，不是环境配置。** 它属于命令行，不属于 values 文件——这也是 `values.yaml` 里 `tag: ""` 且被 `required` 拦住的原因。

---

## 13. 第一次部署，以及自愈

> `[18:40:36]` deployed, watch how each pod went, **in it zero of one**, while its migrations ran, then running but not ready, zero of one, **while it's probs checked it**,

> **译文**：**看每个 pod 是怎么走的：先是 `Init 0/1`——迁移在跑；然后 running 但没 ready，`0/1`——探针在检查它。**

> `[18:41:25]` headless, and **gateway dash public is the node pod**, pod 80 inside the cluster, and 30,080 on every node, which kind maps to this machine's pod 8080, now money through the gateway **on local host 8080**,

> **译文**：**`gateway-public` 是 NodePort 那个：集群内是 80 端口，每个节点上是 30080**，而 kind 把它映射到这台机器的 8080。

💡 `in it zero of one` = **`Init 0/1`**，`the node pod` = **`the NodePort`**。三个状态正是三件套的顺序：

```
Init 0/1   →  initContainer（-migrate）在跑        ← §7.3
0/1        →  主容器起了，readiness 还没过          ← §7.4
1/1        →  ready，进 endpoint                    ← Service 开始给它流量
```

而整条链路是三层映射：`localhost:8080`（笔记本）→ `node:30080` → `Service:80` → `gateway pod:8080`。

> `[18:42:18]` **postgres, and NATS all inside the cluster**, and her balance, $35, same code, same images, same requests, only the runtime changed, now self-healing, a pod is cattily, so **let's lose one**,

> **译文**：**Postgres 和 NATS 全在集群里面。她的余额：35 美元。同样的代码、同样的镜像、同样的请求——只有运行环境变了。** 现在说自愈：**pod 是牲口，所以我们弄丢一个。**

💡 `a pod is cattily` = **`a pod is cattle`**（这个比喻在这一集出现三次，说明它是主题）。而 **"same code, same images, same requests, only the runtime changed"** 是这一集的验收句——**EP12 的 REST client 一个字节都没改**，它还是打 `localhost:8080`。

> `[18:42:34]` **one of the wallet's pods in a variable and deleted**, the old one is terminating, draining as it goes, and **its deployment has already started a replacement**, two were asked for,

> **译文**：**把 wallet 的一个 pod 存进变量然后删掉。旧的那个在 terminating，一边走一边 drain；而它的 deployment 已经启动了一个替代品。**

> `[18:42:51]` so two there will be, **nobody was paged**, and the other wallet **served every request in the meantime**, next, a new version, while money moves, here's what our strategy does,

> **译文**：**我们要的是两个，所以就会有两个。没有人被 call，而另一个 wallet 在这期间服务了每一个请求。**

```
kubectl delete pod wallet-xxx
  → Deployment 控制器发现 ready=1，desired=2
  → 立刻创建新 pod（不需要人）
  → 旧 pod 走 §8 的 drain 流程
  → 期间 Service 的 endpoint 里始终有 ≥1 个 ready 的 wallet
```

**"nobody was paged"（没人被叫醒）是自治系统的定义。** 对比 EP20 的对账：那里"选主"需要人理解，这里**恢复是自发的、无损的、无通知的**。

---

## 14. 滚动更新 + 一个六行的补丁

> `[18:43:07]` **one new pod, its init container migrates**, it starts, and its readiness passes, only then does one old pod go, out of the service, drained, stopped, **repeat until every pod is new**,

> **译文**：**一个新 pod：它的 init container 做迁移，它启动，它的 readiness 通过——只有到这时，才有一个旧 pod 走：从 service 里摘掉、drain、停止。重复，直到每个 pod 都是新的。**

```
旧 v1:  ████████  ████████                        （2 个）
新 v2:            ░░░░░░░░ ← maxSurge:1，先起一个
                  ↓ init: -migrate（advisory lock）
                  ↓ readiness 通过
旧 v1:  ████████  ░░░░░░░░ ← 摘掉一个旧的（maxUnavailable:0 保证还有 2 个 ready）
新 v2:            ████████  ░░░░░░░░
                  ...重复
```

> `[18:43:58]` **a bad version costs time, not an outage**, our new version is the change the wallet needs before it can autoscale, in gRPCX, **new server gets keep-alive parameters**,

> **译文**：**一个坏版本花的是时间，不是一次故障。** 我们的新版本，就是 wallet 在能自动扩容之前需要的那个改动：在 `grpcx` 里，新的 server 拿到 keep-alive 参数。

💡 `expand, then contract`（先加列、再删旧列）在这里多了一层意义：**§16 的 `helm rollback` 无法撤销已经跑过的迁移，所以迁移只能"扩张"。** 两件事在这一集闭环了。

```go
// internal/platform/grpcx/interceptors.go
		// A client keeps its connections for as long as it can, and nothing
		// makes it look for new servers until one closes. Closing each after
		// thirty seconds or so gets new replicas their share of calls, and
		// the grace lets calls in flight finish.
		grpc.KeepaliveParams(keepalive.ServerParameters{
			MaxConnectionAge:      30 * time.Second,
			MaxConnectionAgeGrace: 10 * time.Second,
		}),
```

> `[18:44:13]` **max connection age, 30 seconds**, the server politely closes every connection after that long, with elitity lejitter, and the grace lets calls in flight finish, a client whose connection closes **looks the name up again**,

> **译文**：**max connection age，30 秒：服务器在那之后礼貌地关闭每条连接——带一点点抖动；而 grace 让在途的调用跑完**。**连接被关闭的客户端会重新解析这个名字。**

💡 `elitity lejitter` = **"a little jitter"**。这六行同时解决三个问题：

| 参数 | 值 | 解决什么 |
|---|---|---|
| `MaxConnectionAge` | **30s** | 客户端不会永远粘着旧 pod；**新 pod 一分钟内能分到流量** |
| `MaxConnectionAgeGrace` | **10s** | **在途调用不会被切断**——GOAWAY 之后还有 10 秒 |
| jitter（内部 ±10%） | — | 避免所有连接**同时**重建（惊群） |

**代价是每条连接每 30 秒一次新的 TLS 握手**（`[18:44:48]` 自己说了 "the price is nothing"）。**在每秒几十笔转账的系统里这个交换显然划算——但连接数上万时这笔账要重算。**

---

## 15. 负载下的滚动更新：2774 笔，零失败

> `[18:45:55]` and **not one failed**, every pod in the system was replaced, while money moved, and not a single request was dropped, and **the latency stayed inside every threshold**,

> **译文**：**没有一笔失败。系统里每一个 pod 都被替换了，而钱一直在流动，没有丢掉任何一个请求**。延迟也留在每一个阈值之内。

> `[18:46:10]` **a median of 8 milliseconds**, p9552, p99, 142, higher than a quiet run, because for a minute, 12 new pods started, which is why big services **roll out a few pods at a time**,

> **译文**：**中位数 8 毫秒，p95 是 52，p99 是 142**——比安静时高，**因为在一分钟里有 12 个新 pod 启动**。**这就是为什么大型服务一次只发布几个 pod。**

💡 `p9552` = **`p95 52`**。这三个数字是这一节唯一的定量证据：

| 指标 | 值 | 解读 |
|---|---|---|
| 中位数 | **8 ms** | 和安静时一样——**大部分请求没被发布影响** |
| p95 | **52 ms** | 尾部开始出现新 pod 的冷启动 |
| p99 | **142 ms** | **被 12 个 pod 同时启动拖累**（TLS 握手、连接池建立） |

**"一次只发布几个 pod" 是对 `maxSurge: 1` 的补充解释**：**并发启动的 pod 越多，p99 越差。** 一个 200 副本的服务如果 `maxSurge: 50`，p99 会灾难性地变差。

而最重要的验收不是"没有 500"，是**账本**：用 `kubectl exec` 进 Postgres 查 transfer 库，**每一笔都是 completed**，包括那些在 pod 停止时还在途的请求——它们在 drain 期间跑完了，saga 从断点接着走。**如果 `terminationGracePeriodSeconds` 太小、或 drain 顺序错了，这里会看到 pending/failed。**

`helm history` 也留了痕迹：**revision 1 是安装、revision 2 是升级，两个都留着，带着各自用过的 values**——这是 `helm rollback` 能精确回到 revision 2 的原因。

---

## 16. 坏部署与回滚

> `[18:47:20]` the gateway's pods, **the new one is crashing**, and Kubernetes keeps restarting it, with a growing backoff, and the two old ones are still running, **the new pod never got ready**,

> **译文**：**新的那个在崩，Kubernetes 一直重启它，退避越来越长；而两个旧的还在跑——新 pod 从来没 ready 过。**

> `[18:47:53]` now back, **plain kubernetes has group control rollout undo**, which puts a deployment's previous template back, but here it would be the wrong tool, **the bad value lives in the gateway's config map**,

> **译文**：**纯 Kubernetes 有 `kubectl rollout undo`，它会把 deployment 上一个版本的模板放回去——但在这里它是错的工具**。**那个坏值住在 gateway 的 ConfigMap 里。**

> `[18:48:30]` **a release made with Helm is rolled back with Helm**, Helm rollback, the release goes back to revision 2, config map, checksum and all, **as a new revision**,

> **译文**：**用 Helm 做的发布，就用 Helm 回滚。`helm rollback`：release 回到 revision 2——ConfigMap、checksum 以及所有东西——作为一个新的 revision。**

💡 `group control` = **`kubectl`**。这段是本集**最值得记住的运维推理**：

```
坏值在 ConfigMap 里
  ↓
kubectl rollout undo deployment/gateway
  ↓
pod 模板退回上一个 revision（镜像 tag 退回去了）
  ↓
但 ConfigMap 还是坏的（rollout undo 不碰它）
  ↓
新 pod 用旧镜像 + 坏配置启动 → 又崩 → 回到同一个状态
```

**还有一个更微妙的点**：`checksum/env` 在 pod 模板里，所以**"上一个模板"里嵌着坏配置的哈希**。`rollout undo` 退的是模板，而模板里就有坏配置的影子。

💡 **"坏版本一个请求都没接过"（`[18:47:36]`）是 `maxUnavailable: 0` + readiness 的联合效果**，而这里有一个跨越 20 集的闭环：**EP04 那个"配置缺失就拒绝启动"的严格校验，在 Kubernetes 里变成了"坏配置无法上线"的自动保护。** 如果配置包是"缺省值兜底"，这个 pod 会带着 `limit=0` 正常启动、正常 ready，**然后开始拒绝所有请求**——那就是一次真故障。

> `[18:49:02]` and rolls back if it fails, and **a migration that already ran isn't undone by any rollback**, which is one more reason migrations only ever expand, **last big piece**,

> **译文**：**而一个已经跑过的迁移不会被任何回滚撤销**——**这是"迁移只扩张"的又一个理由。** 最后一大块：

**三个层次的回滚：**

| 手段 | 回滚什么 | 够用吗 |
|---|---|---|
| `kubectl rollout undo` | **只有 pod 模板** | ❌ ConfigMap 不动 → 继续崩 |
| `helm rollback` | pod 模板 + **ConfigMap** + 所有对象 | ✅ |
| 数据库迁移 | **什么都不回滚**（`Up` 过的不会 `Down`） | ⚠️ **所以只能扩张** |

**"发布可以回滚，schema 不行"** —— 一条已经上线的迁移**在物理上无法回滚**，因为你不知道新数据是否已经写进去了。所以规则是 `expand, then contract`。流水线里的 `helm upgrade --rollback-on-failure` 会自己等 rollout、失败就回滚，但它同样绕不过这一条。

---

## 17. metrics-server 与 HPA

> `[18:49:18]` autoscaling, **Kubernetes doesn't measure CPU by itself**, metric server asks every kubelet for its pods usage, and kube control top and the autoscaler read it, **and it never scales**,

> **译文**：**Kubernetes 自己不测 CPU：metrics-server 向每个 kubelet 要它那些 pod 的用量**，`kubectl top` 和自动扩缩器都读它。（没有它）它永远不扩缩。

> `[18:49:34]` too low, and it scales on nothing, **it scales up quickly**, and down only after 5 minutes of lower load, so it doesn't flap, and the deployment must **give up its replicas field**,

> **译文**：**它扩得很快，但只有负载降低持续 5 分钟之后才缩，这样不会来回抖**。而且**deployment 必须交出它的 replicas 字段**。

```yaml
{{- range $name, $svc := .Values.services }}
{{- with $svc.autoscaling }}
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  scaleTargetRef: {apiVersion: apps/v1, kind: Deployment, name: {{ $name }}}
  minReplicas: {{ .min }}
  maxReplicas: {{ .max }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: {type: Utilization, averageUtilization: {{ .cpu }}}
{{- end }}
{{- end }}
```

> `[18:50:58]` and **the wallet gets autoscaling between two and four replicas, at 70%**, the gateway could too, but the wallet is where our load test spends its CPU, **so it's the one we'll watch**,

> **译文**：**wallet 得到 2 到 4 个副本的自动扩缩，目标 70%。gateway 也可以有，但我们的负载测试把 CPU 花在 wallet 上**，所以它才是我们要观察的那个。

💡 **70% 是"占 request 的百分比"，不是"占节点的百分比"**：

```
wallet requests.cpu = 50m
target = 70% → 35m 是目标
实测 572%    → 286m（远超目标 → 扩到 max）
```

**这解释了为什么 `requests` 准不准直接决定 HPA 的行为**：如果写 5m，同样的负载会显示 5720%，**HPA 立刻打满**——看起来"扩容太激进"，其实是基准错了。

> `[18:51:31]` **the moment the chart stops setting replicas**, the deployment falls back to its default, one until the autoscaler sets it again, **with two replicas and a disruption budget**,

> **译文**：**chart 不再设置 replicas 的那一刻，deployment 退回它的默认值——1**，直到自动扩缩器重新设置它。（这里有两个副本和一个 disruption budget，所以）**没人注意到。**

💡 `gacha` = **`gotcha`**（`[18:51:16]` 的 "that handover is a known gotcha"）。这个坑值得完整写出来，因为它是**声明式系统里"所有权交接"的经典问题**：

```
chart 里有 replicas: 2   →  每次 helm upgrade 都写 2
                              ↓
                     HPA 已经扩到 4，upgrade 会把它压回 2
                              ↓
所以：HPA 存在时，chart 必须不写 replicas（if not autoscaling）
                              ↓
但这样首次部署时 replicas 是空的 → Deployment 默认 1
                              ↓
1 个副本 + PDB maxUnavailable:1 → drain 时可能 0 个可用
                              ↓
解药：先让 minReplicas: 2 生效，再让它接管
```

---

## 18. 扩容实测：572%

> `[18:52:20]` **without today's change to the gRPC server**, nothing would make the gateway and the transfer service look for them, their connections to the first two are healthy, so they could **keep them for hours**,

> **译文**：**如果没有今天对 gRPC server 的那个改动，没有任何东西会让 gateway 和 transfer 去找它们**。**它们到最初那两个 pod 的连接是健康的，所以能一直用几个小时。**

**如果没那个补丁，会发生什么：**

```
HPA 扩到 4 个 pod
  wallet-1  ← gateway 的 1 条长连接（全部流量）
  wallet-2  ← transfer 的 1 条长连接（部分流量）
  wallet-3  ← 零流量，CPU ≈ 0
  wallet-4  ← 零流量，CPU ≈ 0
平均 CPU = (90% + 90% + 2% + 2%) / 4 = 46%  ← 还是不达标
  ↓
HPA 继续加（到 max 为止）
  ↓
仪表盘上"4 个副本"，实际只有 2 个在干活
```

💡 **关键在"ready 是 true"**：探针不会说这些 pod 有问题，**因为它们真的没问题**——它们能干活，只是没人给它们活。**这是一个只有"连接生命周期"这一层能解释的故障，任何指标都看不出来。**

> `[18:52:55]` the wallet's CPU climbed far past the target, to **572 percent** of what it requested, and the autoscaler went from two replicas to four, its maximum, **within half a minute**,

> **译文**：**wallet 的 CPU 远远超过目标：达到它 request 的 572%。自动扩缩器在半分钟之内从两个副本变成四个——它的最大值。**

> `[18:53:11]` **then it stayed above the target**, and that's this laptop talking, four wallets share the same few cores as everything else, so **more pods can't mean more CPU**,

> **译文**：**然后它仍然高于目标——而那是这台笔记本在说话**。四个 wallet 和别的一切分享同样的几个核，**所以更多 pod 不可能意味着更多 CPU。**

💡 **HPA 的期望是"加副本 → 每副本负载下降"，这个期望的前提是"节点还有 CPU"。** 在笔记本上，四个 wallet 共享几个核，**加副本只是把同样的 CPU 分给更多进程**——所以 572% 降不下来。这不是 HPA 的 bug，是"资源上限"和"水平扩展"的边界；生产里对应的机制是 Cluster Autoscaler（**pod 扩不出来时加机器**）。

> `[18:53:43]` **every one of them**, including the ones the autoscaler added halfway through, about the same number each, clients found the new pods as their connections aged out, and **round robin did the rest**,

> **译文**：**每一个——包括自动扩缩器在中途加进来的那些——大致相同的数量**。**客户端在连接老化时发现了新 pod，剩下的由 round robin 完成。**

💡 这是本集最重要的**验证方法**：不看 CPU、不看副本数，**看每个 pod 实际处理了多少次调用**（`the cores` = **`the calls`**）。而 `kubectl top` 也印证了"四个忙碌的 wallet"。安静五分钟之后缩回两个，**一次一个 pod，每个都像别的一样被 drain**——**自动扩缩器只是那套滚动/drain 机制的另一个客户。**

---

## 19. NetworkPolicy：默认谁都能连谁

> `[18:54:33]` beyond its passwords, in our Kubernetes cluster, **every pod can reach every other pod by default**, our network policy changes that, and Kain's network plugin enforces them, **this one selects Postgres**,

> **译文**：**在我们的 Kubernetes 集群里，每个 pod 默认都能连到其它每个 pod。我们的网络策略改变了这一点**，而 **kind 的网络插件执行它们**。这一条选中 Postgres。

> `[18:54:49]` Redis and NATS, and only allows incoming connections from pods labeled part of payments, our charts pods, **once a policy selects a pod**, **anything it doesn't allow is dropped**,

> **译文**：**一旦某条策略选中了一个 pod，它没允许的一切都会被丢弃。**

💡 `Kain's` = **kind's**（kindnet）。而上面这句是 NetworkPolicy 最反直觉的规则，**必须单独记住**：

```
没有 NetworkPolicy 时：  全通（default allow）
有条策略选中某个 pod 后：  该 pod 变成 default deny
                          ↑ 不是"加上允许规则"，是"翻转默认"
```

**这意味着一条写错的策略可以让 Postgres 完全不可达**——而不是"多允许了一点"。

```yaml
# deploy/kind/infra.yaml
kind: NetworkPolicy
metadata:
  name: infra
spec:
  podSelector:
    matchExpressions:
      - {key: app, operator: In, values: [postgres, redis, nats]}
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels: {app.kubernetes.io/part-of: payments}
```

演示很干净：一个没有我们标签的外来 pod 去连 Redis，**超时**——数据包在 Redis 看见它们之前就被丢掉了；同一个 pod 加上标签，**pong**。而 `kubectl apply` 再跑一次时，StatefulSet 显示 "configured"（服务器填了一些默认值），**但它们的 pod 没有变**——这是 server-side apply 能区分"我要改"和"服务器填的"。

> `[18:55:38]` **a label is only as trustworthy** as whoever may create pods with it, which are back the sides, **so policies are one layer**, NATS, accounts, and Redis ACLs,

> **译文**：**一个标签的可信度，只取决于"谁有权限创建带这个标签的 pod"**。……所以**策略只是一层**。

💡 **这一节的价值不在于它做了什么，而在于它承认了什么。** 演示证明了策略有效，紧接着立刻说明边界：

| 层次 | 拦住什么 | 拦不住什么 |
|---|---|---|
| **NetworkPolicy** | 没有 `part-of: payments` 标签的 pod | **任何能创建 pod 的人**（能打标签就绕过） |
| **NATS 账号 / Redis ACL** | 有网络可达但没凭据的连接 | 凭据泄漏 |
| **mTLS（EP21）** | 服务名对不上的连接 | 应用层逻辑错误 |

**"标签不是身份，标签是'谁有 RBAC 权限'的函数。"** 这一集只做了一层（`infra` 那条），**并且明确说"每服务一条策略"是下一步**——一个诚实的"部分完成"。

---

## 20. 生产集群还缺什么

> `[18:56:08]` before we commit, **what a production cluster adds** to what we built today, a real-way in, an ingress, or the gateway API, with TLS from cert manager, **instead of a node port**,

> **译文**：**一个生产集群会在我们今天做的东西上加什么**：一个真正的入口——Ingress，或者 Gateway API，**TLS 由 cert-manager 提供**，替换掉 NodePort。

> `[18:56:57]` **nodes across free zones**, a cluster autoscaler that adds machines when pods don't fit, and managed postgres and NATS, none of it changes our services, that's **the payoff of everything since episode 16**,

> **译文**：**跨可用区的节点、一个 pod 放不下时加机器的 Cluster Autoscaler、托管的 Postgres 和 NATS**。**这些没有一样会改变我们的服务——这就是 EP16 以来一切工作的回报。**

💡 `free zones` = **`three zones`**。六项增量，**每一项都只改运行环境，不改代码**：

| 缺的 | 今天用什么代替 | 服务代码要改吗 |
|---|---|---|
| **Ingress + cert-manager** | NodePort + EP21 的证书 | ❌ |
| **registry + 签名 + 扫描** | `kind load docker-image` | ❌ |
| **GitOps（Argo CD/Flux）** | `make deploy` | ❌ |
| **Prometheus Operator** | 手动配的 scrape（EP14） | ❌ |
| **trace/日志出节点** | 本地 Jaeger/Mailpit | ❌ |
| **Cluster Autoscaler + 3 AZ** | 一台笔记本 | ❌ |

⚠️ 有一个诚实的缺口他没提：**`values-kind.yaml` 覆盖了 `APP_ENV`，所以生产的配置必须由另一个 values 文件承载——而那个文件不在这个仓库里。** 这在 GitOps 下是常态（配置在另一个 repo），**但它也意味着"集群里实际跑的配置"和"仓库里的配置"可能不一致**——这是 GitOps 要解决的问题，也是它引入的新问题。

---

## 21. 收尾：`kind delete cluster`

> `[18:57:48]` and the gRPC server's connection edge, git add and commit, and the cluster goes with kind delete cluster, **every node was a container, so it's gone in seconds**,

> **译文**：**而集群用 `kind delete cluster` 消失——每个节点本来就是个容器，所以几秒就没了。**

> `[18:58:50]` and **gRPC connections that age out**, so new pods get calls, a rolling update of every service under load, with no failed transfers, and a bad deploy that's **stored safely and was rolled back**,

> **译文**：**以及会老化的 gRPC 连接，让新 pod 拿到调用；每个服务在负载下的滚动发布，零失败转账；一个坏部署被安全地存下来，然后回滚。**

💡 **`kind delete cluster` 是这一集最好的一堂"声明式"课**：

```
整个集群 = 三个 Docker 容器 → 删掉它们 = 删掉整个集群
但 deploy/ 里的 YAML 还在
kind create cluster + make k8s-secrets + make images + make deploy
  → 一模一样的集群回来
```

**"the chart, the config and the makefile bring it all back"** ——**集群是可抛弃的，代码不是。**

六条清单，**每一条都对应一个机制，而且每一条都是"上一集的伏笔被兑现"**：

| 清单项 | 来自哪一集 | 在这一集的形态 |
|---|---|---|
| 一个模板 + 一个循环 | 本集 | `range` over `.Values.services` |
| 每个新版本之前的迁移 | **EP16** | `initContainer: args: ["-migrate"]` |
| 三个探针 | **EP16**（两个）+ **本集**（startup） | `startupProbe`/`livenessProbe`/`readinessProbe` |
| 加固过的 pod | **EP21** | `runAsNonRoot`、`drop: [ALL]`、只读根 |
| 中断预算 | 本集 | `PodDisruptionBudget` |
| 等 stream 的消费者 | **EP16** 的 `depends_on` | `WaitForStream` |
| 会老化的 gRPC 连接 | **EP09** 的 round robin | `MaxConnectionAge: 30s` |

---

## 22. 转录失真对照表

这一集专有名词密度极高，**几乎每个 Kubernetes 术语都被念成了另一个词**。**语义信转录，名词查 YAML。**

| 转录里的样子 | 实际是 | 出现处 | 判断依据 |
|---|---|---|---|
| `Cop control` / `kube-control` / `kubicontrol` / `ubicontrol` / `group control` | **kubectl** | `[18:17:52]`、`[18:18:55]`、`[18:47:53]` | 同一个工具的多种拼法 |
| `HCD` | **etcd** | `[18:19:25]` | "a small replicated database where every object lives" |
| `quarters` | **quotas** | `[18:20:04]` | 和 permissions 并列 |
| `find to read` | **fine to read** | `[18:20:31]` | 对比下一句的 "a warning" |
| `manage clusters` | **managed clusters** | `[18:20:47]` | 托管集群才默认开 etcd 加密 |
| `pods are catalytic` / `a pod is cattily` | **pods are cattle** | `[18:23:10]`、`[18:42:18]` | "replaced, never repaired" |
| `what our file want to` | **what we won't do** | `[18:23:41]` | 后面接 failover/backups |
| `cloud native pg` | **CloudNativePG** | `[18:23:58]` | Postgres operator |
| `free servers` | **three servers** | `[18:23:58]` | NATS 集群常用 3 副本 |
| `each with a pull of its own` | **each with a pool of its own** | `[18:24:30]` | 连接池 |
| `readiness is pg is ready` | **`pg_isready`** | `[18:24:47]` | `exec` 探针的命令 |
| `melt it` / `Melpit` | **Mailpit** | `[18:25:33]` | notification 的 SMTP |
| `customize` | **Kustomize** | `[18:26:26]` | 和 Helm 对比 |
| `our warning templates` | **our templates** | `[18:27:00]` | `warning` 是 `our` 的复读 |
| `keep end pods` | **keep N pods** | `[18:16:43]` | Deployment 的副本数 |
| `a CPU limit for TLS are busy service` | **a CPU limit throttles a busy service** | `[18:28:54]` | throttling 的语义 |
| `mina siega` | 疑为 **"in kind"** | `[18:29:27]` | 语境是 `values-kind.yaml` |
| `the control plane container's port 3080` | **30080**（NodePort） | `[18:18:31]`、`[18:29:44]` | NodePort 范围 30000–32767 |
| `one extra port at a time` | **one extra pod at a time** | `[18:31:06]` | `maxSurge: 1` |
| `the port template` | **the pod template** | `[18:31:06]` | checksum 在 pod 上 |
| `M fails right here` | **Helm fails right here** | `[18:30:50]` | `required "set image.tag"` |
| `the cube let` / `its kube lets` | **kubelet** | `[18:33:17]`、`[18:49:52]` | 节点上的 agent |
| `golong migrate` | **golang-migrate** | `[18:32:25]` | advisory lock |
| `as the app roll` | **as the app role** | `[18:32:43]` | 对比 owner |
| `the hip` | **the heap** | `[18:33:00]` | Go GC |
| `the canal` | **the kernel** | `[18:33:00]` | OOM killer |
| `a port stops` | **a pod stops** | `[18:33:53]` | 后面讲 terminating |
| `sick term` | **SIGTERM** | `[18:34:09]`、`[18:34:58]` | 信号 |
| `seek kill` | **SIGKILL** | `[18:34:43]` | grace 之后的硬杀 |
| `hours have drained` | **ours have drained** | `[18:34:58]` | 指 EP16 的代码 |
| `wallet off` / `wallet dash GPRC` | **`wallet-grpc`** | `[18:35:13]`、`[18:41:08]` | headless service 名 |
| `HTTP to connection` | **HTTP/2 connection** | `[18:35:29]` | gRPC 的传输层 |
| `link rd` | **Linkerd** | `[18:36:24]` | 和 Istio 并列 |
| `a port disruption budget` | **PodDisruptionBudget** | `[18:37:16]` | `pdb.yaml` |
| `Helm link` / `the chat` | **`helm lint`** / **the chart** | `[18:37:32]` | 下一步是 `helm template` |
| `in our nesks package` | **natsx** | `[18:38:36]` | `WaitForStream` 所在包 |
| `kind spot mapping` | **kind's port mapping** | `[18:41:44]` | `extraPortMappings` |
| `the node pod` | **the NodePort** | `[18:41:25]` | 30080 |
| `in it zero of one` | **`Init 0/1`** | `[18:40:36]` | initContainer 状态 |
| `it's probs checked it` | **its probes checked it** | `[18:40:36]` | readiness |
| `home history` | **`helm history`** | `[18:46:47]` | revision 1/2 |
| `during its train` | **during its drain** | `[18:46:47]` | §8 的时序 |
| `p9552` | **p95 是 52** | `[18:46:10]` | 和 median 8、p99 142 并列 |
| `--rollback on failure` | **`--rollback-on-failure`** | `[18:48:45]` | Helm 的 flag |
| `metric server` | **metrics-server** | `[18:49:18]` | 提供 `kubectl top` |
| `off` / `off's` | **auth** | `[18:28:09]`、`[18:50:25]` | EP08 起的老误听 |
| `gacha` | **gotcha** | `[18:51:16]` | "a known gotcha" |
| `with 50` | **with two**（副本） | `[18:51:46]` | 语境是 2 副本 |
| `the cores each wallet pod logged` | **the calls each wallet pod logged** | `[18:53:27]` | 验证每 pod 的流量 |
| `free zones` | **three zones** | `[18:56:57]` | 可用区 |
| `freego files` | **three Go files** | `[18:57:32]` | diff 里的 Go 文件数 |
| `Flyrun Containers for you` | **Fly.io runs containers for you** | `[18:16:07]` | 中间档平台 |
| `elitity lejitter` | **a little jitter** | `[18:44:13]` | gRPC 的 age 抖动 |
| `a four-way pod` | 一个**外来的** pod | `[18:55:21]` | 对比"加上我们的标签" |
| `which are back the sides` | 疑为 **RBAC decides** | `[18:55:38]` | 下一句讲"策略只是一层" |

💡 **用法**：关于"代码怎么改"的话都能在四个 Go 文件里找到对应物；关于"集群怎么配"的话都能在 `deploy/` 下找到对应物。**读到一个不通的地方，先查表，再查文件——不要猜。**

### 三处被转录切坏/合并的句子

| 时间 | 转录的断法 | 补全后 |
|---|---|---|
| `[18:23:41]` | `what our file want to is replicas, failover, backups, or upgrades,` | `what we won't do is replicas, failover, backups, or upgrades` |
| `[18:47:03]` | `a typo in our values file say,` | `a typo in our values file, say`（`say` 是插入语） |
| `[18:55:38]` | `...which are back the sides, so policies are one layer,` | `...which RBAC decides, so network policies are one layer` |

---

## 23. 我的补注

### ① `checksum/env` 那三行才是这一集真正的技术债分界线

`helm upgrade` 之后 ConfigMap 变了但 pod 没重启，**是 Helm 用户最常见的第一个坑**。三种解法：

| 解法 | 做法 | 代价 |
|---|---|---|
| **checksum annotation**（选的） | 把 ConfigMap 内容哈希进 pod 模板 | ConfigMap 一变就重启**所有**副本（滚动） |
| `Reloader` 之类控制器 | 监听变化，主动 rollout restart | **多一个组件**，多一份权限 |
| 服务自己 watch 配置 | 应用层热重载 | **代码复杂度**，还要处理"半新半旧" |

**他选了最土的那个，而且是对的**：**配置变更本来就该是一次发布**（可回滚、可审计、有 revision）。热重载听起来优雅，但它把一个"发布"变成了一个"状态"，**而状态没法回滚。**

### ② `GOMEMLIMIT` 从 `limits.memory` 来，但两者语义不同

`limits.memory` 是 **cgroup 的上限**（内核在超过时杀进程）；`GOMEMLIMIT` 是 **Go runtime 的软目标**（超过时更努力 GC）。**两者数值相同，但一个是硬墙、一个是"提前刹车"。**

⚠️ `resourceFieldRef` 拿到的是 `256Mi` 这样的字符串，而 `GOMEMLIMIT` 接受 `256MiB` 或字节数。**`Mi` 和 `MiB` 都被 Go 接受**，所以这里不用转换——但这个"恰好都对"是靠 Go 的 `SetMemoryLimit` 解析器宽容，不是设计。

### ③ `notification` 没有 `metrics` 端口，破坏了 EP16 的一致性

看 `values.yaml`：gateway 有 `metrics: 9080` + `internal: 9088`，wallet 有 `internal: 9091`，**notification 只有 `http: 8084`**。后果是它的探针打在业务端口上（`probePort` 没设，默认 `http`）。

**这不算漏洞**（notification 不在公网），但**它破坏了 EP16 §6 那条"探针属于运维面"的一致性**。**一致性本身有价值，因为它让"公网端口上没有探针"变成一条可以机械检查的规则。**

### ④ `WaitForStream` 没有代码里的超时，靠探针兜底

它只受 `ctx`（服务生命周期）约束，**所以一个永远不会出现的 stream 会让它永远停在"等"的状态**。实际上的上限来自 `startupProbe` 的 60 秒预算——**这依赖"探针会兜底"这个隐含前提**。如果哪天 startupProbe 改成 600 秒，**这个循环就会安静地等 10 分钟，日志里只有每秒一条 "waiting for stream"。**

### ⑤ 572% 暴露的是"资源单位"问题

`wallet` 的 `requests.cpu: 50m`，实测 286m，**572%**。关键问题不是"为什么这么高"，而是"**50m 这个基准是怎么来的**"：他说是从负载测试时的 `kubectl top` 反推的（`[18:28:24]`）。

**判据**：`requests.cpu` 应该接近**稳态下的 P50 用量**，而不是峰值。**用峰值定 requests，等于把 HPA 关掉了**；用远低于稳态的值定，HPA 会一直过度扩容。

### ⑥ 这一集**没有**做的

| 没做的事 | 后果 | 谁补 |
|---|---|---|
| **Ingress / Gateway API** | 只有 NodePort，没有主机名路由、没有 TLS 终止 | 生产必备（§20） |
| **`values-prod.yaml`** | 生产配置不在这个仓库 | GitOps 的另一个 repo |
| **每服务一条 NetworkPolicy** | 只有基础设施被保护 | §19 自己说了 |
| **ResourceQuota / LimitRange** | namespace 没有总量上限 | 共享集群必备 |
| **PodSecurityAdmission** | 加固写在 pod 上，没有集群级强制 | 生产应开 `restricted` |
| **`maxSurge` 按服务调** | 六个服务都是 1 | 大服务要单独调 |

💡 最后一行值得展开：**`maxSurge: 1` 对 2 副本的 wallet 是"一次换一半"，对 200 副本的服务是"一次换 0.5%"**——发布 200 个 pod 要 200 个周期。生产里 `maxSurge` 通常是 `25%` 这样的**比例**，这里选绝对值是因为**规模小到比例没有意义**。**"这个值对不对"取决于规模，而规模会变。**

### ⑦ 一个跨集观察：`MaxConnectionAge` 是"发现"问题的通用解

| 集 | 问题 | 解 |
|---|---|---|
| **EP05** | keyset 分页，游标失效 | **游标是不透明字符串** |
| **EP09** | gRPC 连接建立后不知道后端变化 | **round robin + `dns:///`** |
| **EP23** | round robin 只在解析时生效，连接不重建 | **`MaxConnectionAge: 30s`** |

**三次都是同一个问题："缓存了的拓扑信息如何失效"。** EP05 用不透明游标避免缓存，EP09 用 DNS 每次解析，**EP23 用"强制重新解析"给前两者兜底。**

**判据：任何"发现"机制都需要一个"过期"机制。没有过期的发现，就是一次性的快照。**

---

## 24. 自测题

1. `requests.cpu` 和 `limits.cpu` 分别由谁执行？超了之后的后果有什么本质区别？为什么这里**故意不设** CPU limit？
2. `maxSurge: 1` 和 `maxUnavailable: 0` 各自保证什么？如果反过来（`maxSurge: 0, maxUnavailable: 1`），发布期间会发生什么？
3. `checksum/env` 为什么必须放在 **pod 模板的 annotation** 上，而不是 Deployment 的 `metadata.annotations` 上？
4. 为什么 `Deployment.spec.selector` 里不能放 `version` 标签？`_helpers.tpl` 是怎么避开这个坑的？
5. 画出 pod 被删除之后的完整时间轴。30 秒是怎么算出来的？为什么 drain 不能从 shutdown 里扣？
6. 为什么这里**不需要** `preStop` hook，而大多数团队的 chart 里有？EP16 的哪个决定让它可以省掉？
7. 普通 ClusterIP Service 为什么不能给 gRPC 做负载均衡？headless 之后靠什么把调用分散开？
8. `MaxConnectionAge: 30s` 如果没有 `MaxConnectionAgeGrace: 10s`，会发生什么？如果没有 jitter 呢？
9. 没有 `MaxConnectionAge` 时，HPA 扩出来的新 wallet pod 会是什么状态？**为什么监控看不出来**？
10. 为什么 `kubectl rollout undo` 在这里是错的工具？它退的是什么，没退的是什么？
11. 为什么 `helm rollback` 能回退 ConfigMap，而 `rollout undo` 不能？这和 revision 有什么关系？
12. "a migration that already ran isn't undone by any rollback" 如何推出 "migrations only ever expand"？
13. 一个 pod 被 NetworkPolicy 选中之后，默认行为从"全通"变成什么？这对写策略有什么影响？
14. 为什么 NetworkPolicy 只能算"一层"？它的信任根是什么？
15. `WaitForStream` 里为什么必须区分 `ErrStreamNotFound` 和"其它错误"？写成一概重试会有什么现象？
16. 为什么"每个新 pod 跑一次 `-migrate`"在滚动更新里是对的，而 EP16 说"每个实例启动时迁移"是错的？差别到底在哪？
17. `GOMEMLIMIT` 从 `limits.memory` 来的好处是什么？如果写死一个数字会引入什么故障？
18. 572% 说明什么？`requests.cpu` 应该按峰值还是稳态来定？两个方向的错分别导致什么？
19. HPA 接管 `replicas` 时，"gotcha"具体是什么？为什么"先设 `minReplicas`"能缓解它？
20. 为什么 `kind delete cluster` 之后整个系统还能回来？回来的**依据**是什么文件？
