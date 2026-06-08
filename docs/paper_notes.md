# GDN 论文阅读笔记

> 论文：**Graph Neural Network-Based Anomaly Detection in Multivariate Time Series**
> 作者：Ailin Deng, Bryan Hooi
> 会议：AAAI 2021
> 记录日期：2026-06-08

---

## 一、论文基本信息

| 属性 | 内容 |
|------|------|
| 论文标题 | Graph Neural Network-Based Anomaly Detection in Multivariate Time Series |
| 简称 | GDN (Graph Deviation Network) |
| 发表会议 | AAAI 2021 |
| 作者 | Ailin Deng, Bryan Hooi |
| 所属机构 | National University of Singapore (NUS) |
| 论文链接 | https://ojs.aaai.org/index.php/AAAI/article/view/16523 |
| 代码仓库 | https://github.com/d-ailin/GDN |
| 研究方向 | 多元时间序列异常检测、图神经网络 |

---

## 二、研究问题

### 2.1 核心问题

**如何自动检测多元时间序列中的异常，同时捕捉传感器（指标）之间的复杂依赖关系？**

### 2.2 挑战

1. **传感器关系未知**：在实际系统中，传感器/指标之间的依赖关系往往没有显式的拓扑结构（不像社交网络有明确的边），需要从数据中学习。
2. **复杂的时间依赖**：异常可能是时间上的模式偏离，而不仅仅是单个点的突变。
3. **需要可解释性**：检测到异常后，需要定位是哪些传感器/指标出现了异常行为。

### 2.3 与传统方法的对比

| 方法 | 优点 | 缺点 |
|------|------|------|
| 传统统计方法（3σ、ARIMA） | 简单、可解释 | 无法捕捉传感器间关系 |
| 传统机器学习（SVM、RF） | 比纯统计好 | 需要手动特征工程 |
| LSTM/GRU 单变量 | 捕捉时间依赖 | 忽略传感器间交互 |
| LSTM-VAE 多变量 | 联合建模 | 关系是隐式的，解释性差 |
| **GDN** | 显式建模关系+时间+异常评分 | 需要一定数据量训练 |

---

## 三、核心方法：四大模块

### 3.1 模块一：Sensor Embedding（传感器嵌入）

**目的**：为每个传感器（即 Prometheus 中的每个指标维度）学习一个低维向量表示，捕捉其固有特征。

**公式**（简化）：

```
v_i = Embedding(sensor_i)   # 每个传感器学习一个 d 维嵌入向量
```

**在 SockShop 场景中的映射**：
- 每个服务的每个指标（如 `carts-service` 的 `container_cpu_usage_seconds_total`）被视为一个"传感器"
- 嵌入向量维度 `d` 可根据指标数量设定（论文中典型值：64-128）

**关键点**：
- 嵌入向量在整个训练过程中被优化
- 相似的指标（如不同服务的 CPU 使用率）在嵌入空间中距离更近

---

### 3.2 模块二：Graph Structure Learning（图结构学习）

**目的**：从传感器嵌入向量中学习传感器之间的有向依赖图（邻接矩阵 A），替代人工定义的静态拓扑。

**公式**：

```
e_ji = LeakyReLU(W · [v_i || v_j])    # 计算从节点 i 到 j 的注意力分数
A_ji = softmax(e_ji)                     # 归一化为概率分布
```

其中：
- `v_i` 和 `v_j` 是传感器嵌入向量
- `W` 是可训练的权重矩阵
- `||` 表示向量拼接

**在 SockShop 场景中的意义**：
- SockShop 的微服务拓扑（carts → catalogue → orders → payment → shipping）是已知的
- GDN 可以从数据中自动学习这些依赖关系，**无需人工指定**
- 学到的图结构可以与实际拓扑进行对比验证

---

### 3.3 模块三：Graph Attention-Based Forecasting（基于图注意力的预测）

**目的**：利用学到的图结构和传感器嵌入，对每个传感器的未来值进行预测。异常检测基于预测误差。

**公式**：

```
h_i^(t) = GRU(x_i^(t), h_i^(t-1))           # 对每个传感器独立提取时间特征
z_i^(t) = ReLU(∑ A_ji · (h_j^(t) · W))      # 聚合邻居节点信息
s_i^(t+1) = f_θ([v_i, z_i^(t)])              # 预测下一个时间步的值
```

**在 SockShop 场景中的意义**：
- 预测每个服务的 CPU、内存、网络、请求延迟等指标的未来值
- 如果一个服务的指标实际值与预测值差异很大 → 可能发生异常
- 网络故障、Pod 故障等事件会在预测误差中体现

---

### 3.4 模块四：Graph Deviation Scoring（图偏差评分）

**目的**：将每个传感器的预测偏差汇总为一个整体异常分数，并定位异常传感器。

**公式**：

```
Err_i(t) = |s_i^(t) - s_i_actual^(t)|                     # 每个传感器的预测误差
a_i(t) = max(0, (Err_i(t) - μ_i) / σ_i)                  # 归一化偏差（超过正常范围的部分）
AnomalyScore(t) = ∑ a_i(t)                                 # 总异常分数
```

**在 SockShop 场景中的意义**：
- 正常运行时，`AnomalyScore(t)` 应该较低
- 当 ChaosMesh 注入故障（如删除 orders Pod）时，相关指标会出现大幅偏差
- 哪些 `a_i(t)` 最大 → 哪些传感器/服务最受影响 → **异常定位**

---

## 四、原论文数据集

| 数据集 | 描述 | 传感器数 | 训练样本 | 异常类型 |
|--------|------|----------|----------|----------|
| SWaT | 水处理测试平台 | 51 | 496,800 | 真实攻击 |
| WADI | 配水测试平台 | 127 | 1,209,601 | 真实攻击 |
| SMAP | 土壤湿度卫星数据 | 25 | 135,183 | 异常事件 |
| MSL | 火星科学实验室数据 | 55 | 73,217 | 异常事件 |
| SMD | 服务器机器数据集 | 38 | 708,405 | 故障注入 |

---

## 五、与 Prometheus 指标的映射

将 GDN 的"传感器"概念映射到我们的 SockShop + Prometheus 实验环境：

| GDN 概念 | Prometheus 对应 | SockShop 示例 |
|----------|-----------------|---------------|
| Sensor | 一个 `{service, metric}` 组合 | `carts-service:container_cpu_usage_seconds_total` |
| 传感器数 N | 服务数 × 每服务指标数 | ~10服务 × ~5-8指标 = 50-80 个传感器 |
| 时间窗口 T | Prometheus 抓取间隔 × 窗口内数据点数 | 15s 间隔 × 60 步 = 15 分钟窗口 |
| 特征维度 | 每个时间步每个传感器的值 | 原始指标值（经归一化） |
| 异常标签 | ChaosMesh 注入的故障类型 | 网络延迟、Pod 删除、CPU 压力等 |

### 建议采集的 Prometheus 指标

| 类别 | 指标名 | 说明 |
|------|--------|------|
| CPU | `container_cpu_usage_seconds_total` | CPU 累计使用时间 |
| 内存 | `container_memory_working_set_bytes` | 内存工作集 |
| 网络 | `container_network_receive_bytes_total` / `transmit` | 网络收发字节数 |
| 请求数 | `http_requests_total` | HTTP 请求计数 |
| 延迟 | `http_request_duration_seconds` | 请求延迟 |
| 错误率 | `http_errors_total` | HTTP 错误计数 |

---

## 六、后续复现计划

### 6.1 数据准备
1. 从 Prometheus 导出正常状态下至少 **2 小时**的指标数据 → `data/raw/normal/`
2. 从 Prometheus 导出每种故障下至少 **30 分钟**的指标数据 → `data/raw/fault/`
3. 数据格式：时间序列 CSV，列为 `[timestamp, sensor_1, sensor_2, ..., sensor_N]`
4. 标签文件：每行对应该时间戳是否异常（0/1）

### 6.2 预处理
1. 插值填充缺失值（Prometheus 抓取偶有失败）
2. 标准化/归一化（Z-score 或 Min-Max）
3. 滑动窗口切片：窗口大小 `w=60`，步长 `s=1`
4. 生成图邻接矩阵初值（可按已知微服务拓扑初始化）

### 6.3 模型实现（按优先级）
1. **PyTorch 实现 GDN 核心四模块**
2. 训练：仅用正常数据（无监督），优化预测误差
3. 评估：在正常+故障混合数据上计算异常分数
4. 对比：与简单阈值法（3σ）、LSTM-VAE 对比

### 6.4 可视化
1. 时间序列 + 异常分数曲线叠加图
2. 学到的图结构与真实微服务拓扑对比
3. 异常时刻的 Top-K 偏差传感器柱状图

---

## 七、关键参考文献

- Deng, A., & Hooi, B. (2021). Graph Neural Network-Based Anomaly Detection in Multivariate Time Series. *AAAI 2021*.
- 原论文代码：https://github.com/d-ailin/GDN
- SockShop 项目：https://microservices-demo.github.io/
- Prometheus 文档：https://prometheus.io/docs/
- ChaosMesh 文档：https://chaos-mesh.org/docs/

---

## 八、笔记补充（随时记录）

*（此处留空，用于后续阅读过程中的补充记录、疑问、思考等）*

- 
- 
- 
