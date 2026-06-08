# SockShop 微服务系统 — 软件测试与维护大作业

## 项目目标

本项目以 [SockShop](https://microservices-demo.github.io/) 微服务 Demo 系统为被测对象，结合 **Prometheus + Grafana** 监控体系与 **ChaosMesh** 混沌工程工具，完成故障注入、性能测试、功能测试，并尝试复现 **GDN (Graph Deviation Network)** 异常检测论文的核心思路，最终形成完整的软件测试与维护实验报告。

## 技术路线

| 层次 | 工具/技术 | 用途 |
|------|-----------|------|
| 平台 | Minikube / Docker Desktop (K8s) | 本地 Kubernetes 集群 |
| 被测系统 | SockShop (v1) | 微服务 Demo 应用 |
| 监控 | Prometheus + Grafana | 指标采集与可视化 |
| 混沌工程 | ChaosMesh | 故障注入（网络延迟、Pod 删除、CPU 压力等） |
| 性能测试 | JMeter | 吞吐量与响应时间基准测试 |
| 功能测试 | Selenium | Web UI 自动化回归测试 |
| 异常检测（拓展） | GDN 思路复现 | 基于图神经网络的微服务异常检测 |

## 阶段任务

### 阶段一：环境搭建与论文阅读
- [ ] 在 Minikube 上部署 SockShop 微服务系统
- [ ] 验证所有服务正常运行，可通过浏览器访问
- [ ] 阅读 GDN 论文，完成论文笔记（见 `docs/paper_notes.md`）
- [ ] 绘制系统架构图与数据流图

### 阶段二：监控部署与故障注入
- [ ] 部署 Prometheus（含 SockShop 各服务的 ServiceMonitor）
- [ ] 部署 Grafana，导入 SockShop Dashboard
- [ ] 部署 ChaosMesh
- [ ] 采集正常状态下的指标数据（CPU、内存、网络、请求延迟等）
- [ ] 设计并执行故障实验（网络分区、Pod 故障、资源压力）
- [ ] 采集故障状态下的指标数据并标注故障类型

### 阶段三：性能测试与功能测试
- [ ] 编写 JMeter 测试计划，对 SockShop 核心接口进行压测
- [ ] 记录正常与故障场景下的性能变化
- [ ] 编写 Selenium 脚本，覆盖 SockShop 核心用户流程（浏览、加购、下单）
- [ ] 验证故障注入下的功能可用性

### 阶段四（拓展）：GDN 异常检测复现
- [ ] 将 Prometheus 指标按拓扑结构构建图数据
- [ ] 实现 Sensor Embedding + Graph Structure Learning
- [ ] 实现 Graph Attention-Based Forecasting
- [ ] 实现 Graph Deviation Scoring 异常评分
- [ ] 对比 GDN 与传统阈值法的检测效果

## 仓库结构

```
gdn-sockshop-maintenance/
├── README.md                 # 项目说明（本文件）
├── AGENTS.md                 # AI 助手行为约束
├── deploy/                   # 部署配置文件
│   ├── sockshop/             # SockShop 微服务部署
│   ├── prometheus/           # Prometheus 配置与抓取规则
│   ├── grafana/              # Grafana Dashboard JSON
│   └── chaosmesh/            # ChaosMesh 故障实验 YAML
├── test/                     # 测试脚本
│   ├── jmeter/               # JMeter 测试计划 (.jmx)
│   └── selenium/             # Selenium 功能测试脚本
├── data/                     # 实验数据
│   ├── raw/                  # 原始 Prometheus 指标导出
│   ├── processed/            # 预处理后的特征数据
│   └── fault_records/        # 故障注入记录与标注
├── scripts/                  # 辅助脚本
│   ├── prometheus/           # Prometheus API 数据导出脚本
│   ├── preprocess/           # 数据预处理脚本
│   └── visualization/        # 可视化脚本
├── docs/                     # 文档
│   ├── experiment_log.md     # 实验操作日志
│   └── paper_notes.md        # GDN 论文阅读笔记
└── report/                   # 实验报告
    └── assets/               # 截图与图表
```

## 运行环境

| 组件 | 版本/要求 |
|------|-----------|
| 操作系统 | Windows 11 + WSL2 (Ubuntu) |
| Kubernetes | Minikube v1.34+ |
| Docker | Docker Desktop 26+ |
| Helm | v3.16+ |
| kubectl | v1.31+ |
| JMeter | 5.6+ |
| Python | 3.11+ (含 Selenium、numpy、pandas) |
| Chrome/Chromedriver | 最新稳定版 |

## 成员分工（占位，请按实际情况修改）

| 姓名 | 角色 | 负责内容 |
|------|------|----------|
| [成员1] | 组长 | 阶段一：环境搭建与 SockShop 部署 |
| [成员2] | 组员 | 阶段二：Prometheus + Grafana + ChaosMesh |
| [成员3] | 组员 | 阶段三：JMeter 性能测试 + Selenium 功能测试 |
| [成员4] | 组员 | 阶段四（拓展）：GDN 数据处理与复现 |

## 注意事项

- 所有截图统一保存在 `report/assets/` 目录下，以"阶段号-描述-序号.png"格式命名。
- 所有实验操作必须记录到 `docs/experiment_log.md` 中。
- 所有脚本必须有中文注释说明用途。
- 禁止直接假设命令执行成功，必须以实际输出为准。
