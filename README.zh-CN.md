<div align="center">

<img src="assets/socialmedia-gpthalf-logo.png" width="128" alt="SocialMedia GPTHalf 标志" />

# SocialMedia GPTHalf

<a id="中文"></a>
**把来源证据、写作模式和读者感受拆开来看。**

[English](README.md) · **简体中文**

[![Skill 与 CLI](https://img.shields.io/badge/Interface-Codex_Skill_%2B_Python-2563eb)](skills/socialmedia-gpthalf/SKILL.md)
[![许可证](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[先看示例](#先看一个示例) · [快速开始](#快速开始) · [证据边界](#证据边界)

</div>

很多 AI 检测器拿到一篇社媒帖子，直接甩出一个「87% AI」的分数。这种单一数字把完全不同性质的线索揉成了一团，写得工整的人类帖子也常常因此被误伤。

SocialMedia GPTHalf 把判断拆成三个彼此独立的问题：

1. 图片或媒体里有没有可核验的来源元数据（C2PA 内容凭证）？
2. 文本措辞是不是明显依赖常见的套话句式或起草模板？
3. 立场不同的读者看到这篇内容，大概会产生怎样的观感和反感度？

每一栏都附带原文引据和明确的使用限制，适用于小红书、微博、知乎、X 和 Reddit 等公开社交帖子，让阅读者自己审视证据，而不替任何人给作者定性。

[一篇帖子很有「AI 味」，能判断是谁写的吗？](https://yuzhang-zhong.github.io/socialmedia-gpthalf/zh/)

[为什么 13 分不能写成 13%？](https://yuzhang-zhong.github.io/socialmedia-gpthalf/zh/#score) 合成样本的本地文风规则合计 13 分，来源结论仍是 insufficient_evidence。应列出触发规则的原句，同时保留来源结论。这里没有校准过的作者概率。

<a id="see-a-real-sample"></a>
<a id="先看示例再看结论"></a>
## 先看一个示例

[<img src="demo/devpost/slides/slide-03.png" width="568" alt="现有 Build Week 演示页：合成样本的写作模式较强，来源证据不足，不同读者反应也不同" />](demo/devpost/SocialMedia-GPTHalf-Demo.mp4)

[观看配音演示](demo/devpost/SocialMedia-GPTHalf-Demo.mp4) · [查看合成输入](demo/sample-case.json) · [查看预先提供的读者分析](demo/sample-reception.json)

仓库自带一条中文历史与游戏仿写样本，刻意写得很模板化，同时没有任何来源元数据。运行后会得到三条分开的结果：

- 写作模式：`strong_ai_like_drafting_signals`，规则点数 **13**（只是命中的规则计数，并非 13%、校准概率或 AI 创作证明）。
- 来源证据：`insufficient_evidence`，置信度 `low`（缺少来源元数据同样不能反推为人工创作）。
- 读者反应：预先提供的支持者 / 中立者 / 怀疑者视角分别给出低 / 中 / 高反感风险（属于推测人设，非真实受众调查）。

上方画面取自项目演示视频，并非实机产品截图。离线运行时，CLI 只负责校验并整合传入的 reception JSON，不会自行生成读者观点。

<a id="quick-start"></a>
## 快速开始

<a id="run-the-reproducible-sample"></a>
### 运行可复现样本

需要 Python 3，建议在虚拟环境中安装依赖：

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

运行后查看 `demo/run/report.md` 或 `demo/run/report.json`。这个纯文本样本不需要 API key，也不会发起外部图片分析请求；里面的 `example.com` 链接只是占位标识。

<a id="use-it-as-a-codex-skill"></a>
### 作为 Codex Skill 使用

在目标项目目录中运行：

```bash
git clone https://github.com/yuzhang-zhong/socialmedia-gpthalf.git \
  .agents/skills/socialmedia-gpthalf
```

也可以用 GitHub CLI 或跨 Agent 的 Skills CLI 安装：

```bash
gh skill install yuzhang-zhong/socialmedia-gpthalf socialmedia-gpthalf
npx skills add https://github.com/yuzhang-zhong/socialmedia-gpthalf --skill socialmedia-gpthalf
```

在 Skill 目录装好依赖、重载宿主的 Skills，然后直接提问：

```text
使用 $socialmedia-gpthalf 分析这篇公开社交帖子。
请分开讨论 AI 来源证据、写作模式和可能的读者反应。
```

宿主 Agent 具备网页或识图工具时，Skill 可以处理公开 URL、粘贴文本、图片或混合输入；独立 CLI 只读结构化案例文件，不带爬虫功能，详见[输入输出约定](references/input-output-contract.md)。

<a id="evidence-not-accusation"></a>
<a id="使用边界"></a>
## 证据边界

- 人工写作、固定模板、机器翻译和语言模型都可能呈现相似节奏。本地规则点数不是校准过的 AI 概率。
- 读者觉得反感不等于作者用了 AI；人设模拟带有推测性，容易误读反讽、玩梗或特定圈层语气。
- 单张图片的 C2PA 来源凭证不能外推到配文或整篇帖子；元数据缺失或被平台抹除时，只能记录证据不足。
- 外部图片分析默认关闭，必须逐张获得授权后才启用，切勿私自上传私人图片。
- 本项目不做账号监控、批量扫贴或执法裁定，禁止用于处罚、招聘、司法认定、学业处分或自动封禁。

<a id="how-the-pieces-fit"></a>
<a id="verify-and-extend"></a>
<details>
<summary>架构分工、单元测试与参考文档</summary>

宿主 Agent（[`SKILL.md`](skills/socialmedia-gpthalf/SKILL.md)）负责收集授权后的公开上下文，在查看检测输出之前先起草读者反应。`scripts/` 目录下，`social_ai_check.py` 与 `reception_schema.py` 校验输入和人设字段，`local_text_detector.py` 与 `style_signals.py` 运行透明的简体中文规则，`c2pa_verify.py` 与 `providers.py` 负责本地 C2PA 读取与单独授权的外部图片分析，`evidence.py` 把三栏结论分开输出。

OpenAI Build Week 演示采用 Codex 配合 GPT-5.6 推理，这只是当时的演示配置，离线 CLI 并不绑定特定模型。依赖清单见 [`scripts/requirements.txt`](scripts/requirements.txt)。

运行单元测试：

```bash
python -m unittest discover -s scripts/tests
```

86 项测试覆盖 CLI 行为、参数校验和安全边界，通过测试检验的是程序逻辑，不代表真实场景下的检测准确率、召回率或误报率已做过校准。

延伸文档：
- [证据策略](references/evidence-policy.md) · [本地文本方法](references/local-text-detection.md)
- [读者反应协议](references/human-reception.md) · [评估协议](references/evaluation-protocol.md)
- [研究依据](references/research-basis.md) · [平台工作流](references/platform-workflow.md)

</details>

<a id="license--许可证"></a>
## 许可

本项目采用 MIT License，详见 [LICENSE](LICENSE)。

<p align="center"><sub>SocialMedia GPTHalf 标志使用 OpenAI ImageGen 制作。</sub></p>

## 常见问题

**它会告诉我一篇帖子有百分之几是 AI 写的吗？**
不会。写作模式检查给出的是原始规则点数（自带样本是 13 分），不是百分比，也不是校准过的概率。来源证据和读者反应单独成段，从不合并成一个分数。

**C2PA 能说明什么？帖子没有 C2PA 又怎样？**
C2PA 内容凭证是附在图片等媒体上、可以验证的来源元数据。单张图片的凭证不能外推到配文或整篇帖子；元数据缺失或被抹除时只记为 `insufficient_evidence`（证据不足），既不能证明是人写的，也不能证明是 AI 写的。

**能看到是哪几句触发了写作模式规则吗？**
能。报告会引用触发每条规则的原文段落，你可以自己判断这些简体中文套话句式。人工写作、固定模板和翻译同样可能触发这些规则。

**读者反应是怎么来的？**
支持者、中立读者和怀疑者三种人设各给出一个反感风险，并附上引文理由。它们是推测出来的，不是真实问卷数据。人设由宿主 Agent 起草，离线 CLI 只负责校验并合并提供的读者反应 JSON 文件。

**它会上传图片或爬取网页吗？**
独立 CLI 只读结构化 JSON 案例文件，不会爬取网页。外部图片分析默认关闭，必须逐张获得授权才会启用；自带的纯文本样本也不需要 API key。

**报告能用来处理账号吗？**
不能。本项目不做账号监控、批量扫贴或执法裁定，禁止把报告用于处罚、招聘、司法认定、学业处分或自动封禁。

## 相关项目

[Yuzhang Zhong](https://github.com/yuzhang-zhong) 维护的其他 Agent Skills 与研究项目：

- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong)：人际关系与沟通指南及配套 Skill。
- [MovieCompanion.skill](https://github.com/yuzhang-zhong/MovieCompanion.skill)：按 SRT/VTT 播放时间轴防剧透的 AI 陪看电影搭子。
- [API-Guard](https://github.com/yuzhang-zhong/API-Guard)：把 API 密钥留在系统钥匙串、远离明文 `.env` 的 CLI 与 Agent Skill。
