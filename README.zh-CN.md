<div align="center">

[English](README.md) · **中文**

<img src="assets/logo.png" alt="AcademiCats · Find Angles" width="96">

<br>

# 🐱 研究方向发现

**把一个模糊的主题变成整片领域地图 —— 彼此不同的研究方向、具体的子角度，每个节点都配一条可直接搜索的学术查询。专为「有题目、却不知从哪下手」准备。**

<br>

[![License: MIT](https://img.shields.io/badge/License-MIT-13C2C2.svg)](LICENSE)
&nbsp;[![Claude](https://img.shields.io/badge/Claude-13C2C2.svg)](https://claude.com/claude-code)
&nbsp;[![ChatGPT](https://img.shields.io/badge/ChatGPT-13C2C2.svg)](https://chatgpt.com)
&nbsp;[![DeepSeek](https://img.shields.io/badge/DeepSeek-13C2C2.svg)](https://chat.deepseek.com)
&nbsp;[![Full product](https://img.shields.io/badge/完整产品-academicats.com-13C2C2.svg)](https://academicats.com)

</div>

---

> ### 🪶 这是 [**AcademiCats**](https://academicats.com) 的**开源轻量版**（正式版现处公测，免费试用）
> 完整产品在 **[academicats.com](https://academicats.com)** —— 一个 AI 研究工作台，带你从*找方向*一路走到*检索、阅读、写作、自审*。本 skill 把整条工作流的**第一步**——把主题拆成方向——免费开源，自包含、可直接在你自己的 AI 上运行：Claude、ChatGPT 或 DeepSeek 皆可。

---

## ✨ 它能做什么

🧭 **拓宽广度但不跑题** —— 它把你主题下**真正不同**的研究脉络梳理出来（4–8 条），同时让每一条方向都牢牢锚定在你自己的措辞上。绝不会从「AR 游戏」飘到「医疗健康中的游戏化」——而这正是它要防住的失败模式。

🌳 **是一棵树，不是一张清单** —— 每条大方向再展开成 4–7 个具体子角度，让你既看见森林，也看见真正能动手做的那几项研究。

🔍 **每个节点都自带搜索查询** —— 每条方向和子角度都附一条真实可用的学术库查询，直接粘进 **Paper Search**（或 Google Scholar / PubMed）就能把这个角度的论文拉出来。

🚫 **绝不编造结论** —— 它只提出方向和用于探究的查询，绝不声称某篇论文或某个结论存在。纯推理——完全离线可用，任何模型都能跑。

<br>

## 🎬 演示

> *「我想研究 AR 游戏与玩家投入，但不确定该从哪个角度切入。」*

它在内部跑一条三段式管线（拆解 → 扩展 → 构建），返回一棵**固定格式的方向树**——无论哪个模型运行，形状都一样：

> ## 🧭 研究方向：AR 游戏与玩家投入
>
> **核心词：** AR 游戏 · 增强现实 · 玩家投入 · **意图：** 探索型
>
> ### 1. AR 游戏中的投入机制 ⭐
> AR 特有的要素（空间临场感、具身性）如何驱动玩家投入。
> **关键词：** augmented reality · presence · flow · engagement
> 🔍 `augmented reality games player engagement presence flow`
> - **1a · 空间临场感与沉浸** —— 分离出 AR 特有的投入驱动因素 · 🔍 `augmented reality games spatial presence immersion`
> - **1b · AR 游玩中的心流状态** —— 检验 AR 维持心流是否与屏幕游戏不同 · 🔍 `augmented reality games flow state player`
> - **1c · AR 投入度的测量** —— 哪些量表能有效刻画它 · 🔍 `player engagement questionnaire augmented reality validation`
>
> ### 2. 基于位置的 AR 游戏与投入
> …
>
> ---
> 🧭 6 条方向 · 26 个子角度 · 推荐 ⭐ #1 →「AR 游戏中的投入机制」· 把任意 🔍 查询粘进 Paper Search 或数据库

每个标题都带着你的核心词；没有任何一条飘到不相关的领域；而**「把 1b 粘进 Paper Search」**就能开始为这个角度拉真实论文。

<br>

## 🚀 开始使用 —— 选你的平台

用哪个 AI 就选哪条路，每种配置都不到一分钟。

**🖥️ Claude Code** —— 本地运行，自动触发
```bash
mkdir -p ~/.claude/skills
git clone https://github.com/academicatstool-netizen/Cat_find_angles.git ~/.claude/skills/find-angles
```
重启 Claude Code，然后直接问 —— *「帮我找一下……的研究方向」*

**🌐 Claude（网页 / 桌面端）** —— 下载 **[`find-angles.skill`](find-angles.skill)**，在 **Settings → Capabilities → Skills** 里上传。任意对话中即可使用。

**🤖 ChatGPT** —— 打开 **[`PORTABLE_PROMPT.md`](PORTABLE_PROMPT.md)**，粘进 **Custom GPT** 的 *Instructions*（或直接作为第一条消息发送）。然后发你的主题。

**💬 DeepSeek / 任意其他模型** —— 把 **[`PORTABLE_PROMPT.md`](PORTABLE_PROMPT.md)** 作为 **system prompt**（或第一条消息）粘贴。然后发你的主题。

> ✅ **无需联网** —— Find Angles 是纯推理，任何模型在线离线都能完整运行。你给主题，它从不需要去查任何东西。

<br>

## 💙 内部构造

一条三段式管线 —— **拆解 → 扩展 → 构建方向** —— 提炼自完整产品背后同一套「Query Understanding」引擎，在一轮里作为顺序推理逐段执行。

|  | Find Angles（本 skill） | [AcademiCats 完整产品 →](https://academicats.com) |
|---|:---:|:---:|
| ⚡ **速度** | 数秒（一次模型推理） | 数秒 —— 流式、逐方向 |
| 锚定、不跑题的方向 | ✅ | ✅ |
| 每个节点自带可用查询 | ✅ | ✅ |
| 一键「搜索该方向」 | 粘进 Paper Search | ✅ 端到端 |
| 方向历史保存 | — | ✅ |
| 精致的网页与移动端 | — | ✅ |

## 🐱 AcademiCats skill 家族

可串成一条完整研究工作流的开源 skill —— 按需安装：

- 🧭 **Find Angles** *(你在这里)* —— 把主题变成研究方向
- 🔍 [Paper Search](https://github.com/academicatstool-netizen/Cat_paper_search) —— 找文献、读文献
- ✍️ [Synthesis Lab](https://github.com/academicatstool-netizen/Cat_synthesis_lab) —— 用你的来源写出有据可循的文稿
- 🧪 [Paper Review](https://github.com/academicatstool-netizen/Cat_paper_review) —— 给你自己的草稿做同行评审

**一次装齐** —— 克隆任意一个仓库，然后运行 `bash install.sh`。

## 🙋 常见问题

- **这些文件都是干嘛的？** 上面三条路任选其一即可 —— git clone（Claude Code）、`.skill` 文件（Claude 网页/桌面）、或 `PORTABLE_PROMPT.md`（ChatGPT/DeepSeek）。`SKILL.md` 和 `references/` 是助手自动加载的内部文件，无需打开。
- **没触发？** 安装后重启 Claude Code，把消息写成任务式 —— *「帮我找……的研究方向」*、*「……这个题目能从哪些角度切入」*。
- **它会找论文吗？** 不会 —— 它梳理*方向*，并为每个方向给你一条搜索查询。配合 **Paper Search** 即可把任意方向的真实论文拉出来。
- **用哪个模型？** 任意强模型都行 —— Claude Sonnet/Opus、GPT‑4o/o 系列、或 DeepSeek‑V3/R1 效果最好。
- **隐私 & 免费？** 它跑在你自己的 AI 上 —— 无需账号、不向我们发送任何数据、也不需要联网。

<div align="center">
<br>

### 想要完整的研究工作流？
**→ [academicats.com](https://academicats.com) ←**

*🚀 完整产品正在**公测** —— 现在即可免费试用。*

<br>

由 [AcademiCats](https://academicats.com) 团队用 💙 打造 · [MIT License](LICENSE)

</div>
