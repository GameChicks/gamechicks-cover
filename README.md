<p align="center">
  <img src="assets/gamechicks-banner.png" alt="GameChicks — Write the rules" width="100%">
</p>

# gamechicks-cover

为 B 站及全平台数码内容创作者准备的封面生成 Skill。Skill更适用于拥有生图模型的agent，例如codex。它把视频稿件、产品图、实拍素材和创作判断整理成可追溯的封面工作流，适用于skill适用于普通数码评测，摄影摄像评测，数码产品市场或生态分析，校园摄影UP主等。
支持同时输出底图与成稿封面（前者可用于觉得效果不满意，自己再调整文字），支持一次性输出横版与竖版封面
> 面向 B 站横版封面，也同时提供独立设计的竖版，方便分发到抖音、小红书等平台。

> [!IMPORTANT]
> 这是项目的第一个公开 Release。不同设备、系统、Agent 和图像模型组合尚未完整覆盖，非作者本机环境可能出现兼容性问题。欢迎在 [Issues](https://github.com/GameChicks/gamechicks-cover/issues) 中提交复现步骤、输入类型、运行环境和生成结果。

> [!WARNING]
> 在新版 ChatGPT Work（新版桌面端）搭配 GPT 5.6 模型时可能出现的问题有：模型可能无法稳定理解 Skill 中的部分强限制，例如忽略分别生成 `4:3` 与 `3:4` 的要求，转而输出 `16:9`。目前尚无法溯源，暂按模型自身兼容性问题记录。使用该组合时请务必检查最终尺寸与比例，或暂时使用旧版5.5模型以提升兼容性（顺便省用量bushi）。

## 你会得到什么

- 一份封面方案：明确内容钩子、封面路线、版式、取色与取舍理由。
- 四份可复用 prompt sidecar：`4:3` 与 `3:4` 各有一份底图 prompt 和成稿 prompt。
- 四张独立画面：`4:3` / `3:4` 的无最终标题底图与带标题成稿各一张。
- 一份生成记录：说明使用了哪些素材、底图到成稿的引用关系、质检结果与需要重跑的原因。

## 例图展示


| `3:4` 竖向设计 | `4:3` 横向设计 |
| --- | --- |
| <img src="assets/showcase-3x4.jpg" alt="GameChicks 3:4 竖向封面实测" width="430"> | <img src="assets/showcase-4x3.jpg" alt="GameChicks 4:3 横向封面实测" width="560"> |

## 技术原理

### 1. 证据优先，用视频抽帧获得产品全面信息

产品图、实拍图、视频帧、屏幕和人物是封面的事实锚点。Skill 先判断哪些素材足以支撑本期观点，再让图像模型围绕这些真实素材建立画面。对于产品外形、镜头、屏幕、按键和比例等高风险细节，会采用「产品锁定融合」而非让模型自由想象。当你提供你的视频所在的文件地址时，Skill将会自动为少于十分钟的视频抽取100张候选帧（＞十分钟时，抽取150张）。当你没有提供产品图片时，Skill会从中选取合适的帧作为底图帧，再经过重绘等操作变成真正的底图。并根据这一张底图生成成稿。

### 2. 先选路线，再做版式

评测视频的封面会在三种结构中选择：

1. **纯产品排版**：产品图强、背景不重要时，用清晰标题与干净留白突出对象。
2. **真实场景证据**：实拍现场、屏幕、手持产品或人物状态能提高可信度时使用。
3. **产品场景海报**：产品和环境共同讲故事，适合相机、影像设备、耳机等需要氛围与质感的深度评测。

高设计感模式是可选的强化分支；它提升层级和构图，不允许用无意义的科技组件堆满画面。但它不一定适合普通评测，目前实测样本较少，流程尚未得到充分验证。欢迎通过 [Issues](https://github.com/GameChicks/gamechicks-cover/issues) 提交案例，帮助继续调试和改进。

### 3. 两阶段图像生成

第一阶段只生成底图，确认产品、背景、光影、构图和留白；底图不出现最终中文标题、下划线、标签或装饰。第二阶段以底图为视觉参考，让图像模型把标题和少量装饰与画面一起融合完成。这样能避免本地后贴字与画面割裂，也保留了可重跑、可定位的问题边界。

### 4. 双比例原生构图

`4:3` 横版与 `3:4` 竖版分别设计，不是把同一张封面硬裁切。横版优先用短、强的标题建立第一视觉；竖版可承载稍完整的信息，但会重新安排标题块、主体与背景层次。

### 5. 可追溯交付与质检

每次执行都会保留方案、四份 prompt 和生成记录。质检会检查文字是否准确、产品是否保真、标题是否足够大、装饰是否同源、两种比例是否各自成立，以及是否误用旧项目元素或编造事实。

## 工作流程

![GameChicks Cover Skill 工作流程：读取稿件、提炼钩子、抽帧、双比例底图、融合成稿、质检重跑](assets/workflow-image2.png)

（流程图由 image2 生成。）
实际执行时，`4:3` 与 `3:4` 会分别规划；底图与成稿也会分两阶段生成，以便保留成功部分并只重跑失败项。

## 运行依赖

### FFmpeg：视频抽帧所需

[FFmpeg](https://ffmpeg.org/download.html) 是一套开源音视频处理工具。本 Skill 使用 `ffprobe` 读取视频时长、分辨率等信息，并使用 `ffmpeg` 解码视频、抽取候选帧；如果只提供图片而不提供视频，可以不使用抽帧流程。

安装后请确认 `ffmpeg` 与 `ffprobe` 已加入系统 `PATH`：

```bash
ffmpeg -version
ffprobe -version
```

常见安装方式：

- Windows：从 [FFmpeg 官方下载页](https://ffmpeg.org/download.html) 进入 Windows builds，解压后将 `bin` 目录加入 `PATH`。
- macOS：使用 Homebrew 执行 `brew install ffmpeg`。
- Ubuntu / Debian：执行 `sudo apt update && sudo apt install ffmpeg`。

> [!CAUTION]
> 4K 视频解码和批量抽帧会明显占用 CPU。作者在 小新Pro16 2021 with Ryzen 5 5600H 上测试 4K 100mbps母带视频成稿时，抽帧阶段会长时间达到 100% CPU 利用率。当前建议优先上传低于 4K 的视频，或先自行生成较低分辨率的代理文件。该问题已知，正在尝试把流程改为「预压缩/转码 → 精炼为短 clip → 再抽帧」，以降低设备性能压力。

### 图像生成能力

需要在具备图像生成或图生图能力的 Agent 中运行。当前流程会使用真实产品图、视频帧和前一阶段底图作为参考，因此仅有文本能力的环境无法完成最终四张图片的交付。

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
使用 $gamechicks-cover 为这期「产品名字」评测做封面。
视频路径：「在文件夹中复制的视频地址」
完整文案路径，当然也可以直接粘贴文案到聊天框：「稿件地址」
项目模式：「普通 / 高设计感」
产品图片目录：「产品图地址」
如果没有产品图，请说明：这次没有单独的产品图片，请从视频中抽帧锁定产品结构。
视频标题：《视频标题》
```

为了得到稳定结果，尽量提供：

- 视频标题、完整文案稿件；
- 产品图片、透明 PNG、实拍照片、Logo 或关键截图；
- 若有视频，提供成片或 B-roll，以便从真实画面中选择证据；
- 明确的限制，例如是否可出现人物、是否已有背景素材、是否允许高设计感模式。

Skill 会在当前项目的 `runs/<timestamp>-<slug>/` 目录中归档方案、prompt、图片与生成记录。该目录默认不应提交到 Git。

## 当前已知问题

- 产品保真仍受图像模型能力影响，尤其是镜头、按键、屏幕、接口、Logo、型号字样和机械结构；关键产品必须提供多角度高清参考。
- 图像模型可能对产品和视频帧进行过度锐化，出现 HDR 边缘、塑料感、纹理过密或商业渲染感。Skill 已加入反过锐约束，但image 2默认风格就如此，估计要等到下一代模型改善了。
- 中文标题可能出现错字、漏字或奇怪笔画；连续失败时应缩短标题、减少层级，不应把错误文字版本作为完成品，目前skill有自检流程，所以小问题它会自己改，如果一直这样判定为新模型抽风（我chovy不是你上新模型给我测试好了呀）。
- `4:3` 与 `3:4` 偶尔会被模型错误输出为其他比例，尤其需要留意上方提到的新版 ChatGPT Work + 5.6 模型组合。
- 本版本是第一次公开 Release，尚未覆盖所有操作系统、硬件、视频编码和 Agent 环境。请通过 [Issues](https://github.com/GameChicks/gamechicks-cover/issues) 提交问题，越完整的复现信息越容易修复。

## 目录结构

```text
SKILL.md                         Skill 入口与完整约束
agents/openai.yaml               Codex 展示与默认触发提示
references/agent-native-flow.md  Agent 自主执行 SOP
references/cover-rules.md        视觉规则、提示词骨架与质检项
references/high-design-mode.md   高设计感项目的边界与可复用结构
assets/                          Banner、工作流程图与例图
NOTICE                           素材与商标说明、致谢
```

## 致谢

本项目的灵感与 Skill 架构设计参考了 [oil-cover](https://github.com/oil-oil/oil-cover)：特别是以 Skill 为载体组织视觉规范、流程文档和 Agent 自主执行的工程化思路。感谢其作者 [@oil-oil](https://github.com/oil-oil)。

`gamechicks-cover` 在此基础上做了独立的内容定位与规则设计：以 B 站和跨平台数码内容创作者为核心，强调真实产品/场景证据、为面向人群的不同进行了特调提示词、整理了游戏鸡GameChicks过往的所有使用过或者弃用过的封面蒸馏、产品保真度、双比例原生构图，以及由图像模型完成文字与画面的一体化生成。

## 权利说明

仓库代码与文档采用 MIT License。运行时使用的品牌 Logo、产品图、视频帧、人物和其他素材应由使用者确保拥有必要权利；它们不随本仓库提供，也不代表任何品牌合作或背书。详见 [NOTICE](NOTICE)。

## Contributors

- [GameChicks](https://github.com/GameChicks)：项目作者、规则设计与实测。
- **Codex（OpenAI）**：提示词撰写与 image2 生成。

## License

[MIT](LICENSE) © 2026 GameChicks
