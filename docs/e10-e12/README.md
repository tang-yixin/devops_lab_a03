# E10—E12 阶段说明（A03 · A 轨道 EChecker→修复全链）

> 任务：E10 增量/全量一致性矩阵（补做）+ E11 轨道内集成 + E12 五阶段全链路与任务 API + 真实项目接入。
> E10 = 六场景×5 次"增量 vs 全量"矩阵（unchanged→body→include→declaration→flags→header）+
> 性能计时 + BuildChecker 动态交叉核对 + 自主场景；E11-A = 真实 BuildChecker 图接入历史缓存、
> 增量检测对照全量；E11-B = DRAFT 候选真实构建后消费固定 MD 报告；E12 =
> draft→full-check→incremental-check→repair→recheck 五阶段（修复输入取自本轮增量报告）+
> 异步任务 API（幂等/冲突/产物哈希/重启恢复）。
> 教学代码在 `labs/e11e12/`（pipeline.py + test_contract.py），入口 `run_e11e12.py`；
> E10 沿用 `labs/e8e10/lab.py` 与 `run_lab.py`。个人报告在 `docs/students/<学号>/e11-e12/`。
> 本阶段在 2026-11-25 服务器重装重建后的新环境完成（事件始末见组内执行记录与工单档案）。

## 1. 完成情况（2026-11-25 至 11-30，四人交付并合并）

| 学号 | PR（均 MERGED） | 主要 OUT（work/） | 自有测试方向（E10 / E11-E12） | 证据 tar（~/devops-submissions/） |
|---|---|---|---|---|
| 241250061 | E10 #30、E11-E12 #31、回填 #33（组级 #29/#32 另计） | e10-A-manual.bteGid；e11-a-01 / e11-b-02 / e12-01 / e12-real-01 | 链式第 3 头（新增头经既有头间接包含）→全刷新 / 幂等键超 128 先于请求校验拒收 | E10-E12-20261126-195953 |
| 241250093 | E10 #34、E11-E12 #35 | e10-A-manual.mce6fE；e11-a-01 / e11-b-01 / e12-01 / e12-real-01（另 e11-a-02 对调、e11-b-stale-01 STALE 负例） | 删未被包含头文件→刷新发现不变 / 幂等键空串与非字符串输入拒收分支 | E10-E12-20261127-171247 |
| 241250107 | E10 #36、E11-E12 #37 | e10-A-manual.OP4l0s；e11-a-01 / e11-b-01 / e12-01 / e12-real-01（另 e11-a-reverse-01、STALE） | include 与声明同步新增（组合场景）/ execute 对 OUTPUT_EXISTS 的拒绝 | E10-E12-20261129-183811 |
| 241250106 | E10 #38、E11-E12 #39 | e10-A-manual.NDCPmi；e11-a-01 / e11-b-01 / e12-01 / e12-real-01 | CFLAGS 追加 -DMODE=1（白名单内）→刷新发现不变 / check_envelope 的 kind=None 语义 | E10-E12-20261129-220430 |

- 四人 E10 矩阵均 30 行 equal=True（`matrix/gate.json` passed=true rows=30），六场景复用/刷新
  与手册预期逐项一致；性能数据照实保留（刷新场景 full/inc 比值 0.96–0.99，小样例正常现象）。
- 四人 E11/E12/真实项目 job 全部 SUCCEEDED；每人 prepare 的 base/target SHA 各不相同
  （提交时间戳决定），报告与 CSV 一律本人实测值。
- **main 终态**：e8e10 教学测试 **26 项**、e11e12 契约测试 **18 项**，全绿（四人自有测试 8 个
  类，方向互不重复）；合并链 #29→#39，全部三门禁绿后合并（strict 卡处置=分支 `git merge main`
  重推等重跑，未用 --admin）。
- CI artifact 各人下载至 `work/ci-*`（061 另存 main=fbed5f3 三连跑于 `work/ci-main-final/`）。

## 2. 组级前置（组长执行，全组一次）

| 项 | 内容 | 结果 |
|---|---|---|
| 环境 | docker-buildx 安装；dockerd 配 registry mirror（daocloud，docker-cli 镜像经 1ms 拉取 retag）；DRAFT 候选层缓存预热 | 四人双镜像构建分钟级；E11-B/E12 候选构建秒级命中缓存 |
| 导入 PR | `teaching/e11-e12`：run_e11e12.py + labs/e11e12 + e11e12.yml + .gitignore 追加 data/ | #29 合并（main=49ea582） |
| 分支保护 | main 必需检查扩为**三门禁** e7-a + e8e10 + e11e12-integration（strict/enforce_admins 保留） | 11-26 生效 |
| 真实项目 | Minicalc 权威仓 + profile 适配机制（lab.py 增 set_profile/current_targets/current_full_commands 等，pipeline.py 按请求安装 profile）+ 接入三件套（real-candidate.Dockerfile / real-dataset.json / make-real-request.py） | #32 合并（main=805ba0c），5 个新测试随入 |

## 3. 真实项目接入（与固定样例分开验收）

Minicalc（本组维护的真实 C/Make 项目，src/+include 结构）：base=e3a1eda（C0 基线，3MD+1RD）→
target=接入提交 f443489d（含 C1 加 MD、C2 修 RD 与 Dockerfile.broken）。经 profile 适配全链
SUCCEEDED：draft 候选真实构建 `./minicalc "1+2*3"` 输出 7；validation 断言 TOKEN_CAPACITY
256→2 后输出 7→0（修复后的声明图真实触发重编）；recheck findings=[]（C2 后 RD 已被真实历史
消除，与固定样例"RD 保留"不同，如实记录）。适配开发中 Docker COPY 多源目录平铺坑
（`COPY Makefile src include ./` 丢层级）已修正为 `COPY . ./`（见 061 ADR）。
数据清单：`/root/devops-materials/real-project-integration/real-dataset.json`。

## 4. E12 任务 API（本地 serve，四人错峰 8080–8083）

五条契约（提交/轮询/下载+X-Content-SHA256 核对/同幂等键重放同 job/同键改 target 409）+
非法输入 400 + 失败查 result.error 换键重试 + 重启语义（RUNNING 中强杀 serve 容器 → 任务标
SERVER_RESTARTED；已完成任务仍可查）——四人各自实测通过（缓存热后任务约 6–8 秒完成，
重启演示需状态一变 RUNNING 立即杀）。

## 5. E12 跨组联调（与 B03，2026-11-30 完成）

B03 host（serve 仅绑 127.0.0.1:18087），A03 云服务器经 SSH 隧道提交/轮询/下载/哈希核对；
固定样例与真实 Minicalc 各一任务，均 SUCCEEDED；契约抽查（同键重放、同键改 target 409）通过。
完整记录见 [跨组联调记录.md](跨组联调记录.md)；双方各自保存证据，双方记录均按机器级事实撰写。
