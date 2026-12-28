# Changelog

版本号遵循 [SemVer](https://semver.org/lang/zh-CN/)。`0.x` 期间次版本号可能带不兼容变更。

## [0.1.2] - 2026-12-28

### 变更

- 兼容性声明放宽到 `>=0.2.0-rc.2 <0.5.0-0`（`engines.dsh` 与 `dsh.compatibility.dsh` 两处同步），适配 DSH 0.4.0-rc.1 的兼容门禁：旧区间 `<0.4.0-0` 在 semver 预发布规则下不满足 `0.4.0-rc.1`，插件会被宿主静默跳过
- 复验 DSH 0.4.0-rc.1 的 `dsh-client-ui-conversation` 客户端 bundle：插件依赖的 `conversation.input.right` / `.dock` / `.overlay` 槽位仍存在

## [0.1.1] - 2026-12-13

### 变更

- 兼容性声明放宽到 `>=0.2.0-rc.2 <0.4.0-0`，覆盖 DSH 0.3.0-rc.1（宿主升级后实测：`conversation.input.right` / `.dock` / `.overlay` 三个槽位仍在，客户端与宿主半均正常加载）。

## [0.1.0] - 2026-11-02

首个公开版本。能力对齐 WorkBuddy「增强提示词」，并在引用保真、双向改写、效果可测三处做深。

### 新增

- **宿主半**：`POST /prompt-forge/enhance`、`/enhance/stream`（SSE）、`GET /prompt-forge/state`、`GET|POST /prompt-forge/config`；`/enhance` 斜杠命令（支持 `tighten` / `expand` 前缀）
- **就地改写**：✨ 按钮 + `ctrl+alt+e` + 8 秒撤销条（`Ctrl+Z` 等效）
- **预览档**：浮层左原文右预览，`Enter` 采纳 / `Esc` 放弃 / `Tab` 换候选，草稿在接受前不动
- **多候选**：`candidates: 3` 时三路并发（补齐 / 补齐变体 / 重排），`‹ 1/3 ›` 切换即改写
- **引用 chip 保真**：`@` 引用的草稿可增强，chip 不被任何 span 触及；从右往左分段替换 + `draftRev` CAS
- **双向改写**：`tighten` 有硬上限（≥40 字不得长于原文），六维清单在该模式下降级为"保留清单"
- **`auto` 方向判定**：长度 ≥ 80 字且口语填充词命中 ≥2 次才收紧，可关
- **三层配置**：默认值 ← patch 条目 ← 运行期 store 覆盖（原子写，改完立即生效）
- **准入闸**：并发 2、滑动窗口 10/min（只计成功）、连续 3 次失败熔断 30s、回环栅栏
- **评测脚本** `tools/eval.mjs`：FRR / KR / HR / LR / DC，自动发现宿主端口并在重启后重定位
- **互斥开关** `tools/switch.mjs`：安装与停用旧插件绑为一个幂等事务，patch 改动前备份

### 修复（开发期踩到并已在首版内解决）

- 占位符规则未点名"禁止重述"，模型会把同一对占位符输出两次（2 个变 4 个）；改为明确禁止并列 inputs/materials，且**只对 `placeholder-mismatch` 自动重试一次**（带 `refStrict` 强化规则）
- `tighten` 长度约束是建议值，被六维清单顶回（长草稿比例 1.24）；改为硬上限
- 评测尺子三处假阴性：中文单 token 约束被否定词剥空（KR 假报 0.375）、行首序号被当捏造数字（HR 假报 27）、`2025 年 6 月` 与 `2025-06` 判丢、`动现有的表结构` 与 `改动现有表结构` 差一个「的」判丢
- 按钮与撤销条各自用挂载自增兜底键，导致撤销条读不到状态；改为模块级常量
- `switch.mjs --enable` 只检查包名，不检查链接指向：仓库搬家后包名对得上、链接还指着旧副本，脚本会误报"已启用"。改为比对 `link:` 规格
- 旧插件被 pnpm 剪枝或应用清理后，patch 里的 `- id: prompt-enhance / disabled: true` 会悬空，**每次启动都告警** `patch: entry "prompt-enhance" not found`。`--enable` 现在会识别并清理悬空块（改 patch 前仍备份）

### 已知限制

- 效果验证只到 L1 指标（脚本可复算）。L2 盲评 / L3 下游任务 / L4 线上指标需要真实使用数据，未做
- 引用 chip 的重述抖动未根除，靠规则 + 一次重试压到低概率
- 不做流式写入草稿（SSE 只用于进度展示），避免草稿被反复改写
