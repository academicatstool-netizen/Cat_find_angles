<div align="center">

[English](README.md) · **中文**

<img src="assets/cover-zh.png" alt="AcademiCats · Find Angles" width="100%">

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

> ### 🪶 这是 [**AcademiCats**](https://academicats.com) **未来正式版能力的开源预览**
> **说明：** 与家族里其他 skill 不同，「找方向」这一能力**目前的 AcademiCats 产品里还没有**——它计划在未来的正式版中上线。本开源 skill 是这一步（把主题拆成研究方向）的早期、自包含版本，你现在就能直接在自己的 AI 上运行：Claude、ChatGPT 或 DeepSeek 皆可。

---

## ✨ 它能做什么

🧭 **拓宽广度但不跑题** —— 它把你主题下**真正不同**的研究脉络梳理出来（4–8 条），同时让每一条方向都牢牢锚定在你自己的措辞上。绝不会从「AR 游戏」飘到「医疗健康中的游戏化」——而这正是它要防住的失败模式。

🌳 **是一棵树，不是一张清单** —— 每条大方向再展开成 4–7 个具体子角度，让你既看见森林，也看见真正能动手做的那几项研究。

🔍 **每个节点都自带搜索查询** —— 每条方向和子角度都附一条真实可用的学术库查询，直接粘进 **Paper Search**（或 Google Scholar / PubMed）就能把这个角度的论文拉出来。

🚫 **绝不编造结论** —— 它只提出方向和用于探究的查询，绝不声称某篇论文或某个结论存在。纯推理——完全离线可用，任何模型都能跑。

<br>

## 🎬 演示

<div align="center">
<img src="assets/findAngles_large.gif" alt="Find Angles 实际运行" width="100%">
</div>

> *「帮我找 XR experience 的研究方向。」*

它在内部跑一条三段式管线（拆解 → 扩展 → 构建），返回一棵**固定格式的方向树**——无论哪个模型运行，形状都一样：

> ## 🧭 研究方向：XR experience
>
> **核心词：** XR experience · extended reality · user experience · **意图：** 探索型
>
> ### 1. XR 用户体验的测量 ⭐
> 如何有效刻画扩展现实中的用户体验——临场感、舒适度、可用性。
> **关键词：** extended reality · user experience · presence · questionnaire
> 🔍 `extended reality user experience measurement presence`
> - **1a · 临场感与沉浸的测量** —— 分离出 XR 特有的体验驱动因素 · 🔍 `extended reality presence immersion questionnaire`
> - **1b · 晕动症与舒适度** —— XR 中最主要的体验失败模式 · 🔍 `extended reality cybersickness comfort user experience`
> - **1c · 标准化 XR 体验量表** —— 哪些量表能有效刻画它 · 🔍 `extended reality user experience questionnaire validation`
>
> ### 2. 博物馆与文化遗产中的 XR 体验
> …
>
> ---
> 🧭 6 条方向 · 26 个子角度 · 推荐 ⭐ #1 →「XR 用户体验的测量」· 把任意 🔍 查询粘进 Paper Search 或数据库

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

一条三段式管线 —— **拆解 → 扩展 → 构建方向** —— 是我们正在为完整产品打造的「Query Understanding」引擎的预览，在一轮里作为顺序推理逐段执行。

|  | Find Angles（本 skill） | [AcademiCats *(规划中)* →](https://academicats.com) |
|---|:---:|:---:|
| ⚡ **速度** | 数秒（一次模型推理） | 数秒 —— 流式、逐方向 |
| 锚定、不跑题的方向 | ✅ | ✅ |
| 每个节点自带可用查询 | ✅ | ✅ |
| 一键「搜索该方向」 | 粘进 Paper Search | ✅ 端到端 |
| 方向历史保存 | — | ✅ |
| 精致的网页与移动端 | — | ✅ |

## 🐱 AcademiCats 技能家族

四个开源 skill，串起一条完整的研究工作流——按需安装其一或全部：

- 🧭 **Find Angles** *（你在这里）* —— 把主题变成研究方向
- 🔍 [论文检索](https://github.com/academicatstool-netizen/Cat_paper_search) —— 找文献、读文献
- ✍️ [文献写作台](https://github.com/academicatstool-netizen/Cat_synthesis_lab) —— 用你的文献写出有据可查的成稿
- 🧪 [模拟同行评审](https://github.com/academicatstool-netizen/Cat_paper_review) —— 对你自己的草稿做同行评审

**一次装齐** —— clone 任意一个仓库后运行 `bash install.sh`。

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
