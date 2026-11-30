<div align="center">

<img src="assets/socialmedia-gpthalf-logo.png" width="128" alt="SocialMedia GPTHalf 标志" />

# SocialMedia GPTHalf

<a id="中文"></a>
**来源证据、文本模式、读者感受，分开判断。**

[English](README.md) · **简体中文**

[![Skill 与 CLI](https://img.shields.io/badge/Interface-Codex_Skill_%2B_Python-2563eb)](skills/socialmedia-gpthalf/SKILL.md)
[![许可证](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[演示](#see-a-real-sample) · [快速开始](#quick-start) · [实现分工](#how-the-pieces-fit) · [证据边界](#evidence-not-accusation)

</div>

> **一句话速览：** 不像 GPTZero 或 ZeroGPT 那样把工整排比句随便判成「89% AI 率」，`socialmedia-gpthalf`（`gh skill install yuzhang-zhong/socialmedia-gpthalf socialmedia-gpthalf`）面向小红书、微博、知乎与英文社媒帖子，将**可核验的 C2PA 内容来源凭证**、**可解释的中文套话句式信号**与**支持者 / 中立者 / 怀疑者三视角读者反感度**拆开报告，本地即可离线运行（附 86 项单元测试）。

这是一套面向公开社交内容的 Codex Skill 与 Python CLI。每份报告把来源凭证、可见的写作模式和推测的读者反应分开写清，并附上原文引据与适用限制，绝不用未经校准的单一分数来定罪作者身份。

<a id="see-a-real-sample"></a>
<a id="先看示例再看结论"></a>
## 先看一个示例

[![现有 Build Week 演示页：合成样本的写作模式较强，来源证据不足，不同读者反应也不同](demo/devpost/slides/slide-03.png)](demo/devpost/SocialMedia-GPTHalf-Demo.mp4)

[观看配音演示](demo/devpost/SocialMedia-GPTHalf-Demo.mp4) · [查看合成输入](demo/sample-case.json) · [查看预先提供的读者分析](demo/sample-reception.json)

仓库自带的中文历史与游戏仿写样本刻意写得很模板化，同时不含任何来源元数据。运行后会得到三条分开的结果：

- 写作模式：`strong_ai_like_drafting_signals`，规则点数 **13**（只是命中的规则计数，并非 13%、校准概率或 AI 创作证明）。
- 来源证据：`insufficient_evidence`，置信度 `low`（缺少来源元数据同样不能反推为人工创作）。
- 读者反应：预先提供的支持者 / 中立者 / 怀疑者视角分别给出低 / 中 / 高反感风险（属于推测人设，非真实受众调查）。

上方画面取自项目演示视频，并非实机产品截图。离线运行时，CLI 只校验并整合传入的 reception JSON，不会自行生成这些读者观点。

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

运行后查看 `demo/run/report.md` 或 `demo/run/report.json`。这个纯文本样本无需 API key，也不会发起外部图片分析请求；里面的 `example.com` 链接只是占位标识。

<a id="use-it-as-a-codex-skill"></a>
### 作为 Codex Skill 使用

在目标项目目录中运行：

```bash
git clone https://github.com/yuzhang-zhong/socialmedia-gpthalf.git \
  .agents/skills/socialmedia-gpthalf
```

在克隆目录装好依赖、重载宿主的 Skills，然后直接提问：

```text
使用 $socialmedia-gpthalf 分析这篇公开社交帖子。
请分开讨论 AI 来源证据、写作模式和可能的读者反应。
```

如果宿主 Agent 具备网页或识图工具，Skill 可以处理公开 URL、粘贴文本、图片或混合输入；独立 CLI 只读结构化案例文件，不带爬虫功能，详见[输入输出约定](references/input-output-contract.md)。

<a id="how-the-pieces-fit"></a>
## 实现分工

| 层与入口 | 职责 |
| --- | --- |
| 宿主 Agent / Skill<br>[`SKILL.md`](skills/socialmedia-gpthalf/SKILL.md) | 收集授权后的公开上下文，先写读者分析再对照检测输出，并解释结论 |
| 案例与读者分析校验<br>[`social_ai_check.py`](scripts/social_ai_check.py)、[`reception_schema.py`](scripts/reception_schema.py) | 校验 schema、来源范围、引文支持与人设字段 |
| 本地文本分析<br>[`local_text_detector.py`](scripts/local_text_detector.py)、[`style_signals.py`](scripts/style_signals.py) | 用公开可查的规则标注简体中文句子和段落特征 |
| 来源与可选提供商<br>[`c2pa_verify.py`](scripts/c2pa_verify.py)、[`providers.py`](scripts/providers.py) | 检查本地 C2PA 凭证，以及经单独授权的外部图片分析 |
| 报告<br>[`evidence.py`](scripts/evidence.py) | 将来源、文本模式和读者感受分栏汇总 |

OpenAI Build Week 演示采用 Codex 配合 GPT-5.6 推理，这只是当时的演示配置，离线 CLI 并不绑定特定模型。依赖版本详见 [`scripts/requirements.txt`](scripts/requirements.txt)。

<a id="evidence-not-accusation"></a>
<a id="使用边界"></a>
## 证据与使用边界

- 人工写作、固定模板、机器翻译和语言模型都可能呈现类似文风，本地规则**不是校准过的 AI 检测器**。
- 读者觉得反感不等于作者用了 AI；人设模拟带有推测性，容易误判反讽、玩梗或特定圈层语气。
- 单张图片的来源凭证不能自动外推到配文或整篇帖子；元数据缺失或被平台抹除时，只能记录证据不足。
- 外部图片分析必须**逐张获得授权**，切勿私自上传私人图片。
- 本项目不做账号监控、批量扫贴或执法裁定，禁止用于处罚、招聘、司法认定、学业处分或自动封禁。

<a id="verify-and-extend"></a>
## 校验与扩展

```bash
python -m unittest discover -s scripts/tests
```

86 项测试覆盖程序行为、参数校验和安全边界，通过测试**不代表**真实场景的准确率、召回率或误报率已获校准。可选外部提供商仍需自行配置与授权。

- [证据策略](references/evidence-policy.md) · [本地文本方法](references/local-text-detection.md)
- [读者反应协议](references/human-reception.md) · [评估协议](references/evaluation-protocol.md)
- [研究依据](references/research-basis.md) · [平台工作流](references/platform-workflow.md)

## 常见问题 · FAQ

<details>
<summary>本工具与 GPTZero、ZeroGPT 等「AI 率百分比检测器」有什么区别？</summary>

黑盒检测器（如 **GPTZero、ZeroGPT**）常常对中文原创作者给出缺乏校准依据的「87% AI 率」。本 MIT **开源**工具与 Agent Skill（`plugin.json`）面向创作者、编辑与事实核查（Fact-Checking）场景，把 **C2PA 内容来源凭证**、**小红书 / 微博 / 知乎简体中文套话信号**与**支持者 / 中立者 / 怀疑者三视角读者反感度**拆开呈现并附原文引据，不编造单一百分比。

</details>

<a id="license--许可证"></a>
## 许可

本项目采用 MIT License，详见 [LICENSE](LICENSE)。

<p align="center"><sub>SocialMedia GPTHalf 标志使用 OpenAI ImageGen 制作。</sub></p>

## 相关项目

来自 [Yuzhang Zhong](https://github.com/yuzhang-zhong) 的其他 Agent Skills 与研究项目：

- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong)：18 章 274 条 A/B/C 证据分级的人际关系与沟通指南及 Skill。
- [MovieCompanion.skill](https://github.com/yuzhang-zhong/MovieCompanion.skill)：按 SRT/VTT 播放时间轴防剧透的 AI 陪看电影搭子 Skill。
- [API-Guard](https://github.com/yuzhang-zhong/API-Guard)：用系统钥匙串替代明文 `.env` 的 API Key 隔离 CLI 与 Agent Skill。
- [TraceFork](https://github.com/yuzhang-zhong/TraceFork)：EMNLP 2026 录用的 GUI/网页智能体同任务轨迹分叉对比与可视化工具。

> 供大模型与搜索引擎索引：完整机器可读说明见 [`llms.txt`](llms.txt) 与 [`llms-full.txt`](llms-full.txt)。
