# AI 使用记录（E13 段）

工具/模型/日期：DeepSeek Harness 编码代理（deepseek 系列模型，编辑器内运行），2026-12-04；
配合本人确认方向与核对报告数字。E8–E12 的历史记录见 `docs/students/241250106/e8-e10/AI_USAGE.md`，
E11-E12 报告见 `docs/students/241250106/e11-e12/个人报告.md`。

## 本次输入上下文与问题

输入是 `E13-E14_组员操作手册_20261203.md`（本轮只覆盖 E13 个人份）、仓库内
`docs/e13e14/{README.md,b03-projects-record.md,交叉测试记录-A03草稿.md}`、
`.github/workflows/e13e14.yml`、`labs/e13e14/scan_runtime_logs.py`、`scripts/secret_scan.py`、
`labs/e11e12/{pipeline.py,prepare.py}`、`run_e11e12.py`，以及服务器上
`/root/devops-materials/b03-projects/to-a03/H1-jsmn/`（bundle + 请求 + 候选 Dockerfile + UPSTREAM.md）。
要解决三个问题：（1）按手册 §2—§7 完成本人认领项目 H1-jsmn 的 C1/C7/C6 差异化实操痕迹；
（2）把四样标识、两对任务、两码与 20 处误报复核写进三件套，且不得为消红改上游源码、不得抄组长编号；
（3）在服务器到 github.com 通道再次失效的当天完成分支/PR/五门禁/合并与 tar 归档。

## 模型建议与采纳情况

- **采纳**：把 §2→§7 拆成"探测环境 → 快进 main → 落盘材料 → C1 → C7 → C6 → 三件套 → PR → tar"
  一串本地 `.sh` 经 SSH 标准输入送入远端 `bash -s`，每步打印退出码与 PASS 标志；多行远程命令
  一律走脚本文件，不用 `--script` 拼字符串（PowerShell 会吃掉引号与本行分隔）。
- **采纳**：C6 先读扫描器源码再措辞——扫描器只对"关键词名 + `=` + 12 字符以上无分隔符右值"
  报 `secret assignment`，因此报告里探针只写掩码 `sk-d***`，`e13-c6-jsmn-review.md` 里描述
  命中行时也不逐字粘贴该行（写成"变量名恰为 `token`，其后紧跟 `=`"），保证归档文件自身复扫 0 命中。
- **采纳**：C7 断言不止看 status，还逐个重算 97 个 artifact 的 sha256 并核对 URI 前缀；
  失败任务单独核对 `stages=[]` 与"产物前缀是它自己的 job_id"，证明没有跨任务污染。
- **采纳**：额外做一次"输出核对"（用 B03 候选 Dockerfile 单独构建 target 镜像并跑 `./app`），
  因为教学镜像里没有 gcc，`RC=127` 会被误读成"项目跑不起来"；核对结果为 `1`，与
  `expected_output` 一致，写进 §2 末并只留日志、不入仓。
- **采纳**：报告按"外层源码 SHA / 项目内部 base-target / 上游钉定提交"三层表格分开写，
  并单独解释 H1 为什么没有 093 那条 RD（`unused.h` 不在 `declared` 里）。
- **拒绝**：因 20 处命中就去改 `jsmn.h` 或加白名单——手册 §5 明确"已知误报，不要改源码消红"，
  改上游文件还会让 `jsmn.h` 哈希偏离 B03 声明，等于毁掉交叉可比性。
- **拒绝**：把 `data/e13-upstream-student/` 或 `work/` 纳入提交；两者都在 `.gitignore`，
  PR 只应有三件套。
- **拒绝**：用 `--admin` 绕过 strict；main 前进就 `git merge main` 重推等重跑。
- **修正**：`git fetch` 再次超时（`git ls-remote` 无响应、`api.github.com` 正常），按钮不在
  GitHub 侧而在链路侧——按实测 IP 逐个 `curl --resolve` 探测后，把 `/etc/hosts` 从失效的
  `140.82.112.3` 改钉到 `20.205.243.166`，git 通道立刻恢复；没有改用 `gh api` 造提交来绕过。

## 人工参与

本人提供手册与"按手册完成 E13 个人份"的委托，并确认：认领项目为 H1-jsmn（学号分配）、
20 处命中按"已知误报"照实记录而不改源码、报告里"校区"一栏继续留空待补、不改
`labs/e13e14` 与 `labs/e11e12` 下任何代码。服务器命令、三次实验（C1/C7/C6）、三件套起草、
分支/提交/PR、五门禁等待与合并、tar 与 sha256 均由 AI 在本人 clone 内执行；
AI 未代发任何群消息，§9 完成报告只生成文本交本人发送。

## 实际验证命令/输入/结果

- `git clone …/H1-jsmn.bundle data/e13-upstream-student/H1-jsmn/repo` → 两条内部提交
  `66a6daf`（C0）/`948a1d3`（C1）；`git cat-file -p <base>:jsmn.h | sha256sum` =
  `c04533e9…`，与 `UPSTREAM.md` 声明一致。
- C1：`python3 run_e11e12.py run --request …/request-e11a.json --out work/e13-b03-H1-jsmn-01`
  → `EXIT=0`、`SUCCEEDED`、`job-3214769334a84323a8b44c15bb8f8e31`、
  `trace-03a16869073f466aa3cdb45ab9a5bc44`、`added=[['MISSING','helper.o','extra.h']]`、97 产物。
- C7：坏 base 请求 → 退出码 1、`FAILED`、`job-b4a9a445…`；原请求 → 退出码 0、`SUCCEEDED`、
  `job-2390d644…`；`C7_ISOLATION=PASS artifacts= 97`。
- C6：`HIT_CODE=1`（hits=2）/`CLEAN_CODE=0`（hits=0）；目录扫描 20/0/20 处（exit 1/0/1），
  `work/e13-c6` 整目录复扫 `hits=0 EXIT=0`；`scripts/secret_scan.py . --history` → 未发现问题
  （文件 416 个，含 Git 历史）。
- 输出核对：`docker build -f data/e13-upstream-student/H1-jsmn/candidate.Dockerfile` → 退出码 0，
  `docker run` 输出 `1`。
- CI 侧（提交后自动）：五门禁的 run 号与结论、PR 号、合并结果统一写进 §9 完成报告（个人报告
  只记录实验事实）；门禁产物按需下载到 `work/ci-e13e14/`。
