# 展示汇报 PPT 大纲

> **用途**：课堂展示汇报，预计 15 页，每页讲解 1-2 分钟，总计约 15-20 分钟。
> **创建日期**：2026-06-08
> **状态**：大纲阶段，需根据实验进展填充实际截图和结果。

---

## 第 1 页：标题页

**标题**：基于 SockShop 微服务系统的部署、监控、故障注入与测试

**副标题**：面向 GDN 多变量时间序列异常检测复现的数据准备

**内容**：
- 课程名称：软件测试与维护
- 小组名称/编号：【待补充】
- 成员姓名：A / B / C
- 日期：【待补充】

**讲解要点**：一句话概括项目目标——"本项目的目标是：在 Minikube 上部署 SockShop 微服务系统，搭建 Prometheus+Grafana 监控体系，使用 ChaosMesh 进行故障注入，通过 JMeter 和 Selenium 完成测试，并为 GDN 异常检测复现准备数据格式与流程文档。"（注：实验执行由 A/B 负责人完成，当前报告仅包含 C 负责人的文档准备工作）

---

## 第 2 页：项目目标与技术路线

**标题**：项目目标与技术路线

**内容**：
- 左侧：4 个阶段目标（文字列表）
  1. SockShop 微服务部署
  2. Prometheus/Grafana/ChaosMesh 监控与故障注入
  3. JMeter 性能测试 + Selenium 功能测试
  4. GDN 异常检测数据准备（不完整复现阶段四）
- 右侧：技术路线流程图

> 【图：技术路线图 — 用 mermaid 或 draw.io 绘制】

**讲解要点**：
- 四个阶段的关系：部署 → 监控 → 故障注入 → 测试 → 数据导出 → GDN 准备
- 强调这是一个端到端的软件测试与维护实验
- 阶段四是拓展，核心在前三个阶段

---

## 第 3 页：成员分工

**标题**：成员分工

**内容**：
- 三人分工表格（A / B / C）
- 每人 2-3 行关键职责
- 用颜色区分三个人的模块

| 成员 | 角色 | 关键职责 |
|------|------|---------|
| A | 环境部署与故障注入 | Docker/Minikube/SockShop/Prometheus/Grafana/ChaosMesh |
| B | 测试与数据导出 | JMeter/Selenium/Prometheus 数据导出/数据预处理 |
| C | 文档与报告 | GDN 论文阅读/数据映射/报告/PPT/实验日志 |

**讲解要点**：
- 简要说明为什么这样分工（按技术栈和工作流）
- 强调协作方式：人执行 + AI 写文档和脚本

---

## 第 4 页：SockShop 微服务系统介绍

**标题**：SockShop 微服务 Demo 系统

**内容**：
- SockShop 是什么（Weaveworks 微服务 Demo）
- 架构图（8 个微服务 + 6 个数据库/中间件）
- 技术栈：Node.js, Java, Go, MongoDB, Redis, RabbitMQ

> 【图：SockShop 微服务架构图 — 使用 ASCII 图或 draw.io 重绘】

**讲解要点**：
- 14 个 Pod 各司其职
- 这是一个真实的微服务系统，有完整的购物流程
- 微服务间的调用链：front-end → carts/orders/catalogue/payment/shipping/user

---

## 第 5 页：Minikube 部署结果

**标题**：阶段一：Kubernetes 环境与 SockShop 部署

**内容**：
- 环境信息（Docker/Minikube/kubectl 版本）
- Minikube 集群配置（CPU/Memory/Driver）
- SockShop 14 个 Pod 全部 Running（待 A 负责人部署后截图补充）

> 【图：集群 Ready 状态截图 — `report/assets/phase1-cluster-ready-01.png`】
> 【图：14 个 Pod Running 截图 — `report/assets/phase1-pods-status-01.png`】

**讲解要点**：
- 环境搭建过程（待 A 负责人执行后补充：是否遇到问题、如何解决）
- 特别说明镜像拉取的情况（待实际部署后补充）
- 强调 WSL2 + Docker Desktop 的环境配置

---

## 第 6 页：SockShop 页面验证

**标题**：SockShop 页面功能验证

**内容**：
- 首页、商品详情页、购物车页面截图
- 核心功能验证结果

> 【图：SockShop 首页 — `report/assets/phase1-sockshop-home-01.png`】
> 【图：商品详情页 — `report/assets/phase1-sockshop-detail-01.png`】
> 【图：购物车页面 — `report/assets/phase1-sockshop-cart-01.png`】

**讲解要点**：
- 待 A 负责人部署后验证：服务是否可正常访问
- 待验证：浏览、注册、加购、下单流程是否通过
- 为后续性能测试和故障注入提供正常的业务基线（计划中）

---

## 第 7 页：GDN 论文简介

**标题**：GDN 论文简介：图神经网络异常检测

**内容**：
- 论文基本信息（标题/作者/AAAI 2021）
- GDN 解决的核心问题
- 四大模块概览（各一句话）

```text
Sensor Embedding        → 为每个传感器学习嵌入向量
Graph Structure Learning → 自动学习传感器间的依赖图
Attention Forecasting   → 基于图注意力预测未来值
Deviation Scoring       → 异常分数 + 定位异常传感器
```

**讲解要点**：
- 为什么选这篇论文：它把多变量时间序列 + 图神经网络 + 异常检测结合得很好
- 为什么适合微服务场景：微服务之间有依赖关系（调用链），天然适合图建模
- 本项目为什么要复现：验证方法在实际系统数据上的可行性

---

## 第 8 页：GDN 与 Prometheus 指标映射

**标题**：GDN 概念到 Prometheus 指标的映射

**内容**：
- 核心映射表（5 行）

| GDN 概念 | 本项目对应 |
|----------|-----------|
| Sensor | 每个 {服务, 指标} 组合（~70 个） |
| Time Tick | Prometheus 15s 采样点 |
| Training Data | normal.csv（正常状态，80%） |
| Testing Data | fault.csv（故障状态） |
| Anomaly Label | labels.csv（0/1 标注） |

- 数据流简图

> 【图：数据流图 — Prometheus → CSV → 预处理 → GDN 输入】

**讲解要点**：
- 不是生搬硬套——Prometheus 的时间序列数据天然匹配 GDN 的输入格式
- 每个 Prometheus 指标就是一个"传感器"，抓取频率就是"采样率"
- 正常数据用于训练，故障数据用于测试，故障时间用于标注

---

## 第 9 页：Prometheus + Grafana 监控

**标题**：阶段二：Prometheus + Grafana 监控体系

**内容**：
- 部署方式（Helm：kube-prometheus-stack）
- Prometheus Targets 正常
- Grafana Dashboard 展示的指标清单

> 【图：Prometheus Targets — `report/assets/phase2-prometheus-targets-01.png`】
> 【图：Grafana Dashboard — `report/assets/phase2-grafana-dashboard-overview-01.png`】

**讲解要点**：
- Prometheus 抓取了哪些指标（CPU/内存/网络/Pod 重启/请求延迟等）
- Grafana Dashboard 的设计思路（概览 + 细节）
- 监控是故障注入的基础——你得先能看到"正常"长什么样

---

## 第 10 页：ChaosMesh 故障注入

**标题**：ChaosMesh 混沌工程故障注入

**内容**：
- ChaosMesh 部署方式（Helm）
- 故障注入实验矩阵（表格）

| 故障 | 目标服务 | 类型 | 预期影响 |
|------|---------|------|---------|
| F001 | orders | CPU Stress | CPU 飙升，下单变慢 |
| F002 | payment | Network Delay | 支付超时，下单失败 |
| F003 | catalogue | Pod Kill | 商品列表短暂不可用 |

- 每项故障的执行截图

> 【图：故障注入执行命令 — `report/assets/phase2-fault-apply-01.png`】

**讲解要点**：
- ChaosMesh 的故障类型丰富（StressChaos / NetworkChaos / PodChaos）
- 每项故障的设计理由：模拟真实生产环境中可能出现的故障
- 故障注入前必须确认 Pod Label 正确

---

## 第 11 页：故障前后指标变化

**标题**：故障注入下的指标变化分析

**内容**：
- 故障前后 Grafana 指标对比（CPU / 内存 / 网络 / 延迟）
- 2-3 组前后对比截图

> 【图：故障前 Grafana — `report/assets/phase2-fault-cpu-change-01.png`】
> 【图：故障中 Grafana — `report/assets/phase2-fault-cpu-change-01.png`】
> 【图：故障后恢复 Grafana — `report/assets/phase2-fault-network-change-01.png`】

**讲解要点**：
- 待 A 负责人完成故障注入后补充：故障注入后指标变化的实际观察结果
- 预期：不同故障类型影响不同的指标（CPU stress 应影响 CPU，network delay 应影响延迟和吞吐量）
- 这些指标变化就是 GDN 要学习的"异常模式"（设计阶段的分析）

---

## 第 12 页：JMeter 性能测试

**标题**：阶段三：JMeter 性能测试结果

**内容**：
- 测试方案（10/30/50 并发，各 5 分钟）
- 结果汇总表

| 并发 | 平均响应时间 | P95 | 吞吐量 | 错误率 |
|------|------------|-----|--------|--------|
| 10 | 【待补充】 | 【待补充】 | 【待补充】 | 【待补充】 |
| 30 | 【待补充】 | 【待补充】 | 【待补充】 | 【待补充】 |
| 50 | 【待补充】 | 【待补充】 | 【待补充】 | 【待补充】 |

- 性能趋势简要分析

> 【图：JMeter 聚合报告 — `report/assets/phase3-jmeter-50users-01.png`】

**讲解要点**：
- 随并发增加，响应时间和吞吐量的变化趋势
- 是否出现性能瓶颈（CPU/内存/数据库）
- JMeter 的另一个作用是给 SockShop 产生**稳定负载**，让故障注入的效果更明显

---

## 第 13 页：Selenium 功能测试

**标题**：Selenium 基础 UI 功能测试

**内容**：
- 测试流程：打开首页 → 浏览商品 → 返回首页
- 运行结果

> 【图：Selenium 运行终端 — `report/assets/phase3-selenium-run-01.png`】
> 【图：Selenium 截取首页 — `report/assets/phase3-selenium-home-01.png`】
> 【图：Selenium 截取商品页 — `report/assets/phase3-selenium-product-01.png`】

**讲解要点**：
- 待 B 负责人运行 Selenium 后补充：UI 功能在正常状态下的测试结果
- 后续可扩展：在故障注入下运行 Selenium，观察 UI 层面的异常表现
- 脚本使用环境变量配置 URL，灵活可复用（已设计）

---

## 第 14 页：GDN 复现数据准备

**标题**：GDN 异常检测复现——数据准备成果

**内容**：
- 数据导出流程
- 预处理后的文件列表

| 文件 | 用途 | 规模 |
|------|------|------|
| `train.csv` | 训练数据（正常） | 【待补充】行 × 【待补充】传感器 |
| `valid.csv` | 验证数据（正常） | 【待补充】行 |
| `test.csv` | 测试数据（故障） | 【待补充】行 |
| `labels.csv` | 异常标签（0/1） | 【待补充】行 |

- 后续复现计划

> 【图：data/processed 目录 — `report/assets/phase4-processed-dir-01.png`】
> 【图：labels.csv 内容 — `report/assets/phase4-labels-csv-01.png`】

**讲解要点**：
- GDN 数据格式和映射设计已完成（C 负责人文档工作）
- 待 B 负责人导出数据后：通过滑动窗口可将 CSV 转为 GDN 所需的 (w, N) 张量
- 阶段四完整训练和评估未实施（超出课程范围），但数据采集和预处理流程已设计
- 与原论文的差距（数据量、故障类型的差异）

---

## 第 15 页：总结与不足

**标题**：总结与后续计划

**内容**：

📄 **C 负责人文档工作（已完成）**：
- GDN 论文阅读笔记与方法总结
- Prometheus 指标到 GDN sensor 的映射设计
- 项目文档体系（README / AGENTS / 实验日志模板 / 截图清单 / 成员贡献 / 报告大纲 / PPT 大纲）
- 阶段一部署指南文档
- 数据格式与 GDN 复现流程设计

⏳ **A / B 负责人实验工作（待补充）**：
- SockShop 微服务部署与页面验证 → 待 A 负责人完成后补充
- Prometheus + Grafana 监控体系搭建 → 待 A 负责人完成后补充
- ChaosMesh 故障注入（≥2 类） → 待 A 负责人完成后补充
- 正常/故障数据采集与预处理（normal.csv / fault.csv / labels.csv） → 待 B 负责人完成后补充
- JMeter 性能测试（3 组并发） → 待 B 负责人完成后补充
- Selenium 基础 UI 测试 → 待 B 负责人完成后补充

⚠️ **不足与限制**：
- 数据量远小于原论文（小时级 vs 天级）
- 故障类型有限
- GDN 完整训练和评估未实施
- 未做故障注入下的 JMeter/Selenium 交叉测试

🔮 **后续方向**：
- 完整实现 GDN 模型并训练
- 对比多种异常检测方法
- 增加长时间运行和更多故障类型

**讲解要点**：
- 诚实面对当前进度——C 同学的文档框架已就绪，A/B 同学的实验执行待推进
- 强调设计的完整链路：部署→监控→故障→测试→数据的**完整工作流**
- 点出 C 负责人最大的贡献：GDN 论文阅读、数据映射和完整文档体系搭建
