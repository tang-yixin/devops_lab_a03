# E13–E14：A/B 交叉测试与质量门禁 · 集成候选发布（阶段总结）

> 阶段：2026-12-03 ~ 12-05。状态：**全部完成，`v0.9-rc` 已发布**。
> 配对组：B03（EChecker 的 A 轨道对 DRAFT/MDFixer 的 B 轨道，E12 起跨组协作）。

## 做了什么

- **E13 交叉测试与质量门禁**：与 B03 互换了有完整 SHA 的真实项目输入（我方 Minicalc
  base=e3a1eda…→target=f443489d…；对方 jsmn/inih/tiny-AES-c 三个教师适配副本），在
  C1–C8 八个场景上互测（正常链路/旧报告/哈希篡改/超时/坏补丁回滚/假 Key/失败隔离/幂等冲突），
  外加教师隐藏测试（实际未发放，如实记录）。门禁结论：**通过**（双方互认，消费链闭环核验）。
- **E14 集成候选发布**：在教学包四容器 Compose（DRAFT/BuildChecker/EChecker/MDFixer 四个
  HTTP 服务，127.0.0.1:18081–18084）上，组长+三名组员各用本人镜像跑固定样例与配对项目
  五阶段全链、受控超时故障注入与恢复、日志敏感值扫描；与 B03 互核 16 轮运行与全部产物哈希后，
  双方各自发布 `v0.9-rc`。

## 本目录文件索引

| 文件 | 内容 |
|---|---|
| [交叉测试记录-A03.md](交叉测试记录-A03.md) | 老师模板定稿：C1–C8 双方结论、门禁判定=通过、组员附记 |
| [候选发布说明-A03.md](候选发布说明-A03.md) | v0.9-rc 发布说明（双方 SHA/镜像/CI/互核/已知问题/复现回退） |
| [b03-projects-record.md](b03-projects-record.md) | B03 三项目来源、固定 SHA、上游钉定、使用限制 |
| real-request-e11a.json / real-candidate.Dockerfile / real-dataset.json | 我方交换输入（Minicalc） |

## 代码与入口

- `labs/e13e14/`：老师 E13-E14 实验包导入（PR #41，字节与分发包一致）+ CI 专用
  `compose.ci.yaml`（GitHub runner 属主与容器 root 不一致时的 git safe.directory 豁免，
  PR #41 修复）。`handoff_a_to_b.py` 做 A→B 报告交接信封；`scan_runtime_logs.py` 补足
  旧扫描器不扫 work/ 的缺口。
- 统一编排：`python3 labs/e13e14/orchestrate.py --request <json> --out work/<目录>`
  （先 `E14_ROOT=$PWD E14_IMAGE=course-e11e12:<学号> docker compose -f labs/e13e14/compose.yaml -p e14-<学号> up -d`）。
- main 必需检查自此为五门禁：e7-a-quality-gate / e8e10-quality-gate / e11e12-integration /
  contracts / four-services（后者来自 `.github/workflows/e13e14.yml`）。

## 关键结果与证据入口

- **v0.9-rc**：标签钉 `bd488dd6bc1fd6905c2519a91f855f1396eacb4b`（E13 门禁记录定稿点，
  PR #46 合并后 main 终态），发布后不移动；[Release 页](https://github.com/tang-yixin/devops_lab_a03/releases/tag/v0.9-rc)。
  B03 侧同日发布（ea352c8f…），双方 Release Notes 互列。
- **补丁字节互证**：双方对同一 jsmn fixture（66a6dafc→948a1d30）在各自服务器独立跑四服务，
  candidate.patch SHA-256 均为 `8598e9b5…`（我方 job-94aadfd0…，B03 job-62590456…）。
- **A→B 报告交接闭环**：B03 消费我方预备报告（job-ab4b6f63…）的 source_report 哈希
  `b597b51d…` 与我方 incremental-check 产物逐字节一致；其修复重检（job-dcb7aca2…，
  补丁 2255dd7b…）通过。
- **交接归档**（GitHub Release，双方自取互核）：[e13-exchange-01](https://github.com/tang-yixin/devops_lab_a03/releases/tag/e13-exchange-01)
  （预备报告+Minicalc bundle）、[e13-exchange-02](https://github.com/tang-yixin/devops_lab_a03/releases/tag/e13-exchange-02)
  （三项目检测结果+C7/C8）、[e14-exchange-01](https://github.com/tang-yixin/devops_lab_a03/releases/tag/e14-exchange-01)
  （四服务 lead+三人归档，16 轮）。B03 侧证据包（E13/E14 各一份）均经我方逐项核验。
- **运行证据**：服务器各 clone `work/` 下（组长官方份见执行记录；四人 e13/e14 各目录齐全）；
  每人证据 tar 在 `/root/devops-submissions/<学号>/`。

## 已知问题（均非阻断，详见候选发布说明）

1. jsmn.h 在扫描器 token 赋值启发式下命中（上游 C 源码变量名误报，哈希与 B03 声明逐字节一致，复核件在 E13 归档）。
2. Minicalc（src/+include/ 布局）超出四服务一键入口的教学形状校验，记 UNSUPPORTED_PROJECT；其五阶段由 run_e11e12.py E2E 路径覆盖，四服务配对项目由 B03 fixture 覆盖；入口 profile 扩展列为后续项。
3. 组员报告两处记录性事项：093 的 E14 compose-sample trace 笔误（服务器实证为准）；106 的 E14 固定样例为自行 prepare 生成（结构核验通过，已如实记录）。

## 分工

| 成员 | 内容 |
|---|---|
| 组长 241250061 | 版本定稿与交换（A→B / B→A）、官方 C1×3+C7+C8+C6、实验包导入 PR #41 与五门禁接入、交叉测试记录与候选发布说明定稿（PR #42/#46/#47）、v0.9-rc 打标发布 |
| 241250093 | 个人份：H2-inih 检测+C7+C6（E13，PR #43）；候选提交上 E2E 双轮+四服务双轮+故障注入（E14，PR #48） |
| 241250106 | 同上，认领 H1-jsmn（PR #45 / #49；jsmn 误报口径复核实证） |
| 241250107 | 同上，认领 H3-tiny-AES-c（PR #44 / #50；含 E13 C6 哈希件补办） |
