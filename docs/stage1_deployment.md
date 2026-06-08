# 阶段一：SockShop 微服务系统部署指南

> **适用范围**：Windows 11 + WSL2 (Ubuntu) 或纯 Linux 环境  
> **目标**：在本地 Kubernetes 集群（Minikube）上部署 SockShop 微服务系统并验证可用性  
> **期望耗时**：首次部署约 30-60 分钟（含镜像拉取）  
> **文档版本**：v1.0 | 2026-06-08

---

## 目录

1. [前置条件检查](#1-前置条件检查)
2. [启动 Minikube 集群](#2-启动-minikube-集群)
3. [创建 SockShop 命名空间](#3-创建-sockshop-命名空间)
4. [部署 SockShop 微服务](#4-部署-sockshop-微服务)
5. [查看 Pod 状态与排错](#5-查看-pod-状态与排错)
6. [暴露与访问 SockShop 前端](#6-暴露与访问-sockshop-前端)
7. [完整验证清单](#7-完整验证清单)
8. [常见错误排查](#8-常见错误排查)
9. [当前环境信息记录](#9-当前环境信息记录)
10. [截图清单](#10-截图清单)

---

## 1. 前置条件检查

在开始部署之前，必须逐一验证以下工具已正确安装且版本兼容。

### 1.1 检查 Docker

```bash
docker version --format '{{.Server.Version}}'
```

**预期输出**（示例）：
```
26.1.4
```
> 版本 ≥ 20.10.0 即可。如果已安装 Docker Desktop，应显示对应版本号。

**如果失败**，请将以下信息提供给 AI 助手：
```
docker version 命令失败，完整输出：
[paste stderr here]
操作系统：Ubuntu 22.04 / Windows 11 WSL2
[ ] 已安装 Docker Desktop
[ ] 仅安装 Docker Engine
```

**截图位置**：`report/assets/phase1-docker-version-01.png`（截图整个终端输出）

---

### 1.2 检查 Minikube

```bash
minikube version --short 2>/dev/null || minikube version
```

**预期输出**（示例）：
```
v1.34.0
```

**如果失败**，请将以下信息提供给 AI 助手：
```
minikube version 命令失败，完整输出：
[paste stderr here]
安装方式：[ ] chocolatey  [ ] 官方二进制  [ ] apt/yum  [ ] 未安装
```

**截图位置**：`report/assets/phase1-minikube-version-01.png`

---

### 1.3 检查 kubectl

```bash
kubectl version --client --short 2>/dev/null || kubectl version --client
```

**预期输出**（示例）：
```
Client Version: v1.31.0
```

**如果失败**，请将以下信息提供给 AI 助手：
```
kubectl version 命令失败，完整输出：
[paste stderr here]
```

**截图位置**：`report/assets/phase1-kubectl-version-01.png`

---

### 1.4 检查 Helm（可选，备用方案）

```bash
helm version --short 2>/dev/null || helm version
```

**预期输出**（示例）：
```
v3.16.0+gabcdef1
```

> Helm 在阶段一不是必需的（可以直接用 `kubectl apply`），但阶段二部署 Prometheus 时会用到。推荐提前安装。

**截图位置**：`report/assets/phase1-helm-version-01.png`

---

### 1.5 工具未安装时的安装命令参考

> **注意**：以下命令仅作为参考，请根据实际情况选择。不要盲目执行，先确认操作系统和环境。

**安装 kubectl（Linux）**：
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

**安装 Minikube（Linux）**：
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

**安装 Helm（Linux）**：
```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

---

## 2. 启动 Minikube 集群

### 2.1 推荐启动命令

```bash
minikube start \
  --cpus=4 \
  --memory=8192 \
  --disk-size=30g \
  --driver=docker \
  --kubernetes-version=v1.31.0
```

**参数说明**：

| 参数 | 含义 | 建议值 |
|------|------|--------|
| `--cpus` | 分配给 K8s 的 CPU 核数 | 至少 2，推荐 4 |
| `--memory` | 分配给 K8s 的内存（MB） | 至少 6144（6GB），推荐 8192 |
| `--disk-size` | 磁盘大小 | 至少 20g |
| `--driver` | Minikube 驱动 | docker（WSL2 首选） |
| `--kubernetes-version` | K8s 版本 | v1.31.0 或与 kubectl 匹配的版本 |

**预期输出**（摘要）：
```
😄  minikube v1.34.0 on Ubuntu 22.04
✨  Using the docker driver based on existing profile
👍  Starting "minikube" primary control-plane node in "minikube" cluster
🚜  Pulling base image ...
💾  Downloading Kubernetes v1.31.0 preload ...
🔥  Creating docker container (CPUs=4, Memory=8192MB) ...
🐳  Preparing Kubernetes v1.31.0 on Docker 26.1.4 ...
🔗  Configuring bridge CNI ...
🔎  Verifying Kubernetes components...
🌟  Enabled addons: storage-provisioner, default-storageclass
🏄  Done! kubectl is now configured to use "minikube" cluster and "default" namespace
```

**如果失败**，请将以下信息提供给 AI 助手：
```
minikube start 命令失败

完整命令：
minikube start --cpus=4 --memory=8192 --disk-size=30g --driver=docker --kubernetes-version=v1.31.0

完整输出（包含 stderr）：
[paste full output here]

补充信息：
- Docker 是否正在运行：docker ps 输出 [paste]
- WSL2 还是原生 Linux：[answer]
- 是否首次安装 Minikube：[answer]
- Virtualization 是否已启用（BIOS）：[answer]
```

**截图位置**：`report/assets/phase1-minikube-start-01.png`（截取 `minikube start` 的完整输出）

---

### 2.2 验证集群状态

```bash
minikube status
```

**预期输出**：
```
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

```bash
kubectl cluster-info
```

**预期输出**：
```
Kubernetes control plane is running at https://192.168.49.2:8443
CoreDNS is running at https://192.168.49.2:8443/api/v1/.../proxy
```

```bash
kubectl get nodes
```

**预期输出**：
```
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   1m    v1.31.0
```

> **关键检查**：`STATUS` 必须为 `Ready`。如果不是 Ready，请跳到 [第 8 节 常见错误排查](#8-常见错误排查)。

**截图位置**：`report/assets/phase1-cluster-ready-01.png`（包含上述三条命令及其输出）

---

## 3. 创建 SockShop 命名空间

### 3.1 创建 namespace

```bash
kubectl create namespace sock-shop
```

**预期输出**：
```
namespace/sock-shop created
```

### 3.2 验证 namespace 已创建

```bash
kubectl get namespaces
```

**预期输出**（应包含 `sock-shop`）：
```
NAME              STATUS   AGE
default           Active   5m
kube-system       Active   5m
kube-public       Active   5m
kube-node-lease   Active   5m
sock-shop         Active   10s
```

**如果失败**（如 namespace 已存在），输出如下：
```
Error from server (AlreadyExists): namespaces "sock-shop" already exists
```
此时不需要额外操作，继续下一步即可。

**截图位置**：`report/assets/phase1-namespace-01.png`

---

## 4. 部署 SockShop 微服务

### 4.1 方案选择

| 方案 | 命令 | 优点 | 缺点 |
|------|------|------|------|
| **A: kubectl apply（推荐）** | `kubectl apply -f <URL>` | 简单直接，不依赖 Helm | 配置文件需手动管理 |
| **B: Helm Chart** | `helm install sockshop ...` | 支持参数化配置，易于升级 | 需要额外添加 Helm 仓库 |

> **以下以方案 A 为首选**，方案 B 作为备选。阶段一的目标是让 SockShop 跑起来，方案 A 完全满足需求。

---

### 4.2 方案 A：使用 kubectl apply 部署（推荐）

#### 步骤 1：下载并部署完整 YAML

SockShop 官方提供了一站式 Kubernetes 部署清单 `complete-demo.yaml`，包含全部微服务：

```bash
kubectl apply -f https://raw.githubusercontent.com/microservices-demo/microservices-demo/master/deploy/kubernetes/complete-demo.yaml
```

**预期输出**（缩写，实际输出会列出所有创建的资源）：
```
namespace/sock-shop unchanged
deployment.apps/carts created
service/carts created
deployment.apps/carts-db created
service/carts-db created
deployment.apps/catalogue created
service/catalogue created
deployment.apps/catalogue-db created
service/catalogue-db created
deployment.apps/front-end created
service/front-end created
deployment.apps/orders created
service/orders created
deployment.apps/orders-db created
service/orders-db created
deployment.apps/payment created
service/payment created
deployment.apps/queue-master created
service/queue-master created
service/rabbitmq created
deployment.apps/rabbitmq created
deployment.apps/session-db created
service/session-db created
deployment.apps/shipping created
service/shipping created
deployment.apps/user created
service/user created
deployment.apps/user-db created
service/user-db created
```

**如果失败**，请将以下信息提供给 AI 助手：
```
kubectl apply 命令失败

完整命令：
kubectl apply -f https://raw.githubusercontent.com/microservices-demo/microservices-demo/master/deploy/kubernetes/complete-demo.yaml

完整输出：
[paste full output here]

补充信息：
- kubectl cluster-info 输出：[paste]
- kubectl get nodes 输出：[paste]
- 网络环境：[ ] 可访问 GitHub  [ ] 需要代理
```

**截图位置**：`report/assets/phase1-apply-sockshop-01.png`

#### 步骤 2（可选）：手动指定 namespace

如果官方 YAML 中的 namespace 不是 `sock-shop`（有些版本是 `sock-shop`，有些是 `sockshop`），可以手动指定：

```bash
# 先检查 YAML 内容
curl -sL https://raw.githubusercontent.com/microservices-demo/microservices-demo/master/deploy/kubernetes/complete-demo.yaml | grep namespace | head
```

如果 namespace 是 `sock-shop`，前面的 `kubectl create namespace sock-shop` 已创建，直接 apply 即可。如果 namespace 是 `sock-shop` 但你已创建 `sock-shop`，则两边一致。

> **注意**：SockShop 官方部署文件中的 namespace 就是 `sock-shop`，与我们 3.1 步创建的命名空间一致。

---

### 4.3 方案 B：使用 Helm 部署（备选）

```bash
# 添加 SockShop Helm 仓库
helm repo add sockshop https://microservices-demo.github.io/helm-charts

# 更新仓库
helm repo update

# 部署到 sock-shop namespace
helm install sockshop sockshop/sockshop --namespace sock-shop --create-namespace
```

**如果方案 A 失败**，可以尝试方案 B，将错误信息提供给 AI 助手。

---

## 5. 查看 Pod 状态与排错

### 5.1 查看所有 Pod

```bash
kubectl get pods -n sock-shop
```

**预期输出**（所有 Pod STATUS 均为 Running，READY 列显示 n/n）：
```
NAME                            READY   STATUS    RESTARTS   AGE
carts-66f7b6c7d-xxxxx           1/1     Running   0          2m
carts-db-66f7b6c7d-xxxxx        1/1     Running   0          2m
catalogue-66f7b6c7d-xxxxx       1/1     Running   0          2m
catalogue-db-66f7b6c7d-xxxxx    1/1     Running   0          2m
front-end-66f7b6c7d-xxxxx       1/1     Running   0          2m
orders-66f7b6c7d-xxxxx          1/1     Running   0          2m
orders-db-66f7b6c7d-xxxxx       1/1     Running   0          2m
payment-66f7b6c7d-xxxxx         1/1     Running   0          2m
queue-master-66f7b6c7d-xxxxx    1/1     Running   0          2m
rabbitmq-66f7b6c7d-xxxxx        1/1     Running   0          2m
session-db-66f7b6c7d-xxxxx      1/1     Running   0          2m
shipping-66f7b6c7d-xxxxx        1/1     Running   0          2m
user-66f7b6c7d-xxxxx            1/1     Running   0          2m
user-db-66f7b6c7d-xxxxx         1/1     Running   0          2m
```

> **注意**：Pod 名称中的随机后缀（`xxxxx`）在实际中会不同，共有 **14 个 Pod**。

**如果 Pod 不是 Running 状态**，请立即执行以下诊断命令并将输出提供给 AI 助手：

```bash
# 查看异常 Pod 的详细状态
kubectl describe pod <pod-name> -n sock-shop

# 查看异常 Pod 的日志
kubectl logs <pod-name> -n sock-shop --tail=50

# 查看所有 Pod（含更多信息）
kubectl get pods -n sock-shop -o wide
```

**提供给 AI 助手的信息模板**：
```
Pod 未就绪，需要帮助。

kubectl get pods -n sock-shop 完整输出：
[paste here]

异常 Pod 名称：[pod-name]
异常状态：[Pending / CrashLoopBackOff / ImagePullBackOff / Error / 其他]

kubectl describe pod [pod-name] -n sock-shop 完整输出：
[paste here]

kubectl logs [pod-name] -n sock-shop 完整输出：
[paste here]
```

**截图位置**：
- `report/assets/phase1-pods-status-01.png`（`kubectl get pods -n sock-shop` 输出）
- 如存在异常 Pod，额外截图 `kubectl describe` 输出 → `report/assets/phase1-pods-debug-01.png`

---

### 5.2 持续监控 Pod 启动过程

```bash
# 实时刷新 Pod 状态（按 Ctrl+C 退出）
watch -n 2 kubectl get pods -n sock-shop
```

> 在镜像拉取阶段执行此命令，可以观察 Pod 状态从 `Pending` → `ContainerCreating` → `Running` 的完整过程。

---

### 5.3 查看所有 Service

```bash
kubectl get services -n sock-shop
```

**预期输出**（缩写）：
```
NAME           TYPE        CLUSTER-IP      PORT(S)
carts          ClusterIP   10.x.x.x        80/TCP
catalogue      ClusterIP   10.x.x.x        80/TCP
front-end      NodePort    10.x.x.x        80:30001/TCP
orders         ClusterIP   10.x.x.x        80/TCP
...
```

**截图位置**：`report/assets/phase1-services-01.png`

---

## 6. 暴露与访问 SockShop 前端

### 6.1 查看前端 Service 类型

```bash
kubectl get service front-end -n sock-shop
```

**预期输出**：
```
NAME        TYPE       CLUSTER-IP    EXTERNAL-IP   PORT(S)        AGE
front-end   NodePort   10.x.x.x      <none>        80:30001/TCP   5m
```

> `TYPE` 为 `NodePort` 说明服务已通过 NodePort 暴露在集群端口上。

---

### 6.2 方法 A：使用 Minikube Service 命令（推荐）

```bash
minikube service front-end -n sock-shop
```

**预期行为**：
- 终端会输出一个 URL（如 `http://192.168.49.2:30001`）
- 自动打开默认浏览器访问该 URL

**预期输出**：
```
|-----------|------------|-------------|----------------------------|
| NAMESPACE |    NAME    | TARGET PORT |            URL             |
|-----------|------------|-------------|----------------------------|
| sock-shop | front-end  |        80   | http://192.168.49.2:30001  |
|-----------|------------|-------------|----------------------------|
🏃  Opening service sock-shop/front-end in default browser...
```

> **注意**：在 WSL2 中，如果浏览器未自动打开，可以手动复制终端输出的 URL 粘贴到 Windows 浏览器中访问。

**截图位置**：`report/assets/phase1-frontend-browser-01.png`（SockShop 主页在浏览器中的截图）

---

### 6.3 方法 B：端口转发（备用）

```bash
kubectl port-forward service/front-end -n sock-shop 8080:80
```

**预期输出**：
```
Forwarding from 127.0.0.1:8080 -> 80
Forwarding from [::1]:8080 -> 80
```

然后在浏览器中访问：`http://localhost:8080`

> 端口转发的好处是不依赖 Minikube IP，通过 localhost 直接访问。

**截图位置**：`report/assets/phase1-frontend-browser-01.png`

---

### 6.4 验证 SockShop 功能

在浏览器中访问 SockShop 后，确认以下内容：

| 序号 | 验证项 | 预期结果 |
|------|--------|----------|
| 1 | 主页加载 | 显示袜子商品列表 |
| 2 | 浏览商品 | 点击商品可进入详情页 |
| 3 | 注册账号 | 可注册新用户 |
| 4 | 加入购物车 | 可将商品加入购物车 |
| 5 | 下单 | 可完成下单流程 |

> 至少完成前 3 项验证，截图保存。

**截图位置**：
- `report/assets/phase1-sockshop-home-01.png`（首页）
- `report/assets/phase1-sockshop-detail-01.png`（商品详情页）
- `report/assets/phase1-sockshop-cart-01.png`（购物车页面）

---

## 7. 完整验证清单

完成以下所有步骤后，阶段一才算"通过"：

- [ ] Docker 版本检查完成 → `report/assets/phase1-docker-version-01.png`
- [ ] Minikube 版本检查完成 → `report/assets/phase1-minikube-version-01.png`
- [ ] kubectl 版本检查完成 → `report/assets/phase1-kubectl-version-01.png`
- [ ] Minikube 启动成功（`kubectl get nodes` 显示 Ready）→ `report/assets/phase1-cluster-ready-01.png`
- [ ] sock-shop namespace 创建成功 → `report/assets/phase1-namespace-01.png`
- [ ] SockShop YAML apply 成功 → `report/assets/phase1-apply-sockshop-01.png`
- [ ] **全部 14 个 Pod 处于 Running 状态** → `report/assets/phase1-pods-status-01.png`
- [ ] 所有 Service 就绪 → `report/assets/phase1-services-01.png`
- [ ] 浏览器可访问 SockShop 首页 → `report/assets/phase1-sockshop-home-01.png`
- [ ] 商品详情页可正常访问 → `report/assets/phase1-sockshop-detail-01.png`
- [ ] 购物车功能可用 → `report/assets/phase1-sockshop-cart-01.png`
- [ ] 在 `docs/experiment_log.md` 中记录了所有操作步骤

---

## 8. 常见错误排查

### 8.1 Minikube 启动失败

#### 错误：`Exiting due to DRV_CP_ENDPOINT: ...`

```
原因：Docker 未运行或 Docker Desktop 未启动
解决：
  1. 确认 Docker Desktop 正在运行（Windows 任务栏托盘图标）
  2. 在 WSL2 中执行: docker ps（应返回空列表或无报错）
  3. 如果 WSL2 中 docker 命令不可用，检查 Docker Desktop 的 WSL2 集成设置
```

#### 错误：`Exiting due to HOST_CPU: ...`

```
原因：CPU 不支持虚拟化 或 虚拟化未在 BIOS 中启用
解决：
  1. 在 BIOS 中启用 Intel VT-x 或 AMD-V
  2. Windows 功能中启用 "Hyper-V" 和 "虚拟机平台"
```

#### 错误：`Exiting due to MEMORY_LOW: ...`

```
原因：可用内存不足
解决：
  1. 关闭其他应用释放内存
  2. 调低 --memory 参数值（如 --memory=4096）
  3. 推荐至少保留 4GB 空闲内存给 Minikube
```

---

### 8.2 Pod 处于 Pending 状态

```bash
kubectl describe pod <pod-name> -n sock-shop | tail -20
```

最常见的原因：
```
Events:
  Type     Reason            Age   From               Message
  ----     ------            ----  ----               -------
  Warning  FailedScheduling  2m    default-scheduler  0/1 nodes available: insufficient cpu
```

**解决方案**：
- CPU 不足 → 降低 Minikube `--cpus` 或关闭其他应用
- 内存不足 → 参考上述内存不足解决方案
- PVC 未绑定 → 检查 `kubectl get pvc -n sock-shop`

---

### 8.3 Pod 处于 ImagePullBackOff 或 ErrImagePull

```bash
# 检查具体错误
kubectl describe pod <pod-name> -n sock-shop | grep -A 5 "Failed"
```

**常见原因与解决方案**：

| 原因 | 现象 | 解决方案 |
|------|------|----------|
| Docker Hub 拉取限流 | `toomanyrequests` | 等待 10-30 分钟后重试；或配置镜像代理 |
| 网络不通 | `dial tcp: lookup ... no such host` | 检查 DNS/网络；尝试 `minikube ssh` 然后 `ping registry-1.docker.io` |
| 镜像 tag 不存在 | `manifest for ... not found` | 检查 YAML 文件中的镜像 tag 是否正确 |
| WSL2 代理问题 | 长时间卡在 Pulling | 检查 Windows 代理设置是否影响 WSL2 网络 |

**镜像代理方案**（中国大陆用户）：
```bash
# 为 Minikube 配置 Docker 镜像加速
minikube start --registry-mirror=https://registry.cn-hangzhou.aliyuncs.com
```

如果 Minikube 已启动，可以先删除再重建：
```bash
minikube delete
minikube start --registry-mirror=https://registry.cn-hangzhou.aliyuncs.com --cpus=4 --memory=8192
```

---

### 8.4 Pod 处于 CrashLoopBackOff

```bash
# 查看 Pod 日志，寻找崩溃原因
kubectl logs <pod-name> -n sock-shop --tail=50
kubectl logs <pod-name> -n sock-shop --previous  # 查看上一次崩溃的日志
```

常见原因：
- 依赖服务未就绪（如 carts 依赖 carts-db）→ 等待数据库 Pod Ready 后会自动恢复
- 端口冲突 → 检查是否有重复 Service 定义
- 配置文件错误 → 检查 ConfigMap（`kubectl get configmap -n sock-shop`）

---

### 8.5 无法访问 SockShop 前端

```bash
# 确认 front-end Pod 正在运行
kubectl get pods -n sock-shop -l name=front-end

# 确认 front-end Service 端口映射
kubectl get service front-end -n sock-shop

# 在集群内部测试连通性
minikube ssh
curl http://front-end.sock-shop.svc.cluster.local
```

---

## 9. 当前环境信息记录

> **在开始部署前，执行以下命令并记录输出。** 这是实验报告的环境信息部分。

```bash
# 环境信息一键收集
echo "=== 操作系统 ===" && uname -a
echo "=== WSL 版本（如适用）===" && wsl.exe --version 2>/dev/null || echo "非 WSL 环境"
echo "=== Docker ===" && docker version --format '{{.Server.Version}}' 2>/dev/null
echo "=== Minikube ===" && minikube version --short 2>/dev/null
echo "=== kubectl ===" && kubectl version --client --short 2>/dev/null
echo "=== Helm ===" && helm version --short 2>/dev/null
```

将以上命令的完整输出粘贴到实验日志中，并截图保存。

**截图位置**：`report/assets/phase1-environment-info-01.png`

---

## 10. 截图清单

> **必须截图**：共需至少 **12 张截图**。

| # | 位置 | 内容 | 必需? |
|---|------|------|-------|
| 1 | `report/assets/phase1-environment-info-01.png` | 完整环境信息（uname, docker, minikube, kubectl, helm 版本） | ✅ |
| 2 | `report/assets/phase1-minikube-start-01.png` | `minikube start` 命令完整输出 | ✅ |
| 3 | `report/assets/phase1-cluster-ready-01.png` | `minikube status` + `kubectl cluster-info` + `kubectl get nodes` 输出 | ✅ |
| 4 | `report/assets/phase1-namespace-01.png` | `kubectl create namespace sock-shop` + `kubectl get namespaces` 输出 | ✅ |
| 5 | `report/assets/phase1-apply-sockshop-01.png` | `kubectl apply -f` 命令输出 | ✅ |
| 6 | `report/assets/phase1-pods-status-01.png` | `kubectl get pods -n sock-shop` 显示全部 14 个 Pod Running | ✅ |
| 7 | `report/assets/phase1-services-01.png` | `kubectl get services -n sock-shop` 输出 | ✅ |
| 8 | `report/assets/phase1-frontend-expose-01.png` | `minikube service front-end -n sock-shop` 或端口转发命令输出 | ✅ |
| 9 | `report/assets/phase1-sockshop-home-01.png` | 浏览器中 SockShop 首页 | ✅ |
| 10 | `report/assets/phase1-sockshop-detail-01.png` | 浏览器中商品详情页 | ✅ |
| 11 | `report/assets/phase1-sockshop-cart-01.png` | 浏览器中购物车页面 | ✅ |
| 12+ | `report/assets/phase1-pods-debug-01.png` | 仅当出现问题时：`kubectl describe pod` 异常输出 | ❌（按需） |

> **截图文件命名规则**：`阶段号-描述-序号.png`。所有截图统一保存在 `report/assets/` 目录下，与 `README.md` 中的约定一致。

---

## 附录 A：SockShop 微服务架构

```
┌──────────┐     ┌───────────┐     ┌──────────┐
│ front-end│────▶│ catalogue │────▶│catalogue │
│  (Node)  │     │  (Go)     │     │ -db(Mgo) │
└────┬─────┘     └───────────┘     └──────────┘
     │
     │           ┌──────────┐     ┌──────────┐
     ├──────────▶│  carts   │────▶│ carts-db │
     │           │  (Java)  │     │ (Mongo)  │
     │           └──────────┘     └──────────┘
     │
     │           ┌──────────┐     ┌──────────┐
     ├──────────▶│  orders  │────▶│orders-db │
     │           │  (Java)  │     │ (Mongo)  │
     │           └────┬─────┘     └──────────┘
     │                │
     │           ┌────┴─────┐
     │           │  payment │
     │           │  (Java)  │
     │           └──────────┘
     │
     │           ┌──────────┐
     ├──────────▶│ shipping │     ┌───────────┐
     │           │  (Java)  │────▶│queue-master│
     │           └──────────┘     │  (Java)   │
     │                            └─────┬─────┘
     │           ┌──────────┐           │
     ├──────────▶│   user   │     ┌─────┴─────┐
     │           │  (Java)  │     │ rabbitmq  │
     │           └────┬─────┘     └───────────┘
     │                │
     │           ┌────┴─────┐
     │           │ user-db  │
     │           │ (Mongo)  │
     │           └──────────┘
     │
     │           ┌───────────┐
     └──────────▶│session-db │
                 │ (Redis)   │
                 └───────────┘
```

- 共 **14 个 Pod**（8 个微服务应用 + 6 个数据库/中间件）
- 前端为 **Node.js**
- 后端服务为 **Java** 和 **Go**
- 数据库：**MongoDB**（carts-db, orders-db, user-db, catalogue-db），**Redis**（session-db）
- 消息队列：**RabbitMQ**（queue-master 通过 RabbitMQ 异步处理 shipping）

---

## 附录 B：清理与重新部署

如果在部署过程中遇到难以解决的问题，可以完全清理后重新开始：

```bash
# 删除 SockShop 命名空间（会删除内部所有资源）
kubectl delete namespace sock-shop

# 等待 namespace 完全删除（可能需要 1-2 分钟）
kubectl get namespaces

# 重新创建 namespace
kubectl create namespace sock-shop

# 重新部署 SockShop
kubectl apply -f https://raw.githubusercontent.com/microservices-demo/microservices-demo/master/deploy/kubernetes/complete-demo.yaml
```

> ⚠️ **注意**：`kubectl delete namespace sock-shop` 会删除该 namespace 下的所有资源（Deployment、Service、Pod、PVC 等），请确认后再执行。
