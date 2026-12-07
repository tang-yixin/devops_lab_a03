# DevOps 实验 A 组仓库

本仓库是 DevOps 教学实验 **A 组**（A03）的成果仓库。E1—E4 成果按轮次目录
归档；自 E5 起，仓库根目录是 A 轨道（BuildChecker）E5—E7 云主机实验的
工作区：全组共用 main 上的课程参考实现，个人工作在 `student/<学号>/e5-e7`
分支上进行，通过 PR 合并回 main。
E8—E10 为论文2复现（EChecker，ISSTA 2024，增量构建依赖检查），教学代码在
`labs/e8e10/`（lab.py + test_profile.py + environment/），统一入口 `run_lab.py`，
个人工作在 `student/<学号>/e8-e10` 分支，报告在 `docs/students/<学号>/e8-e10/`。
E11—E12 为轨道内集成与五阶段全链路（DRAFT→BuildChecker→EChecker→MDFixer→重新检测），
教学代码在 `labs/e11e12/`（pipeline.py + test_contract.py），统一入口 `run_e11e12.py`，
个人工作在 `student/<学号>/e11-e12-integration` 分支，报告在 `docs/students/<学号>/e11-e12/`；
真实项目接入（Minicalc profile 机制）、任务 API 与 E12 跨组联调说明见 [docs/e10-e12/README.md](docs/e10-e12/README.md)。
E13—E14 为 A/B 交叉测试与质量门禁 + 集成候选发布：教学包在 `labs/e13e14/`（handoff_a_to_b.py、
scan_runtime_logs.py、service.py、orchestrate.py、compose.yaml、compose.ci.yaml），四容器四服务
（DRAFT/BuildChecker/EChecker/MDFixer）经 `docker compose` 起（仅绑 127.0.0.1:18081–18084），
统一编排入口 `python3 labs/e13e14/orchestrate.py`；个人工作在 `student/<学号>/e13e14` 分支，
报告在 `docs/students/<学号>/e13-e14/`。E13 交叉测试记录、B03 三项目溯源与 v0.9-rc 候选发布
说明见 [docs/e13e14/](docs/e13e14/)。

## E5—E7 工作区（仓库根目录）

- 可运行的教学参考实现（已含 E6/E7 代码），统一入口：`python3 scripts/course.py`
  （子命令 `doctor / build / e5 / e6 / gate`，镜像名 `course1027-buildchecker:<学号>`）。
- 操作手册见课程包 `DevOps_E4_E7_GitHub`（03_E5论文复现 / 04_E6核心实现 / 05_E7验证与CI）。
- `work/` 为个人运行证据，不提交（服务器上在各人克隆内；组长本地 `work/<学号>/`
  镜像四人证据，随整项目打包携带）；`course-support/` 内含 CI 配置与报告模板。
- E4 及更早阶段的 Makefile/Compose 命令属于旧阶段接口；E5 起优先使用 course.py，
  避免与 E4 镜像标签混用。
- `.github/workflows/e7-quality-gate.yml` 供 E7 GitHub Actions 使用。
- 阶段进度：**E5、E6、E7 全部完成**（E5 2026-10-31、E6 2026-11-02、E7 2026-11-09，四人均交付并合并；服务测试 24 项、判定测试 13 项）。**E8、E9、E10 完成**（E8/E9 2026-11-14/15，E10 2026-11-25~29 补做，四人均交付；E8-E10 测试 17 项、E10 后 26 项，详见 [docs/e8e10/README.md](docs/e8e10/README.md) 与 [docs/e10-e12/README.md](docs/e10-e12/README.md)）。**E11、E12 完成**（2026-11-26~30，四人均交付并合并；契约测试 18 项；含真实项目 Minicalc 接入与任务 API 全套验证；与 B03 的 E12 跨组联调 2026-11-30 完成，记录见 [docs/e10-e12/跨组联调记录.md](docs/e10-e12/跨组联调记录.md)）。**E13、E14 完成**（2026-12-03~05，四人均交付；与配对组 B03 的 C1–C8 交叉门禁双方互认通过，
四服务 16 轮联合验收互核，双方对同一 jsmn fixture 独立修复出字节一致的补丁 8598e9b5…；
`v0.9-rc` 已发布并钉在 bd488dd6bc1fd6905c2519a91f855f1396eacb4b，发布后不移动）。
main 门禁自 E11 起增加 e11e12-integration，自 E13 起再增 contracts 与 four-services（共五项）。
  main 自 E7 起受 e7-a-quality-gate 保护，自 E8 起同时受 e8e10-quality-gate 保护，自 E13 起共五门禁必需（另三门见上段），变更一律走 PR。
  阶段说明与事件记录见 [docs/e5/README.md](docs/e5/README.md)、[docs/e6/README.md](docs/e6/README.md)、[docs/e8e10/README.md](docs/e8e10/README.md)；
  个人成果在各 `docs/<学号>/` 与 `docs/students/<学号>/e8-e10/` 目录。

## 分支约定

| 分支 | 内容 | 状态 |
|---|---|---|
| `main` | 实验成果主线（课程参考实现 + 全员合并成果） | 默认分支 |
| `e2` `e3` `e4` | E2—E4 阶段成果分支（已完成） | 保留 |
| `e5-reference-import` | E5—E7 课程参考模板一次性导入 | 合并后保留 |
| `student/<学号>/e5-e7` | 每位成员的 E5—E7 个人分支 | 长期使用 |
| `teaching/e8-e10` | E8—E10 教学包一次性导入（PR #21） | 合并后保留 |
| `student/<学号>/e8-e10` | 每位成员的 E8—E10 个人分支 | 长期使用 |
| `teaching/e11-e12` | E11-E12 教学包一次性导入（PR #29） | 合并后保留 |
| `teaching/real-project` | 真实项目 profile 适配（PR #32） | 合并后保留 |
| `student/<学号>/e11-e12-integration` | 每位成员的 E11-E12 个人分支 | 长期使用 |
| `teaching/e13e14` | E13-E14 教学包一次性导入（PR #41） | 合并后保留 |
| `student/<学号>/e13e14` | 每位成员的 E13-E14 个人分支 | 长期使用 |

> E1—E4 各轮成果同时保留在 main 对应目录（`e2-a03/ e3-a03/ e4-a03/`），互不覆盖。

## 组队信息

| 字段 | 值 |
|---|---|
| A 组编号 | A03（配对 B03，鼓楼校区） |
| A 组联系人 | 唐一心（241250061） |
| B 组联系人 | 王宇晗（241250086） |
| A 组仓库 | https://github.com/tang-yixin/devops_lab_a03.git |
| B 组仓库 | https://github.com/Wangyuhan29/b-group-project.git |
| 目标项目 | https://github.com/hardtosleep/Minicalc-DevOps-Test.git |

成员分工详见 `e2-a03/docs/TEAM.md`（成员跨轮次不变，各轮次具体贡献见对应目录的
`docs/CONTRIBUTIONS.md`）。
