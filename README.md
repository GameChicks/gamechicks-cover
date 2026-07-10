# gamechicks-cover

为 B 站及全平台数码内容创作者准备的封面生成 Skill。它把视频稿件、产品图、实拍素材和创作判断整理成可追溯的封面工作流，适用于数码评测、摄影摄像器材、手机影像、创作工具、市场观察、校园技术项目、幕后制作、社团活动、发布会与 PV。

它不是把标题贴到一张图上的模板，而是先确定内容钩子、真实证据与构图，再由图像模型将文字、产品、场景和少量内容相关装饰融合成最终画面。

> 面向 B 站横版封面，也同时提供独立设计的竖版，方便分发到抖音、小红书、视频号、YouTube Shorts、Instagram Reels 等信息流场景。

## 你会得到什么

- 一份封面方案：明确内容钩子、封面路线、版式、取色、禁忌项与取舍理由。
- 四份可复用 prompt sidecar：`4:3` 与 `3:4` 各有一份底图 prompt 和成稿 prompt。
- 四张独立画面：`4:3` / `3:4` 的无最终标题底图与带标题成稿各一张。
- 一份生成记录：说明使用了哪些素材、底图到成稿的引用关系、质检结果与需要重跑的原因。

## 技术原理

### 1. 证据优先，而不是凭空重绘

产品图、实拍图、视频帧、屏幕和人物是封面的事实锚点。Skill 先判断哪些素材足以支撑本期观点，再让图像模型围绕这些真实素材建立画面。对于产品外形、镜头、屏幕、按键和比例等高风险细节，会采用「产品锁定融合」而非让模型自由想象。

### 2. 先选路线，再做版式

普通项目只在三种结构中选择：

1. **纯产品排版**：产品图强、背景不重要时，用清晰标题与干净留白突出对象。
2. **真实场景证据**：实拍现场、屏幕、手持产品或人物状态能提高可信度时使用。
3. **产品场景海报**：产品和环境共同讲故事，适合相机、影像设备、耳机等需要氛围与质感的深度评测。

高设计感模式是可选的强化分支，只服务专题、市场情报或「超 S 级」项目；它提升层级和构图，不允许用无意义的科技组件堆满画面。

### 3. 两阶段图像生成

第一阶段只生成底图，确认产品、背景、光影、构图和留白；底图不出现最终中文标题、下划线、标签或装饰。第二阶段以底图为视觉参考，让图像模型把标题和少量装饰与画面一起融合完成。这样能避免本地后贴字与画面割裂，也保留了可重跑、可定位的问题边界。

### 4. 双比例原生构图

`4:3` 横版与 `3:4` 竖版分别设计，不是把同一张封面硬裁切。横版优先用短、强的标题建立第一视觉；竖版可承载稍完整的信息，但会重新安排标题块、主体与背景层次。

### 5. 可追溯交付与质检

每次执行都会保留方案、四份 prompt 和生成记录。质检会检查文字是否准确、产品是否保真、标题是否足够大、装饰是否同源、两种比例是否各自成立，以及是否误用旧项目元素或编造事实。

## 工作流程

```mermaid
flowchart LR
  A[稿件与素材] --> B[提炼对象、判断与点击钩子]
  B --> C[选择封面路线与产品保真策略]
  C --> D[分别设计 4:3 与 3:4 底图]
  D --> E[以底图为参考生成整图成稿]
  E --> F[视觉质检、记录与定向重跑]
```

## 安装

将仓库克隆到 Codex 或 Claude Code 的 skills 目录。目录名必须保持为 `gamechicks-cover`，以便 Skill 名称与资源路径一致。

```bash
# Codex
git clone https://github.com/GameChicks/gamechicks-cover.git ~/.codex/skills/gamechicks-cover

# Claude Code
git clone https://github.com/GameChicks/gamechicks-cover.git ~/.claude/skills/gamechicks-cover
```

Windows PowerShell：

```powershell
git clone https://github.com/GameChicks/gamechicks-cover.git "$HOME\.codex\skills\gamechicks-cover"
```

安装后重启或新开一个 Codex / Claude Code 会话，使其重新发现 Skill。

## 使用方式

在支持图像生成的 Agent 中直接描述任务，或显式调用：

```text
使用 $gamechicks-cover 为这期 DJI Pocket 评测做封面。
标题是「Pro 之下，体验如何？」；提供的产品图必须保真。
请输出 B 站 4:3 横版与 3:4 竖版，并优先走产品场景海报路线。
```

为了得到稳定结果，尽量提供：

- 视频标题、完整稿件、字幕或清晰提纲；
- 产品图片、透明 PNG、实拍照片、Logo 或关键截图；
- 若有视频，提供成片或 B-roll，以便从真实画面中选择证据；
- 明确的限制，例如是否可出现人物、是否已有背景素材、是否允许高设计感模式。

Skill 会在当前项目的 `runs/<timestamp>-<slug>/` 目录中归档方案、prompt、图片与生成记录。该目录默认不应提交到 Git。

## 目录结构

```text
SKILL.md                         Skill 入口与完整约束
agents/openai.yaml               Codex 展示与默认触发提示
references/agent-native-flow.md  Agent 自主执行 SOP
references/cover-rules.md        视觉规则、提示词骨架与质检项
references/high-design-mode.md   高设计感项目的边界与可复用结构
NOTICE                           素材与商标说明、致谢
```

## 致谢

本项目的灵感与 Skill 架构设计参考了 [oil-cover](https://github.com/oil-oil/oil-cover)：特别是以 Skill 为载体组织视觉规范、流程文档和 Agent 自主执行的工程化思路。感谢其作者 [@oil-oil](https://github.com/oil-oil)。

`gamechicks-cover` 在此基础上做了独立的内容定位与规则设计：以 B 站和跨平台数码内容创作者为核心，强调真实产品/场景证据、数码评测语境、产品保真、双比例原生构图，以及由图像模型完成文字与画面的一体化生成。

## 权利说明

仓库代码与文档采用 MIT License。运行时使用的品牌 Logo、产品图、视频帧、人物和其他素材应由使用者确保拥有必要权利；它们不随本仓库提供，也不代表任何品牌合作或背书。详见 [NOTICE](NOTICE)。

## License

[MIT](LICENSE) © 2026 GameChicks
