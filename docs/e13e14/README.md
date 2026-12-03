# E13-E14 交换材料与版本记录

本目录是 A03 对 B03 交叉测试的**可追踪交换材料**（`data/` 在 .gitignore 中，故按老师
要求将来源、请求与提交 SHA 入仓登记）。

## 交换项目与版本（2026-12-03 定稿，待 B03 书面确认）

- 项目：Minicalc（本组维护的真实 C/Make 项目）
- 仓库：https://github.com/hardtosleep/Minicalc-DevOps-Test（私有；同轮提供 git bundle 归档）
- base = c0 = `e3a1eda0965e545d96467d275bccaf78c890fcac`（3 MISSING + 1 REDUNDANT 基线）
- target = `f443489d753d1e139e239f988a7f1cb1ee88bb56`（c1 + 课程接入提交，含 Dockerfile.broken）
- 备选参考：c1=`f863c2deff1bd95e56f1578b872ae6aa26e3bfc8`、c2=`e103bcb3726a3fd7253deb0d791ac74fac77cafe`
- 预期输出：`./minicalc "1+2*3"` → `7`；构建 `make all`；build_timeout=600s

## 本目录文件

| 文件 | 说明 |
|---|---|
| real-request-e11a.json | A 侧（BuildChecker/EChecker）请求全文；`/course/...` 路径按运行侧放置改写 |
| real-candidate.Dockerfile | 候选 Dockerfile（digest 钉底 + TUNA apt 源） |
| real-dataset.json | 数据集与故障说明（来源、故障矩阵、profile 要点） |

## C1 预备报告（口径确认后即作 A 侧当次报告）

- 运行目录 `work/e13-pre-real-01`（服务器 lead clone；`work/` 不入仓，归档另交）
- job_id=`job-ab4b6f63a4724e5d96afd0e691bfb19f`；trace_id=`trace-2a51f90bf1d1423b917374b6edc08208`
- full-check 与 incremental-check 均 SUCCEEDED；added=[MISSING parser.o include/config.h]
- 归档 `e13-pre-real-01.tar.gz` sha256=`985dbbbf49f7519df87aaeeadadfd1954b4f1afbea93093ea22d81911b96e9fb`
- incremental-report.json sha256=`4760adecba535e62d3700d44667de209607d6877f12dc14d1f80ef8ec951fdf7`

## 实验包导入说明

`labs/e13e14/` 与 `.github/workflows/e13e14.yml` 来自老师 `DevOps_E13_E14` 包
`03_实验包/`（2026-12-03 导入，字节与分发包一致）。`scan_runtime_logs.py` 补足旧
`secret_scan.py` 不扫 `work/` 的缺口；C6/C7 假 Key 与失败隔离预检证据在
`work/e13-c6/`、`work/e13-c7-failed/`、`work/e13-c7-success/`。
