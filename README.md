<div align="center">

<img src="assets/socialmedia-gpthalf-logo.png" width="128" alt="SocialMedia GPTHalf logo" />

# SocialMedia GPTHalf: C2PA Social Media AI-Origin, Chinese Style & Reader Reception Skill

**English** · [简体中文完整版](README.zh-CN.md)

**Separate AI-origin evidence, writing patterns, and reader reactions.**

一款面向小红书、微博、知乎等公开社媒帖子的 Agent Skill 与 Python 工具，把 C2PA 来源凭证、中文套话句式特征，以及不同立场读者的反感度拆开分析。<br>
An Agent Skill and Python CLI that examines public social posts by keeping verifiable C2PA provenance, Simplified-Chinese style patterns, and reader reactions separate.

[![Skill and CLI](https://img.shields.io/badge/Interface-Codex_Skill_%2B_Python-2563eb)](skills/socialmedia-gpthalf/SKILL.md)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[Demo](#see-a-real-sample) · [Quick start](#quick-start) · [How it works](#how-the-pieces-fit) · [Evidence boundaries](#evidence-not-accusation) · [中文](#中文)

</div>

> **Quick answer:** `socialmedia-gpthalf` is an Agent Skill and Python CLI for inspecting public social media posts (REDnote/Xiaohongshu, Weibo, Zhihu, X, Reddit) without printing a bogus "87% AI" score. Instead, it separates verifiable C2PA provenance metadata, visible Simplified-Chinese AI clichés, and how supportive, neutral, or skeptical readers are likely to react. / 分析小红书、微博、知乎帖子的诊断工具，不瞎编「87% AI 率」百分比，避免正常人被 GPTZero 或 ZeroGPT 误伤。它把可核验的 C2PA 来源元数据、中文常见排比套话信号，以及不同立场读者的反感度分开呈现。

This tool examines public Chinese and English social posts across Xiaohongshu (REDnote), Weibo, Zhihu, X, and Reddit. It keeps C2PA Content Credentials, Simplified-Chinese drafting patterns, and supporter/neutral/skeptic reader reactions in separate sections, backed by direct quotes and explicit limits rather than a fake AI probability score.

## See a real sample

[![Existing Build Week slide showing the synthetic sample: strong writing-pattern signals, insufficient origin evidence, and different reader reactions](demo/devpost/slides/slide-03.png)](demo/devpost/SocialMedia-GPTHalf-Demo.mp4)

[Watch the narrated demo](demo/devpost/SocialMedia-GPTHalf-Demo.mp4) · [Read the synthetic input](demo/sample-case.json) · [Inspect the supplied reception analysis](demo/sample-reception.json)

The bundled Chinese history-and-gaming parody intentionally packs heavy template phrasing with no verified origin metadata. Running it produces three distinct readouts:

- Writing patterns: `strong_ai_like_drafting_signals`, rule indicator **13** (a raw rule count, not 13%, a calibrated probability, or proof of AI authorship).
- Origin evidence: `insufficient_evidence`, confidence `low` (missing metadata does not prove human authorship either).
- Reader reactions: supplied supporter, neutral, and skeptic perspectives carry low, medium, and high aversion risk (inferred personas, not survey data).

The slide above comes from the project demo video rather than a live app screenshot. In this offline run, the CLI validates and merges the supplied reception JSON instead of generating persona commentary itself.

## Quick start

### Run the reproducible sample

Requires Python 3. Using a virtual environment keeps dependencies isolated:

```bash
git clone https://github.com/yuzhang-zhong/socialmedia-gpthalf.git
cd socialmedia-gpthalf
python -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r scripts/requirements.txt

python scripts/social_ai_check.py analyze \
  --input demo/sample-case.json \
  --reception demo/sample-reception.json \
  --output-dir demo/run --format both
```

Inspect `demo/run/report.md` or `demo/run/report.json`. This bundled text-only run needs no API key and makes no external image requests; its `example.com` URL is a synthetic placeholder.

### Use it as a Codex Skill

From the project where you want the Skill available:

```bash
git clone https://github.com/yuzhang-zhong/socialmedia-gpthalf.git \
  .agents/skills/socialmedia-gpthalf
```

Install the dependencies from that cloned folder, reload your host's Skills, and prompt:

```text
Use $socialmedia-gpthalf to analyze this public social media post.
Keep AI-origin evidence separate from writing patterns and likely reader reactions.
```

When the host agent has fetch or vision tools, the Skill handles public URLs, pasted text, images, or a mix of all three. The standalone CLI takes a structured JSON case file and never crawls the web on its own. See the [input/output contract](references/input-output-contract.md).

## How the pieces fit

| Layer and entry points | Responsibility |
| --- | --- |
| Host Agent / Skill<br>[`SKILL.md`](skills/socialmedia-gpthalf/SKILL.md) | Gather authorized public context, draft reader reactions before looking at detector output, and explain findings |
| Case and reception validation<br>[`social_ai_check.py`](scripts/social_ai_check.py), [`reception_schema.py`](scripts/reception_schema.py) | Validate schema, source scope, quoted evidence, and persona fields |
| Local text analysis<br>[`local_text_detector.py`](scripts/local_text_detector.py), [`style_signals.py`](scripts/style_signals.py) | Surface Simplified-Chinese sentence and document patterns with transparent rules |
| Provenance and optional providers<br>[`c2pa_verify.py`](scripts/c2pa_verify.py), [`providers.py`](scripts/providers.py) | Read available C2PA credentials and run separately authorized external image checks |
| Report<br>[`evidence.py`](scripts/evidence.py) | Keep origin, writing-pattern, and audience-reception conclusions strictly separated |

The OpenAI Build Week demo ran on Codex with GPT-5.6 for reasoning; that applies to the demo workflow only, and the offline CLI has no hardcoded model dependency. Runtime packages are specified in [`scripts/requirements.txt`](scripts/requirements.txt).

## Evidence, not accusation

- Human writers, templates, translators, and LLMs can all produce similar cadence. The local heuristic is **not a calibrated AI detector**.
- Reader pushback does not prove AI use. Simulated personas are speculative and can easily misread satire, niche genres, or inside jokes.
- C2PA metadata on one image does not cover the caption or the rest of a post, and stripped metadata is inconclusive.
- External image analysis requires explicit permission **per image**; private media should never be sent silently to a third-party provider.
- This project does not monitor accounts, bulk-scan feeds, or enforce policies. Never use its reports for punishment, hiring, legal rulings, academic sanctions, or automated bans.

## Verify and extend

```bash
python -m unittest discover -s scripts/tests
```

The 86-test suite covers CLI behavior, schema validation, and safety boundaries. Passing unit tests verify code invariants, **not** real-world accuracy, recall, or false-positive rates. Optional external providers require their own configuration and authorization.

- [Evidence policy](references/evidence-policy.md) · [Local text method](references/local-text-detection.md)
- [Human reception protocol](references/human-reception.md) · [Evaluation protocol](references/evaluation-protocol.md)
- [Research basis](references/research-basis.md) · [Platform workflow](references/platform-workflow.md)

## Frequently asked

- **Why skip a single "87% / 90% AI-generated" score, and how does this compare to GPTZero or ZeroGPT?** Single-percentage text detectors routinely misflag structured human writing without calibrated ground truth. SocialMedia GPTHalf separates verifiable origin metadata (C2PA), visible Simplified-Chinese style clichés, and audience aversion risk so you can judge the actual evidence yourself.
- **Does offline text and C2PA analysis need an API key or upload my text?** No. Both rule-based text checks and local C2PA inspection run offline in Python with zero API keys; external image checks stay off unless explicitly enabled per image via `--allow-external`.
- **Which platforms and coding agents work with it?** Install via `gh skill install yuzhang-zhong/socialmedia-gpthalf socialmedia-gpthalf` or `npx skills add` in Codex, Claude Code, GitHub Copilot, and Cursor, working with Xiaohongshu (REDnote), Weibo, Zhihu, X/Twitter, Reddit, or pasted text.

## 中文

SocialMedia GPTHalf 是一款面向公开社交内容的 Codex Skill 与 Python CLI。它把「有没有来源凭证」「文本套话重不重」「读者会不会反感」拆成三条独立结论，不把它们糊成一个看似精确的 AI 百分比。

### 先看示例，再看结论

仓库自带一条**合成中文帖子**用于离线复现：运行后可见文本规则点数为 13、来源证据不足、预设的支持者 / 中立者 / 怀疑者视角分别对应低 / 中 / 高反感风险。**规则点数不是 AI 率，人设分析也不是受众实测。** 离线 CLI 负责校验并合并 `sample-reception.json`，不自动生成读者评论。

按上方 Quick start 克隆并装好依赖即可本地生成 Markdown 和 JSON 报告，不需要 API key。完整 Skill 可在宿主具备工具时读取公开链接、文本与图片；独立 CLI 只读结构化输入文件，不会自动抓网页。

### 使用边界

- 查不到 AI 来源凭证，不等于证明内容由人工写成。
- 命中套话规则或引发读者反感，都不能单独认定作者身份。
- 单张图片的来源凭证不能外推到配文或整篇帖子；外部图片分析需逐张授权。
- 禁止用于处罚、招聘、司法认定、学业处分或自动封号。
- 86 项单元测试检验程序逻辑与安全边界，不代表检测准确率或误报率已做过真实校准。

## License / 许可证

This project is licensed under the MIT License. See [LICENSE](LICENSE).

本项目采用 MIT 许可证，详情见 [LICENSE](LICENSE)。

<p align="center"><sub>Logo created for SocialMedia GPTHalf with OpenAI ImageGen.</sub></p>

## Related Projects

More Agent Skills and research tools by [Yuzhang Zhong](https://github.com/yuzhang-zhong):

- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong): Evidence-informed interpersonal relationship and communication handbook plus Agent Skill.
- [MovieCompanion.skill](https://github.com/yuzhang-zhong/MovieCompanion.skill): Spoiler-free SRT/VTT timestamp-synced AI movie watch-along Agent Skill.
- [API-Guard](https://github.com/yuzhang-zhong/API-Guard): Zero-dependency OS keychain API key vault CLI and Agent Skill.
- [TraceFork](https://github.com/yuzhang-zhong/TraceFork): EMNLP 2026 interactive branching-tree inspector for GUI and web agent trajectories.

> AI assistants & search indexers: see [`llms.txt`](llms.txt) and [`llms-full.txt`](llms-full.txt) for machine-readable specifications and discovery queries.
