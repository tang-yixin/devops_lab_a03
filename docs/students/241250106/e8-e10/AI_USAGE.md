# AI使用记录

工具/模型/日期：DeepSeek Harness 编码代理（deepseek 系列模型，编辑器内运行），2026-11-15；配合本人手工确认方向与数据。

输入上下文与问题：输入是教师手册 `8_E8_A组.md`、`9_E9_A组.md`、`08_个人测试编写示例.md`、本组 `E8-E9_组员操作手册_20261114.md` 与仓库内 `labs/e8e10/lab.py`、`labs/e8e10/test_profile.py`。要解决的问题有三个：（1）按手册把 E8 的 0—7 步、E9 的 0—10 步在自己的 OUT 里逐框跑通并留下可回溯证据；（2）在分配给我的方向上写出"先有独立预期、再看实现结果"的测试；（3）把 OUT 里的真实数字（提交 SHA、trace 行号、reused/refreshed/added/resolved）填进报告三件套，而不是抄参考值。

模型建议：① 把 E8 基线拆成"gcc -MM 投影"与"真实 BuildChecker 投影"两步，先用前者写独立预期、再用后者覆盖 `actual` 并标注 `baseline_source`，避免把工具输出当预期；② E8 测试选"删除未被包含的 extra.h"，E9 测试选"CFLAGS -O0→-O1"，两者都只动 key 的一个成员（文件集合 / 配置），因此能把"刷新"和"发现不变"分开断言；③ 每个用例补一条反例断言（`extra.h` 不在实际依赖里；`-O7` 抛 `UNSUPPORTED_FLAGS`）；④ 报告里如实记录套件计数 15→17 而不是手册的 11→13，因为 main 已并入 093/107 的 PR。

采纳/拒绝及理由：采纳 ①②③④。拒绝的写法有两种：一是把 `scan()` 的返回值在测试里写成硬编码字典再断言（107 的两个用例是这种风格），它验证的是测试自己写死的常量，无法发现实现回归，我不采用；二是为了让 `refreshed` 看起来"更聪明"去改 `lab.py` 的失效粒度，这会连带改掉 E10 矩阵断言的预期，超出本次范围，也不采用。另外拒绝把 `key` 的整个 JSON 直接与旧值比较来代替字段级断言——那样断言失败时无法指出是文件集合变了还是配置变了。

人工修改：本人确认了 E8/E9 的方向与用例命名（类名带学号 `StudentE8A241250106` / `StudentE9A241250106`）、确认报告里 `校区` 一栏留空待补（后已补填：鼓楼）、确认不修改 `lab.py`、确认只在手册给的 `test_profile.py` 底部粘贴位置追加类。测试里的换行用 `'\n'` 字面量写在 `write_text(...)` 中（不经 shell 转义），与手册示例语义一致。

实际验证命令/输入/结果：
- `docker run --rm --network none --user "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD:/course" -w /course "course-e8e10:241250106" python3 -m unittest discover -s labs/e8e10 -p test_profile.py -v`
  → 加用例前 `Ran 15 tests ... OK`（`work/unit-tests-before-20261115-190344.log`），加完后 `Ran 17 tests ... OK`（`work/unit-tests-20261115-190353.log`），两次退出码 0。
- `lab_python "$OUT"`（E8 0—7 步）→ `BASELINE_PASS`、`BUILDCHECKER_BASELINE_PASS`、`REUSE_PASS`，逐步 `STEP_EXIT_CODE=0`；证据在 `work/e8-A-manual.rkuztf/`。
- `lab_python "$OUT"`（E9 0—10 步）→ `C0_BUILD_AND_BASELINE_PASS`、`C1_REUSE_PASS`、`C2_REFRESH_PASS`、`C3_RESOLVED_PASS`；证据在 `work/e9-A-manual.S8RK1A/`。
- CI 侧（提交后自动）：两个门禁 `e7-a-quality-gate` 与 `e8e10-quality-gate` 在该 head 上均为 success，artifact 已下载到 `work/ci-e8e10/<run_id>/`（最终 run ID 与结论以 PR 记录为准）。

未调用模型时写明未调用；记录参考实现和自己的贡献边界：本阶段**调用了** AI 编码代理来执行手册命令、起草测试与报告初稿；参考实现（`lab.py`、`fixture/scan/commit`、课程包样例与组长已合并的两个测试类）是课程提供的既有代码，不是我的产出；我的贡献边界是：分配方向上的两个测试用例（断言与预期由本人确认）、E8/E9 两个 OUT 里的实跑证据、报告三件套中的真实数字与解释。
﻿
---

## E10—E12 续（2026-11-29）

工具/模型/日期：DeepSeek Harness 编码代理（deepseek 系列模型），2026-11-29，配合本人手工确认方向、授权 GitHub CLI 设备码、核对报告数字。

输入上下文与问题：输入是 `10_E10_A组.md`、`DevOps_E11_E12/02_操作手册/00—04`、`04_模板/` 四份、本组 `E10-E12_组员操作手册_20261126.md`，以及仓库内 `labs/e8e10/lab.py`、`labs/e11e12/{pipeline,server,prepare,test_contract}.py`、`run_e11e12.py`、组长已合并的参考报告。要解决三个问题：（1）服务器 11-25 重装后从零恢复（新密码、主机密钥变更、`/root/devops-auth/241250106` 不存在需重新授权、本地 clone 与 git 身份都丢了）；（2）按手册把 E10（六场景×5 次矩阵）与 E11-A/E11-B/E12/真实项目全部跑通并留下可回溯证据；（3）在分配方向上写"先独立预期、再看实现"的测试（E10 一个、E11-E12 一个），并把真实数字填进报告与 CSV。

模型建议（采纳）：① 重装的恢复顺序做成"先修主机密钥 → 重新 gh 授权 → 修 git 身份 → 快进 main → 建两条分支 → 再构建镜像"，其中 GitHub OAuth 端点在本机与服务器都抖，先把 `/etc/hosts` 的 `github.com` 固定到实测 10/10 可达的 IP 再登录，避免反复拿设备码；② E10 自主场景选 `-O0 → -O0 -DMODE=1`（白名单里唯一未用的值），预期写成"key 变→两目标刷新 / 三集合不变 / 比值≈1"四条可证伪命题，先打印预期再跑；③ E11-E12 测试选 `check_envelope` 的 `kind=None` 语义，因为它是 e12 内部"消费本轮报告"的真实调用方式（`pipeline.py:145`），可以同时断言"三维仍严"和"类型放行"；④ 真实项目适配只填请求 `profile` 字段、不改 `lab.py`，这样固定样例逐字不变。

拒绝或修改的写法：（a）拒绝为了让 `include/flags/header` 的比值"好看"而重跑挑选——手册明说比值<1 照实保留，我照抄了 0.99/0.98/0.96 与自主场景的 0.967；（b）拒绝把真实项目的 `expected=7`/`header_change=0` 写死进 `lab.py`——那是把项目特定断言塞进公共实现，改为请求字段；（c）拒绝在 API 联调里用"睡固定秒数再杀容器"——缓存热后任务 6-8 秒就完成，改成**轮询到 RUNNING 立刻 `docker kill`**，实测在任务开始后 1 次轮询就杀到了；（d）拒绝把 E11-B 的 STALE 演示只做一层——多做了一层 `data.commit` 篡改，证明两级校验都在。

人工修改：本人完成 GitHub CLI 设备码授权（两次失效后重来，第三次在 `github.com` 固定 IP 后成功，账号 `DreamInsight24`）；确认 E10 自主场景与两个测试方向的选型；确认报告里 `校区` 一栏仍留空待补（后已补填：鼓楼）；确认不改 `lab.py`/`pipeline.py`；确认 API 端口用 8082、幂等键一律带学号。

实际验证命令/输入/结果：
- E10：`lab_python "$OUT"`（`work/e10-A-manual.NDCPmi`）→ 六个 `*_FIVE_REPEATS_PASS` → `DYNAMIC_CROSSCHECK_AND_MATRIX_PASS` → `MATRIX_PASS {'unchanged':5,'body':5,'include':5,'declaration':5,'flags':5,'header':5}` → 性能汇总写入 `matrix/performance-summary.csv`；自主场景 → `SELF_CFLAGS_DMODE_FIVE_REPEATS_PASS`；最终 BuildChecker `status=SUCCEEDED`、`elapsed_ms=282`、findings 只余 RD。
- 测试：e8e10 套件 24 → 26 `OK`（`work/unit-tests-before-20261129-214408.log`/`work/unit-tests-20261129-214408.log`）；e11e12 契约套件 16 → 18 `OK`（`work/e11e12-tests-before-20261129-214610.log`/`work/e11e12-tests-20261129-214610.log`）。
- E11-A/B、E12、真实项目：四个 run 均 `SUCCEEDED`（job `job-97afd6b5…`/`job-7b094047…`/`job-e6a03d6d…`/`job-aa9de5a3…`），自主任务两条（对调/同提交、两级 STALE）与 API 五条契约全部实测，证据在 `work/e11-a-0*/`、`work/e11-b-0*/`、`work/e12-0*/`、`work/e12-real-01/`、`work/api-client/`。
- CI 侧（提交后自动）：E10 的三条 `pull_request` run（46269409601 / 46269409640 / 46269409693）与 E11-E12 的三条（46269430285 / 46269430262 / 46269430208）均 success，详见个人报告里的 PR 记录；artifact 已下载到 `work/ci-e8e10/` 与 `work/ci-e11e12/`。

未调用模型时写明未调用；记录参考实现和自己的贡献边界：本阶段**调用了** AI 编码代理来执行手册命令、起草测试与报告初稿；参考实现（`lab.py`、`pipeline.py`、`server.py`、`prepare.py`、`run_e11e12.py`、课程样例与组长/同学已合并的测试与报告）是课程与同学既有产出，不是我的；我的贡献边界是：OUT 里的实跑证据（四类 OUT + API 记录）、两个分配方向的自有测试（断言与预期本人确认）、报告与 CSV 中的真实数字、以及服务器重装后的环境恢复过程记录。
