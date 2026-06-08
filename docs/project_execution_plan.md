# GDN + SockShop 微服务测试维护实验执行方案

## 0. 项目定位

本方案用于完成“软件测试与维护”大作业中的前两到前三个阶段：

- **阶段一**：部署 SockShop 微服务系统，阅读 GDN 论文。
- **阶段二**：部署 Prometheus、Grafana、ChaosMesh，采集正常与故障数据。
- **阶段三**：尽量完成 JMeter 性能测试和一个基础 Selenium 功能测试。
- **阶段四**：暂不完整实现，只完成 GDN 后续复现所需的数据格式、标签文件和文档准备。

本项目选择论文：

> Graph Neural Network-Based Anomaly Detection in Multivariate Time Series，简称 GDN。

本项目的核心思路是：

> 使用 SockShop 作为微服务系统，通过 JMeter/Selenium 产生业务负载，通过 ChaosMesh 注入故障，通过 Prometheus/Grafana 采集和展示指标数据，最后将 Prometheus 多维指标数据整理为 GDN 后续复现所需的多变量时间序列数据。

---

## 1. 人与 Codex 的协作方式

### 1.1 人负责的内容

人主要负责真实环境中的操作、验证与截图：

1. 安装 Docker、Minikube、kubectl、Helm、JMeter、浏览器驱动。
2. 执行命令。
3. 检查页面是否能访问。
4. 确认 Pod 状态是否正常。
5. 记录故障注入开始与结束时间。
6. 对关键结果截图。
7. 把报错贴给 Codex，让 Codex 分析和修正文档、脚本或 YAML。

### 1.2 Codex 负责的内容

Codex 主要负责工程文件、脚本和文档：

1. 创建项目目录。
2. 编写部署文档。
3. 编写 ChaosMesh YAML。
4. 编写 Prometheus 数据导出脚本。
5. 编写数据预处理脚本。
6. 编写 JMeter/Selenium 脚本。
7. 编写实验日志模板。
8. 编写报告初稿和 PPT 大纲。

### 1.3 工作循环

每个任务都按如下循环推进：

```text
Codex 生成文件 → 人执行命令 → 人截图或贴报错 → Codex 修正 → 更新实验日志
```

不要让 Codex 自动假设实验已经成功。所有实验结果必须由人实际运行、检查和截图。

---

## 2. 三人分工

### 2.1 A 同学：环境部署与故障注入负责人

负责内容：

```text
Docker
Minikube
kubectl
SockShop
Prometheus
Grafana
ChaosMesh
故障注入
截图
```

最终证据：

```text
Docker version 截图
minikube status 截图
kubectl get pods -A 截图
SockShop 首页截图
Prometheus targets 截图
Grafana dashboard 截图
ChaosMesh 故障注入截图
故障前后指标变化截图
```

### 2.2 B 同学：测试与数据导出负责人

负责内容：

```text
JMeter
Selenium
Prometheus API 导出 CSV
正常数据 / 故障数据整理
labels.csv
```

最终证据：

```text
JMeter 测试计划
JMeter 聚合报告截图
不同并发下响应时间、吞吐量、错误率表
Selenium 脚本和运行截图
normal.csv
fault.csv
labels.csv
```

### 2.3 C 同学：GDN 论文阅读、文档、报告负责人

负责内容：

```text
GDN 论文阅读
GDN 方法总结
Prometheus 指标到 GDN sensor 的映射
报告初稿
PPT 初稿
GitHub README
实验日志整理
```

GDN 论文需要重点理解四个模块：

1. Sensor Embedding
2. Graph Structure Learning
3. Graph Attention-Based Forecasting
4. Graph Deviation Scoring

在本项目中，可将 Prometheus 的每个指标视为 GDN 中的一个 sensor，将每个采样时间点视为一个 time tick。

---

## 3. 项目目录初始化

### 3.1 人先执行

```bash
mkdir gdn-sockshop-maintenance
cd gdn-sockshop-maintenance
git init
```

### 3.2 给 Codex 的提示词 1：初始化项目结构

```text
你现在是本项目的软件工程助理。我们要完成“软件测试与维护”大作业，目标是完成阶段一、阶段二，并尽量完成阶段三的一部分。

项目内容：
1. 阶段一：部署 SockShop 微服务系统，阅读 GDN 论文。
2. 阶段二：部署 Prometheus、Grafana、ChaosMesh，采集正常与故障数据。
3. 阶段三：完成 JMeter 性能测试和一个基础 Selenium 功能测试。
4. 阶段四暂不完整实现，只为 GDN 后续复现准备数据格式和文档。

请在当前仓库中创建以下目录结构：

deploy/
  sockshop/
  prometheus/
  grafana/
  chaosmesh/
test/
  jmeter/
  selenium/
data/
  raw/
  processed/
  fault_records/
scripts/
  prometheus/
  preprocess/
  visualization/
docs/
report/
  assets/

请创建以下文件：

1. README.md
   内容包括项目目标、技术路线、阶段任务、仓库结构、运行环境、成员分工占位。

2. AGENTS.md
   约束后续所有 Codex 工作：
   - 不要假设实验命令已经成功。
   - 不要编造实验结果。
   - 所有命令必须写入 docs 文档。
   - 所有脚本必须有注释。
   - 每个阶段都要写清楚截图位置。
   - 不要删除用户已有文件。
   - 生成内容使用中文说明。

3. docs/experiment_log.md
   用表格记录：
   日期、阶段、操作、命令、结果、截图文件名、负责人、备注。

4. docs/paper_notes.md
   创建 GDN 论文阅读模板，包含：
   - 论文基本信息
   - 研究问题
   - 核心方法
   - 四个模块：Sensor Embedding、Graph Structure Learning、Graph Attention-Based Forecasting、Graph Deviation Scoring
   - 原论文数据集
   - 与 Prometheus 指标的映射
   - 后续复现计划

只创建文件和文档，不要执行任何 docker、minikube、kubectl、helm 命令。
```

### 3.3 初始化提交

```bash
git add .
git commit -m "init: 初始化大作业项目结构"
```

---

## 4. 阶段一：SockShop 部署与 GDN 论文阅读

### 4.1 阶段一目标

完成：

```text
Docker 可用
Minikube 可用
kubectl 可用
SockShop 部署成功
SockShop 页面可访问
GDN 论文阅读笔记完成
```

---

### 4.2 给 Codex 的提示词 2：生成阶段一部署文档

```text
请创建 docs/stage1_deployment.md，作为阶段一 SockShop 部署指南。

要求：
1. 面向 Windows + WSL2 Ubuntu 或 Linux 环境。
2. 不要执行命令，只写文档。
3. 文档必须包含：
   - Docker 检查命令
   - minikube 检查命令
   - kubectl 检查命令
   - 启动 minikube 的建议命令
   - 创建 sock-shop namespace 的命令
   - 部署 SockShop 的步骤
   - 查看 Pod 状态的命令
   - 暴露 SockShop 前端服务的方法
   - 访问 SockShop 页面的方式
   - 常见错误排查
4. 每一步都要包含：
   - 执行命令
   - 预期输出
   - 失败时该贴给 Codex 的信息
   - 需要截图的位置
5. 不要编造任何已经成功的结果。
```

---

### 4.3 人实际执行阶段一命令

#### 4.3.1 检查环境

```bash
docker version
minikube version
kubectl version --client
```

需要截图：

```text
图 1：docker version
图 2：minikube version
图 3：kubectl version --client
```

#### 4.3.2 启动 minikube

优先尝试：

```bash
minikube start --driver=docker --cpus=4 --memory=8192
```

如果机器资源不足：

```bash
minikube start --driver=docker --cpus=2 --memory=4096
```

检查：

```bash
minikube status
kubectl get nodes
```

需要截图：

```text
图 4：minikube status
图 5：kubectl get nodes
```

#### 4.3.3 部署 SockShop

具体命令以课程指南或 SockShop 官方 YAML 为准。常见形式如下：

```bash
kubectl create namespace sock-shop
kubectl apply -f deploy/kubernetes/complete-demo.yaml
kubectl get pods -n sock-shop
```

如果课程提供了 SockShop 部署指南，则优先按课程指南执行。

#### 4.3.4 等待 Pod Running

```bash
kubectl get pods -n sock-shop -w
```

需要截图：

```text
图 6：kubectl get pods -n sock-shop 所有核心 Pod Running
```

#### 4.3.5 访问 SockShop

方式一：

```bash
kubectl get svc -n sock-shop
minikube service front-end -n sock-shop
```

方式二：

```bash
kubectl port-forward -n sock-shop svc/front-end 30001:80
```

访问：

```text
http://localhost:30001
```

需要截图：

```text
图 7：SockShop 首页
图 8：商品列表页面
```

---

### 4.4 阶段一报错时给 Codex 的格式

```text
我在阶段一部署 SockShop 时失败。

当前执行步骤：
xxx

执行命令：
xxx

终端完整输出：
xxx

当前状态：
docker version:
xxx

minikube status:
xxx

kubectl get pods -A:
xxx

请分析原因。只修改 docs/stage1_deployment.md 或相关 deploy/sockshop 文件，不要改动其他模块。
```

---

### 4.5 给 Codex 的提示词 3：整理 GDN 论文笔记

```text
请根据 docs/paper_notes.md 模板，整理 GDN 论文阅读笔记。

要求：
1. 不要写成泛泛介绍，要围绕本项目复现需要。
2. 必须解释：
   - GDN 解决什么问题
   - 为什么 Prometheus 多指标数据可以对应论文中的 multivariate time series
   - 为什么每个 Prometheus 指标可以看作 sensor
   - 正常数据如何作为 training data
   - 故障注入数据如何作为 test data
   - 故障时间段如何作为 anomaly label
3. 重点说明 GDN 四个模块：
   - Sensor Embedding
   - Graph Structure Learning
   - Graph Attention-Based Forecasting
   - Graph Deviation Scoring
4. 说明本项目暂不完整复现阶段四，只完成数据采集和后续复现准备。
5. 不要编造实验结果。
```

---

## 5. 阶段二：Prometheus / Grafana / ChaosMesh / 数据采集

### 5.1 阶段二目标

完成：

```text
Prometheus 部署成功
Prometheus 能抓取 SockShop / Kubernetes 指标
Grafana 能连接 Prometheus
Grafana 有至少一个 dashboard
ChaosMesh 部署成功
完成至少 2 类故障注入
采集正常数据和故障数据
导出 CSV
记录故障标签
```

---

### 5.2 给 Codex 的提示词 4：生成阶段二文档与 ChaosMesh YAML

```text
请创建阶段二相关文档和配置。

一、创建 docs/stage2_monitoring.md，内容包括：
1. Prometheus 部署步骤。
2. Prometheus targets 验证方法。
3. Grafana 部署步骤。
4. Grafana 添加 Prometheus 数据源的方法。
5. 建议创建的 Dashboard 指标。
6. ChaosMesh 部署步骤。
7. ChaosMesh 故障注入验证方法。
8. 每一步的预期输出、失败排查、截图位置。

二、在 deploy/chaosmesh/ 下创建三个示例故障注入 YAML：
1. orders-cpu-stress.yaml
2. payment-network-delay.yaml
3. catalogue-pod-kill.yaml

要求：
1. YAML 中必须有中文注释。
2. 注释说明故障目标、故障类型、持续时间、如何应用、如何删除、预期指标变化。
3. namespace 暂时使用 sock-shop。
4. selector label 要写成待确认形式，并在注释中提醒用户先用 kubectl get pods -n sock-shop --show-labels 确认。
5. 不要执行任何命令。

三、创建 data/fault_records/fault_injection_log.csv，表头为：
fault_id,target_service,fault_type,start_time,end_time,expected_effect,actual_effect,screenshot
```

---

### 5.3 人执行阶段二：Prometheus

#### 5.3.1 检查 Helm

```bash
helm version
```

#### 5.3.2 部署 Prometheus

常见 Helm 方式：

```bash
kubectl create namespace monitoring
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring
```

检查：

```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```

需要截图：

```text
图 9：monitoring namespace 下 Prometheus/Grafana 相关 Pod Running
```

#### 5.3.3 访问 Prometheus

```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```

访问：

```text
http://localhost:9090
```

打开：

```text
Status → Targets
```

需要截图：

```text
图 10：Prometheus targets 页面
```

---

### 5.4 人执行阶段二：Grafana

常见 port-forward：

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

访问：

```text
http://localhost:3000
```

获取密码的命令可能是：

```bash
kubectl get secret -n monitoring monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 --decode
```

需要截图：

```text
图 11：Grafana 登录页面
图 12：Grafana 数据源 Prometheus
图 13：Grafana Dashboard
```

Dashboard 至少包含：

```text
CPU 使用率
内存使用量
Pod 重启次数
网络收发
请求速率
请求延迟
错误率
```

如果一开始没有 HTTP 请求指标，至少先完成 Kubernetes 层指标：

```text
container_cpu_usage_seconds_total
container_memory_working_set_bytes
kube_pod_container_status_restarts_total
container_network_receive_bytes_total
container_network_transmit_bytes_total
```

---

### 5.5 人执行阶段二：ChaosMesh

常见 Helm 安装：

```bash
kubectl create namespace chaos-mesh
helm repo add chaos-mesh https://charts.chaos-mesh.org
helm repo update
helm install chaos-mesh chaos-mesh/chaos-mesh -n chaos-mesh
```

检查：

```bash
kubectl get pods -n chaos-mesh
```

需要截图：

```text
图 14：chaos-mesh namespace 下 Pod Running
```

---

### 5.6 应用故障前确认 label

先执行：

```bash
kubectl get pods -n sock-shop --show-labels
```

找到 orders、payment、catalogue 对应 Pod 的 label。

可能是：

```text
name=orders
name=payment
name=catalogue
```

也可能是：

```text
app=orders
app=payment
app=catalogue
```

然后修改 `deploy/chaosmesh/*.yaml` 中 selector。

---

### 5.7 故障实验 1：orders CPU stress

执行：

```bash
kubectl apply -f deploy/chaosmesh/orders-cpu-stress.yaml
kubectl get stresschaos -n sock-shop
```

记录开始时间：

```text
F001 orders cpu_stress start_time
```

故障期间观察：

```bash
kubectl get pods -n sock-shop
```

Grafana 观察：

```text
orders CPU
orders memory
frontend latency
Pod 状态
```

故障结束后删除：

```bash
kubectl delete -f deploy/chaosmesh/orders-cpu-stress.yaml
```

记录结束时间。

需要截图：

```text
图 15：orders CPU stress YAML 应用结果
图 16：Grafana 中 orders CPU 上升
图 17：故障恢复后指标变化
```

---

### 5.8 故障实验 2：payment network delay

执行：

```bash
kubectl apply -f deploy/chaosmesh/payment-network-delay.yaml
kubectl get networkchaos -n sock-shop
```

记录：

```text
F002 payment network_delay start_time/end_time
```

需要截图：

```text
图 18：payment network delay 应用结果
图 19：Grafana 中 payment/frontend/orders 相关延迟变化
```

---

### 5.9 可选故障 3：catalogue pod kill

执行：

```bash
kubectl apply -f deploy/chaosmesh/catalogue-pod-kill.yaml
```

或者直接用 kubectl 删除 Pod 作为简化版：

```bash
kubectl delete pod -n sock-shop <catalogue-pod-name>
```

需要截图：

```text
图 20：catalogue Pod 重启或重新创建
```

---

## 6. Prometheus 数据导出与预处理

### 6.1 给 Codex 的提示词 5：生成 Prometheus 导出脚本

```text
请在 scripts/prometheus/ 下编写 Prometheus 指标导出工具。

创建文件：

1. scripts/prometheus/export_prometheus_metrics.py

功能要求：
- 使用 Python。
- 支持命令行参数：
  --prometheus-url
  --start
  --end
  --step
  --config
  --output
- 读取 metrics_config.yaml 中定义的多个指标。
- 调用 Prometheus /api/v1/query_range。
- 将所有指标按 timestamp 对齐。
- 输出 CSV：
  timestamp,metric_1,metric_2,...,metric_n
- 如果某个指标查询为空，要给出 warning，但不要直接崩溃。
- 如果 HTTP 请求失败，要输出清晰错误。
- 缺失值保留为空，后续由 preprocess 脚本处理。

2. scripts/prometheus/metrics_config.yaml

请给出 SockShop/Kubernetes 场景下的建议指标，包括：
- frontend/orders/payment/catalogue/carts 的 CPU
- memory
- network receive/transmit
- pod restart
- 如果可用，加入 request rate、latency、error rate
- 每个指标包含 name 和 promql
- 对可能因环境不同而不可用的 PromQL 写注释，提醒用户去 Prometheus 页面确认实际指标名。

3. docs/prometheus_export_usage.md

内容：
- 如何确认 Prometheus 地址
- 如何在 Prometheus UI 测试 PromQL
- 如何运行导出脚本
- normal.csv 和 fault.csv 应该如何命名
- 常见问题排查

不要运行脚本，不要编造导出结果。
```

### 6.2 人执行数据导出

假设 Prometheus 地址是：

```text
http://localhost:9090
```

导出正常数据：

```bash
python scripts/prometheus/export_prometheus_metrics.py \
  --prometheus-url http://localhost:9090 \
  --start "2026-06-xxT14:00:00" \
  --end "2026-06-xxT14:30:00" \
  --step 10s \
  --config scripts/prometheus/metrics_config.yaml \
  --output data/raw/normal.csv
```

导出故障数据：

```bash
python scripts/prometheus/export_prometheus_metrics.py \
  --prometheus-url http://localhost:9090 \
  --start "2026-06-xxT14:30:00" \
  --end "2026-06-xxT15:00:00" \
  --step 10s \
  --config scripts/prometheus/metrics_config.yaml \
  --output data/raw/fault.csv
```

需要截图：

```text
图 21：normal.csv 文件
图 22：fault.csv 文件
```

---

### 6.3 给 Codex 的提示词 6：生成预处理脚本

```text
请在 scripts/preprocess/ 下编写数据预处理脚本，为后续 GDN 复现准备数据。

输入：
1. data/raw/normal.csv
2. data/raw/fault.csv
3. data/fault_records/fault_injection_log.csv

输出：
1. data/processed/train.csv
2. data/processed/valid.csv
3. data/processed/test.csv
4. data/processed/labels.csv
5. data/processed/metric_names.txt
6. data/processed/scaler.json

要求：
1. 按 timestamp 排序。
2. 自动解析 timestamp。
3. normal.csv 按 8:2 划分 train.csv 和 valid.csv。
4. fault.csv 作为 test.csv。
5. 缺失值先前向填充，再后向填充，仍缺失则填 0。
6. 删除全空列。
7. 删除方差为 0 的指标列。
8. 标准化参数只从 train.csv 计算。
9. test.csv 和 valid.csv 使用 train.csv 的均值方差标准化。
10. labels.csv 根据 fault_injection_log.csv 的 start_time/end_time 生成，故障时间段 label=1，否则 label=0。
11. metric_names.txt 保存最终保留的指标名。
12. scaler.json 保存均值、标准差、保留列名。
13. 创建 docs/data_preprocess_usage.md，说明运行方式和输出文件含义。

不要实现 GDN 模型，不要编造数据。
```

### 6.4 人执行预处理

```bash
python scripts/preprocess/build_dataset.py \
  --normal data/raw/normal.csv \
  --fault data/raw/fault.csv \
  --fault-log data/fault_records/fault_injection_log.csv \
  --output-dir data/processed
```

需要截图：

```text
图 23：data/processed 目录
图 24：labels.csv 内容
```

这一部分非常关键。即使暂不完整做阶段四，也可以在报告中说明：已经完成 GDN 复现所需数据格式准备。

---

## 7. 阶段三：JMeter + 基础 Selenium

### 7.1 阶段三目标

时间紧时，优先完成 JMeter。Selenium 做一个基础用户流程即可。

完成：

```text
JMeter 能产生稳定负载
完成 10 / 30 / 50 并发测试中的至少一部分
记录平均响应时间、P95、吞吐量、错误率
Selenium 至少能打开首页并截图
```

---

### 7.2 给 Codex 的提示词 7：生成 JMeter 文档和基础计划

```text
请为阶段三创建 JMeter 性能测试材料。

创建：

1. docs/stage3_jmeter.md
内容包括：
- JMeter 测试目标
- 为什么需要 JMeter 给 SockShop 产生稳定负载
- 推荐测试路径：
  首页
  商品列表
  商品详情
  购物车
- 三组并发：
  10 users
  30 users
  50 users
- 每组持续 5 分钟或 10 分钟
- 记录指标：
  平均响应时间
  P95 响应时间
  吞吐量
  错误率
- 截图位置
- 常见问题排查

2. test/jmeter/sockshop_load_test_plan.md
详细说明在 JMeter GUI 中如何创建测试计划。

3. test/jmeter/result_template.csv
表头：
concurrent_users,duration,avg_response_time_ms,p95_response_time_ms,throughput_req_per_sec,error_rate,notes

4. 尝试创建 test/jmeter/sockshop_basic_load_test.jmx
要求：
- 使用 BASE_URL 变量
- 包含 Thread Group
- 包含 HTTP Request Defaults
- 包含几个基础 GET 请求
- 包含 Summary Report 或 Aggregate Report
如果无法保证完全可用，请在文档中说明如何手动调整。

不要运行 JMeter。
```

### 7.3 人执行 JMeter

SockShop 地址示例：

```text
http://localhost:30001
```

测试三组：

```text
10 users，5 min
30 users，5 min
50 users，5 min
```

记录表：

| 并发用户 | 平均响应时间 | P95 响应时间 | 吞吐量 | 错误率 |
|---:|---:|---:|---:|---:|
| 10 | 待填 | 待填 | 待填 | 待填 |
| 30 | 待填 | 待填 | 待填 | 待填 |
| 50 | 待填 | 待填 | 待填 | 待填 |

需要截图：

```text
图 25：JMeter 测试计划
图 26：10 用户聚合报告
图 27：30 用户聚合报告
图 28：50 用户聚合报告
```

---

### 7.4 给 Codex 的提示词 8：生成 Selenium 基础脚本

```text
请为阶段三创建 Selenium 基础功能测试脚本。

创建：

1. test/selenium/test_sockshop_basic_flow.py

要求：
- Python 编写。
- 从环境变量 SOCKSHOP_URL 读取地址，默认 http://localhost:30001。
- 打开 SockShop 首页。
- 等待页面加载。
- 保存首页截图。
- 尝试点击第一个商品。
- 保存商品页截图。
- 返回首页。
- 如果可以，尝试点击购物车或加入购物车按钮。
- 找不到元素时不要直接崩溃，要输出清晰提示，说明需要根据实际页面 HTML 调整 selector。
- 脚本结束时关闭浏览器。

2. test/selenium/requirements.txt

3. docs/selenium_usage.md
内容包括：
- 安装依赖
- 设置 SOCKSHOP_URL
- 运行脚本
- ChromeDriver 或浏览器驱动问题排查
- 页面元素找不到时如何修改 selector
- 需要截图的位置

不要运行脚本。
```

### 7.5 人执行 Selenium

```bash
cd test/selenium
pip install -r requirements.txt
export SOCKSHOP_URL=http://localhost:30001
python test_sockshop_basic_flow.py
```

需要截图：

```text
图 29：Selenium 运行终端
图 30：首页截图
图 31：商品页截图
```

如果失败，给 Codex：

```text
Selenium 脚本失败。

执行命令：
xxx

错误输出：
xxx

SockShop 页面地址：
xxx

我能手动打开页面吗：
能/不能

请修改 test/selenium/test_sockshop_basic_flow.py，让 selector 更稳健。不要改其他文件。
```

---

## 8. 报告与 PPT

### 8.1 给 Codex 的提示词 9：生成报告初稿

```text
请根据当前仓库内容生成 docs/report_draft.md 和 report/outline.md。

报告题目：
基于 SockShop 微服务系统的部署、监控、故障注入与测试：面向 GDN 多变量时间序列异常检测复现的数据准备

要求：
1. 不要编造实验结果。
2. 仓库中没有的数据用“待补充”标记。
3. 报告结构包括：
   - 项目概述
   - 成员分工
   - 阶段一：SockShop 部署与 GDN 论文阅读
   - 阶段二：Prometheus/Grafana/ChaosMesh 监控与故障注入
   - 阶段三：JMeter/Selenium 测试
   - GDN 复现准备
   - 数据格式说明
   - 当前不足与后续计划
   - 附录：关键命令和截图清单
4. 在需要插图处加入占位符：
   【图：SockShop 首页】
   【图：kubectl get pods】
   【图：Prometheus targets】
   【图：Grafana dashboard】
   【图：ChaosMesh 故障注入】
   【图：JMeter 聚合报告】
   【图：Selenium 首页截图】
5. GDN 部分要说明：
   - Prometheus 指标对应 sensor
   - timestamp 对应 time tick
   - normal.csv 对应正常训练数据
   - fault.csv 对应故障测试数据
   - labels.csv 对应异常标签
   - 后续可按 GDN 的预测误差和偏差打分进行异常检测
```

### 8.2 给 Codex 的提示词 10：生成 PPT 大纲

```text
请生成 report/ppt_outline.md，作为展示汇报 PPT 大纲。

要求 12-15 页，每页包含：
- 标题
- 主要内容
- 应放置的截图或图表
- 讲解要点

PPT 结构建议：
1. 标题页
2. 项目目标与技术路线
3. 成员分工
4. SockShop 微服务系统介绍
5. Minikube 部署结果
6. GDN 论文简介
7. GDN 与 Prometheus 指标映射
8. Prometheus + Grafana 监控
9. ChaosMesh 故障注入
10. 故障前后指标变化
11. JMeter 性能测试
12. Selenium 功能测试
13. 数据导出与 GDN 复现准备
14. 不足与后续工作
15. 总结
```

---

## 9. 每日执行计划

### 9.1 第一天：项目初始化 + SockShop 跑起来

目标：

```text
仓库结构完成
阶段一文档完成
SockShop 部署成功
GDN 论文笔记框架完成
```

A 做：

```text
安装/检查 Docker、Minikube、kubectl
部署 SockShop
截图
```

B 做：

```text
准备 JMeter/Selenium 环境
记录 SockShop URL
```

C 做：

```text
让 Codex 初始化仓库
整理 GDN 论文笔记
整理实验日志
```

当天必须产出：

```text
README.md
AGENTS.md
docs/stage1_deployment.md
SockShop 首页截图
kubectl get pods 截图
docs/paper_notes.md 初稿
```

---

### 9.2 第二天：Prometheus + Grafana

目标：

```text
Prometheus 能采集指标
Grafana 能展示指标
```

A 做：

```text
部署 Prometheus
部署 Grafana
port-forward 访问
截图
```

B 做：

```text
配合确认 Prometheus 查询
准备导出脚本需求
```

C 做：

```text
让 Codex 生成 stage2_monitoring.md
整理报告中阶段一内容
```

当天必须产出：

```text
Prometheus targets 截图
Grafana dashboard 截图
docs/stage2_monitoring.md
```

---

### 9.3 第三天：ChaosMesh + 故障注入

目标：

```text
ChaosMesh 成功注入至少 2 类故障
Grafana 能看到故障影响
```

A 做：

```text
部署 ChaosMesh
确认 SockShop pod labels
修改 ChaosMesh YAML
执行 orders CPU stress
执行 payment network delay
截图
```

B 做：

```text
记录故障开始/结束时间
维护 fault_injection_log.csv
```

C 做：

```text
整理故障注入说明
更新 experiment_log.md
```

当天必须产出：

```text
deploy/chaosmesh/orders-cpu-stress.yaml
deploy/chaosmesh/payment-network-delay.yaml
fault_injection_log.csv
故障前后 Grafana 截图
```

---

### 9.4 第四天：Prometheus 数据导出

目标：

```text
导出 normal.csv 和 fault.csv
生成 processed 数据
```

A 做：

```text
保持 SockShop/Prometheus/Grafana 可用
```

B 做：

```text
运行 Prometheus 导出脚本
导出 normal.csv
导出 fault.csv
运行 preprocess 脚本
生成 train/valid/test/labels
```

C 做：

```text
让 Codex 修正导出脚本和预处理脚本
写 GDN 数据映射说明
```

当天必须产出：

```text
data/raw/normal.csv
data/raw/fault.csv
data/processed/train.csv
data/processed/test.csv
data/processed/labels.csv
docs/prometheus_export_usage.md
docs/data_preprocess_usage.md
```

---

### 9.5 第五天：JMeter

目标：

```text
完成 JMeter 三组并发测试
```

B 主导：

```text
10 users
30 users
50 users
```

A 配合：

```text
保证 SockShop 运行
观察 Grafana
```

C 整理：

```text
JMeter 结果表
报告阶段三部分
```

当天必须产出：

```text
test/jmeter/sockshop_basic_load_test.jmx
JMeter 聚合报告截图
test/jmeter/result_template.csv 填好
```

---

### 9.6 第六天：Selenium + 报告初稿

目标：

```text
完成一个 Selenium 基础流程
报告初稿成型
```

B 做：

```text
运行 Selenium
保存截图
```

C 做：

```text
生成 report_draft.md
生成 ppt_outline.md
整理截图清单
```

A 做：

```text
补齐部署截图
补齐故障截图
```

当天必须产出：

```text
Selenium 运行截图
首页/商品页截图
docs/report_draft.md
report/ppt_outline.md
```

---

### 9.7 第七天：收尾

目标：

```text
GitHub 仓库整理
报告/PPT 定稿
演示流程排练
```

三人一起：

```text
检查 README
检查所有截图
检查实验日志
检查成员分工
检查是否有编造结果
提交 GitHub
准备答辩
```

---

## 10. 最终验收清单

### 10.1 阶段一验收

```text
[ ] Docker 可用
[ ] Minikube 可用
[ ] kubectl 可用
[ ] SockShop 部署成功
[ ] SockShop 页面可访问
[ ] GDN 论文阅读笔记完成
[ ] GDN 与 Prometheus 指标映射说明完成
```

### 10.2 阶段二验收

```text
[ ] Prometheus 部署成功
[ ] Prometheus targets 正常
[ ] Grafana 可访问
[ ] Grafana 能显示指标
[ ] ChaosMesh 部署成功
[ ] 至少 2 类故障注入成功
[ ] 故障时间记录完成
[ ] 正常数据 normal.csv 导出
[ ] 故障数据 fault.csv 导出
[ ] labels.csv 生成
```

### 10.3 阶段三验收

```text
[ ] JMeter 测试计划完成
[ ] 10/30/50 并发测试至少完成一部分
[ ] JMeter 结果表完成
[ ] Selenium 基础脚本完成
[ ] Selenium 至少能打开首页并截图
```

### 10.4 报告/PPT 验收

```text
[ ] PDF 报告
[ ] PPT
[ ] GitHub 仓库链接
[ ] 成员分工
[ ] 截图证据
[ ] 实验日志
[ ] 不足与后续计划
```

---

## 11. 最重要的执行原则

本项目不要追求自动化完成一切，而要追求：

```text
每一步都有文件
每一步有命令
每一步有截图
每一步有日志
每一步能解释
```

Codex 的最佳使用方式是：

```text
写脚本、写 YAML、写文档、修报错、整理报告
```

人的最佳工作是：

```text
跑环境、看结果、截图、判断是否真实成功
```

最终最稳的成果是：

```text
前两阶段完整完成；
第三阶段完成 JMeter + 基础 Selenium；
GDN 做论文阅读、数据映射、数据导出与后续复现准备。
```

