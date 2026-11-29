# ADR：集成接口决策

编号/日期/作者：ADR-E11E12-01 / 2026-11-29 / 241250106 王子贤

**问题**：真实项目 Minicalc 是 `src/*.c` + `include/*.h` 的四目标工程（main.o/parser.o/token.o/util.o），而 E8–E10 的 `declarations()/scan()` 默认只认 `main.c/helper.c/config.h` 与 `-O0`/`-O1` 白名单。要让 E12 在**不改参考实现**的前提下跑真实项目，同时固定样例必须继续按原样通过（两者分开验收）。

**候选方案**
- A：把 `labs/e8e10/lab.py` 的目标映射与 flags 白名单直接改成 Minicalc 的形状（甚至写死四目标）。
- B：在 `lab.py` 里加一层 profile 机制，由请求 JSON 的 `profile` 字段携带目标/白名单/globs/header 断言，默认 profile 保持原教学行为。
- C：为真实项目单独复制一份 `lab_real.py`，`pipeline` 按项目类型选实现。
- D：不接真实项目，只交固定样例。

**采用方案与原因**：选 **B**（该机制由组长合入 main，我负责用请求字段把它用对，不新增代码分支）。理由有三条可验证的约束：
1. **固定样例必须逐字不变**——B 的默认 profile 与原来完全一致，`UNSUPPORTED_PROJECT` 检查仍在（真实项目若不传 profile 会立刻被 `snapshot()` 拒掉，而不是静默按 main.c 分析）；
2. **适配必须可审计**——目标/白名单写在请求 JSON 里，随 `request.json` 一起进产物目录，评审直接看到"用了什么映射"；A 会把这些常量埋进代码，且会顺手改掉 E10 矩阵的断言前提（`-O0/-O1` 白名单），连带作废我刚提交的 E10 测试；
3. **C 会制造两份实现**，未来修一处漏一处；D 则放弃了手册明确要求的"真实项目单独验收"。

**输入输出字段**：请求新增 `profile`：`targets`（[目标, 源文件] 四对）、`flags_whitelist`（`-std=c11 -Wall -Wextra -Iinclude -g`，精确串匹配）、`key_globs`（`src/*.c`,`include/*.h` 决定指纹覆盖范围）、`ignore`、`build`/`run`（`make all` / `./minicalc 1+2*3`）、`expected`（`7`）、`header`+`header_search`/`header_repl`（`include/config.h` 的 `TOKEN_CAPACITY 256→2`）、`expected_after`（`0`）、`full_build`/`full_clean`。产物信封仍是 `e11e12-1`，`kind/commit/status/data/artifacts` 字段不变。

**兼容性与测试**：固定样例（无 `profile`）四项全过（E11-A/E11-B/E12 三个 run 都是 `SUCCEEDED`）；真实项目跑出 4 条 MD、补丁修 2 条规则、validation 的 `test=7` 与 `header_change=0` 都成立、recheck `findings=[]`。代价与风险照实记：①profile 必须在每个请求里重复一遍，漏字段会退化成默认教学检查（好在那会以 `UNSUPPORTED_PROJECT` 显式失败，不会静默算错）；②`flags_whitelist` 是**精确字符串**匹配，Minicalc 换一个 `-Wall` 就会 `UNSUPPORTED_FLAGS`，属"宁可拒绝也不猜"的有意取舍；③`header_search/repl` 让"改头文件后程序输出变化"这条断言也进了请求，若项目改写 `config.h` 的宏名，这条断言会失效——这是当前实现已知的窄点，报告里已记，暂未扩大覆盖面。

**为什么不把"STALE 演示"当作主决策**：篡改 commit 的两级校验（信封 `commit` 与 `data.commit`）是既有实现的属性，我只是找到并验证了它，谈不上取舍；真正的取舍是上面这条"用请求 profile 接真实项目 vs 改参考实现"。
