# 最终报告大纲

> **报告题目**：基于 SockShop 微服务系统的部署、监控、故障注入与测试——面向 GDN 多变量时间序列异常检测复现的数据准备

**创建日期**：2026-06-08  
**当前状态**：大纲阶段，所有实验结果用"待补充"标记  

---

## 第 1 章 项目概述

### 1.1 项目背景
- 微服务架构的普及和运维挑战
- 混沌工程在微服务可靠性测试中的作用
- 基于 AI/ML 的异常检测方法（引入 GDN）的前景

### 1.2 项目目标
- 在 Minikube + Docker 环境中部署 SockShop 微服务系统 【待截图验证】
- 搭建 Prometheus + Grafana 监控体系 【待补充】
- 使用 ChaosMesh 进行故障注入并观察指标变化 【待补充】
- 完成 JMeter 性能测试和 Selenium 功能测试 【待补充】
- 为 GDN 异常检测复现准备数据格式和流程说明 【📄 文档与映射设计已完成 / 实验数据待 A/B 负责人采集】

### 1.3 技术路线图
> 【图：技术路线图 — 可用 draw.io 或 mermaid 绘制】
> SockShop → Prometheus → Grafana → ChaosMesh → JMeter/Selenium → 数据导出 → GDN 数据准备

---

## 第 2 章 成员分工

### 2.1 分工原则
- A 同学：环境部署与故障注入
- B 同学：测试与数据导出
- C 同学：GDN 论文阅读、文档、报告/PPT

### 2.2 详细贡献表
> 内容详见 `docs/member_contribution.md`

---

## 第 3 章 阶段一：SockShop 部署与 GDN 论文阅读

### 3.1 运行环境
| 组件 | 实际版本（待填） | 要求 |
|------|----------------|------|
| 操作系统 | 【待补充】 | Windows 11 + WSL2 Ubuntu |
| Docker | 【待补充】 | ≥ 20.10 |
| Minikube | 【待补充】 | ≥ v1.34 |
| kubectl | 【待补充】 | ≥ v1.31 |
| Helm | 【待补充】 | ≥ v3.16 |

> 【图：环境信息汇总截图 — `report/assets/phase1-environment-info-01.png`】

### 3.2 Minikube 集群启动
- 启动命令：【待补充】
- 集群状态验证：【待补充】

> 【图：Minikube 启动输出 — `report/assets/phase1-minikube-start-01.png`】
> 【图：集群 Ready 状态 — `report/assets/phase1-cluster-ready-01.png`】

### 3.3 SockShop 微服务系统部署
- Namespace 创建：【待补充】
- 部署方式：kubectl apply / Helm（实际使用的方法：【待补充】）
- 服务列表（共 14 个 Pod）：【待补充实际 Pod 列表】

> 【图：kubectl apply 输出 — `report/assets/phase1-apply-sockshop-01.png`】
> 【图：14 个 Pod Running — `report/assets/phase1-pods-status-01.png`】

### 3.4 SockShop 页面验证
- 首页访问：【待补充 URL】
- 功能验证：浏览、注册、购物车、下单【待补充验证结果】

> 【图：SockShop 首页 — `report/assets/phase1-sockshop-home-01.png`】
> 【图：商品详情页 — `report/assets/phase1-sockshop-detail-01.png`】
> 【图：购物车页面 — `report/assets/phase1-sockshop-cart-01.png`】

### 3.5 GDN 论文阅读（C 负责人文档工作）

- 论文基本信息：已记录在 `docs/paper_notes.md`
- 四大核心模块理解：已完成分析（文档层面）
- Prometheus 指标到 GDN sensor 的映射：已完成设计，详见 `docs/gdn_prometheus_mapping.md`
- 本项目与 GDN 的关系说明：已完成（文档层面）
- **注意**：以上均为 C 负责人的文档和分析工作。GDN 模型的实际训练和评估（需 A/B 先完成数据采集）尚未实施。

---

## 第 4 章 阶段二：Prometheus / Grafana / ChaosMesh 监控与故障注入

### 4.1 Prometheus 部署
- 部署方式：Helm（kube-prometheus-stack）【待补充】
- Namespace：monitoring【待补充】
- Pod 状态：【待补充】

> 【图：Prometheus Pod Running — `report/assets/phase2-prometheus-pods-01.png`】
> 【图：Prometheus Targets — `report/assets/phase2-prometheus-targets-01.png`】

### 4.2 Grafana 部署
- 部署方式：随 kube-prometheus-stack 部署【待补充】
- 数据源配置：Prometheus【待补充】
- Dashboard 指标：CPU、内存、网络、Pod 重启、请求延迟、请求速率【待补充】

> 【图：Grafana Dashboard 概览 — `report/assets/phase2-grafana-dashboard-overview-01.png`】

### 4.3 ChaosMesh 部署
- 部署方式：Helm【待补充】
- Namespace：chaos-mesh【待补充】
- 版本：【待补充】

> 【图：ChaosMesh Pod Running — `report/assets/phase2-chaosmesh-pods-01.png`】

### 4.4 故障实验设计

#### 4.4.1 实验方案

| # | 故障 ID | 目标服务 | 故障类型 | 持续时间 | 预期影响 |
|---|--------|---------|---------|---------|---------|
| 1 | F001 | orders | CPU Stress | 【待补充】 | orders CPU 飙升，前端响应变慢 |
| 2 | F002 | payment | Network Delay | 【待补充】 | payment 响应延迟增大，影响下单流程 |
| 3 | F003（可选） | catalogue | Pod Kill | 【待补充】 | catalogue Pod 重启，短暂不可用 |

#### 4.4.2 故障实验 1：orders CPU Stress

- YAML 文件：【待补充路径】
- 执行时间：【待补充】
- 观察指标变化：【待补充】

> 【图：CPU 故障注入命令 — `report/assets/phase2-fault-apply-01.png`】
> 【图：故障前后 CPU 变化 — `report/assets/phase2-fault-cpu-change-01.png`】

#### 4.4.3 故障实验 2：payment Network Delay

- YAML 文件：【待补充路径】
- 执行时间：【待补充】
- 观察指标变化：【待补充】

> 【图：故障前后网络延迟变化 — `report/assets/phase2-fault-network-change-01.png`】

### 4.5 故障数据记录

- `fault_injection_log.csv` 内容：【待补充】
- 故障数量：【待补充】
- 总故障时长：【待补充】

---

## 第 5 章 阶段三：JMeter 性能测试与 Selenium 功能测试

### 5.1 JMeter 性能测试

#### 5.1.1 测试设计

- 测试目标 URL：【待补充】
- 测试路径：首页 → 商品列表 → 商品详情 → 购物车
- 并发级别：10 / 30 / 50 users
- 每级持续时间：5 分钟

#### 5.1.2 测试结果

| 并发用户 | 平均响应时间 (ms) | P95 响应时间 (ms) | 吞吐量 (req/s) | 错误率 (%) | 备注 |
|---------|------------------|-------------------|---------------|-----------|------|
| 10 | 【待补充】 | 【待补充】 | 【待补充】 | 【待补充】 | |
| 30 | 【待补充】 | 【待补充】 | 【待补充】 | 【待补充】 | |
| 50 | 【待补充】 | 【待补充】 | 【待补充】 | 【待补充】 | |

> 【图：JMeter 10 用户聚合报告 — `report/assets/phase3-jmeter-10users-01.png`】
> 【图：JMeter 30 用户聚合报告 — `report/assets/phase3-jmeter-30users-01.png`】
> 【图：JMeter 50 用户聚合报告 — `report/assets/phase3-jmeter-50users-01.png`】

#### 5.1.3 结果分析

【待补充：分析不同并发下性能变化趋势，瓶颈分析，与正常/故障状态的关系】

### 5.2 Selenium 功能测试

#### 5.2.1 测试设计

- 测试目标 URL：【待补充】
- 测试流程：打开首页 → 浏览第一个商品 → 返回首页
- 运行环境：【待补充】

#### 5.2.2 测试结果

> 【图：Selenium 运行终端输出 — `report/assets/phase3-selenium-run-01.png`】
> 【图：Selenium 自动截取首页 — `report/assets/phase3-selenium-home-01.png`】
> 【图：Selenium 自动截取商品页 — `report/assets/phase3-selenium-product-01.png`】

#### 5.2.3 结果分析

【待补充：功能测试结果，是否发现UI问题】

---

## 第 6 章 GDN 复现准备

### 6.1 数据导出

- 正常数据导出：start=【待补充】, end=【待补充】, step=【待补充】
  → `data/raw/normal.csv`，共【待补充】行
- 故障数据导出：start=【待补充】, end=【待补充】, step=【待补充】
  → `data/raw/fault.csv`，共【待补充】行

> 【图：normal.csv 内容 — `report/assets/phase4-normal-csv-01.png`】
> 【图：fault.csv 内容 — `report/assets/phase4-fault-csv-01.png`】

### 6.2 数据预处理

- 执行脚本：`scripts/preprocess/build_dataset.py`
- 划分方式：normal.csv → train.csv (80%) + valid.csv (20%)
- fault.csv → test.csv
- 标准化：Z-score（参数从 train.csv 计算）
- labels.csv 生成：【待补充标注统计】

> 【图：data/processed 目录 — `report/assets/phase4-processed-dir-01.png`】
> 【图：labels.csv 内容 — `report/assets/phase4-labels-csv-01.png`】

### 6.3 GDN 数据映射

| GDN 概念 | 本项目对应 | 数量/规模 |
|----------|-----------|----------|
| Sensor | {service, metric} 组合 | ~【待补充】个 |
| Time tick | Prometheus 采样点 | 【待补充】步 |
| Training data | train.csv | 80% normal |
| Validation data | valid.csv | 20% normal |
| Testing data | test.csv | 含故障时间段 |
| Anomaly label | labels.csv | 0/1 标注 |

### 6.4 与原论文的差异说明

- 本项目数据量远小于原论文，仅用于验证数据格式和流程
- 不追求与原论文同等的检测精度
- 重点在流程完整性和方法理解

---

## 第 7 章 数据格式说明

### 7.1 原始数据格式（normal.csv / fault.csv）

```csv
timestamp,sensor_1,sensor_2,...,sensor_N
2026-06-08T14:00:00Z,0.023,52428800,...,1024000
...
```

列名 `sensor_i` = `{service_name}::{metric_name_short}`

### 7.2 处理后数据格式

| 文件 | 格式 | 说明 |
|------|------|------|
| `train.csv` | CSV，同原始格式，已归一化 | 正常数据 80% |
| `valid.csv` | CSV，同原始格式，已归一化 | 正常数据 20% |
| `test.csv` | CSV，同原始格式，已归一化 | 故障数据 |
| `labels.csv` | `timestamp,label` | 0=正常, 1=异常 |
| `metric_names.txt` | 每行一个指标名 | 最终保留的传感器列表 |
| `scaler.json` | JSON，含 mean/std/columns | 标准化参数 |

### 7.3 故障注入日志格式（fault_injection_log.csv）

```csv
fault_id,target_service,fault_type,start_time,end_time,expected_effect,actual_effect,screenshot
```

---

## 第 8 章 当前不足与后续计划

### 8.1 当前不足

1. **数据量不足**：
   - 本项目仅采集约 2 小时正常数据，而 GDN 原论文使用数十万时间步
   - 训练样本太少，模型可能欠拟合

2. **故障类型有限**：
   - 仅使用 ChaosMesh 注入少量故障类型（CPU stress、network delay、pod kill）
   - 未覆盖更复杂的故障场景（级联故障、间歇性故障）

3. **应用层指标依赖**：
   - SockShop 各服务是否暴露 HTTP metrics endpoint 不确定
   - 如果不可用，只能使用 cAdvisor 容器级指标，缺少业务维度

4. **JMeter 测试时间**：
   - 测试时间可能不充分，仅满足课程最低要求

5. **Selenium 测试覆盖**：
   - 仅覆盖基础用户流程
   - 未做故障注入下的 UI 异常测试

### 8.2 后续计划

1. **补充数据**：
   - 延长正常数据采集时间（24 小时以上）
   - 增加故障注入的种类和次数

2. **完整 GDN 复现**：
   - 使用 PyTorch 实现 GDN 四大模块
   - 在正常数据上训练
   - 在故障数据上评估

3. **多模型对比**：
   - 对比 GDN 与 LSTM-VAE、Isolation Forest 等方法的检测效果

4. **参数调优**：
   - 调整滑动窗口大小、嵌入向量维度、图结构稀疏度等参数

5. **可视化增强**：
   - 异常分数与时间序列叠加图
   - 学到的依赖图与真实微服务拓扑对比

---

## 第 9 章 附录

### 9.1 关键命令索引

| 目的 | 命令 | 对应阶段 |
|------|------|---------|
| 检查 Docker | `docker version` | 阶段一 |
| 检查 Minikube | `minikube version` | 阶段一 |
| 启动 Minikube | `minikube start --cpus=4 --memory=8192 --driver=docker` | 阶段一 |
| 部署 SockShop | `kubectl apply -f complete-demo.yaml` | 阶段一 |
| 查看 Pod | `kubectl get pods -n sock-shop` | 阶段一 |
| 部署 Prometheus | `helm install monitoring kube-prometheus-stack -n monitoring` | 阶段二 |
| 访问 Prometheus | `kubectl port-forward -n monitoring svc/... 9090:9090` | 阶段二 |
| 部署 ChaosMesh | `helm install chaos-mesh chaos-mesh/chaos-mesh -n chaos-mesh` | 阶段二 |
| 应用故障 | `kubectl apply -f deploy/chaosmesh/xxx.yaml` | 阶段二 |
| 导出指标 | `python export_prometheus_metrics.py ...` | 阶段二/四 |
| 预处理数据 | `python build_dataset.py ...` | 阶段四 |

### 9.2 截图清单

> 详见 `docs/report_assets_checklist.md`（共 43 项截图）

### 9.3 文件索引

| 文件 | 用途 |
|------|------|
| `README.md` | 项目说明 |
| `AGENTS.md` | AI 助手约束 |
| `docs/stage1_deployment.md` | 阶段一部署指南 |
| `docs/experiment_log.md` | 实验操作日志 |
| `docs/paper_notes.md` | GDN 论文阅读笔记 |
| `docs/gdn_prometheus_mapping.md` | GDN-Prometheus 映射 |
| `docs/report_assets_checklist.md` | 截图清单 |
| `docs/member_contribution.md` | 成员贡献说明 |
| `report/report_outline.md` | 本报告大纲 |
| `report/ppt_outline.md` | PPT 大纲 |
| `deploy/chaosmesh/*.yaml` | 故障注入配置 |
| `scripts/prometheus/export_prometheus_metrics.py` | Prometheus 导出脚本 |
| `scripts/preprocess/build_dataset.py` | 数据预处理脚本 |
| `test/jmeter/sockshop_basic_load_test.jmx` | JMeter 测试计划 |
| `test/selenium/test_sockshop_basic_flow.py` | Selenium 测试脚本 |
