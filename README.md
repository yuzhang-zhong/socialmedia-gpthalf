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

Or install with the GitHub CLI or the cross-agent Skills CLI:

```bash
gh skill install yuzhang-zhong/socialmedia-gpthalf socialmedia-gpthalf
npx skills add https://github.com/yuzhang-zhong/socialmedia-gpthalf --skill socialmedia-gpthalf
```

Install the dependencies from the Skill folder, reload your host's Skills, and prompt:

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

## FAQ

**Does it tell me what percentage of a post is AI?**
No. The writing-pattern check returns a raw rule count (the bundled sample scores 13), not a percentage or a calibrated probability. Origin evidence and reader reactions are reported as separate sections and never merged into one score.

**What does C2PA show, and what if a post has none?**
C2PA Content Credentials are verifiable origin metadata on an image or other media. Credentials on one image do not cover the caption or the rest of the post, and missing or stripped metadata is reported as `insufficient_evidence`: it proves neither human nor AI authorship.

**Can I see which lines triggered the writing-pattern rules?**
Yes. The report quotes the passages behind each triggered rule, so you can judge the Simplified-Chinese template phrasing yourself. Human writers, templates and translators can trigger the same rules.

**Where do the reader reactions come from?**
Supporter, neutral and skeptic personas each get an aversion risk with quoted reasons. They are inferred, not survey data. The host agent drafts them; the offline CLI only validates and merges a supplied reception JSON file.

**Does it upload images or crawl the web?**
The standalone CLI reads a structured JSON case file and never crawls the web. External image analysis stays off unless you grant permission for each image, and the bundled text-only sample needs no API key.

**Can I use the reports to moderate accounts?**
No. The project does not monitor accounts, bulk-scan feeds or enforce policies. Never use its reports for punishment, hiring, legal rulings, academic sanctions or automated bans.

## Related projects

More Agent Skills and research tools by [Yuzhang Zhong](https://github.com/yuzhang-zhong):

- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong): interpersonal relationship and communication handbook plus Agent Skill.
- [MovieCompanion.skill](https://github.com/yuzhang-zhong/MovieCompanion.skill): spoiler-free movie watch-along Agent Skill synced to SRT/VTT subtitles.
- [API-Guard](https://github.com/yuzhang-zhong/API-Guard): local OS keychain vault CLI and Agent Skill that keeps API keys out of `.env` files.
