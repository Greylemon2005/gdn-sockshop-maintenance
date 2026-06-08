# 成员贡献说明

> **说明**：本文件记录三位成员在项目中的具体贡献。各项工作默认标记为"待补充"，待实际完成后由各负责人更新完成情况。
> **更新日期**：2026-06-08

---

## A 同学：环境部署与故障注入负责人

### 负责模块

```text
Docker 环境配置
Minikube 集群管理
kubectl 操作
SockShop 微服务部署与验证
Prometheus 部署与配置
Grafana 部署与 Dashboard
ChaosMesh 部署与故障注入
故障注入 YAML 编写与执行
故障前后 Grafana 指标截图
```

### 具体工作清单

| # | 工作内容 | 交付物 | 完成情况 |
|---|---------|--------|---------|
| A1 | 安装/检查 Docker、Minikube、kubectl | 版本截图 | 待补充 |
| A2 | 启动 Minikube 集群（4 CPU / 8 GB） | `kubectl get nodes` 截图 | 待补充 |
| A3 | 部署 SockShop 14 个微服务 | `kubectl get pods -n sock-shop` 全部 Running 截图 | 待补充 |
| A4 | 验证 SockShop 页面可访问 | 首页/商品页/购物车截图 | 待补充 |
| A5 | 部署 Prometheus（kube-prometheus-stack） | Prometheus targets 截图 | 待补充 |
| A6 | 部署 Grafana 并配置数据源 | Grafana Dashboard 截图 | 待补充 |
| A7 | 创建 Grafana Dashboard（CPU/内存/网络/重启） | Dashboard JSON 或截图 | 待补充 |
| A8 | 部署 ChaosMesh | chaos-mesh namespace Pod 截图 | 待补充 |
| A9 | 确认 SockShop Pod labels | `--show-labels` 截图 | 待补充 |
| A10 | 编写并执行故障实验 1（orders CPU stress） | 故障 YAML + 执行截图 | 待补充 |
| A11 | 编写并执行故障实验 2（payment network delay） | 故障 YAML + 执行截图 | 待补充 |
| A12 | 故障前后 Grafana 指标变化截图 | CPU/内存/网络 对比截图 | 待补充 |
| A13 | 填写 `fault_injection_log.csv` | 故障起止时间记录 | 待补充 |
| A14 | 记录 `experiment_log.md` 中部署和故障操作 | 日志条目 | 待补充 |

---

## B 同学：测试与数据导出负责人

### 负责模块

```text
JMeter 测试计划设计与执行
Selenium 基础功能测试脚本
Prometheus API 数据导出（normal.csv / fault.csv）
数据预处理（build_dataset.py）
labels.csv 生成
test/jmeter/ 和 test/selenium/ 目录文件编写
数据导出脚本调试
```

### 具体工作清单

| # | 工作内容 | 交付物 | 完成情况 |
|---|---------|--------|---------|
| B1 | 编写 JMeter 测试计划（.jmx） | `test/jmeter/sockshop_basic_load_test.jmx` | 待补充 |
| B2 | 执行 10 用户并发测试（5 min） | JMeter 聚合报告截图 | 待补充 |
| B3 | 执行 30 用户并发测试（5 min） | JMeter 聚合报告截图 | 待补充 |
| B4 | 执行 50 用户并发测试（5 min） | JMeter 聚合报告截图 | 待补充 |
| B5 | 填写 `test/jmeter/result_template.csv` | CSV 中填入实测数据 | 待补充 |
| B6 | 编写 Selenium 基础脚本 | `test/selenium/test_sockshop_basic_flow.py` | 待补充 |
| B7 | 安装 Selenium 依赖 | `test/selenium/requirements.txt` | 待补充 |
| B8 | 运行 Selenium 脚本并调试 | 终端运行截图 + 自动截图 | 待补充 |
| B9 | 运行 `export_prometheus_metrics.py` | `data/raw/normal.csv` | 待补充 |
| B10 | 运行 `export_prometheus_metrics.py` | `data/raw/fault.csv` | 待补充 |
| B11 | 运行 `build_dataset.py` | `data/processed/` 下全部 6 个文件 | 待补充 |
| B12 | 验证 `labels.csv` 标注正确性 | labels.csv 部分内容截图 | 待补充 |
| B13 | 记录 `experiment_log.md` 中测试和数据导出操作 | 日志条目 | 待补充 |

---

## C 同学：GDN 论文阅读、文档、报告负责人

### 负责模块

```text
GDN 论文阅读与方法总结
Prometheus 指标到 GDN sensor 的映射设计
项目文档体系搭建
实验日志整理与维护
截图清单跟踪
报告初稿（report_outline.md）
PPT 初稿（ppt_outline.md）
GitHub README
成员贡献文档
阶段一部署指南协作
```

### 具体工作清单

| # | 工作内容 | 交付物 | 完成情况 |
|---|---------|--------|---------|
| C1 | 创建项目目录结构（19 个目录） | 仓库目录 | ✅ 已完成 |
| C2 | 编写 `README.md` | 项目说明文件 | ✅ 已完成 |
| C3 | 编写 `AGENTS.md` | AI 助手行为约束 | ✅ 已完成 |
| C4 | 编写 `docs/experiment_log.md` 模板 | 实验日志框架 | ✅ 已完成 |
| C5 | 编写 `docs/paper_notes.md` 初稿 | GDN 论文阅读笔记 | ✅ 已完成 |
| C6 | 协作编写 `docs/stage1_deployment.md` | 阶段一部署指南 | ✅ 已完成 |
| C7 | 编写 `docs/gdn_prometheus_mapping.md` | GDN-Prometheus 映射文档 | ✅ 已完成（本次） |
| C8 | 编写 `docs/report_assets_checklist.md` | 截图清单（43 项） | ✅ 已完成（本次） |
| C9 | 编写 `docs/member_contribution.md` | 成员贡献说明 | ✅ 已完成（本次） |
| C10 | 编写 `report/report_outline.md` | 最终报告大纲 | ✅ 已完成（本次） |
| C11 | 编写 `report/ppt_outline.md` | PPT 大纲（15 页） | ✅ 已完成（本次） |
| C12 | 完善 `docs/paper_notes.md`（新增实验设置/评估指标/差异/复现说明） | 增强版论文笔记 | ✅ 已完成（本次） |
| C13 | 根据实验进展更新所有文档 | 持续维护 | 待补充（跟踪中） |
| C14 | 整理最终 PDF 报告 | `report/` 目录下最终报告 | 待补充 |
| C15 | 整理最终 PPT | `report/` 目录下最终 PPT | 待补充 |
| C16 | 持续更新 `docs/experiment_log.md` | 实验日志条目 | 待补充（跟踪中） |
| C17 | 检查仓库完整性（截图/文件/日志） | 验收清单 | 待补充 |

---

## 协作事项

| # | 内容 | 负责人 | 完成情况 |
|---|------|--------|---------|
| X1 | 每天实验后更新 `experiment_log.md` | A / B / C 各自 | 待补充 |
| X2 | 截图文件放入 `report/assets/` | A / B 各自 | 待补充 |
| X3 | 报错信息同步给 C 更新文档 | A / B → C | 待补充 |
| X4 | 最终验收：检查所有截图和日志完整性 | C | 待补充 |

---

## 注意事项

1. 各负责人在完成每项工作后，立即在 `docs/experiment_log.md` 中记录操作，并将本文件中的"完成情况"从"待补充"更新为"✅ 已完成"。
2. C 同学负责每晚检查本文件和实验日志，确保所有工作都有对应记录。
3. 任何成员遇到问题时，应立即在实验日志中记录，并将错误信息提供给 Codex 分析。
