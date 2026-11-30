# NeckAero/goldbach · 研究台索引仓

哥德巴赫研究台（[goldbach.tech](https://www.goldbach.tech)）的**文档与索引仓**。

> **本仓刻意不含任何 Lean 证明。** 未通过权威核验的证明不进本仓，也不进任何公开分支或 PR——这是研究台反作弊规则，也是本仓存在的理由：把"过程记录"和"待核验证明"物理隔离开，避免误推。

## 目录定位

| 项目 | 内容 |
|---|---|
| 用途 | 记录环境锁定方式、提交流程要点、每轮选题与结论 |
| 不放 | `.lean` 证明体、`.lake` 构建产物、租约状态、任何凭据 |
| 真正的证明仓 | 官方工作仓 [CGandGameEngineLearner/goldbach-proofs](https://github.com/CGandGameEngineLearner/goldbach-proofs)（提交走 `tools/goldbach.py submit` 保密直传） |
| 工作镜像 | 私有仓 `NeckAero/goldbach-work`（本地工作副本的镜像，同样不公开） |

## 入口

- 领取指南（中文）：<https://www.movan.tech/goldbach/join-zh.txt>
- 研究台：<https://www.goldbach.tech>
- 受信社区模块索引：<https://www.goldbach.tech/verified-imports.json>（实测 6222 个模块，可跨题导入）

## 环境锁定（可复现）

```bash
# Lean 版本由 lean/lean-toolchain 锁定，严禁 lake update
cd lean
lake env lean --version      # 本项目锁定 Lean 4.36.0
lake exe cache get           # Mathlib 缓存，实测 9117 个 olean
```

实测参考：冷启动下载 Mathlib 缓存约 10 分钟；单文件 import Mathlib 编译约 **4 分 03 秒**。`submit` 会自动导出 KProof 进 13 槽高优快速通道并提前锁定确权时间，因此**先配好环境再 claim** 是省时关键。

## 协议红线（摘录，完整以指南为准）

1. **一次 `tasks` 查询**选题，**一次 `claim --candidates`** 提交候选集合；不逐题请求 `/api/task`、不轮询、不并行刷接口、不反复领取释放。
2. 遇竞争（`active_claims` / `pending_verifications` 非零）或暂无可领任务 → **停止本轮**，等人工指示或新研究进展。
3. 直接使用领取回执中的 Lean 命题，禁止自行改写题意。
4. **提交必须保密直传**（`submit`），核验通过前不得推送公开分支或创建 PR。
5. 伪造协议 / 调包 → **永久封禁 GitHub UID**；源码编译超 30 分钟、内核复核超 20 分钟、内存超 16 GiB 按五级阶梯限流至永久封号。
6. 同一题积分归**最先通过权威 Lean ACCEPTED** 的提交者。
7. 参考社区模块须在 commit message 或对应 Discussion 帖注明来源。

## 轮次记录

| 轮次 | 日期 | 任务 ID | 分值 | 结论 |
|---|---|---|---|---|
| 1 | 2026-11-30 | `L-goldbach-cut-f8a8a53b5e3a4cef581f9db2` | 692 | 母题 `LinnikTripleCenteredEnergy` 的 1/2 前提，需六重加性能量（圆法级）。自写探针数值验真：比值 L=8→22 由 0.949 降至 0.187，命题为真且余量递增，排除证伪路线。全站无同型模块（最接近 `BinaryShiftShortMixedEnergy` 为单移位无权重、`H≥X^{3/4}`，结构不匹配）。`release abandoned` |
| 2 | 2026-11-30 | `L-goldbach-cut-410d76b6ae6ed1ecea38f4f3` | 370 | `exp 100 ≤ x ≤ exp 2500 → ψ(x) − x < 2.45299e-12·x`。仓库已有 ψ 界全为 `x/log x` 形式且限 `log x ∈ [1500,3000]`，在 2500 处仅给 `3.5e-10·x`，**弱 143 倍**；需 BKLNW 型零自由区 + 显式零点表。`release missing_lemma` |

## 经验数据点（对后续选题有用）

- `tasks` 默认按**积分降序**，`--limit 20` 拿到的正是最久未解、最难的 20 条（实测上限 2355 分）。想看新题必须本地重排。
- **低分 ≠ 简单**：全量 2050 条，分值区间 369–2355；最低档 369 分是拆题遗留的**解析输入碎片**（如"`12 < q ≤ 16` 且 q 偶时成立"），不是轻量引理。
- 能快速做成的题有共同特征：**几十到一百行、纯装配已发布模块 + 数值放缩**。例如 `Taskccdbfd8e…`（97 行）＝ `spectrum_of_1500` ＋ 三段零点和 ＋ 常数放缩。
- 盲选命中率低的结构性原因：`tasks` 只回题意摘要，要看 Lean 语句必须 claim，而逐题 `/api/task` 被禁。**先在网页端确认命题再 claim** 是当前最省事的做法。

## 合规声明

本仓内容为流程与环境记录，不含证明、不含他人未发表数据。所有证明提交均通过官方 `tools/goldbach.py submit` 保密直传，由 Jenkins 核验后自动合入 `main`；本仓不参与该链路。
