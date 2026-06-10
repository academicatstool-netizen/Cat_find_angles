<div align="center">

**English** · [中文](README.zh-CN.md)

<img src="assets/cover.png" alt="AcademiCats · Find Angles" width="100%">

<br>

# 🐱 Find Angles

**Turn one vague topic into a map of the field — distinct research directions, concrete sub-angles, and a search query for each. For when you have a topic but don't know where to focus.**

<br>

[![License: MIT](https://img.shields.io/badge/License-MIT-13C2C2.svg)](LICENSE)
&nbsp;[![Claude](https://img.shields.io/badge/Claude-13C2C2.svg)](https://claude.com/claude-code)
&nbsp;[![ChatGPT](https://img.shields.io/badge/ChatGPT-13C2C2.svg)](https://chatgpt.com)
&nbsp;[![DeepSeek](https://img.shields.io/badge/DeepSeek-13C2C2.svg)](https://chat.deepseek.com)
&nbsp;[![Full product](https://img.shields.io/badge/full%20product-academicats.com-13C2C2.svg)](https://academicats.com)

</div>

---

> ### 🪶 A free, open-source **preview** of a capability coming to [**AcademiCats**](https://academicats.com)
> **Note:** unlike the other skills in this family, direction-finding **isn't in the current AcademiCats product yet** — it's planned for a future official release. This open skill is an early, self-contained version of that first step — turning a topic into research directions — that you can already run today on your own AI: Claude, ChatGPT, or DeepSeek.

---

## ✨ What it does

🧭 **Breadth without drift** — it maps the genuinely *distinct* lines of work on your topic (4–8 of them), while keeping every direction anchored to your own words. No wandering from "AR games" into "gamification in healthcare" — the failure mode it's built to prevent.

🌳 **A tree, not a list** — each big direction expands into 4–7 concrete sub-angles, so you can see both the forest and the specific studies you could actually run.

🔍 **Every node ships a search query** — each direction and sub-angle comes with a real academic-database query you can paste straight into **Paper Search** (or Google Scholar / PubMed) to pull the papers for that angle.

🚫 **No made-up findings** — it proposes directions and the queries to investigate them; it never claims a paper or result exists. Pure reasoning — runs fully offline, on any model.

<br>

## 🎬 Demo

<div align="center">
<img src="assets/findAngles_large.gif" alt="Find Angles in action" width="100%">
</div>

> *"find angles for XR experience"*

It runs a three-stage pipeline internally (decompose → expand → build) and returns a **fixed-shape directions tree** — the same shape no matter which model runs it:

> ## 🧭 Research directions for: XR experience
>
> **Core terms:** XR experience · extended reality · user experience · **Intent:** exploratory
>
> ### 1. Measuring XR user experience ⭐
> How to validly capture user experience in extended reality — presence, comfort, usability.
> **Keywords:** extended reality · user experience · presence · questionnaire
> 🔍 `extended reality user experience measurement presence`
> - **1a · Presence & immersion measures** — isolates the XR-specific driver of experience · 🔍 `extended reality presence immersion questionnaire`
> - **1b · Cybersickness & comfort** — the dominant UX failure mode in XR · 🔍 `extended reality cybersickness comfort user experience`
> - **1c · Standardized XR UX questionnaires** — which scales validly capture it · 🔍 `extended reality user experience questionnaire validation`
>
> ### 2. XR experience in museums & cultural heritage
> …
>
> ---
> 🧭 6 directions · 26 sub-angles · recommended ⭐ #1 → "Measuring XR user experience" · paste any 🔍 query into Paper Search or a database

Every title carries one of your core terms; nothing drifts into an unrelated field; and **"paste 1b into Paper Search"** is all it takes to start pulling real papers for that angle.

<br>

## 🚀 Get started — pick your platform

Pick whichever AI you use; each setup takes under a minute.

**🖥️ Claude Code** — runs locally, triggers itself
```bash
mkdir -p ~/.claude/skills
git clone https://github.com/academicatstool-netizen/Cat_find_angles.git ~/.claude/skills/find-angles
```
Restart Claude Code, then just ask — *"help me find research directions for …"*

**🌐 Claude (web / desktop app)** — download **[`find-angles.skill`](find-angles.skill)**, then upload it under **Settings → Capabilities → Skills**. Ask in any chat.

**🤖 ChatGPT** — open **[`PORTABLE_PROMPT.md`](PORTABLE_PROMPT.md)** and paste it into a **Custom GPT**'s *Instructions* (or just send it as your first message). Then send your topic.

**💬 DeepSeek / any other model** — paste **[`PORTABLE_PROMPT.md`](PORTABLE_PROMPT.md)** as the **system prompt** (or first message). Then send your topic.

> ✅ **No web access needed** — Find Angles is pure reasoning, so it runs fully on any model, online or off. You bring the topic; it never needs to look anything up.

<br>

## 💙 What's inside

A three-stage pipeline — **decompose → expand → build directions** — a preview of the "Query Understanding" engine we're building into the full product, run as sequential reasoning passes in one turn.

|  | Find Angles (this skill) | [AcademiCats *(planned)* →](https://academicats.com) |
|---|:---:|:---:|
| ⚡ **Speed** | seconds (one model pass) | seconds — streamed, per-direction |
| Anchored, drift-free directions | ✅ | ✅ |
| Ready-to-run search query per node | ✅ | ✅ |
| One-click "search this direction" | paste into Paper Search | ✅ end-to-end |
| Saved direction history | — | ✅ |
| Polished web & mobile app | — | ✅ |

## 🐱 The AcademiCats skill family

Four open skills that chain into one research workflow — install any or all:

- 🧭 **Find Angles** *(you are here)* — turn a topic into research directions
- 🔍 [Paper Search](https://github.com/academicatstool-netizen/Cat_paper_search) — find & read papers
- ✍️ [Synthesis Lab](https://github.com/academicatstool-netizen/Cat_synthesis_lab) — write grounded papers from your sources
- 🧪 [Paper Review](https://github.com/academicatstool-netizen/Cat_paper_review) — peer-review your own draft

**Install all at once** — clone any one repo, then run `bash install.sh`.

## 🙋 FAQ

- **What are all these files?** Use just one path above — a git clone (Claude Code), the `.skill` file (Claude web/desktop), or `PORTABLE_PROMPT.md` (ChatGPT/DeepSeek). `SKILL.md` and `references/` are internals your assistant loads for you — no need to open them.
- **It didn't trigger?** Restart Claude Code after installing, and phrase your message as a task — *"find research directions for …"*, *"what angles can I take on …"*.
- **Does it find papers?** No — it maps *directions* and hands you a search query for each. Pair it with **Paper Search** to pull the real papers for any direction.
- **Which model?** Any strong model works — Claude Sonnet/Opus, GPT‑4o/o‑series, or DeepSeek‑V3/R1 give the best results.
- **Private & free?** It runs on your own AI — no account, nothing sent to us, no web access required.

<div align="center">
<br>

### Want the whole research workflow?
**→ [academicats.com](https://academicats.com) ←**

*🚀 The full product is in **open beta** — free to try right now.*

<br>

Made with 💙 by the [AcademiCats](https://academicats.com) team · [MIT License](LICENSE)

</div>
