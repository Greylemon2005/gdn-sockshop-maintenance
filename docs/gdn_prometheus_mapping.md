# GDN 概念到 Prometheus 指标的映射说明

> **目的**：本文件详细说明如何将 GDN 论文中的概念映射到本项目的 SockShop + Prometheus 环境中，为阶段四的复现工作提供数据基础。
> **负责**：C 同学
> **创建日期**：2026-06-08

---

## 一、核心概念映射

### 1.1 GDN Sensor ↔ Prometheus 指标

| GDN 概念 | 本项目中对应 | 说明 |
|----------|-------------|------|
| **Sensor**（传感器） | 一个 `{service_name, metric_name}` 组合 | 例如 `carts-service:container_cpu_usage_seconds_total` |
| **传感器数量 N** | 服务数 × 每个服务的指标数 | 估计 10 服务 × ~7 指标 = **约 70 个传感器**（实际数量待 A 负责人部署后确认） |
| **传感器特征维度 d** | 每个时间步的标量值（归一化后） | 原始值经 Z-score 或 Min-Max 归一化 |

**映射原理**：

在原论文中，"传感器"是部署在物理系统（如水处理厂）中的物理传感器，每个传感器按固定频率上报一个标量值（如水位、流速）。这与 Prometheus 的行为完全一致：

- Prometheus 按固定频率（如 15s）抓取每个服务的指标
- 每个指标在每个抓取时间点产生一个标量值
- 多个指标形成多元时间序列矩阵 `X ∈ R^(N×T)`，其中 N=传感器数，T=时间步数

```text
原论文场景                    本项目场景
────────────────────────────────────────────────
SWaT 系统                   SockShop 微服务系统
水位传感器                   carts-service:container_cpu_usage_seconds_total
流量传感器                   orders-service:container_memory_working_set_bytes
压力传感器                   front-end:http_request_duration_seconds
...
共 51 个传感器               共 ~70 个传感器
```

---

### 1.2 GDN Time Tick ↔ Prometheus 抓取时间点

| GDN 概念 | 本项目中对应 | 说明 |
|----------|-------------|------|
| **Time tick**（时间步） | Prometheus 一次抓取周期对应的时间戳 | 抓取间隔通常为 15s，即每 15 秒产生一个 time tick |
| **时间窗口长度 w** | 滑动窗口中包含的连续时间步数 | GDN 论文使用 w=60；本项目推荐 w=60（15s×60=15 分钟数据） |
| **总时间步数 T** | 数据采集时间段内的抓取次数 | 2 小时正常数据 = 7200s / 15s = 480 个时间步 |

**关键约束**：
- 所有传感器必须在**同一时间点**有值（时间对齐）
- Prometheus 的 `query_range` API 天然支持按统一 `step` 参数对齐时间
- 如果某个指标在某个时间点缺失，由预处理脚本填充

---

### 1.3 GDN Training Data ↔ 正常状态数据

| GDN 概念 | 本项目中对应 | 说明 |
|----------|-------------|------|
| **Training data** | `data/processed/train.csv` | 仅使用**正常状态下**采集的指标数据 |
| **训练目标** | 最小化预测误差 | GDN 学习"什么是正常"，训练时从未见过异常样本 |
| **训练数据量** | 正常数据 × 80% | normal.csv 按 8:2 划分，80% 用于训练 |

**为什么仅用正常数据训练**：
GDN 采用半监督异常检测范式：模型只在正常数据上训练预测能力。当遇到异常时，预测能力失效，预测误差显著增大，从而实现异常检测。这符合实际场景——我们很难获得大量有标注的异常样本。

---

### 1.4 GDN Testing Data ↔ 故障状态数据

| GDN 概念 | 本项目中对应 | 说明 |
|----------|-------------|------|
| **Testing data** | `data/processed/test.csv` | 包含**故障状态下**采集的指标数据 |
| **测试方式** | 在 test.csv 上计算异常分数 | 模型对每个时间步给出异常分数 |
| **期望效果** | 故障时间段的异常分数明显高于正常时间段 | 通过对比标签评估检测效果 |

---

### 1.5 GDN Anomaly Label ↔ 故障注入标签

| GDN 概念 | 本项目中对应 | 说明 |
|----------|-------------|------|
| **Anomaly label** | `data/processed/labels.csv` | 0 = 正常，1 = 异常（故障注入期间） |
| **标注来源** | `data/fault_records/fault_injection_log.csv` | 人工记录的故障起止时间 |
| **标注方式** | 根据 `start_time` 和 `end_time` 匹配到每个 time tick | 故障时间段内的所有 tick 标记为 1 |

**示例 `labels.csv`**：
```
timestamp,label
2026-06-08T14:00:00,0
2026-06-08T14:00:15,0
...
2026-06-08T14:30:00,1    # 故障注入开始
2026-06-08T14:30:15,1
...
2026-06-08T14:35:00,1    # 故障注入结束
2026-06-08T14:35:15,0
...
```

---

## 二、Prometheus CSV 格式

### 2.1 推荐列结构

```csv
timestamp,sensor_1,sensor_2,sensor_3,...,sensor_N
```

其中 `sensor_i` 的命名规则：

```text
{service_name}::{metric_name_short}
```

**示例**（前几列）：
```csv
timestamp,carts::cpu_usage,carts::memory_bytes,carts::net_rx_bytes,orders::cpu_usage,orders::memory_bytes,...
2026-06-08T14:00:00Z,0.023,52428800,1024000,0.031,67108864,...
2026-06-08T14:00:15Z,0.025,52535296,1028608,0.033,67112960,...
```

### 2.2 normal.csv

| 属性 | 说明 |
|------|------|
| 来源 | 在**未注入任何故障**的情况下，从 Prometheus 导出 |
| 数据时长 | 至少 **2 小时** |
| 采样间隔 | 15s（与 Prometheus 抓取间隔一致） |
| 数据点数 | 2h × 3600s/h ÷ 15s = **480 个时间步** |
| 存放路径 | `data/raw/normal.csv` |
| 使用方式 | 80% 作为 train.csv（训练），20% 作为 valid.csv（验证） |

### 2.3 fault.csv

| 属性 | 说明 |
|------|------|
| 来源 | 在**故障注入期间**，从 Prometheus 导出 |
| 数据时长 | 至少覆盖每次故障前后 **30 分钟** |
| 采样间隔 | 15s |
| 存放路径 | `data/raw/fault.csv` |
| 使用方式 | 作为 test.csv（测试），用于评估异常检测效果 |

### 2.4 labels.csv

| 属性 | 说明 |
|------|------|
| 来源 | 由预处理脚本根据 `fault_injection_log.csv` 自动生成 |
| 格式 | `timestamp,label`，label 为 0（正常）或 1（异常） |
| 时间对齐 | label 的时间戳与 test.csv 的 timestamp 严格对齐 |
| 存放路径 | `data/processed/labels.csv` |

---

## 三、GDN 滑动窗口构造说明

### 3.1 滑动窗口原理

GDN 的输入不是单个时间步，而是一个**滑动窗口**内的连续数据：

```text
原始数据 shape: (T, N)    # T 个时间步，N 个传感器
窗口数据 shape: (T-w+1, w, N)   # 每个样本是长度为 w 的窗口
```

```text
示例（w=5, N=3）：

时刻0: [x0, x1, x2, x3, x4]  → 预测 x5
时刻1: [x1, x2, x3, x4, x5]  → 预测 x6
时刻2: [x2, x3, x4, x5, x6]  → 预测 x7
...
```

### 3.2 本项目推荐参数

| 参数 | 推荐值 | 依据 |
|------|--------|------|
| 窗口大小 w | **60**（15 分钟） | 与 GDN 论文一致，足以捕捉微服务指标的短周期模式 |
| 滑动步长 s | **1** | 每个时间步预测一次 |
| 预测步长 | **1** | 预测下一个时间步的值 |

### 3.3 后续实现伪代码

```python
# 伪代码，暂不实现——仅供说明数据结构
def build_sliding_windows(data, w=60):
    """
    data: numpy array of shape (T, N)
    w: window size
    返回: numpy array of shape (T-w, w, N)
    """
    T, N = data.shape
    windows = []
    for i in range(T - w):
        windows.append(data[i : i + w, :])
    return np.array(windows)  # shape: (T-w, w, N)
```

---

## 四、异常分数计算说明

### 4.1 GDN 异常评分流程

```text
                    ┌────────────────────┐
滑动窗口 [t-w, t] → │  GDN 模型（已训练） │ → 预测 t+1 时刻的值 ŝ_i^(t+1)
                    └────────────────────┘
                              │
                              ▼
                    ┌────────────────────┐
  ŝ_i^(t+1)       │  计算预测误差         │
  vs               │  Err_i = |ŝ_i - s_i_actual| │
  s_i_actual^(t+1)  └────────────────────┘
                              │
                              ▼
                    ┌────────────────────┐
                    │  Graph Deviation    │
                    │  Scoring            │
                    │  Score(t) = Σ a_i(t)│
                    └────────────────────┘
                              │
                              ▼
                    ┌────────────────────┐
                    │  如果 Score(t) > τ  │
                    │  → 判定为异常        │
                    │  a_i(t) 最大 → 定位  │
                    └────────────────────┘
```

### 4.2 各步骤含义

| 步骤 | 公式（简化） | 含义 |
|------|-------------|------|
| 预测 | `ŝ_i^(t+1) = GDN(X[t-w:t])` | 基于过去 w 个时间步预测下一个值 |
| 误差 | `Err_i(t) = \|ŝ_i^(t) - s_i(t)\|` | 实际值与预测值的绝对差 |
| 归一化偏差 | `a_i(t) = max(0, (Err_i(t) - μ_i) / σ_i)` | 超过正常波动范围的部分 |
| 总分数 | `Score(t) = Σ_i a_i(t)` | 所有传感器的归一化偏差之和 |

> **注意**：此处的公式为简化示意。实际实现需参考论文原文公式（8）-（11）和官方代码。

---

## 五、使用故障注入时间段评估检测效果

### 5.1 评估逻辑

```text
已知事实（来自 fault_injection_log.csv）：
  → 时间段 [T1, T2] 内发生了 fault_001（orders CPU stress）

GDN 输出：
  → 每个时间步 t 的异常分数 Score(t)

评估方法：
  如果 Score(t) 在 [T1, T2] 内显著高于其他时间段
  → 说明 GDN 检测到了这次故障
```

### 5.2 评估指标

| 指标 | 含义 | 计算方式 |
|------|------|----------|
| **Precision**（精确率） | 被判定为异常的时间步中，真正异常的占比 | TP / (TP + FP) |
| **Recall**（召回率） | 真正异常的时间步中，被判定为异常的占比 | TP / (TP + FN) |
| **F1-Score** | Precision 和 Recall 的调和平均 | 2 × P × R / (P + R) |

其中：
- **TP（True Positive）**：故障注入期间，Score(t) > 阈值 τ 的时间步
- **FP（False Positive）**：正常运行期间，Score(t) > 阈值 τ 的时间步
- **FN（False Negative）**：故障注入期间，Score(t) ≤ 阈值 τ 的时间步

### 5.3 预期效果（定性）

```text
正常状态（30 min）：
  Score(t) ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁ (低波动)

开始故障注入 ↑
  Score(t) ▁▁▁▁▁▁▁▁████████████ (显著上升)
                                    ↑ 峰值对应 orders 服务指标异常

停止故障注入 ↓
  Score(t) ████▅▃▂▁▁▁▁▁▁▁▁▁ (逐渐回落)
```

---

## 六、前三阶段需要采集的指标清单

### 6.1 指标总览

在本项目的前三阶段中，需要通过 Prometheus 采集以下指标的时序数据，作为后续 GDN 复现的数据基础。

### 6.2 容器级指标（Kubernetes 层，cAdvisor 提供）

| # | 指标名（PromQL 风格） | 类别 | 说明 | 单位 |
|---|----------------------|------|------|------|
| 1 | `rate(container_cpu_usage_seconds_total{namespace="sock-shop"}[1m])` | **CPU** | 各容器 CPU 使用率 | cores/s |
| 2 | `container_memory_working_set_bytes{namespace="sock-shop"}` | **Memory** | 各容器内存工作集 | bytes |
| 3 | `rate(container_network_receive_bytes_total{namespace="sock-shop"}[1m])` | **Network** | 各容器网络接收速率 | bytes/s |
| 4 | `rate(container_network_transmit_bytes_total{namespace="sock-shop"}[1m])` | **Network** | 各容器网络发送速率 | bytes/s |
| 5 | `kube_pod_container_status_restarts_total{namespace="sock-shop"}` | **Pod Restart** | Pod 容器重启次数 | count |

### 6.3 应用级指标（需服务暴露 metrics endpoint）

| # | 指标名（PromQL 风格） | 类别 | 说明 | 单位 |
|---|----------------------|------|------|------|
| 6 | `rate(http_requests_total{namespace="sock-shop"}[1m])` | **Request Rate** | HTTP 请求速率 | req/s |
| 7 | `histogram_quantile(0.95, rate(http_request_duration_seconds_bucket{namespace="sock-shop"}[1m]))` | **Latency** | HTTP 请求 P95 延迟 | seconds |
| 8 | `rate(http_errors_total{namespace="sock-shop"}[1m])` | **Error Rate** | HTTP 错误速率 | err/s |

> **注意**：应用级指标（#6-8）是否可用 **取决于 SockShop 各服务是否暴露了 HTTP metrics endpoint**。SockShop 是基于 Weaveworks 的微服务 Demo，部分服务使用 Prometheus 客户端库暴露自定义指标。如果应用指标不可用，至少确保容器级指标（#1-5）被采集。

### 6.4 指标采集优先级

| 优先级 | 指标 | 原因 |
|--------|------|------|
| **P0（必须）** | CPU、Memory、Network RX/TX | cAdvisor 默认提供，所有 K8s 环境均可采集 |
| **P1（推荐）** | Pod Restart、HTTP Request Rate | Restart 指标在 Pod kill 故障中关键；Request Rate 反映业务负载 |
| **P2（条件）** | HTTP Latency P95、HTTP Error Rate | 如果 SockShop 暴露了 HTTP metrics endpoint |

### 6.5 传感器列表构造示例

假设 SockShop 部署后有 10 个核心 Pod：`front-end`, `carts`, `carts-db`, `catalogue`, `catalogue-db`, `orders`, `orders-db`, `payment`, `shipping`, `queue-master`, `rabbitmq`, `session-db`, `user`, `user-db`。

取 P0 + P1 共 7 个指标，则传感器总数 = 14 Pod × 7 指标 ≈ **98 个传感器**。

如果只取 P0（5 个指标），则传感器总数 ≈ 14 × 5 = **70 个传感器**。

实际数量取决于：
- 部署后实际运行的 Pod 数量
- `metrics_config.yaml` 中定义了哪些指标
- 导出后删除了哪些方差为 0 或全空的列

---

## 七、数据流概览（目标架构）

> **注意**：以下数据流图展示的是**本项目的目标数据流**，即各阶段完成后数据应如何流转。当前状态：C 负责人的文档和映射设计已完成；数据采集（normal.csv / fault.csv）和预处理（train.csv / test.csv / labels.csv）**待 A/B 负责人实际执行后生成**。

```text
目标数据流（待全部阶段完成后实现）：
─────────────────────────────────────────────────────────────

Prometheus                          data/processed/
   │                                  ├── train.csv  (80% normal)    ← 待 B 导出+预处理
   │  query_range API                 ├── valid.csv  (20% normal)    ← 待 B 导出+预处理
   ▼                                  ├── test.csv   (fault data)    ← 待 B 导出+预处理
data/raw/                             ├── labels.csv (0/1 标注)      ← 待 B 生成
   ├── normal.csv    ← 待 B 导出      └── metric_names.txt           ← 待预处理脚本输出
   └── fault.csv     ← 待 B 导出          │
         │                                 ▼
         ▼                          GDN 模型（待后续阶段四实现）
scripts/preprocess/                   │
   build_dataset.py  ← 待 B 编写      ├── Sensor Embedding
         │                            ├── Graph Structure Learning
         ▼                            ├── Graph Attention Forecasting
         │                            └── Graph Deviation Scoring
                                          │
                                          ▼
                                    异常分数序列
                                     ├── 故障时间段内 → 高分（预期）
                                     └── 正常时间段内 → 低分（预期）
```

---

## 八、与原论文的对比总结

| 维度 | 原论文（SWaT/WADI） | 本项目（SockShop） |
|------|---------------------|---------------------|
| 系统类型 | 工业控制系统（ICS） | 微服务 Web 应用 |
| 传感器数 | 51 / 127 | ~70 / ~98 |
| 采样频率 | 1 秒 | 15 秒 |
| 数据规模 | 496K - 1.2M 时间步 | ~480（2h 正常）+ ~120（30min 故障） |
| 异常来源 | 真实攻击（SWaT/WADI） | 人工故障注入（ChaosMesh） |
| 传感器关系 | 未知（需学习） | 部分已知（微服务调用拓扑）+ 需学习（指标间关联） |
| 数据量级 | 大规模、长期采集 | 小规模、短期采集（课程作业限制） |
| 复现目标 | 完整 GDN 训练评估 | **数据准备** + 后续复现设计 |

> 本项目的数据量远小于原论文，仅用于**验证数据格式和流程可行性**，不追求与原论文同等的检测精度。

---

## 九、后续注意事项

1. **数据量**：GDN 原论文使用数十万时间步进行训练。本项目 2 小时数据仅约 480 步，模型可能欠拟合。报告和 PPT 中应如实说明。
2. **指标可用性**：应用级 HTTP 指标依赖于 SockShop 各微服务是否暴露 metrics endpoint。如果不可用，只能使用 cAdvisor 容器级指标。
3. **故障类型**：ChaosMesh 注入的故障是**瞬态**的（几秒到几分钟），可能与长时间运行的工业控制系统异常模式不同。
4. **图结构**：SockShop 的微服务调用拓扑可作为 GDN 图结构学习的**先验知识**或**验证基准**。
