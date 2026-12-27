# AI Skills Before 2027 — 视觉素材调研与视频制作交接套件

> 🌐 **语言 / Languages**: **简体中文** | [English](./docs/i18n/README.en.md) | [日本語](./docs/i18n/README.ja.md) | [한국어](./docs/i18n/README.ko.md)

本公开仓库是英文 YouTube 科普视频 **《4 AI Skills to Learn Before 2027 (So You Don't Fall Behind)》（2027 年前必学的 4 项 AI 技能）** 的标准化交接工程包，用于衔接 **Grok Bot**（版权核验与视觉素材调研）与 **Claude Code**（16:9 视频程序化编排与制作）。

---

## 项目简介

本视频围绕一个真实感极强的职场冲突场景展开：一份 AI 起草的汇报写着网站将于**周五（Friday）**上线，但最新的 Slack 消息却将其改为了**周二（Tuesday），且附带“仅在测试完成的前提下（only if testing is done）”**这一关键条件。视频摒弃空洞的工具教程与千篇一律的“敲键盘”素材拼接，按严格的先后优先级讲解四项核心 AI 能力：

1. **提示词设计（Prompting）** —— 在提问前先定义“有价值的回答长什么样”（要求引用原文、标注发言人与日期、呈现分歧，且禁止模型擅自替你做决定）。
2. **信息核查与调研（Research）** —— 点开回答末尾的链接查看真实源页面，核实“月付价格”背后是否捆绑年付，以及核心功能是否包含在内。
3. **工作流自动化（Automation）** —— 用自动化连接每周重复的复制粘贴任务（例如“表单提交 → 触发器 → 电子表格记录”），并在引入 AI 前先用空白提交与重复提交测试边界情况。
4. **智能体（Agents）** *（明确放在前三项跑通之后再考虑）* —— 当消息仅写着“使用修订版排期表”却没给链接时，给智能体划定极窄的检索取证任务，并由人工复核是否存在未能打开而漏掉的文件。

---

## 仓库目录结构

```text
.
├── README.md                              # 项目总览与制作交接说明
├── SCRIPT_LOCKED.md                       # 锁定的英文口播文稿（约 827 个口播词）
├── GROK_BOT_ASSET_PROMPT.md               # 供 Grok Bot 使用的视觉素材调研与版权核验提示词
├── CLAUDE_CODE_START_HERE.md              # 供 Claude Code 直接复制执行的视频制作启动提示词
├── CLAUDE_CODE_HANDOFF.md                 # 构建顺序、UI 组件规范、真实时长测算与 QA 清单
├── SOURCES_AND_RIGHTS.md                  # 许可证溯源证据、SHA-256 校验值与未上传素材记录
├── asset_manifest.csv                     # 候选素材元数据与公开仓库再分发权限清单
├── shot_asset_map.csv                     # 22 个叙事节拍（01–22）的口播锚点与画面调度映射表
└── assets/                                # 仅存放已核验可公开再分发（REDISTRIBUTABLE）的 SVG 图标
    ├── icon_calendar_tango_pd.svg         # A01: 日历图标（公有领域 Public Domain）
    ├── icon_magnifier_tango_pd.svg        # A02: 放大镜/搜索图标（公有领域 Public Domain）
    ├── icon_spreadsheet_tango_pd.svg      # A03: 电子表格图标（公有领域 Public Domain）
    ├── icon_document_tango_pd.svg         # A04: 文档图标（公有领域 Public Domain）
    ├── icon_warning_tango_pd.svg          # A05: 警告图标（公有领域 Public Domain）
    ├── icon_message_new_tango_pd.svg      # A06: 新消息图标（公有领域 Public Domain）
    ├── icon_robot_wmf_cc0.svg             # A07: 机器人图标（CC0 1.0）
    ├── icon_checkmark_circle_pd.svg       # A08: 圆圈对勾图标（公有领域 / CC0）
    └── icon_robot_openmoji_ccbysa4.svg    # A09: OpenMoji 机器人图标（CC BY-SA 4.0，使用需署名）
```

### 核心文件说明

- [`SCRIPT_LOCKED.md`](./SCRIPT_LOCKED.md) —— 已锁定的英文口播定稿。未经创作者明确批准，不得擅自修改口播措辞或调整段落顺序。
- [`GROK_BOT_ASSET_PROMPT.md`](./GROK_BOT_ASSET_PROMPT.md) —— 复制到 Grok Bot 并附带锁定文稿使用的调研提示词，明确了视觉基调、严格的版权审查规则以及 22 个分镜节拍（Beat）的最低视觉要求。
- [`asset_manifest.csv`](./asset_manifest.csv) 与 [`shot_asset_map.csv`](./shot_asset_map.csv) —— 结构化清单：将所有候选素材（`A01`–`A15`）与原创图形（`GFX-01`–`GFX-22`）按 `01`–`22` 节拍与口播原句开头锚点逐一对齐。
- [`SOURCES_AND_RIGHTS.md`](./SOURCES_AND_RIGHTS.md) —— 完整的版权核验证据链（Wikimedia Commons 页面与 API 元数据核查、文件 SHA-256 哈希、署名要求），以及禁止上传至公开 GitHub 的素材分类说明（`VIDEO_USE_ONLY`、`LINK_ONLY`、`RIGHTS_UNCLEAR`、`REJECTED`）。
- [`CLAUDE_CODE_HANDOFF.md`](./CLAUDE_CODE_HANDOFF.md) —— 面向视频构建的详细交接文档，涵盖 1080p 设计系统、可复用原创界面组件、诚实的时长评估以及防误导 QA 检查项。
- [`CLAUDE_CODE_START_HERE.md`](./CLAUDE_CODE_START_HERE.md) —— 当调研产物就绪后，可直接复制到 Claude Code 启动完整视频工程构建的指令模板。

---

## 诚实的时长测算（Runtime）

[`SCRIPT_LOCKED.md`](./SCRIPT_LOCKED.md) 共包含约 **827 个口播单词**（含标题共 840 词）：

- 按 **130–150 词/分钟（wpm）** 的自然语速计算，纯人声时长约为 **5.5–6.4 分钟**。
- 加上节拍切换处的自然停顿，预计成片自然时长约为 **6.0–6.8 分钟**，低于期望的 7–9 分钟目标区间。
- **剪辑铁律**：在构建完整剪辑工程前，必须先实测真实配音音轨并汇报预计时长；**严禁为了凑够目标时长而强行注水拖慢画面（Padding），也严禁未经批准改写口播稿**。

---

## 协作与制作流程（Grok Bot → Claude Code）

### 1. 视觉素材调研与版权分级（Grok Bot）

1. 将 [`GROK_BOT_ASSET_PROMPT.md`](./GROK_BOT_ASSET_PROMPT.md) 复制到 Grok Bot，并附上 [`SCRIPT_LOCKED.md`](./SCRIPT_LOCKED.md)。
2. 将所有候选媒体严格划分为五类权利状态：`REDISTRIBUTABLE`、`VIDEO_USE_ONLY`、`LINK_ONLY`、`RIGHTS_UNCLEAR` 或 `REJECTED`。
3. [`assets/`](./assets/) 目录**仅允许**放入已核实可在公开 GitHub 仓库原样再分发（`REDISTRIBUTABLE`）的文件；若需补充 Pexels 实拍画面等 `VIDEO_USE_ONLY` 素材，仅限本地下载用于视频渲染，并在清单中记录具体源链接与许可条款，切勿将原始媒体提交到公开仓库。

### 2. 视频工程构建与质量验收（Claude Code）

核查完 [`asset_manifest.csv`](./asset_manifest.csv)、[`shot_asset_map.csv`](./shot_asset_map.csv)、[`SOURCES_AND_RIGHTS.md`](./SOURCES_AND_RIGHTS.md) 与 [`CLAUDE_CODE_HANDOFF.md`](./CLAUDE_CODE_HANDOFF.md) 及实际文件后，使用 [`CLAUDE_CODE_START_HERE.md`](./CLAUDE_CODE_START_HERE.md) 中的指令按以下顺序执行：

1. **建立 16:9 设计系统（`1920×1080`）**：采用在手机屏幕上依然清晰易读的大字号排版（正文 `≥ 48 px`，核心关键词 `≥ 72 px`），使用干净的中性色板配单一“条件/警告”强调色，并在画面角落固定展示 **`ILLUSTRATIVE EXAMPLE`（示意示例）** 角标。
2. **开发可复用的原创界面组件（`GFX-01`–`GFX-22`）**：
   - 模拟聊天消息卡片（使用虚构人名，不展示 Slack 标志）与模拟共享文档
   - AI 回答卡片与结构化提示词卡片
   - 四步技能路线条（`Prompting → Research → Automation → Agents`，其中 Agents 置灰标为 `"later"`）
   - 自动化工作流节点图（`Form → Trigger → Sheet`）与电子表格网格
   - 带“无法打开（couldn't open）”状态的文件列表、`DRAFT`（草稿）印章以及 `✓` / `⚠` 检查清单
3. **贯穿周五 / 周二核心冲突母题**：将日历图标（`A01`）构成的两个日期标签与 `"only if testing is done"` 条件标签组合，在节拍 `01`、`04`、`06`、`15`、`16` 中反复呼应。
4. **按序组装 22 个节拍并导出交付物**：严格依据 [`shot_asset_map.csv`](./shot_asset_map.csv) 将节拍 `01`–`22` 与口播锚点对齐。先渲染一小段节奏与风格样片并汇报实测语音时长，随后导出 16:9 1080p MP4 视频、字幕文件、可编辑工程源码、最终素材与署名清单以及 QA 验收说明。

---

## 已核验素材清单与版权合规规范

### `assets/` 目录内可公开再分发图标

[`assets/`](./assets/) 中的 9 个 SVG 矢量图标均已核验允许用于视频改编及公开 GitHub 仓库分发（完整来源链接与 SHA-256 校验值见 [`SOURCES_AND_RIGHTS.md`](./SOURCES_AND_RIGHTS.md)）：

| 编号 | 本地文件路径 | 创作者 / 项目 | 许可证 | 署名（Credit）要求 |
|---|---|---|---|---|
| `A01` | [`assets/icon_calendar_tango_pd.svg`](./assets/icon_calendar_tango_pd.svg) | Tango Desktop Project（HarJIT 编辑） | 公有领域（Public Domain） | 无需强制署名 |
| `A02` | [`assets/icon_magnifier_tango_pd.svg`](./assets/icon_magnifier_tango_pd.svg) | Tango Desktop Project | 公有领域（Public Domain） | 无需强制署名 |
| `A03` | [`assets/icon_spreadsheet_tango_pd.svg`](./assets/icon_spreadsheet_tango_pd.svg) | Tango Desktop Project | 公有领域（Public Domain） | 无需强制署名 |
| `A04` | [`assets/icon_document_tango_pd.svg`](./assets/icon_document_tango_pd.svg) | Tango Desktop Project | 公有领域（Public Domain） | 无需强制署名 |
| `A05` | [`assets/icon_warning_tango_pd.svg`](./assets/icon_warning_tango_pd.svg) | Tango Desktop Project | 公有领域（Public Domain） | 无需强制署名 |
| `A06` | [`assets/icon_message_new_tango_pd.svg`](./assets/icon_message_new_tango_pd.svg) | Tango Desktop Project | 公有领域（Public Domain） | 无需强制署名 |
| `A07` | [`assets/icon_robot_wmf_cc0.svg`](./assets/icon_robot_wmf_cc0.svg) | Bilboq（Wikimedia Commons） | CC0 1.0 | 无需强制署名 |
| `A08` | [`assets/icon_checkmark_circle_pd.svg`](./assets/icon_checkmark_circle_pd.svg) | andrea_S（Openclipart） | 公有领域 / CC0 | 无需强制署名 |
| `A09` | [`assets/icon_robot_openmoji_ccbysa4.svg`](./assets/icon_robot_openmoji_ccbysa4.svg) | OpenMoji | CC BY-SA 4.0 | **若使用则必须署名**（修改版须保持相同许可） |

> **`A09` 署名提示**：仅当成片实际使用了 `A09` 时，需在画面片尾或视频简介中附上署名：
> `Robot Face by OpenMoji – CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/)`

### 示意声明与商标合规护栏

- **严格区分示意场景与真实测评**：文稿中的 Slack 对话、Google 文档、ChatGPT/AI 回答、给主管的进度汇报、价格对比（须使用虚构名称如 `"Vendor A"`）、自动化表单测试记录、表格数据行及智能体文件检索过程均为假设性教学示例。所有重现界面必须标明 `ILLUSTRATIVE EXAMPLE`，绝不可将虚构消息、价格或运行结果包装为真实产品实测证据。
- **工具品牌纯文本展示**：`Make`、`Zapier` 和 `n8n` 仅以纯文本名称呈现，不使用未经商标条款核验的品牌 Logo，避免暗示任何官方背书。
- **排除存疑或受限素材**：`A10`–`A15`（涵盖版权链条不明、仅链接未核验商标条款、禁止扒取第三方创作者视频、仅限本地视频使用而不可公开转存等情形）均未上传至 [`assets/`](./assets/)，详见 [`SOURCES_AND_RIGHTS.md`](./SOURCES_AND_RIGHTS.md)。
