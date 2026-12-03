# AI 使用记录（E13 段）

工具/模型/日期：WorkBuddy AI 助手（腾讯混元 Hy / Tencent Hunyuan Hy）/ 2026-12-03。
E8–E12 段见 `docs/students/241250093/e8-e10/AI_USAGE.md`。

## 本次输入上下文与问题

`E13-E14_组员操作手册_20261203.md`（本轮只覆盖 E13 个人份）、仓库 `docs/e13e14/b03-projects-record.md`
与 `docs/e13e14/README.md`、`.github/workflows/e13e14.yml`、`labs/e13e14/scan_runtime_logs.py`、
`scripts/secret_scan.py`、`/root/devops-materials/b03-projects/to-a03/H2-inih/` 交接件。
用户委托按手册完成 E13 个人份：认领 H2-inih，做 C1/C7/C6 差异化实操痕迹，写三件套、开 PR、
五门禁绿后自行合并、打证据 tar。学号 241250093 由组长按学号分配认领项目。

## 模型建议与采纳情况

- 按手册 §2→§7 拆成「探测环境 → 切 main 追平 → clone 材料 → C1 → C7 → C6 → 报告三件套 →
  PR/门禁/合并 → tar」，每步打印退出码与 PASS 标志，原始输出留在各自 `work/` 目录。**采纳**。
- 多行远程命令写成本地 `.sh` 经标准输入送入 SSH 会话；`remote_exec.py` 用 `" ".join()` 拼参数，
  直接传多行会把换行吞掉。**采纳**，全程零换行事故。
- 先读 `scripts/secret_scan.py` 与 `labs/e13e14/scan_runtime_logs.py` 的正则，再决定报告措辞：
  假 Key 只写掩码 `sk-d***`，绝不把完整探针字符串写进入仓文件，否则 `contracts` 门禁的
  `secret_scan.py . --history` 会把本次提交判红。**采纳**。
- 报告用「外层源码 SHA / 项目内部 base-target / 上游钉定提交」三层表格分开写，避免沿用 E10-E12
  习惯把两类 SHA 混用。**采纳**。
- C7 的隔离校验不只看 status，还逐个重算 97 个 artifact 的 sha256 并核对 URI 前缀。**采纳**。
- 生成文件统一 LF 行尾、CSV 由 `csv` 模块产出，避免 `git diff --check` 把中文报告判成整文件重写。**采纳**。

## 拒绝/修正的建议

- **拒绝**照抄组长官方交叉测试记录里的 job_id/trace_id：手册明确各跑各的，本人报告只填
  `work/e13-*` 里实测的三个 job/trace 对。
- **拒绝**把 `data/e13-upstream-student/` 或 `work/` 加进提交：两者都在 `.gitignore`，PR diff
  只应有三份报告。
- **拒绝**为 C6 消红去改上游项目源码：093 本就零命中；106 的 jsmn 命中是已知误报，也不该改源码。
- **修正**：本机默认 Python 3.13 无 paramiko，沿用装有 paramiko 4.0.0 的 Python 3.10 解释器执行
  所有远程脚本；SFTP 下载证据时 `sftp.get()` 内部 stat 曾偶发 ENOENT，改为先 stat 父目录预热、
  再用文件句柄直读（E10-E12 已验证的做法）。
- **拒绝**用 `--admin` 绕过 strict；main 前进就 merge 重推等重跑。

## 人工参与

用户只提供手册与「按手册要求完成任务」的委托。服务器命令、三次实验、报告撰写、分支/提交/PR、
门禁等待与合并、tar 与 sha256 均由 AI 在本人 clone 内执行；用户未参与中途决策，AI 未代发任何
群消息或外部通知，§9 完成报告只生成文本交用户自行发送。
