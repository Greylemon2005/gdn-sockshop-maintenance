# 最终报告截图清单

> **用途**：跟踪最终 PDF 报告和 PPT 中所需的所有截图证据。每项截图在完成后将状态从"待补充"改为"已完成"。
> **维护人**：C 同学
> **更新日期**：2026-06-08

---

## 截图汇总表

### 阶段一：环境搭建与 SockShop 部署

| # | 负责人 | 截图说明 | 推荐文件名 | 当前状态 | 备注 |
|---|--------|----------|-----------|----------|------|
| 1 | A | Docker 版本输出 | `phase1-docker-version-01.png` | 待补充 | `docker version` 命令输出 |
| 2 | A | Minikube 版本输出 | `phase1-minikube-version-01.png` | 待补充 | `minikube version` 命令输出 |
| 3 | A | kubectl 版本输出 | `phase1-kubectl-version-01.png` | 待补充 | `kubectl version --client` 命令输出 |
| 4 | A | 完整环境信息汇总 | `phase1-environment-info-01.png` | 待补充 | uname + 所有工具版本的一键收集脚本输出 |
| 5 | A | Minikube 启动成功输出 | `phase1-minikube-start-01.png` | 待补充 | `minikube start` 完整终端输出 |
| 6 | A | 集群状态三连确认 | `phase1-cluster-ready-01.png` | 待补充 | `minikube status` + `kubectl cluster-info` + `kubectl get nodes` 输出 |
| 7 | A | sock-shop namespace 创建 | `phase1-namespace-01.png` | 待补充 | `kubectl create namespace sock-shop` + `kubectl get namespaces` 输出 |
| 8 | A | SockShop YAML apply 输出 | `phase1-apply-sockshop-01.png` | 待补充 | `kubectl apply -f complete-demo.yaml` 的输出 |
| 9 | A | 14 个 Pod 全部 Running | `phase1-pods-status-01.png` | 待补充 | `kubectl get pods -n sock-shop` 完整输出 |
| 10 | A | Service 列表 | `phase1-services-01.png` | 待补充 | `kubectl get services -n sock-shop` 输出 |
| 11 | A | 前端暴露命令输出 | `phase1-frontend-expose-01.png` | 待补充 | `minikube service front-end -n sock-shop` 或端口转发输出 |
| 12 | A | SockShop 首页 | `phase1-sockshop-home-01.png` | 待补充 | 浏览器中完整的 SockShop 主页截图 |
| 13 | A | SockShop 商品详情页 | `phase1-sockshop-detail-01.png` | 待补充 | 点击商品后进入的详情页 |
| 14 | A | SockShop 购物车页面 | `phase1-sockshop-cart-01.png` | 待补充 | 加入商品后的购物车页面 |

### 阶段二：监控部署与故障注入

| # | 负责人 | 截图说明 | 推荐文件名 | 当前状态 | 备注 |
|---|--------|----------|-----------|----------|------|
| 15 | A | Prometheus Pod Running | `phase2-prometheus-pods-01.png` | 待补充 | `kubectl get pods -n monitoring` 输出（含 Prometheus Pod） |
| 16 | A | Prometheus Targets 页面 | `phase2-prometheus-targets-01.png` | 待补充 | Prometheus UI → Status → Targets 截图 |
| 17 | A | Grafana Pod Running | `phase2-grafana-pods-01.png` | 待补充 | `kubectl get pods -n monitoring` 输出（含 Grafana Pod） |
| 18 | A | Grafana 数据源配置 | `phase2-grafana-datasource-01.png` | 待补充 | Grafana 中 Prometheus 数据源已配置的截图 |
| 19 | A | Grafana Dashboard（概览） | `phase2-grafana-dashboard-overview-01.png` | 待补充 | 包含 CPU/内存/网络/重启次数的概览面板 |
| 20 | A | Grafana Dashboard（细节） | `phase2-grafana-dashboard-detail-01.png` | 待补充 | 单个服务指标面板放大截图 |
| 21 | A | ChaosMesh Pod Running | `phase2-chaosmesh-pods-01.png` | 待补充 | `kubectl get pods -n chaos-mesh` 输出 |
| 22 | A | SockShop Pod Labels | `phase2-sockshop-labels-01.png` | 待补充 | `kubectl get pods -n sock-shop --show-labels` 输出 |
| 23 | A | 故障注入 YAML 内容 | `phase2-fault-yaml-01.png` | 待补充 | 任一故障注入 YAML 文件内容截图（如 orders-cpu-stress.yaml） |
| 24 | A | 故障注入执行命令 | `phase2-fault-apply-01.png` | 待补充 | `kubectl apply -f deploy/chaosmesh/xxx.yaml` 输出 |
| 25 | A | 故障注入状态查看 | `phase2-fault-status-01.png` | 待补充 | `kubectl get stresschaos -n sock-shop` 或类似命令输出 |
| 26 | A | 故障前后 Grafana 指标变化（CPU） | `phase2-fault-cpu-change-01.png` | 待补充 | Grafana 中 CPU 指标在故障前后的对比（时间轴拉长） |
| 27 | A | 故障前后 Grafana 指标变化（内存） | `phase2-fault-memory-change-01.png` | 待补充 | Grafana 中内存指标在故障前后的对比 |
| 28 | A | 故障前后 Grafana 指标变化（网络） | `phase2-fault-network-change-01.png` | 待补充 | Grafana 中网络指标在故障前后的对比 |

### 阶段三：JMeter 性能测试与 Selenium 功能测试

| # | 负责人 | 截图说明 | 推荐文件名 | 当前状态 | 备注 |
|---|--------|----------|-----------|----------|------|
| 29 | B | JMeter 测试计划概览 | `phase3-jmeter-plan-01.png` | 待补充 | JMeter GUI 中 Thread Group 和 Sampler 全景 |
| 30 | B | JMeter 10 用户聚合报告 | `phase3-jmeter-10users-01.png` | 待补充 | 10 并发用户的 Aggregate Report |
| 31 | B | JMeter 30 用户聚合报告 | `phase3-jmeter-30users-01.png` | 待补充 | 30 并发用户的 Aggregate Report |
| 32 | B | JMeter 50 用户聚合报告 | `phase3-jmeter-50users-01.png` | 待补充 | 50 并发用户的 Aggregate Report |
| 33 | B | Selenium 脚本代码 | `phase3-selenium-script-01.png` | 待补充 | `test_sockshop_basic_flow.py` 代码截图 |
| 34 | B | Selenium 运行终端输出 | `phase3-selenium-run-01.png` | 待补充 | `python test_sockshop_basic_flow.py` 的终端输出 |
| 35 | B | Selenium 首页截图 | `phase3-selenium-home-01.png` | 待补充 | Selenium 自动截取保存的首页截图 |
| 36 | B | Selenium 商品页截图 | `phase3-selenium-product-01.png` | 待补充 | Selenium 自动截取保存的商品详情页截图 |

### 数据导出与 GDN 准备

| # | 负责人 | 截图说明 | 推荐文件名 | 当前状态 | 备注 |
|---|--------|----------|-----------|----------|------|
| 37 | B | normal.csv 文件内容 | `phase4-normal-csv-01.png` | 待补充 | `head -20 data/raw/normal.csv` 输出 |
| 38 | B | fault.csv 文件内容 | `phase4-fault-csv-01.png` | 待补充 | `head -20 data/raw/fault.csv` 输出 |
| 39 | B | labels.csv 文件内容 | `phase4-labels-csv-01.png` | 待补充 | `cat data/processed/labels.csv` 部分输出，可见 0/1 标注 |
| 40 | B | fault_injection_log.csv 内容 | `phase4-fault-log-01.png` | 待补充 | `cat data/fault_records/fault_injection_log.csv` 输出 |
| 41 | B | data/processed 目录文件列表 | `phase4-processed-dir-01.png` | 待补充 | `ls -la data/processed/` 输出，显示所有输出文件 |
| 42 | B | 导出脚本运行命令 | `phase4-export-cmd-01.png` | 待补充 | `python export_prometheus_metrics.py ...` 命令及输出 |
| 43 | B | 预处理脚本运行命令 | `phase4-preprocess-cmd-01.png` | 待补充 | `python build_dataset.py ...` 命令及输出 |

---

## 截图统计

| 阶段 | 必需截图数 | 已完成 | 待补充 |
|------|-----------|--------|--------|
| 阶段一 | 14 | 0 | 14 |
| 阶段二 | 14 | 0 | 14 |
| 阶段三 | 8 | 0 | 8 |
| 数据导出 | 7 | 0 | 7 |
| **合计** | **43** | **0** | **43** |

---

## 截图文件命名规范

```
阶段号-描述-序号.png
```

- **阶段号**：`phase1` / `phase2` / `phase3` / `phase4`
- **描述**：英文小写，单词用 `-` 连接（如 `sockshop-home`）
- **序号**：两位数字，从 `01` 开始

**示例**：
- `phase1-sockshop-home-01.png`  → 阶段一的 SockShop 首页截图
- `phase2-grafana-dashboard-overview-01.png` → 阶段二的 Grafana Dashboard 概览
- `phase3-jmeter-10users-01.png` → 阶段三的 10 用户 JMeter 报告

---

## 注意事项

1. 所有截图统一存放在 `report/assets/` 目录下。
2. 每张截图完成后，负责人应将文件名填写到 `docs/experiment_log.md` 对应操作的"截图文件名"列中。
3. C 同学负责定期更新本文件的"当前状态"列。
4. 最终报告中引用截图时，使用相对于 `report/assets/` 的路径（仅文件名）。
