<div align="center">
<br>

# Awesome Robot Reward Models:<br>A Survey and Capability Benchmark

<a href="https://ethanliang99.github.io/">Guoqiang Liang</a><sup>&ast;</sup> &middot;
<a href="https://linyq17.github.io/">Yiqi Lin</a><sup>&ast;</sup> &middot;
<a href="https://shangchenzhou.com/">Shangchen Zhou</a> &middot;
<a href="https://wenzhengzeng.github.io/">Wenzheng Zeng</a> &middot;
<a href="https://chenanno.github.io/">Yanzhe Chen</a> &middot;
<a href="https://www.baizechen.site/">Zechen Bai</a> &middot;
<a href="https://sites.google.com/view/showlab/home">Mike Zheng Shou</a><sup>&dagger;</sup>

<a href="https://sites.google.com/view/showlab/home">Show Lab @ National University of Singapore</a> &middot; Nanyang Technological University<br>
<sub><sup>&ast;</sup>Equal contribution &nbsp; <sup>&dagger;</sup>Corresponding author</sub>

<p align="center">
  <a href="https://arxiv.org/abs/2611.20741">📄 Paper</a> &nbsp; | &nbsp;
  <a href="https://ethanliang99.github.io/awesome-robot-reward-model/">🌐 Project Website</a> &nbsp; | &nbsp;
  <a href="https://github.com/showlab/RewardBox">🧰 RewardBox</a> &nbsp; | &nbsp;
  <a href="https://huggingface.co/datasets/Ethanliang99/RRM-Bench-1K">🤗 RRM-Bench-1K</a>
</p>

</div>

---

This repository accompanies our survey [**Robotic Reward Models in the Foundation-Model Era**](https://arxiv.org/abs/2611.20741). A robotic reward model (RRM) is a task-conditioned evaluator that uses a foundation model to judge robot behavior against a task. The survey asks one question: ***under the one word "reward", what is each model actually answering?***

<p align="center">
  <a href="./assets/readme/teaser.png">
    <img src="./assets/readme/teaser.png" width="100%" alt="From per-task reward engineering to task-conditioned reward modeling">
  </a>
</p>

<p align="center"><sub>From per-task reward engineering (a) to one task-conditioned evaluator shared across tasks (b).</sub></p>

- 🔎 **One word, five questions.** We organize 114 methods into five semantic families by the question their native output answers: Outcome, Absolute Progress, Relative, Temporal Value, and Hybrid.
- 🧪 **A benchmark of the hard cases.** RRM-Bench-1K holds 1,117 real-robot videos with task-state and camera-evidence labels, in four contrast suites that separate the credited condition from its usual cues.
- 📉 **What one score hides.** Across 27 evaluators, the strongest final scores rank whole executions well, yet dense credit follows the progression of an execution more closely than its task state, and no evaluator signals when the decisive view is missing.

> [!IMPORTANT]
> **This area is growing quickly, and so is this list.** If we missed a paper, or you have just published one of your own, please open an issue or send a pull request. We are always glad to add new work!

## 🌳 Taxonomy

<p align="center">
  <a href="./assets/readme/taxonomy.png">
    <img src="./assets/readme/taxonomy.png" width="100%" alt="Taxonomy of 114 robotic reward models by semantic family and design route">
  </a>
</p>

<p align="center"><sub>114 survey methods by semantic family and design route (the list below now tracks 155 methods). * evaluates generated behavior; ‡ is a protocol or harness.</sub></p>

| Family | Question it answers | Typical native output | Methods |
|---|---|---|---|
| [Outcome](#outcome) | Is the task done, or will it fail? | success probability, 1–5 grade, failure score | 23 |
| [Absolute Progress](#absolute-progress) | How far along is it? | progress in [0, 1], completion percentage | 37 |
| [Relative](#relative) | Which is better? | pairwise preference, signed change between two states | 27 |
| [Temporal Value](#temporal-value) | Which stage, and how well is it going? | stage progress, seconds to completion, V and Q values | 31 |
| [Hybrid](#hybrid) | What happened, and on what evidence? | progress with success and preference, a verdict with its cause | 37 |

## 📢 News

- [x] `2026.12` Added 41 recent robotic reward models, 7 benchmarks, 4 datasets, and 8 empirical audits (Oct–Dec 2026).
- [x] `2026.11` First release: 114 methods in five families, with benchmarks and data resources.
- [x] `2026.11` [RewardBox](https://github.com/showlab/RewardBox) toolbox (RRM-Hub) and [RRM-Bench-1K](https://huggingface.co/datasets/Ethanliang99/RRM-Bench-1K) data released.
- [x] `2026.11` Survey paper released on [arXiv:2611.20741](https://arxiv.org/abs/2611.20741).

## 📑 Contents

- [Taxonomy](#-taxonomy) · [News](#-news)
- [A. Related Surveys](#-a-related-surveys)
- [B. Robotic Reward Models](#-b-robotic-reward-models)
  - [Outcome](#outcome) · [Absolute Progress](#absolute-progress) · [Relative](#relative) · [Temporal Value](#temporal-value) · [Hybrid](#hybrid)
- [C. Benchmarks](#-c-benchmarks)
- [D. Data](#%EF%B8%8F-d-data)
- [Contributing](#-contributing) · [Acknowledgements](#-acknowledgements) · [License](#%EF%B8%8F-license) · [Citation](#-citation)

---

## 📚 A. Related Surveys

- **Progress Reward Modeling for Robotic Learning: A Comprehensive Survey**  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2607.21655)

- **No Free Checker: A Survey of Verifiers for Robot Policies**  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2609.09250)

- **Position: Good Embodied Reward Models Need Bad Behavior Data**  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.01036)

- **Intrinsic Robot Rewarding**  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2609.17115)

**Empirical audits and analyses**
- [CriticHack](https://arxiv.org/abs/2610.02527) (`2026.10`): wrong-object reward hacking in visual reward models (Robometer, RoboReward-8B) under RL fine-tuning.
- [Coverage Shift in VLM Success Monitoring](https://arxiv.org/abs/2610.24801) (`2026.10`): stronger policies leave harder-to-detect residual failures for fixed VLM judges.
- [The Right Kind of Wrong](https://arxiv.org/abs/2611.36563) (`2026.11`): systematic comparison of four counterfactual failure data sources for manipulation reward learning.
- [EgoOddball](https://arxiv.org/abs/2611.38981) (`2026.11`): audits episode-length confounds in runtime failure monitors (FIPER, Sentinel, SAFE).
- [Knowing When to Yield](https://arxiv.org/abs/2612.02664) (`2026.12`): audits duration-dependent scoring and decision-time alarms for chunked diffusion policies.
- [Judging the Robot Arena](https://arxiv.org/abs/2612.02846) (`2026.12`): evaluates video-language model judges against human A/B votes across 3,879 RoboArena sessions.
- [Under Pressure](https://arxiv.org/abs/2612.24602) (`2026.12`): characterizes learned progress reward reliability under increasing shaping weight in real-world RL.
- [Correlation Is Not Agreement](https://arxiv.org/abs/2612.26425) (`2026.12`): audits trial-level verdict agreement of world models used as robot policy evaluators.

Related lists: [Awesome Progress Reward Model](https://github.com/VanceChu/Awesome-Progress-Reward-Model) · [Awesome Robot Failure Management](https://robot-failures.github.io/awesome-robot-failure-management/datasets.html) · [RewardScope](https://github.com/philfung/reward-scope)

## 🤖 B. Robotic Reward Models

Methods are grouped by semantic family and design route, in order of first release. The native output is what a model returns before any downstream transformation. ![RewardBox](https://img.shields.io/badge/-RewardBox-3E5C76?style=flat-square) marks the 14 methods that the survey benchmarks and the RewardBox toolbox runs. \* evaluates generated behavior; ‡ is a protocol or harness.

### Outcome

[![Outcome](https://img.shields.io/badge/-Outcome-0072B2?style=flat-square)](#-taxonomy) ***Is the task done, or will it fail?*** Judges whether a declared event has occurred or will occur: terminal success, an end-of-episode grade, or a failure forecast.

#### Episode-level outcome and ordinal judgments

- **ZSRM**: Zero-Shot Reward Specification via Grounded Natural Language `2022.07`  
  [![Paper](https://img.shields.io/badge/-Paper-7FAFD4?style=flat-square)](https://proceedings.mlr.press/v162/mahmoudieh22a.html) <sub>Native output: binary goal condition</sub>

- **SuccessVQA**: Vision-Language Models as Success Detectors `2023.03`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2303.07280) <sub>Native output: binary success answer</sub>

- **RoboCLIP**: One Demonstration is Enough to Learn Robot Policies `2023.10`  
  [![Paper](https://img.shields.io/badge/-Paper-7FAFD4?style=flat-square)](https://papers.nips.cc/paper_files/paper/2023/hash/ae54ce310476218f26dd48c1626d5187-Abstract-Conference.html) [![Code](https://img.shields.io/github/stars/sumedh7/RoboCLIP?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/sumedh7/RoboCLIP) <sub>Native output: episode compatibility</sub>

- **RoboFuME**: Robot Fine-Tuning Made Easy: Pre-Training Rewards and Policies for Autonomous Real-World Reinforcement Learning `2023.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2310.15145) <sub>Native output: binary completion</sub>

- **I-FailSense**: Towards General Robotic Failure Detection with Vision-Language Models `2025.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2509.16072) [![Code](https://img.shields.io/github/stars/clemgris/I-FailSense?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/clemgris/I-FailSense) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/collections/ACIDE/failsense-3b) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square)](https://clemgris.github.io/I-FailSense/) <sub>Native output: binary success/failure</sub>

- **RoboReward**: General-Purpose Vision-Language Reward Models for Robotics `2026.01`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2601.00675) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/teetone/RoboReward-4B) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/datasets/teetone/RoboReward) ![RewardBox](https://img.shields.io/badge/-RewardBox-3E5C76?style=flat-square) <sub>Native output: end-episode progress (1–5)</sub>

- **World-VLA-Loop**\*: Closed-Loop Learning of Video World Model and VLA Policy `2026.02`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2602.06508) <sub>Native output: success score</sub>

- **VLMeg**: Harnessing VLM in Embodied RL: From Reward Regressor to Success Detector via Exploration-Augmented Key-Observation Gating `2026.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.15401) <sub>Native output: gated binary success</sub>

- **RoboJev-27B**: RoboJev: An Open Vision-Language Judge for Robot Success Detection `2026.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.33718) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/josefchen/RoboJev-27B) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/datasets/josefchen/RoboJev-evals) <sub>Native output: binary success probability</sub>

- **Robotic Reward-R1**: RL-Based Reward Model Training for World-Model-Driven VLA Policy `2026.12`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.19314) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/pkulium/RoboReward-R1) <sub>Native output: 1–5 progress grade + rationale</sub>

#### Predictive and policy-internal failure monitors

- **Sentinel**‡: Unpacking Failure Modes of Generative Policies: Runtime Monitoring of Consistency and Progress `2024.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2410.04640) <sub>Native output: failure forecast + rationale</sub>

- **SAFE**: Multitask Failure Detection for Vision-Language-Action Models `2025.06`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2506.09937) <sub>Native output: running failure score</sub>

- **VLAConf**: Calibrated Task-Success Confidence for Vision-Language-Action Models `2026.05`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2605.29605) <sub>Native output: calibrated success confidence</sub>

- **OpenVLA warning probe**: Early Warning Signals for OpenVLA Failure under Visual Distribution Shift `2026.06`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.29699) <sub>Native output: failure probability</sub>

- **FAVOR**: Future Anchored Verification and Online Recovery for World Action Models `2026.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.06280) <sub>Native output: deviation-event probability</sub>

- **Progress Probes**: Progress Probes P²: Lightweight Runtime Monitoring for Vision-Language-Action Models `2026.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.31613) <sub>Native output: activation-probed progress deviation</sub>

- **VLA-Tug**: Failure Prediction and Classification in Vision-Language-Action Models Via Calibrated Latent Probing `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.08425) <sub>Native output: calibrated failure score + failure mode</sub>

- **MIND**: Detecting and Explaining Robot Policy Failures from Sparse Internal Features `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.10400) <sub>Native output: failure alarm + concept attribution</sub>

- **SFF**: Streaming Failure Forecasting: VLA Failure Monitors That Keep Learning After Deployment `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.11688) <sub>Native output: online-adapted failure score</sub>

- **WAIT**: Introspective Features for Failure Prediction in Vision-Language-Action Models `2026.12`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.06308) <sub>Native output: failure probability</sub>

- **TRACE**: Tracking Intra- and Inter-Chunk Evolution via Action-to-Action Attention for VLA Failure Detection `2026.12`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.06941) <sub>Native output: online failure score</sub>

- **VSAS**: Visual State-Attention Stagnation for Detecting and Escaping VLA Failures `2026.12`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.16143) <sub>Native output: stagnation failure score</sub>

- **ReSET**: Smoke Before Fire: Sequential VLA Failure Detection for Timely Robot-Use Agent Intervention `2026.12`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.24820) <sub>Native output: sequential change-point alarm</sub>

### Absolute Progress

[![Absolute Progress](https://img.shields.io/badge/-Absolute_Progress-E69F00?style=flat-square)](#-taxonomy) ***How far along is it?*** Estimates advancement on a whole-task scale, anchored by a goal, a reference, a learned scale, or the task procedure.

#### Distances to goal or demonstration representations

- **VIP**: Towards Universal Visual Reward and Representation via Value-Implicit Pre-Training `2022.09`  
  [![Paper](https://img.shields.io/badge/-Paper-7FAFD4?style=flat-square)](https://openreview.net/forum?id=YJ7o2wetJ2) [![Code](https://img.shields.io/github/stars/facebookresearch/vip?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/facebookresearch/vip) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square)](https://github.com/facebookresearch/vip#vip-usage-examples) <sub>Native output: goal distance</sub>

- **LIV**: Language-Image Representations and Rewards for Robotic Control `2023.06`  
  [![Paper](https://img.shields.io/badge/-Paper-7FAFD4?style=flat-square)](https://proceedings.mlr.press/v202/ma23b.html) [![Code](https://img.shields.io/github/stars/penn-pal-lab/LIV?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/penn-pal-lab/LIV) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/jasonyma/LIV) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square)](https://github.com/penn-pal-lab/LIV/blob/main/liv/dataset/README.md) <sub>Native output: value</sub>

- **VLM-RM**: Vision-Language Models are Zero-Shot Reward Models for Reinforcement Learning `2023.10`  
  [![Paper](https://img.shields.io/badge/-Paper-7FAFD4?style=flat-square)](https://openreview.net/forum?id=N0I2RtD8je) [![Code](https://img.shields.io/github/stars/AlignmentResearch/vlmrm?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/AlignmentResearch/vlmrm) <sub>Native output: compatibility</sub>

- **Adapt2Reward**: Adapting Video-Language Models to Generalizable Robotic Rewards via Failure Prompts `2024.07`  
  [![Paper](https://img.shields.io/badge/-Paper-7FAFD4?style=flat-square)](https://doi.org/10.1007/978-3-031-72998-0_10) <sub>Native output: compatibility</sub>

- **ReWiND**: Language-Guided Rewards Teach Robot Policies without New Demonstrations `2025.05`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2505.10911) [![Code](https://img.shields.io/github/stars/rewind-reward/ReWiND?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/rewind-reward/ReWiND) <sub>Native output: progress</sub>

- **SPARTA-L**: Mash, Spread, Slice! Learning to Manipulate Object States via Visual Spatial Progress `2025.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2509.24129) <sub>Native output: object-state progress</sub>

- **Rewarding DINO**: Predicting Dense Rewards with Vision Foundation Models `2026.03`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2603.16978) <sub>Native output: reward</sub>

- **HiRE**: Hindsight Reward Editing for Policy Finetuning `2026.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2609.27068) <sub>Native output: success/failure support potential</sub>

#### Temporal supervision and progress proxies

- **Video-Language Critic**: Transferable Reward Functions for Language-Conditioned Robotics `2024.05`  
  [![Paper](https://img.shields.io/badge/-Paper-7FAFD4?style=flat-square)](https://openreview.net/forum?id=jJOVpnNrEp) [![Code](https://img.shields.io/github/stars/minttusofia/video_language_critic?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/minttusofia/video_language_critic) <sub>Native output: clip value</sub>

- **GVL**: Vision Language Models are In-Context Value Learners `2024.11`  
  [![Paper](https://img.shields.io/badge/-Paper-7FAFD4?style=flat-square)](https://openreview.net/forum?id=friHAl5ofG) ![RewardBox](https://img.shields.io/badge/-RewardBox-3E5C76?style=flat-square) <sub>Native output: completion %</sub>

- **PROGRESSOR**: A Perceptually Guided Reward Estimator with Self-Supervised Online Refinement `2024.11`  
  [![Paper](https://img.shields.io/badge/-Paper-7FAFD4?style=flat-square)](https://doi.org/10.1109/ICCV51701.2025.00959) <sub>Native output: progress distribution</sub>

- **VITA**: Zero-Shot Value Functions via Test-Time Adaptation of Vision-Language Models `2025.06`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2506.10085) <sub>Native output: normalized progress</sub>

- **RARM**: Confidence-Gated Progress Reward Modeling for RL in Manipulation `2026.06`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.22027) <sub>Native output: confidence-gated progress</sub>

- **ReTVL**: Beyond Monotonic Progress: Retry-Supervised Value Learning for Robot Imitation `2026.06`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.24633) <sub>Native output: value</sub>

- **WVM**: World Value Models for Robotic Manipulation `2026.06`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.24742) <sub>Native output: progress sequence</sub>

- **WARP-RM**: A Warp-Augmented Relative Progress Reward Model for Data Curation `2026.06`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.28320) [![Code](https://img.shields.io/github/stars/uynitsuj/WARP-RM?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/uynitsuj/WARP-RM) <sub>Native output: progress (+ velocity)</sub>

- **DenseReward**: Dense Reward Learning via Failure Synthesis for Robotic Manipulation `2026.07`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2607.13033) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/densereward/densereward-3frame-thinking) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/datasets/densereward/DenseReward) <sub>Native output: progress</sub>

- **AnyviewMeter**: Adapting Robotic Reward Models with Camera Geometry and Multi-View Attention `2026.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2609.20106) <sub>Native output: task progress</sub>

- **DiTaR**: Disentangling Task-Relevant Latent Dynamics for Reward Modeling `2026.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.14159) [![Code](https://img.shields.io/github/stars/phai-lab/DiTaR?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/phai-lab/DiTaR) <sub>Native output: directional latent-dynamics progress</sub>

- **NimCritic**: Predictive Long-Horizon Progress Modeling with Action-Aware Quantification `2026.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.32776) <sub>Native output: continuous dense progress</sub>

- **RoboLongR**: Causally Consistent Rewards Teach Robots to Progressively Master Long-Horizon Manipulation `2026.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.33863) <sub>Native output: history-dependent progress</sub>

- **Yuheng**: Toward Universal Progress Modeling through In-Context Learning and Semantic Alignment `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.38542) [![Code](https://img.shields.io/github/stars/primotion-ai/Yuheng-Inference?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/primotion-ai/Yuheng-Inference) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/primotion-ai/Yuheng) <sub>Native output: reference-anchored progress</sub>

- **RoboProgress**: Dense Reward Prediction with Spatio-Temporal Reasoning `2026.12`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.10013) [![Code](https://img.shields.io/github/stars/paulpacaud/roboprogress?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/paulpacaud/roboprogress) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/paulpacaud/RoboProgress-Qwen3VL-4B) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/datasets/paulpacaud/RoboticRewardModels-Benchmarks) <sub>Native output: grounded frame-level progress</sub>

#### Prompted, token-level, and reasoning-based progress

- **ProgressLM**: Towards Progress Reasoning in Vision-Language Models `2026.01`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2601.15224) <sub>Native output: progress / unanswerable</sub>

- **TOPReward**: Token Probabilities as Hidden Zero-Shot Rewards for Robotics `2026.02`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2602.19313) [![Code](https://img.shields.io/github/stars/TOPReward/TOPReward?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/TOPReward/TOPReward) ![RewardBox](https://img.shields.io/badge/-RewardBox-3E5C76?style=flat-square) <sub>Native output: progress (log-prob)</sub>

- **R²VLM**: Recurrent Reasoning with Vision-Language Models for Estimating Long-Horizon Embodied Task Progress `2026.03`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2603.17312) <sub>Native output: completion % + rationale</sub>

- **SOLE-R1**: Video-Language Reasoning as the Sole Reward for On-Robot Reinforcement Learning `2026.03`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2603.28730) [![Code](https://img.shields.io/github/stars/rai-opensource/sole-r1?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/rai-opensource/sole-r1) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/collections/theaiinstitute/sole-r1) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/collections/theaiinstitute/sole-r1) ![RewardBox](https://img.shields.io/badge/-RewardBox-3E5C76?style=flat-square) <sub>Native output: progress + rationale</sub>

- **ProcVLM**: Learning Procedure-Grounded Progress Rewards for Robotic Manipulation `2026.05`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2605.08774) [![Code](https://img.shields.io/github/stars/ProcVLM/ProcVLM?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/ProcVLM/ProcVLM) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/ce-amtic/ProcVLM-2B) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/datasets/ce-amtic/ProcCorpus-60M) ![RewardBox](https://img.shields.io/badge/-RewardBox-3E5C76?style=flat-square) <sub>Native output: progress + proc. rationale</sub>

- **Feat2Go**: Visual Feature-Grounded Value Estimation for Embodied Reinforcement Learning `2026.05`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2605.30795) <sub>Native output: binned structural progress</sub>

- **LLM-as-a-Verifier**‡: A General-Purpose Verification Framework `2026.07`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2607.05391) <sub>Native output: progress (score-token expectation)</sub>

- **ARS**‡: Agentic Reward System for Robot Learning `2026.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2609.34484) <sub>Native output: per-frame progress</sub>

- **D&A**: Decoupling Description and Assessment Enables VLMs as Zero-Shot Robotic Reward Models `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.03622) [![Code](https://img.shields.io/github/stars/memmelma/dna?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/memmelma/dna) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/datasets/memmelma/dnabench) <sub>Native output: rubric-calibrated progress</sub>

#### Policy- and world-model-coupled progress

- **World-Env**\*: RehearseVLA: Simulated Post-Training for VLAs with Physically-Consistent World Model `2025.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2509.24948) [![Code](https://img.shields.io/github/stars/amap-cvlab/world-env?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/amap-cvlab/world-env) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square)](https://www.modelscope.cn/models/junjxiao/world-env) <sub>Native output: completion probability</sub>

- **ProgressVLA**: Progress-Guided Diffusion Policy for Vision-Language Robotic Manipulation `2026.03`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2603.27670) <sub>Native output: progress</sub>

- **NavWAM**: A Navigation World Action Model for Goal-Conditioned Visual Navigation `2026.06`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.13494) <sub>Native output: progress value</sub>

- **VICTR (IC-VFE)**: VICTR: Value-Informed In-Context Learning for Vision-Language-Action Models `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.08698) [![Code](https://img.shields.io/github/stars/ai4ce/VICTR?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/ai4ce/VICTR) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/collections/ai4ce/victr-value-informed-in-context-learning-for-vlas) <sub>Native output: demo-conditioned task progress</sub>

- **PACE**: Progress Actively-internalized Conditioning Execution for Long-horizon Manipulation `2026.12`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.04051) [![Code](https://img.shields.io/github/stars/Fei-Ni/PACE?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/Fei-Ni/PACE) <sub>Native output: internalized progress + pace consistency</sub>

### Relative

[![Relative](https://img.shields.io/badge/-Relative-009E73?style=flat-square)](#-taxonomy) ***Which is better?*** Orders executions, states, or actions, from a direct comparison of a pair to a utility learned from preferences.

#### Direct pairwise and transition comparators

- **DecisionNCE-T**: DecisionNCE: Embodied Multimodal Representations via Implicit Preference Learning `2024.02`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2402.18137) <sub>Native output: transition-direction score</sub>

- **TimeRewarder**: Learning Dense Reward from Passive Videos via Frame-wise Temporal Distance `2025.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2509.26627) [![Code](https://img.shields.io/github/stars/CowAndSheep/TimeRewarder?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/CowAndSheep/TimeRewarder) <sub>Native output: signed temporal distance</sub>

- **Robo-Dopamine**: General Process Reward Modeling for Robotic Reinforcement Learning `2025.12`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2512.23703) [![Code](https://img.shields.io/github/stars/FlagOpen/Robo-Dopamine?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/FlagOpen/Robo-Dopamine) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/tanhuajie2001/Robo-Dopamine-GRM-8B) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/datasets/tanhuajie2001/Robo-Dopamine-GRM-Dataset) ![RewardBox](https://img.shields.io/badge/-RewardBox-3E5C76?style=flat-square) <sub>Native output: relative progress</sub>

- **Small Stuff**: Robot Critics that Sweat the Small Stuff `2026.06`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.21572) <sub>Native output: pairwise progress judgment</sub>

- **Dream2Reward**: Transition-Alignment Reward Models from Positive Demonstrations for Robotic Manipulation `2026.08`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2608.18787) <sub>Native output: signed transition alignment</sub>

#### Pointwise utilities learned from preferences

- **RL-VLM-F**: Reinforcement Learning from Vision Language Foundation Model Feedback `2024.02`  
  [![Paper](https://img.shields.io/badge/-Paper-7FAFD4?style=flat-square)](https://proceedings.mlr.press/v235/wang24bn.html) <sub>Native output: scalar task utility</sub>

- **Rank2Reward**: Learning Shaped Reward Functions from Passive Video `2024.04`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2404.14735) <sub>Native output: temporal-order utility</sub>

- **VLP**: Vision-Language Preference Learning for Embodied Manipulation `2025.02`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2502.11918) <sub>Native output: trajectory utility</sub>

- **VARP**: Reinforcement Learning from Vision-Language Model Feedback with Agent Regularized Preferences `2025.03`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2503.13817) <sub>Native output: preference utility</sub>

- **MVR**: Multi-view Video Reward Shaping for Reinforcement Learning `2026.03`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2603.01694) [![Code](https://img.shields.io/github/stars/mvr-rl/mvr?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/mvr-rl/mvr) <sub>Native output: state relevance utility</sub>

- **GIFT**: Generalizing Intent for Flexible Test-Time Rewards `2026.03`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2603.22574) <sub>Native output: intent-conditioned utility</sub>

- **FPL**: Freeform Preference Learning for Robotic Manipulation `2026.06`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.32027) [![Code](https://img.shields.io/github/stars/freeform-pl/fpl?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/freeform-pl/fpl) <sub>Native output: criterion-cond. utility</sub>

- **VLM-AR3L**: Vision-Language Models for Absolute and Relative Rewards in Reinforcement Learning `2026.07`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2607.00483) <sub>Native output: utility / pair preference</sub>

- **Listwise VLM reward**: Beyond Pairwise Feedback: Listwise Vision-Language Supervision for Preference-Based Reward Learning `2026.08`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2608.25350) <sub>Native output: preference utility</sub>

- **RAPID**: Scaling Vision-Language Reward Learning for Robot Manipulation in Parallel Simulation `2026.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2609.21767) <sub>Native output: preference utility</sub>

- **SPEAR**: Selective Preference Elicitation with Adaptive Rewards for VLM-Guided Robotic Manipulation `2026.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.21621) <sub>Native output: selective VLM preference utility</sub>

#### Candidate-action comparators

- **RoboMonkey**: Scaling Test-Time Sampling and Verification for Vision-Language-Action Models `2025.06`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2506.17811) [![Code](https://img.shields.io/github/stars/robomonkey-vla/RoboMonkey?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/robomonkey-vla/RoboMonkey) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/robomonkey-vla/monkey-verifier-7b) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/datasets/robomonkey-vla/action_preference_bridge) <sub>Native output: rank</sub>

- **RoVer**: Robot Reward Model as Test-Time Verifier for Vision-Language-Action Model `2025.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2510.10975) <sub>Native output: rank + direction</sub>

- **EVE**‡: A Generator-Verifier System for Generative Policies `2025.12`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2512.21430) <sub>Native output: candidate selection</sub>

- **CoVer**: Scaling Verification Can Be More Effective than Scaling Policy Learning for Vision-Language-Action Alignment `2026.02`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2602.12281) [![Code](https://img.shields.io/github/stars/cover-vla/cover-vla?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/cover-vla/cover-vla) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/cover-vla) <sub>Native output: alignment score</sub>

- **TapSampling**: Inference-Time Sampling with a Task-Progress-Understanding Verifier for Robotic Manipulation `2026.05`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2605.25547) [![Code](https://img.shields.io/github/stars/aipixel/TapSampling?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/aipixel/TapSampling) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/collections/SizheZhao/tapsampling) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/datasets/SizheZhao/TapSampling-CALVIN-Part-Data) <sub>Native output: progress delta</sub>

- **PreferenceFlow**: Test-Time Guidance of Flow-Matching Robot Policies from Human Interventions `2026.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2609.36872) <sub>Native output: action preference utility</sub>

- **TeV**: Looking Back to Move Forward: Temporal Verification for Generative Robot Policies `2026.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2609.39038) <sub>Native output: action energy</sub>

- **DiVeR**: Decision-Critical Verifier Learning for VLA Test-Time Scaling `2026.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.04933) <sub>Native output: candidate utility</sub>

- **ForkCast**: Predictive Recovery for Vision-Language-Action Policies via Counterfactual Futures `2026.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.18650) <sub>Native output: counterfactual candidate progress</sub>

- **VeriVLA**: Adaptive Test-Time Verification for Flow-Based VLAs with Latent World Models `2026.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.21985) <sub>Native output: candidate-chunk progress ranking</sub>

- **HDH**: Learning Low-Latency Action Verification for Frozen Vision-Language-Action Models `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.14834) <sub>Native output: candidate-chunk success score</sub>

### Temporal Value

[![Temporal Value](https://img.shields.io/badge/-Temporal_Value-CC79A7?style=flat-square)](#-taxonomy) ***Which stage, and how well is it going?*** Measures against a reference the execution itself sets: the stage reached, the time to go, or the return expected under the policy that continues it.

#### Stage-decomposed values

- **CLIP-Motion**: Learning Reward Functions for Robotic Actions Using Consecutive Observations `2023.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2311.03485) <sub>Native output: motion stage / stage reward</sub>

- **VICtoR**: Learning Hierarchical Vision-Instruction Correlation Rewards for Long-horizon Manipulation `2024.05`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2405.16545) <sub>Native output: stage-aware motion progress</sub>

- **REDS**: Subtask-Aware Visual Reward Learning from Segmented Demonstrations `2025.02`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2502.20630) <sub>Native output: subtask-conditioned reward</sub>

- **TeViR**: Text-to-Video Reward with Diffusion Models for Efficient Reinforcement Learning `2025.05`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2505.19769) <sub>Native output: reached-reference stage</sub>

- **T2-VLM**‡: Training-free Generation of Temporally Consistent Rewards from VLMs `2025.07`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2507.04789) <sub>Native output: tracked subgoal reward</sub>

- **SARM**: Stage-Aware Reward Modeling for Long Horizon Robot Manipulation `2025.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2509.25358) [![Code](https://img.shields.io/github/stars/xdofai/opensarm?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/xdofai/opensarm) <sub>Native output: stage + progress</sub>

- **PALM**: Progress-Aware Policy Learning via Affordance Reasoning for Long-Horizon Robotic Manipulation `2026.01`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2601.07060) [![Code](https://img.shields.io/github/stars/PLAN-Lab/PALM?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/PLAN-Lab/PALM) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square)](https://github.com/PLAN-Lab/PALM#-checkpoints) <sub>Native output: progress</sub>

- **MARVL**: Multi-Stage Guidance for Robotic Manipulation via Vision-Language Models `2026.01`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2602.15872) <sub>Native output: staged similarity</sub>

- **SARM2**: Multi-Task Stage Aware Reward Modeling for Self Improving Robotic Manipulation `2026.06`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.10305) [![Code](https://img.shields.io/github/stars/xdofai/opensarm?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/xdofai/opensarm) <sub>Native output: stage + value</sub>

- **STDR**: Stage-Transition Dense Reward Modeling for Reinforcement Learning `2026.06`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.31377) <sub>Native output: stage + within-stage progress</sub>

- **REMORA**: Tracking Task Progress Through Errors and Recovery: A Benchmark and Recurrent Distributional Model `2026.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.39125) <sub>Native output: distributional stage progress</sub>

- **RM-VLM**: From Natural-Language Task Descriptions to Vision-Grounded Reward Machines `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.08308) <sub>Native output: automaton transition value</sub>

- **Grana**: Compositional Reward Modeling for Long-Horizon Robot Manipulation `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.24926) [![Code](https://img.shields.io/github/stars/NVlabs/Grana?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/NVlabs/Grana) <sub>Native output: open-vocab subtask + composed progress</sub>

- **RoboStep**: Robot Rewards Benefit from Tracking Task Progress Step by Step `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.39097) <sub>Native output: step-gated dense reward</sub>

#### Temporal distance values

- **Self-Improving EFM**: Self-Improving Embodied Foundation Models `2025.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2509.15155) <sub>Native output: steps-to-go distribution</sub>

- **RynnValue**: Scaling Robotic Value Foundation Models with Temporal Distance `2026.08`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2608.09853) [![Code](https://img.shields.io/github/stars/alibaba-damo-academy/RynnValue?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/alibaba-damo-academy/RynnValue) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/Alibaba-DAMO-Academy/RynnValue-4B) ![RewardBox](https://img.shields.io/badge/-RewardBox-3E5C76?style=flat-square) <sub>Native output: temporal distance (absolute + signed)</sub>

#### Policy-indexed and value-in-the-loop models

- **V-PTR**: Robotic Offline RL from Internet Videos via Value-Function Learning `2023.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2309.13041) <sub>Native output: task Q-value</sub>

- **Hume**: Introducing System-2 Thinking in Visual-Language-Action Model `2025.05`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2505.21432) [![Code](https://img.shields.io/github/stars/hume-vla/hume?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/hume-vla/hume) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/Hume-vla/Hume-System2) <sub>Native output: Q-value</sub>

- **RECAP**: (^*_0.6): A VLA That Learns From Experience `2025.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2511.14759) <sub>Native output: return distribution (steps to success)</sub>

- **Cosmos Policy**: Fine-Tuning Video Models for Visuomotor Control and Planning `2026.01`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2601.16163) [![Code](https://img.shields.io/github/stars/NVlabs/cosmos-policy?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/NVlabs/cosmos-policy) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/collections/nvidia/cosmos-policy) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/collections/nvidia/cosmos-policy) <sub>Native output: return value</sub>

- **RISE**\*: Self-Improving Robot Policy with Compositional World Model `2026.02`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2602.11075) [![Code](https://img.shields.io/github/stars/OpenDriveLab/RISE?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/OpenDriveLab/RISE) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square)](https://github.com/OpenDriveLab/RISE) <sub>Native output: progress/TD value</sub>

- **ViVa**: A Video-Generative Value Model for Robot Reinforcement Learning `2026.04`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2604.08168) [![Code](https://img.shields.io/github/stars/GigaAI-research/ViVa?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/GigaAI-research/ViVa) <sub>Native output: task value</sub>

- **Frozen-VLA value probes**: What Frozen VLAs Already Know About Success: A Probing Study of Value-Like Structure in Foundation Robot Policies `2026.05`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2605.28527) <sub>Native output: discounted outcome</sub>

- **MV-WAM**: Manifold-Aware World Action Model with Value Augmentation `2026.06`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.21088) <sub>Native output: return value</sub>

- **DGAC**: Robot Self-Improvement via Human-Video Dynamics Models `2026.06`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.21406) <sub>Native output: value / candidate rank</sub>

- **Robo-ValueRL**: Reliable Value Estimation for Offline-to-Online Reinforcement Learning `2026.07`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2607.09866) [![Code](https://img.shields.io/github/stars/Open-X-Humanoid/Robo-ValueRL?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/Open-X-Humanoid/Robo-ValueRL) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/X-Humanoid/Robo-ValueRL) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/datasets/X-Humanoid/Robo-ValueRL) ![RewardBox](https://img.shields.io/badge/-RewardBox-3E5C76?style=flat-square) <sub>Native output: normalized time-to-go value</sub>

- **WCM**: A World Critic Model for Vision-Language-Action Reinforcement Learning `2026.07`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2607.29613) [![Code](https://img.shields.io/github/stars/sylvestf/WCM?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/sylvestf/WCM) <sub>Native output: history value</sub>

- **SeeQ**: Training Generalist Value Functions for Long-Horizon Robotic Manipulation `2026.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2609.22085) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/CMU-AIRe/SeeQ-3B) <sub>Native output: subtask Q-value</sub>

- **eVTA**: Demonstration-Free Success-Probability Reward Learning for Generalist Robot Policies `2026.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2609.33653) <sub>Native output: expected future success</sub>

- **MetaWAM**: From Video Frames to Robot Meta-Frames: A Unified Latent Interface for World Action Models `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.14365) <sub>Native output: return value</sub>

- **DexWAC**: A Unified World-Actor-Critic Model for Dexterous Robot Manipulation `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.32654) <sub>Native output: endpoint reward + bootstrapped value</sub>

### Hybrid

[![Hybrid](https://img.shields.io/badge/-Hybrid-6E6E6E?style=flat-square)](#-taxonomy) ***What happened, and on what evidence?*** Composes several judgments, from different families or as the fields of a structured verification judgment.

#### Composite rewards and multi-interface models

- **GRAPE**: Generalizing Robot Policy via Preference Alignment `2024.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2411.19309) <sub>Native output: stage cost + self-likelihood + success</sub>

- **VLAC**: A Vision-Language-Action-Critic Model for Robotic Real-World Reinforcement Learning `2025.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2509.15937) [![Code](https://img.shields.io/github/stars/InternRobotics/VLAC?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/InternRobotics/VLAC) ![RewardBox](https://img.shields.io/badge/-RewardBox-3E5C76?style=flat-square) <sub>Native output: relative progress + done</sub>

- **Robometer**: Scaling General-Purpose Robotic Reward Models via Trajectory Comparisons `2026.03`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2603.02115) [![Code](https://img.shields.io/github/stars/robometer/robometer?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/robometer/robometer) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/robometer/Robometer-4B) ![RewardBox](https://img.shields.io/badge/-RewardBox-3E5C76?style=flat-square) <sub>Native output: progress + success + pref.</sub>

- **Large Reward Models**: Generalizable Online Robot Reward Generation with Vision-Language Models `2026.03`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2603.16065) [![Code](https://img.shields.io/github/stars/physical-superintelligence-lab/Large-Reward-Models?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/physical-superintelligence-lab/Large-Reward-Models) ![RewardBox](https://img.shields.io/badge/-RewardBox-3E5C76?style=flat-square) <sub>Native output: multi-part reward</sub>

- **VLLR**: Generalizable Dense Reward for Long-Horizon Robotic Tasks `2026.03`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2604.00055) <sub>Native output: subgoal progress (critic init.) + self-certainty + outcome</sub>

- **ARM**: Advantage Reward Modeling for Long-Horizon Manipulation `2026.04`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2604.03037) <sub>Native output: advantage + completion</sub>

- **CoRe**: Combined Rewards with Vision-Language Model Feedback for Preference-Aligned Reinforcement Learning `2026.07`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2607.01721) <sub>Native output: formal + residual reward</sub>

- **ACE-Brain-0.5**: A Unified Embodied Foundational Model for Physical Agentic AI `2026.07`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2607.04426) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/ACERobotics/ACE-Brain-0.5-8B) <sub>Native output: progress + preference</sub>

- **TrustRoboReward**: Preference-Ordered Isotonic Score Editing for Multi-Paradigm Robot Reward Models `2026.08`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2608.08491) <sub>Native output: scores / comparisons + rationale</sub>

- **FIERCE**: From Generalist Robot Policies to Fast Specialists via Progress-Failure Feedback `2026.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2609.18651) <sub>Native output: progress + future failure risk</sub>

- **Flora-Rewarder**: FLORA: An Open Model Suite for Scaling Robotics Data Engines `2026.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.31779) [![Code](https://img.shields.io/github/stars/NVlabs/Flora?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/NVlabs/Flora) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/nvidia/Flora-Rewarder) ![RewardBox](https://img.shields.io/badge/-RewardBox-3E5C76?style=flat-square) <sub>Native output: episode grade (1–5) + step action quality + rubric scores</sub>

- **Event2Reward**: Learning Robotic Rewards from Progress Relations `2026.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.39212) <sub>Native output: absolute + relative progress potential</sub>

- **RoboFailAtlas**: Structured Reward Learning from Diverse Robot Failures `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.41560) [![Code](https://img.shields.io/github/stars/LianGroup-NJU/RoboFailAtlas-2026?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/LianGroup-NJU/RoboFailAtlas-2026) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/LianGroup-NJU/RoboFailAtlas-Joint-RM) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/datasets/LianGroup-NJU/RoboFailAtlas) <sub>Native output: progress + success + failure taxonomy</sub>

- **TouchMeter**: Grounding Robotic Reward Models in Physical Interaction Events `2026.12`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.17163) <sub>Native output: progress + contact keyframes + countdown</sub>

- **RoboPRM**: Knowing How Far Is Not Knowing Which Way: Robotics Progress Ranking Model for Test-Time Steering `2026.12`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.23627) <sub>Native output: global progress + local candidate ranking</sub>

- **Glancer**: Done or Gone Wrong, at a Glance: An Online Judge for Closed-Loop Embodied Agents `2026.12`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.24607) <sub>Native output: subtask completion + failure probability</sub>

#### Structured process critics and failure diagnosis

- **AHA**: A Vision-Language-Model for Detecting and Reasoning Over Failures in Robotic Manipulation `2024.10`  
  [![Paper](https://img.shields.io/badge/-Paper-7FAFD4?style=flat-square)](https://openreview.net/forum?id=JVkdSi7Ekg) <sub>Native output: sub-task verdict + failure explanation</sub>

- **Guardian**: Detecting Robotic Planning and Execution Errors with Vision-Language Models `2025.12`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2512.01946) [![Code](https://img.shields.io/github/stars/paulpacaud/Guardian-FailCot?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/paulpacaud/Guardian-FailCot) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/paulpacaud/guardian-thinking) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/collections/paulpacaud/robotic-failure-detection-dataset-and-model-guardian) <sub>Native output: verdict + reasoning trace</sub>

- **PRIMO-R1**: From Passive Observer to Active Critic: Reinforcement Learning Elicits Process Reasoning for Robotic Manipulation `2026.03`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2603.15600) ![RewardBox](https://img.shields.io/badge/-RewardBox-3E5C76?style=flat-square) <sub>Native output: progress + failure + CoT</sub>

- **VLAC-Cut**: HELP: Human-Efficient Large-Scale Robot Post-Training with Rollout Segmentation `2026.07`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2607.09776) [![Code](https://img.shields.io/github/stars/InternRobotics/VLAC-cut?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/InternRobotics/VLAC-cut) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/InternRobotics/VLAC-Cut) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/datasets/InternRobotics/VLAC-Cut-FullData) ![RewardBox](https://img.shields.io/badge/-RewardBox-3E5C76?style=flat-square) <sub>Native output: signed progress + diagnosis + cut points</sub>

- **PROVE / PROVE-Lite**: PROVE: Predict-to-Specify and Observe-to-Verify for Human-Aligned Evaluation of Mobile Manipulation `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.33733) <sub>Native output: outcome + per-condition diagnosis</sub>

- **Pass-Critic**: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies `2026.12`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.05317) [![Code](https://img.shields.io/github/stars/dreamkeeperhu/Pass-Critic?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/dreamkeeperhu/Pass-Critic) <sub>Native output: 4-way phase-semantic verdict</sub>

- **APE**: Agentic Progress Estimation for Robotic Tasks `2026.12`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.13848) <sub>Native output: progress + when/why/where diagnosis</sub>

#### Judges for generated robot behavior

- **ReWorld**\*: Multi-Dimensional Reward Modeling for Embodied World Models `2026.01`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2601.12428) <sub>Native output: hierarchical four aspects</sub>

- **RoboAlign-R1**\*: Distilled Multimodal Reward Alignment for Robot Video World Models `2026.05`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2605.03821) <sub>Native output: six scores</sub>

- **Reward as an Agent**\*: Reward as An Agent for Embodied World Models `2026.06`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.19990) [![Code](https://img.shields.io/github/stars/SpursLipu/Reward-as-An-Agent-for-Embodied-World-Models?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/SpursLipu/Reward-as-An-Agent-for-Embodied-World-Models) <sub>Native output: 4-aspect scores + rationale</sub>

- **RoboGaze**\*‡: Evaluating Robot World Models via Structured Vision-Language Analysis `2026.06`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.28385) <sub>Native output: localized failure events + severity</sub>

- **EVO-WAM**\*‡: Evolving World Action Models through Video-Action Verification `2026.09`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2609.38057) <sub>Native output: completion + action consistency</sub>

- **RoboJudge-9B**\*: RoboJudge: Multimodal Language Models as Judges for Embodied Video Generation `2026.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.27782) <sub>Native output: physical adherence + instruction alignment + rationale</sub>

- **TIF\***: Trusting Imagined Futures: Auditing Imagined Rewards for VLA Post-Training `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.04873) <sub>Native output: utility + 5D quality + audit risk</sub>

- **Verify2Act\***: Critic-Guided Latent World Models for Verifying Language-Conditioned Manipulation Plans `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.25243) <sub>Native output: consistency + goal satisfaction</sub>

- **WorldPhyReward\***: WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.34130) [![Code](https://img.shields.io/github/stars/chuziyuan139/WorldPhy?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/chuziyuan139/WorldPhy) [![Weights](https://img.shields.io/badge/-Weights-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/pandabear139/WorldPhyReward) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/datasets/pandabear139/WorldPhy) <sub>Native output: 7D physical/instruction scores + reasons</sub>

#### Protocol judges and runtime verification

- **PRM-as-a-Judge**‡: A Dense Evaluation Paradigm for Fine-Grained Robotic Auditing `2026.03`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2603.21669) [![Code](https://img.shields.io/github/stars/Yuheng2000/PRM-as-a-Judge?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/Yuheng2000/PRM-as-a-Judge) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/datasets/yuheng2000/RoboPulse) <sub>Native output: outcome–process–diagnosis profile</sub>

- **Thea**‡: Towards the Harness of Embodied Agents `2026.08`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2608.11246) [![Code](https://img.shields.io/github/stars/EIT-HAI/Thea?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/EIT-HAI/Thea) <sub>Native output: status + evidence + cause</sub>

- **VeriFine-Judge**: VeriFine: Scaling Verification for Self-Improvement in Embodied Reasoning `2026.10`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.08761) <sub>Native output: rubric scores + diagnostics</sub>

- **SealedLoop‡**: Keep or Roll Back? Out-of-Loop Judges for Self-Improving VLA and End-to-End Embodied Policies `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.33794) [![Code](https://img.shields.io/github/stars/zilin-huang/SealedLoop?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/zilin-huang/SealedLoop) [![Data](https://img.shields.io/badge/-Data-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/datasets/zilinhuang/SealedLoop) <sub>Native output: sealed sequential keep/rollback test</sub>

- **RoboVerify‡**: A Self-Verification Harness for Agentic Robotics `2026.11`  
  [![Paper](https://img.shields.io/badge/-Paper-E58A8F?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.40769) [![Code](https://img.shields.io/github/stars/roboverify/roboverify?style=flat-square&logo=github&label=Code&color=B7CADB)](https://github.com/roboverify/roboverify) <sub>Native output: geometry-grounded candidate selection</sub>

Related evaluators outside the survey's corpus: [GORDON](https://arxiv.org/abs/2608.03753) · [ProgAgent](https://arxiv.org/abs/2603.07784) · [EVOLVE-VLA](https://arxiv.org/abs/2512.14666) · [ProgVLA](https://arxiv.org/abs/2605.28231) · [Diffusion Reward](https://arxiv.org/abs/2312.14134) · [VLA-Corrector](https://arxiv.org/abs/2609.06508) · [Success Visitation Matching](https://arxiv.org/abs/2606.23640)

## 🧪 C. Benchmarks

**RRM-Bench-1K** (ours) tests whether a reward follows the task state of a real execution rather than motion, elapsed time, or what the camera happens to show. Its four contrast suites each separate the credited condition from a cue that usually comes with it.

<p align="center">
  <a href="./assets/readme/suites.jpg">
    <img src="./assets/readme/suites.jpg" width="100%" alt="The four contrast suites of RRM-Bench-1K">
  </a>
</p>

| Benchmark | Measures | Scale |
|---|---|---|
| [**RRM-Bench-1K**](https://ethanliang99.github.io/awesome-robot-reward-model/#bench) (ours) | Whether credit follows the task state: fulfillment, credit withdrawal, and camera evidence | 1,117 real-robot videos |
| [ManiRewardBench](https://arxiv.org/abs/2602.19313) | Stage progress; success detection | 653 episodes; 130 tasks |
| [RBM-EVAL](https://arxiv.org/abs/2603.02115) | Progress alignment; ranking | 571 OOD videos |
| [PRIMO Bench](https://arxiv.org/abs/2603.15600) | Progress under task and scene shift | 18k samples; humanoid set |
| [RoboRewardBench](https://arxiv.org/abs/2601.00675) | Episode-end progress grade (1–5) | 2,831 test items |
| [RoboRMBench](https://arxiv.org/abs/2609.05401) | Paraphrase invariance of rewards | 2,390 trajectories |
| [Progress-Bench](https://arxiv.org/abs/2601.15224) | Progress from a demo; answerability | > 3k instances |
| [OpenGVL](https://arxiv.org/abs/2509.17321) | Temporal order of shuffled frames | 200 trajectories; 4 datasets |
| [RoboPulse](https://arxiv.org/abs/2603.21669) | Pairwise progress discrimination | 1,800 pairs; 816 tasks |
| [Suboptimal-Value-Bench](https://arxiv.org/abs/2606.24742) | Value under hesitation and retry | 800 trajectories; 15 tasks |
| [RoboPulse++](https://arxiv.org/abs/2608.14284) | Interval-level progress direction | 2,244 intervals |
| [FailBench](https://arxiv.org/abs/2609.03611) | Binary success detection | 2,197 attempts; 14 sources |
| [RoboValue](https://arxiv.org/abs/2610.26663) | Grounding, progress, recovery, and subtask credit | 2,792 test trajectories; 15 sim + 20 real tasks |
| [LOOM](https://arxiv.org/abs/2610.32776) | Long-horizon action-weighted dense progress | 19,618 calibrated frames |
| [ReSTEP](https://arxiv.org/abs/2610.39125) | Stage progress through errors and recovery | 3,156 real-robot episodes; 2 tasks |
| [WorldPhy](https://arxiv.org/abs/2611.34130) | Fine-grained physical plausibility of world models | 300 tasks; > 12k annotations |
| [Yuheng Bench](https://arxiv.org/abs/2611.38542) | OOD progress calibration across balanced outcomes | OOD success/suboptimal/failure set |
| [RoboGrade](https://arxiv.org/abs/2611.40931) | Multidimensional execution quality (REQS 0–5) | ~2,300 episodes; 23 sources; 15 embodiments |
| [RoboProgBench](https://arxiv.org/abs/2612.10013) | Grounded dense progress and progress transition accuracy | 80k train; 1k annotated OOD eval |
| [WorldTruth](https://arxiv.org/abs/2612.11851) | Failure fidelity in robotic world models | 506 task-specific failure templates |

## 🗂️ D. Data

**Reward corpora released with a model**
- [RBM-1M](https://arxiv.org/abs/2603.02115) (Robometer): more than one million trajectories with progress, success, and preference labels.
- [Robo-Dopamine GRM data](https://huggingface.co/datasets/tanhuajie2001/Robo-Dopamine-GRM-Dataset): multiview state pairs built from annotated keyframes.
- [DenseReward corpus](https://huggingface.co/datasets/densereward/DenseReward): simulated episodes with failures and recoveries.
- [RoboFailAtlas](https://huggingface.co/datasets/LianGroup-NJU/RoboFailAtlas) ([paper](https://arxiv.org/abs/2611.41560)): 124,354 manipulation trajectories across 85 tasks, including 29,500 with event-level failure, progress, and outcome annotations.

**Robot failure and recovery data**
- [RoboMIND](https://arxiv.org/abs/2412.13877): real teleoperation failures annotated with their causes.
- [RoboFAC](https://arxiv.org/abs/2505.12224), [FailSafe](https://arxiv.org/abs/2510.01642), [AHA](https://arxiv.org/abs/2410.00371): failures generated in simulation, with failure reasoning or corrections.
- [Guardian / FailCoT](https://arxiv.org/abs/2512.01946): planning and execution failures with reasoning traces, in simulation and on a real UR5.
- [ViFailback](https://arxiv.org/abs/2512.02787): real manipulation failures with correction guidance.
- [Dream2Fix](https://arxiv.org/abs/2603.13528): failures generated by a world model from real demonstrations.
- [SO-101 deployment study](https://arxiv.org/abs/2606.08881): naturally occurring failures on a low-cost arm.
- [EgoRecovery](https://arxiv.org/abs/2607.19745): human recovery behavior from an egocentric view.
- [Rollout then Recycle (ArmnetBench v0.1)](https://arxiv.org/abs/2611.03168): 3,718 labelled real-robot SO-101 episodes (73% failures) across 7 policies and 12 tasks, released in reward-model format.
- [VLA-Tug dataset](https://arxiv.org/abs/2611.08425): 3,180 annotated manipulation episodes for latent failure detection in VLAs.
- [FailureGen](https://arxiv.org/abs/2611.22367): synthetic robot failure videos with temporal event annotations generated by an action-conditioned Cosmos world model.

**Real-robot evaluation platforms**
- [RoboChallenge Table30 and Table30 V2](https://robochallenge.ai/): learned policies scored by a rubric on standardized tasks; the source of RRM-Bench-1K.
- [RoboArena](https://arxiv.org/abs/2506.18123): double-blind pairwise comparisons of policies on the DROID setup.
- [REASSEMBLE](https://researchdata.tuwien.ac.at/records/0ewrv-8cb44), [RH20T](https://rh20t.github.io/): real demonstrations with success or quality labels.

**Human and egocentric video with error or outcome labels**
- [HRDexDB](https://snuvclab.github.io/HRDexDB/) · [IndEgo](https://indego-dataset.github.io/) · [EgoPER](https://khoury.northeastern.edu/home/eelhami/egoper.htm) · [CaptainCook4D](https://captaincook4d.github.io/captain-cook/) · [HoloAssist](https://holoassist.github.io/) · [Assembly101](https://assembly-101.github.io/)

## 🤝 Contributing

Contributions are very welcome: new papers, corrections, better categorization, or dead-link fixes.

1. Read [CONTRIBUTING.md](./CONTRIBUTING.md) for the entry format and placement rules.
2. Edit this README and submit a pull request against `main`. Include the first public release date, the native output, and your family choice when adding a paper.

## 🙏 Acknowledgements

We thank the researchers who make their papers, code, models, and datasets publicly available, and the maintainers of the related collections that help the community navigate this fast-moving field.

## ⚖️ License

The list is released under [CC0-1.0](./LICENSE). The listed papers remain under their own licenses and copyright. On the project page, the fonts keep their SIL Open Font License, and the robot videos, which record RoboChallenge executions, keep their own terms.

## 📝 Citation

If you find our repository useful, please cite:

```bibtex
@article{liang2026rrm,
  title   = {Robotic Reward Models in the Foundation-Model Era},
  author  = {Liang, Guoqiang and Lin, Yiqi and Zhou, Shangchen and
             Zeng, Wenzheng and Chen, Yanzhe and Bai, Zechen and
             Shou, Mike Zheng},
  journal = {arXiv preprint arXiv:2611.20741},
  year    = {2026},
  url     = {https://arxiv.org/abs/2611.20741}
}
```

If you like the repository, please give us a star ⭐
