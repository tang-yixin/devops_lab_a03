# AI使用记录（E13–E14 · 组长官方件）

工具/模型/日期：Claude Code（ccs-claude-zhipu GLM-5.3）/ 2026-12-03 ~ 12-05。
前段记录见 `docs/students/241250061/e8-e10/AI_USAGE.md`、`docs/students/241250061/e11-e12/AI_USAGE.md`。

输入上下文与问题：教师 DevOps_E13_E14 分发包（操作手册+实验包+模板）；B03 交接件（E13 输入包与其 E14 证据 tar）；服务器重建后环境。组长委托 AI 执行 E13-E14 组级官方件与组员复核，组长全程知情并对关键结论与对外材料审定。

主要使用环节：

- 阶段前置：服务器五项检查（HEAD/四人镜像/契约 18 项/基线 run/敏感扫描）、Minicalc 版本定稿核对（base=e3a1eda…→target=f443489d…）与权威仓推送、scan_runtime_logs.py 上传、预备报告运行与归档。
- 实验包导入（PR #41）：labs/e13e14 + e13e14.yml 接入；诊断 CI dubious ownership（GitHub runner 属主 uid 1001 与容器 root 不一致），以 compose.ci.yaml 注入 GIT_CONFIG safe.directory，教师包文件字节不动；分支保护必需检查扩为五门禁（既有设置全保留）。
- E13 官方矩阵：C1 三项目（H1-jsmn/H2-inih/H3-tiny-AES-c）运行与 added 逐项核对、C7 坏 base 对、C8 serve:8084 同 job 202/改 target 409、C6 六目录扫描与 jsmn 误报复核件比对。
- 与 B03 交接：回信/确认信/回执信起草，e13-exchange-01/02 与 e14-exchange-01 归档组织，B 侧证据包逐项核验（21 文件、三方哈希链）。
- 组员复核：三人 E13/E14 个人份与服务器实证比对（job/trace/status、tar sha256、107 C6 哈希件补救命令）。
- E14 组长份：E2E 双轮（固定样例+真实 Minicalc）、四容器 compose-sample、jsmn pair、故障注入与恢复、日志敏感值扫描。
- 发布件：候选发布说明（PR #47）起草、v0.9-rc 发布前只读核对清单、annotated tag 说明文本、Release 页终稿。

模型建议与采纳/拒绝：

- 采纳：TUNA 瞬时失败以 rerun-failed-jobs 恢复（失败与修复记录如实保留）；多源归档先 cp 到 staging 目录一次性打包（tar 追加压缩包不可用的教训）；Minicalc 走四服务记 UNSUPPORTED_PROJECT 而不改动教师运行时文件。
- 拒绝：以 --admin 绕过 strict（main 前进一律 merge 重推等重跑）；为消除 jsmn 扫描命中而改动上游项目源码或扫描器正则（哈希与 B03 声明逐字节一致，记非阻断已知问题）。
- 组长决策（AI 提供选项与事实）：v0.9-rc 钉 E13 门禁记录定稿点 bd488dd…（而非发布当日 main）；汇报窗口与排期调整；组员差异化认领（093=H2、106=H1、107=H3）。

人工参与：版本定稿口径、与 B03 全部信件的审定与发出、各 PR 合并授权（#41–#51）、发布操作确认（tag push、Release 发布）、关键值（job/trace/SHA/CI 结论）抽查核对均由组长本人完成；AI 未代发任何对外通知或群消息。

实际验证结果：契约 18/18；E2E 双轮双 PASS；四容器四轮 SUCCEEDED；故障注入 DRAFT_TIMED_OUT 422 后恢复；与 B03 对同一 jsmn fixture 补丁字节互证（SHA-256 8598e9b5…）；v0.9-rc 发布（tag=bd488dd…，发布后不移动）。

红线声明：AI 未被用于伪造任何提交记录、测试数据、CI 结果或演示；未完成项与已知问题均如实记录。
