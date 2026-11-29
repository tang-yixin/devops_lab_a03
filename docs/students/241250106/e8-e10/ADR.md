# 决策记录

背景与约束：本次 E8—E9 每人至少 1 个自有测试，方向由组长分配以避免组内重复（组长已占"声明补齐复用""新建头文件间接包含""头文件内加 include""删冗余声明消 RD"；093 占"helper.c 直接包含"与"依赖行换成 main.c config.h"；107 占"加 include 同时补声明"与"config.h VALUE 1→2"）。我分到 **E8：删除未被包含的 extra.h → 指纹变、两目标刷新、发现集合不变**，**E9：CFLAGS -O0→-O1 → 配置指纹变、两目标刷新、发现不变**。约束：只能改 `labs/e8e10/test_profile.py`（`lab.py` 的保守刷新是 E10 矩阵断言的前提，不动机），测试要在成品镜像内、`--network none`、无 root 的容器里可重复跑，且样例必须落临时目录，不能碰手册 OUT 里的项目。

选择与替代方案：
A（E8）：选"删除一个从未被 `#include` 的头文件"。理由是它能**只动 key 里的文件集合、不动任何文件内容**：`scan()` 的 `key.directives` 是按文件名收录所有 `.c/.h` 的预处理指令行，`extra.h` 消失后 key 必然变化，而 `gcc -MM` 的结果与声明行都不含 `extra.h`，于是"刷新但发现不变"可以在同一份数据里被精确断言。替代方案否掉的原因：(a) 在 `helper.c` 里加 include——已被 093 占用，且会新增 MD，方向变成"发现变化"；(b) 新建头文件经 `config.h` 间接包含——组长已占，同样新增 MD；(c) 改 Makefile 配方行字节——虽然也触发刷新，但那是"配方身份"而不是"文件集合"，与 C1/C3 的复用叙事混在一起，解释力弱。
B（E9）：选 `CFLAGS` 从 `-O0` 改为 `-O1`。理由是 `-O1` 在白名单内（不会触发 `UNSUPPORTED_FLAGS`），且只影响代码生成、按定义不可能改变 `#include` 关系，于是"key.flags 变 → 刷新，而实际图/声明图/发现不变"是可解释的强预期，而不是巧合。替代方案否掉的原因：(a) 改 `config.h` 的 VALUE——107 已占，且那属于 `directives`，测不到 `flags` 这个成员；(b) 改 Makefile 声明行——走复用分支，完全不碰配置身份；(c) 加 `-DMODE=1`——虽在 flags 白名单里，但它改变预处理宏，容易与"依赖集不变"的预期纠缠，且在 E8/E9 的叙事里没有 `-O1` 干净。
另外每个用例都额外加了**反例方向的断言**（E8：`extra.h` 不在任何实际依赖里、增量与全量三集合一致；E9：`-O7` 必须抛 `UNSUPPORTED_FLAGS`），用来说明"配置/输入不被识别时应拒绝，而不是当作没变化"。

代价与覆盖范围：保守刷新是 key 级而不是边级，代价是删一个无关文件也会让两个目标全部重算——在真实仓库里这会放大无效分析成本，我的测试恰好把这条代价固化成可观察行为（而不是靠注释声明）。覆盖范围有限：只覆盖 `direct` 声明风格的两个翻译单元，`macro`/`mixed` 风格、系统头文件、宏条件编译、多目标共享同一 key 的情形都未覆盖；`-O0 -DMODE=1` 这个白名单分支也没测。E8 用例只证明"文件移除"会失效，没有证明"文件新增但无人包含"也会失效（同一 key 机制，但未单独断言）。

验证命令与实际证据：在 `student/241250106/e8-e10` 分支、`course-e8e10:241250106` 镜像内执行
`docker run --rm --network none --user "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD:/course" -w /course "course-e8e10:241250106" python3 -m unittest discover -s labs/e8e10 -p test_profile.py -v`。
加用例前 `Ran 15 tests ... OK`（`work/unit-tests-before-20261115-190344.log`），加完后 `Ran 17 tests ... OK`（`work/unit-tests-20261115-190353.log`），退出码均 0；两条新用例首次运行即通过。实际值：E8 用例 `key` 不等、`directives` 里 `extra.h` 消失、`reused=[]`、`refreshed=['main.o','helper.o']`、`findings` 与旧值逐字段相同、`added=[]`、`resolved=[]`；E9 用例 `key.flags` `-O0`→`-O1`、`reused=[]`、`refreshed=['main.o','helper.o']`、`findings` 不变、`added=[]`、`resolved=[]`、`-O7` 抛 `ValueError('UNSUPPORTED_FLAGS')`。
﻿
---

## E10 续：自主场景选型（2026-11-29）

背景与约束：E10 要求每人**先写预期再跑**一个自主场景（手册步骤 14），方向不能与组内他人撞。已占：093=删除一个未被任何源文件包含的头文件；107=include 与声明同步新增（组合场景）；组长=链式第 3 个头（新增头经既有头间接包含）；我自己 E9 已占 `-O0→-O1`。手册给 106 的建议是"编译配置变化（在白名单内换 flags）"。约束：白名单只有三个精确值 `-O0`、`-O1`、`-O0 -DMODE=1`（`lab.py:50`），场景必须能在不改 `lab.py` 的前提下重复 5 次并给出自己的统计。

选择与替代方案：选 `CFLAGS` 从 `-O1`（矩阵走到 flags 场景后的状态）改为 **`-O0 -DMODE=1`**——它是白名单里唯一还没被用到的值，而且只动 `key.flags` 一个成员，`directives`/`recipes` 都不动。预期因此可写成强命题：key 变 → 两目标保守刷新；`-DMODE=1` 不改变任何 `#include` 关系 → `actual/declared/findings` 与上一场景逐字段相同、`added/resolved` 为空；无复用 → 增量耗时约等于全量。替代方案否掉的原因：(a) 改 Makefile 配方行字节——那是 `recipes` 成员，与 E9 的 `flags` 边界不同，但会同时改变 make 行为，叙事混；(b) 新建一个从未被包含的 `.h`——与 093 的"删除未被包含头"互为镜像，属撞方向；(c) 改 `unused.h` 内容——它是 RD 的依赖，改内容会牵扯声明图，测不出"配置"这一维；(d) 用白名单外的值（如 `-O2`）做主场景——直接 `UNSUPPORTED_FLAGS`，跑不出一致性矩阵，只能当反例。另外每个用例都带一条**反例断言**：`-O2`/`-O0 -DMODE=2`/`-O1 -DMODE=1`/`-DMODE=1` 必须抛 `UNSUPPORTED_FLAGS`，说明白名单是精确串匹配而不是前缀或包含匹配。

代价与覆盖范围：只动 flags 意味着这条用例对"哪些目标真的需要重编"没有信息量——`scan()` 的失效是 key 级，刷新即全部目标，所以本场景在真实仓库里会浪费一次全量分析；这正好与矩阵里 include/flags/header 三类的"比值≈1"互相印证。覆盖不到：`-O0 -DMODE=1` 改变宏后条件编译引起 include 变化的情形（本样例没有条件编译）、多目标共享同一 key 的情形。

验证命令与实际证据：`lab_python "$OUT"`（OUT=`work/e10-A-manual.NDCPmi`）→ `SELF_CFLAGS_DMODE_FIVE_REPEATS_PASS`（5 次 `equal=True`，`reused=[]`，`refreshed=['main.o','helper.o']`，`flags='-O0 -DMODE=1'`，三集合与 header 场景相同，`added=[]/resolved=[]`），自有统计 `matrix/performance-self.csv`：增量中位 0.012858 s / 全量 0.012440 s，比值 **0.967**（<1，照实保留）；矩阵 `matrix/gate.json` = `{"track":"A","passed":true,"rows":30}`。测试侧：`StudentE10A241250106` 两个用例（含对照组：什么都不改时两目标复用），套件 24 → 26 tests OK（`work/unit-tests-before-20261129-214408.log`、`work/unit-tests-20261129-214408.log`）。
