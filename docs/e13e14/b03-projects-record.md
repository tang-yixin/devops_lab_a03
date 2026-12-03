# B03 三项目来源与使用限制记录（E13 交叉测试，A03 侧）

按 E13 出口门禁第 1 项（对方实际项目有来源、提交与使用限制记录）登记。

## 材料来源

- 交接方：B03 组长（E13 正式交叉测试 B→A 方向）
- 交接时间：2026-12-03；通道：`b03-to-a03-e13-inputs.tar.gz`
  （sha256=`9144d9a4a3f231e261ed502d213fce836351551da70ce5e442ca24bbe9567588`，内附 SHA256SUMS 13/13 校验通过）
- 性质：**教师发放的课程适配副本**（B03 README 明确），非外部数据集；上游核心保留，
  main.c/Makefile/Dockerfile/helper 包装为课程新增
- 服务器存放：权威接收件 `/root/devops-materials/b03-projects/`；运行件
  `data/e13-upstream-student/<项目>/`（repo=bundle 克隆，candidate.Dockerfile=同包附件）
- 我方运行请求：`data/e13-upstream-student/<项目>/request-e11a.json`
  （mode=e11-a，路径按我方布局改写；base/target/expected_output/build_timeout 按 B03 值原样）

## 三项目固定输入

| 项目 | 上游 | 上游钉定提交 | base 完整 SHA | target 完整 SHA | 预期 |
|---|---|---|---|---|---|
| H1-jsmn | github.com/zserge/jsmn | 25647e692c7906b96ffd2b05ca54c097948e879c | 66a6dafcc20cea76bf017923d3db725d78407845 | 948a1d30cd758d32d45a50f788e5a95fb1d89c69 | 输出 1 |
| H2-inih | github.com/benhoyt/inih | 611ab51f8dd7ec583543815b0de693495045fbf8 | aafc740a2cac05a74541abede93b7d59ed23b87f | 3aadb81763c79651e4dfa99b725ba921ee2b8a39 | 输出 1 |
| H3-tiny-aes | github.com/kokke/tiny-AES-c | 23856752fbd139da0b8ca6e471a13d5bcc99a08d | dc8099306d7023b7337328d718149973e7b17978 | 5640bb69a01e64559207e9f74d15a9ae71a4d0f3 | 输出 1 |

上游文件哈希（B03 UPSTREAM.md 声明，jsmn.h 已实测逐字节一致）：
- H1：jsmn.h=c04533e9181e1e33baceb0f55ac449b05145bb936e8c68cc77dfe0d8277514fb
- H2：ini.h=db3995229183d50d42cb675bf048f04525aed857fe3e4e39a54a1d7dd2f0f2e9、helper.c=49635826cc1ae71209ba88cdad0640d7d1a079779ee24c521efd1e06f4a60633
- H3：aes.h=9f74a4de3bd11621ff6e8fb9b352b060f699e6c1c67f81a22d104aacad61a23b、helper.c=f7f78b44654efd3542b6886923dd05194286807ebcfeb078ea05d21fe901ee9e

## 适配预检结论（2026-12-03）

三项目均为双 C 源文件（main.c+helper.c）、显式 Make 规则、make 构建、验证输出 1——
**全部在 E11-E12 适配范围内，UNSUPPORTED_PROJECT=无，零适配直接运行**。
故障设计（B03 README）：C1 相对 C0 引入 extra.h（H1/H3 在 helper.c，H2 在 main.c），
Make 规则保留对该头文件的遗漏。实测 added 逐项吻合。

## 使用限制

- 仅用于本课程 E13-E14 交叉测试与验收；不外传、不二次分发
- 项目运行不依赖网络；Docker 构建时限 600s（候选镜像 digest 钉底，apt 走 TUNA 源行）
- 不向项目注入真实密钥；C6 假 Key 场景仅限隔离测试副本

## 相关交换 Release

- e13-exchange-01：A→B 预备报告归档 + Minicalc bundle
- e13-exchange-02：A→B 三项目检测结果 + C7/C8 证据（归档 sha256=6d2eb32e…）
