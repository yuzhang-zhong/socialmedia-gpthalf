<div align="center">

<img src="assets/socialmedia-gpthalf-logo.png" width="128" alt="SocialMedia GPTHalf logo" />

# SocialMedia GPTHalf

**Separate origin evidence, writing patterns, and reader reactions on public social posts.**

**English** · [简体中文](README.zh-CN.md)

[![Skill and CLI](https://img.shields.io/badge/Interface-Codex_Skill_%2B_Python-2563eb)](skills/socialmedia-gpthalf/SKILL.md)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[Sample](#see-a-sample) · [Quick start](#quick-start) · [Evidence boundaries](#evidence-boundaries)

</div>

Many AI detectors take a social media post and hand back a single headline number like "87% AI." That blurs together very different kinds of evidence and regularly mislabels structured human writing.

SocialMedia GPTHalf is an open Python CLI and Agent skill built to evaluate social post AI-origin vs clichés without fake percentage scores. Instead of merging everything into one opaque number, it splits the review into three separate questions:

1. **Origin & C2PA provenance**: Is there verifiable origin metadata attached to the media (C2PA Content Credentials)?
2. **Chinese AI style & style signals**: Does the wording rely on familiar drafting templates or Simplified-Chinese phrasing patterns?
3. **Reader reception**: How might supportive, neutral, and skeptical readers react to the post?

Each section stays backed by direct quotes and explicit limits so you can inspect C2PA provenance, Chinese style signals, and reader reception yourself across Xiaohongshu (REDnote), Weibo, Zhihu, X, and Reddit.

[Watch the analysis](https://yuzhang-zhong.github.io/socialmedia-gpthalf/#exhibit) · [Run the text-only example](https://yuzhang-zhong.github.io/socialmedia-gpthalf/#start)

[Why is 13 not a percentage?](https://yuzhang-zhong.github.io/socialmedia-gpthalf/#score) The synthetic post accumulates 13 points under local writing rules. Its origin result is insufficient_evidence. Report the passages that triggered the rules and keep that result alongside them. There is no calibrated authorship probability.

<a id="see-a-real-sample"></a>
## See a sample

[<img src="demo/devpost/slides/slide-03.png" width="568" alt="Existing Build Week slide showing the synthetic sample: strong writing-pattern signals, insufficient origin evidence, and different reader reactions" />](demo/devpost/SocialMedia-GPTHalf-Demo.mp4)

[Watch the narrated demo](demo/devpost/SocialMedia-GPTHalf-Demo.mp4) · [Read the synthetic input](demo/sample-case.json) · [Inspect the supplied reception analysis](demo/sample-reception.json)

The bundled Chinese history-and-gaming parody packs heavy template phrasing with no verified origin metadata. Running it produces three separate readouts:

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

When your host agent has fetch or vision tools, the Skill works with public URLs, pasted text, images, or a mix of all three. The standalone CLI reads a structured JSON case file and never crawls the web on its own (see the [input/output contract](references/input-output-contract.md)).

<a id="evidence-not-accusation"></a>
## Evidence boundaries

- Human writers, templates, translators, and language models can all produce similar cadence. The local rule count is not a calibrated AI probability.
- Reader pushback does not prove AI use. Simulated personas are speculative and can easily misread satire, niche genres, or inside jokes.
- C2PA metadata on one image does not cover the caption or the rest of a post, and stripped or missing metadata is inconclusive.
- External image analysis stays off unless you grant explicit permission per image; private media should never be uploaded silently to a third-party provider.
- This project does not monitor accounts, bulk-scan feeds, or enforce policies. Never use its reports for punishment, hiring, legal rulings, academic sanctions, or automated bans.

<a id="how-the-pieces-fit"></a>
<a id="verify-and-extend"></a>
<details>
<summary>Architecture, tests, and reference docs</summary>

The host agent ([`SKILL.md`](skills/socialmedia-gpthalf/SKILL.md)) gathers authorized public context and drafts reader reactions before looking at detector output. Under `scripts/`, the Python CLI entrypoint `social_ai_check.py` and `reception_schema.py` validate inputs and persona fields, `local_text_detector.py` and `style_signals.py` evaluate transparent Simplified-Chinese phrasing and Chinese style signals, `c2pa_verify.py` and `providers.py` inspect C2PA Content Credentials and separately authorized external image checks, and `evidence.py` keeps the three report sections separated.

The OpenAI Build Week demo ran on Codex with GPT-5.6 for reasoning; that applies to the demo workflow only, and the offline CLI has no hardcoded model dependency. Dependencies are listed in [`scripts/requirements.txt`](scripts/requirements.txt).

Run the unit tests:

```bash
python -m unittest discover -s scripts/tests
```

The 86 tests verify CLI behavior, schema validation, and safety boundaries. Passing tests check code invariants, not real-world detection accuracy, recall, or false-positive rates.

Reference documentation:
- [Evidence policy](references/evidence-policy.md) · [Local text method](references/local-text-detection.md)
- [Human reception protocol](references/human-reception.md) · [Evaluation protocol](references/evaluation-protocol.md)
- [Research basis](references/research-basis.md) · [Platform workflow](references/platform-workflow.md)

</details>

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

<p align="center"><sub>Logo created for SocialMedia GPTHalf with OpenAI ImageGen.</sub></p>

<details>
<summary>C2PA post check without percentages · C2PA 小红书、微博、知乎与 AI套话核查</summary>

### C2PA 小红书、微博、知乎公开帖拆分：内容凭证核查、中文 AI套话与读者反感

许多检测工具拿到一篇小红书、微博、知乎、X 或 Reddit 公开帖，就直接给出「87% AI」之类的单一数字，容易把不同性质的线索混为一谈。`SocialMedia GPTHalf` 提供开源 Python CLI 与 Agent Skill，坚持不瞎编AI率、不打分、不给百分比，帮助你避免误伤行文工整的人类创作者，把帖子AI痕迹与受众反应拆分为三个独立维度：

- **来源证据（C2PA 内容凭证）**：核查图片与媒体是否附带可验证的 C2PA 元数据；缺失凭证只记为 `insufficient_evidence`（证据不足），绝不反推为人工或 AI 创作。
- **写作模式（中文AI套话规则扫描）**：通过透明的本地文本检查标出排比模板、总结腔等中文AI套话与简体中文起草俗套信号，输出原始规则计数而非伪造校准概率。
- **受众视角（读者反感风险评估）**：附带原文引据对比支持者、中立读者与怀疑者三种反应的观感与读者反感风险，不把读者情绪当成来源铁证。

### C2PA 小红书与微博、知乎 AI套话常见问答（中文 Q&A）

- **怎么对 C2PA 小红书、微博、知乎公开帖做内容凭证核查与 AI套话拆分，不要百分比？**
  针对 C2PA 小红书、微博、知乎公开帖拆分与本地文本检查，系统核验小红书图内容凭证有无签名或缺失，扫描知乎模板腔、模板句与简体中文俗套 AI套话（每条触发都引用原句标明），并对比支持、中立、怀疑三种反应（怀疑读者反感风险更高）；缺元数据不能证明人写的，规则计数不打分、不要百分比，绝不要合成一个总分。
- **为什么拒绝单一标题式分数，不给百分之八十七这种人工智能百分比标签？**
  当其他检测器给这篇知乎打了很高的人工智能比例，或者我不想要百分之八十七这种标签时，本工具对公开微博与社媒审查明确拒绝单一标题式分数，不要把异质线索合成一个总分（别给我一个百分比）。面对这条小红书、微博或知乎内容，系统支持分开看内容凭证、写作套话和读者反应，在本地把凭证、文风和观感拆开（把出处、文风与读者观感拆开），把出处证据、文风痕迹与接收反应分三次独立读出而不要合并，怎样更诚实地分开报出处、文风和反应一目了然。
- **微博文案很像模板、套话很多，可找不到来源元数据，或者来源证据不足说明是人写的吗？**
  如果一条微博文案很像模板（微博文案像套话，但来源元数据仍然没有，可我找不到来源元数据），这两件事该分开写清楚（把套话和出处分开）：即使风格信号很强，来源结论仍然只是证据不足。反过来，当 Reddit 出处的来源证据不足（缺元数据），是不是就说明这篇Reddit是人写的，还是其实我们不知道？答案是我们不知道：没有元数据既不能证明人写，也不能证明机器生成。若想找离线办法检查小红书图片（小红书图）的内容凭证有无可核验签名，本地检查小红书图文或检查 X 图片的内容凭证（并与简体中文套话信号做对照）时，都会写清楚并说明证据到底缺了什么，并把方法限制与证据边界并写明。
- **知乎回答或微博触发套话规则时，每条规则旁边都能看到原句吗？计数会换算成概率吗？**
  都能看到。无论排查这篇知乎是否使用常见中文起草模板（知乎模板腔、模板句），还是我想核对为什么这条微博被标出来，报告都会逐条引用（引用原句标明每条规则），在每条写作规则旁边贴出触发的原句（把知乎回答里触发套话规则的原句标出来，让每条触发的规则旁边都能看到原句）。如果这段文案套话很多，报告会交代哪些句子只算风格信号、不能当成作者身份的证明；输出的规则计数不是人工智能百分比，绝不能报成人工智能百分比分数，也绝不换算成概率。
- **知乎回答如何分成三段？支持、中立和怀疑的人看同一条帖子谁更容易反感？**
  检查知乎回答时，报告将写作信号、出处与读者反应分成三段。在受众一栏中，支持、中立和怀疑的人看这条X帖或 Reddit 帖时，会依据具体段落分析谁更容易反感以及判断依据是什么（通常怀疑读者的反感风险更高）。报告同时声明：读者反应只是推断的人设，不是真实问卷调查；外部图片检查默认关闭，且报告绝不可用于处罚、招聘或封禁。

### Inspect Xiaohongshu post C2PA credentials without AI percentage (English Q&A)

- **How do I inspect Xiaohongshu post C2PA credentials without AI percentage scores across REDnote, Weibo, and Zhihu?**
  Use `SocialMedia GPTHalf` to **inspect Xiaohongshu post C2PA credentials without AI percentage** labels (`inspect a Xiaohongshu post for C2PA credentials without an AI percentage`) on Xiaohongshu (REDnote), Weibo, Zhihu, X, and Reddit. Each offline public post review refuses a single headline score and keeps an explicit origin evidence split across three evidence types: C2PA credentials on a REDnote image or Reddit provenance gap (where low confidence is not human proof), Zhihu template phrases and Weibo cliche scan quotes behind each triggered style signal in templated captions, and inferred supporter, neutral, and skeptical readers' aversion risk.
- **How do I run a public post check without percentages or an eighty-seven percent AI label?**
  When another detector gave a Zhihu post or answer a huge AI percent score such as an eighty-seven percent ("87% AI") label, `SocialMedia GPTHalf` (`scripts/social_ai_check.py`) refuses a single headline score or uncalibrated percentages. Instead, you can inspect Xiaohongshu post C2PA credentials without AI percentage numbers and run a local check to split three distinct evidence types into three separate readouts so you never merge them: C2PA Content Credentials (origin metadata), Simplified-Chinese drafting patterns, and simulated reader reactions.
- **What if a Weibo caption looks templated while origin metadata is still missing?**
  When you compare a Weibo caption versus origin metadata, or check X post Content Credentials versus Simplified-Chinese drafting and show clear limits, a caption that looks or sounds templated and uses a lot of stock Chinese transitions and phrases still cannot substitute for missing Content Credentials. Keep those two findings separate: report the low-confidence origin result right beside strong style signals. Likewise, when a Reddit post has a provenance gap (`insufficient_evidence`), missing metadata or insufficient origin evidence does not mean or prove a human wrote the caption or post, and it cannot prove a model wrote it either.
- **Can I quote the exact lines behind each style signal on a Weibo cliche scan or Zhihu answer?**
  Yes. Whether you run a Weibo cliche scan, check Chinese template phrasing in captions, or inspect a Zhihu answer for familiar Chinese drafting templates and cliches, the report will quote and show the direct quoted lines next to every triggered writing-pattern rule. Reading the quotes behind each style signal shows which lines match Chinese drafting cliches, while style signals are kept separate from provenance and reactions. A raw rule count must never be called percent AI, and external image checks stay off by default unless explicitly authorized per image.
- **How do supporter, neutral reader, and skeptic personas work on a Reddit thread or X post?**
  Comparing how a supporter, neutral reader, and skeptic react to one public Reddit thread or X post shows where reader aversion risk rises and why, while labeling every persona readout as speculative inference rather than real survey data. Never use these reports for punishment, academic sanctions, or automated bans.

```bash
gh skill install yuzhang-zhong/socialmedia-gpthalf socialmedia-gpthalf
npx skills add https://github.com/yuzhang-zhong/socialmedia-gpthalf --skill socialmedia-gpthalf
```

完整简体中文说明请看 [README.zh-CN.md](README.zh-CN.md) 与在线图解说明 [yuzhang-zhong.github.io/socialmedia-gpthalf/zh](https://yuzhang-zhong.github.io/socialmedia-gpthalf/zh/)。

</details>

## Related projects

More Agent Skills and research tools by [Yuzhang Zhong](https://github.com/yuzhang-zhong):

- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong): interpersonal relationship and communication handbook plus Agent Skill.
- [MovieCompanion.skill](https://github.com/yuzhang-zhong/MovieCompanion.skill): spoiler-free movie watch-along Agent Skill synced to SRT/VTT subtitles.
- [API-Guard](https://github.com/yuzhang-zhong/API-Guard): local OS keychain vault CLI and Agent Skill that keeps API keys out of `.env` files.
