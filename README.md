# Omni Intelligence

A curated list of papers on omni-modal intelligence: foundations, modeling and training, evaluation, real-world agents, and recursive self-improvement.

Papers are listed in tables. The name links to the paper.

## Contents

- [Foundations](#foundations)
  - [LLM and Reasoning](#llm-and-reasoning)
  - [DeepSeek](01-foundations/deepseek.md)
  - [Persona](01-foundations/persona.md)
  - [Vision-Language Models](#vision-language-models)
  - [Audio Foundations](#audio-foundations)
  - [OCR](01-foundations/ocr.md)
  - [World Model](01-foundations/world-model.md)
  - [Embody](01-foundations/embody.md)
  - [RL](01-foundations/rl.md)
- [Omni Modeling and Training](#omni-modeling-and-training)
  - [Duplex Omni Models](#duplex-omni-models)
    - [Full-duplex Audio-Visual Models](#full-duplex-audio-visual-models)
    - [Streaming Video Interaction](#streaming-video-interaction)
  - [Simplex Omni Models](#simplex-omni-models)
    - [Qwen Omni Series](#qwen-omni-series)
    - [MiMo Series](#mimo-series)
    - [MiniCPM Series](#minicpm-series)
    - [Other Open Models](#other-open-models)
  - [Duplex Audio Models](#duplex-audio-models)
- [Omni Evaluation](#omni-evaluation)
  - [Simplex Omni Evaluation](#simplex-omni-evaluation)
  - [Duplex Omni Evaluation](#duplex-omni-evaluation)
  - [Audio Duplex Evaluation](#audio-duplex-evaluation)
  - [Audio Simplex Evaluation](#audio-simplex-evaluation)
  - [Speech Generation Evaluation](#speech-generation-evaluation)
- [Real-world Omni Agents](#real-world-omni-agents)
  - [Voice Agents](#voice-agents)
  - [Audio-Visual Agents](#audio-visual-agents)
- [RSI](05-rsi/README.md)

## Foundations

Language, DeepSeek, persona, vision-language, audio, OCR, world-model, embodied, and RL foundations that omni models build on.

### LLM and Reasoning

Language modeling, instruction following, long context, and multi-step reasoning used as the backbone for later omni systems.

### DeepSeek

How DeepSeek trains and stores a language model. Multi-token prediction adds future tokens to the loss. Engram looks up local n-gram patterns in constant time.

### Persona

How a model acquires a stable way of behaving: written principles, character training, and the directions inside the network that those traits correspond to.

### Vision-Language Models

How images and video connect to language: visual encoders, connectors into the LLM, joint training, and instruction tuning.

### Audio Foundations

Speech and general audio before fusion with other modalities: recognition, speaker and paralinguistic cues, representation, and speech generation.

### OCR

Reading printed and handwritten text in images, documents, and video.

### World Model

An internal model of how the world changes, used for prediction and planning.

### Embody

Models that connect seeing and language to physical action.

### RL

Reinforcement learning after pretraining: preference and policy optimization, on-policy distillation, training frameworks, and agentic RL.

DPO 是离线的偏好学习,GRPO 是在线的结果奖励,OPD 把在线采样和每个 token 的教师信号结合起来,MOPD 等于 OPD 加多教师再加 GRPO。

## Omni Modeling and Training

How text, vision, and audio are combined in one model and trained for interaction over time.

### Duplex Omni Models

The model watches a live stream and can decide to speak, stay silent, or keep going while new frames arrive.

#### Full-duplex Audio-Visual Models

The model keeps receiving audio and video while it speaks.

| Model | Venue | What it does | Links |
| --- | --- | --- | --- |
| [Sage-Interaction](https://arxiv.org/abs/2612.02084) | Xu et al., arXiv 2026 | 9B full-duplex audio-visual model built on MiniCPM-o 4.5. Every second it chooses to listen, speak, or delegate a longer task to a backend, and reports the result later in the conversation. | [Project](https://internlm.github.io/Sage-Interaction/) · [Code](https://github.com/internlm/Sage-Interaction) |
| [MOSS-Live](https://openmoss.ai/blog/en/moss-live/) | OpenMOSS, 2026 | Full-duplex dialogue with camera and screen-sharing input. A foreground model listens and speaks, and a background model handles reasoning and tools while the conversation continues. No technical report found. | [Code](https://github.com/OpenMOSS/MOSS-Live) · [API](https://platform.moss.cn/en/docs/models/moss-live-1.1) |
| [Higgs Realtime Duplex](https://www.boson.ai/blog/higgs-realtime-duplex) | Boson AI, 2026 | 45B MoE front model that listens, watches, talks, and renders its own face in 160 ms chunks. It thinks, calls tools, and delegates to a larger model without pausing. Research preview; no technical report found. | [Page](https://www.boson.ai/higgs-realtime-duplex) |
| [Jarvis](https://arxiv.org/abs/2610.23804) | Wang et al., arXiv 2026 | Coordination harness between a full-duplex front model and background workers. Jarvis-Omni builds on Venus-Omni and rechecks visual evidence before and during playback, since the scene can change while nobody speaks. | [Project](https://amphionteam.github.io/Jarvis-Demo/) · [Code](https://github.com/AmphionTeam/Jarvis) |
| [Realtime-Venus](https://arxiv.org/abs/2609.13814) | Venus Team, arXiv 2026 | Full-duplex system with two models. Realtime-Venus-Omni does audio-visual dialogue. A background harness can reason and use tools while the conversation continues. | |
| [Gander](https://arxiv.org/abs/2609.08977) | Hunyuan Speech Team, arXiv 2026 | Full-duplex audio-visual dialogue. A cerebellum speaks in real time, and a brain handles reasoning and tools while the conversation continues. | [Project](https://Omni-Interaction-Gander.github.io/Omni-Interaction-Agent) · [Code](https://github.com/Omni-Interaction-Gander/Omni-Interaction-Agent) |
| [DuplexOmni](https://arxiv.org/abs/2606.09186) | Huang et al., arXiv 2026 | Streaming audio and video in, text and speech out. An interaction layer speaks in real time, and a thinking layer handles reasoning and tools in parallel. | [Code](https://github.com/MuyeHuang/DuplexOmni) |
| [MiniCPM-o 4.5](https://arxiv.org/abs/2604.27393) | Cui et al., arXiv 2026 | Sees, listens, and speaks at the same time. Omni-Flow puts inputs and outputs on one timeline, including proactive reminders. | [Code](https://github.com/OpenBMB/MiniCPM-o) |

#### Streaming Video Interaction

The model watches a video stream and chooses when to speak, stay silent, or continue.

| Model | Venue | What it does | Links |
| --- | --- | --- | --- |
| [MOSS-VL](https://arxiv.org/abs/2608.15045) | Wang et al., arXiv 2026 | Real-time vision-language interaction. The Realtime variant keeps seeing new frames while it generates, and is trained on when to speak, stay silent, or revise. | [Project](https://openmoss.ai/MOSS-VL/moss-vl.html) |
| [JoyAI-VL-Interaction](https://arxiv.org/abs/2606.14777) | Yao et al., arXiv 2026 | Watches a live video and, each second, chooses to stay silent, respond, or hand the problem to a background model. | [Code](https://github.com/jd-opensource/JoyAI-VL-Interaction) |
| [AURA](https://arxiv.org/abs/2604.04184) | Lu et al., arXiv 2026 | Streaming video model for real-time questions and proactive replies. It can remain silent or respond on its own. | [Project](https://aurateam2026.github.io/) |
| [Proact-VL](https://arxiv.org/abs/2603.03447) | Yan et al., ICML 2026 | A response head decides when to speak on a live video, aimed at commentary and guidance. | [Code](https://github.com/microsoft/AnthropomorphicIntelligence/tree/main/Proact-VL) |
| [Streamo](https://arxiv.org/abs/2512.21334) | Xia et al., CVPR 2026 | Streaming video assistant. Silence, standby, and response states decide when to speak. | [Code](https://github.com/maifoundations/Streamo) |
| [MMDuet2](https://arxiv.org/abs/2512.06810) | Wang et al., ICLR 2026 | During playback, decides from the video so far whether to reply or stay silent. Trained with multi-turn reinforcement learning. | [Code](https://github.com/yellow-binary-tree/MMDuet2) |
| [LiveCC](https://arxiv.org/abs/2504.16030) | Chen et al., CVPR 2025 | Real-time video commentary, trained by interleaving ASR words with frames by timestamp. | [Project](https://showlab.github.io/livecc) |
| [VideoLLM-online](https://arxiv.org/abs/2406.11816) | Chen et al., CVPR 2024 | Dialogue inside a continuous video stream, including when to respond during the stream. | [Code](https://github.com/showlab/VideoLLM-online) |

### Simplex Omni Models

The model receives the whole input and returns one answer. It does not have to decide, on its own, when to speak during a live stream.

#### Qwen Omni Series

Text, image, audio, and video go in. Text and speech come out. Later models change the Thinker–Talker design, the context length, and how speech stays aligned with text.

| Model | Venue | What it does | Links |
| --- | --- | --- | --- |
| [Qwen3.8-Omni-Flash](https://arxiv.org/abs/2609.25611) | Qwen Team, arXiv 2026 | Sparse MoE and a 1M context, for long video and audio work that calls tools. | |
| [Qwen3.5-Omni](https://arxiv.org/abs/2604.15804) | Qwen Team, arXiv 2026 | Longer audio and video context. Text and speech stay aligned, and this generation adds turn-taking and interruption. | [API](https://www.alibabacloud.com/help/en/model-studio/qwen-omni) |
| [Qwen3-Omni](https://arxiv.org/abs/2509.17765) | Qwen Team, arXiv 2025 | MoE Thinker–Talker, longer audio, and lower streaming latency. Instruct, Thinking, and Captioner are branches of this generation. | [Code](https://github.com/QwenLM/Qwen3-Omni) |
| [Qwen2.5-Omni](https://arxiv.org/abs/2503.20215) | Qwen Team, arXiv 2025 | Text, image, audio, and video in. Text and streaming speech out, with a Thinker–Talker design. | [Code](https://github.com/QwenLM/Qwen2.5-Omni) |

#### MiMo Series

Xiaomi's omni line. These entries follow official model pages and release notes.

| Model | Venue | What it does | Links |
| --- | --- | --- | --- |
| [MiMo-V2.6-Pro](https://mimo.mi.com/docs/en-US/news/latest/v2-6) | Xiaomi, 2026 | Fully multimodal flagship in the V2.6 release, aimed at long-horizon agent tasks. | [Release](https://mimo.mi.com/docs/en-US/news/latest/v2-6) |
| [MiMo-V2.6-Flash](https://mimo.mi.com/docs/en-US/news/latest/v2-6) | Xiaomi, 2026 | Smaller fully multimodal model in the same release. | [Release](https://mimo.mi.com/docs/en-US/news/latest/v2-6) |
| [MiMo-V2.5](https://mimo.mi.com/models/en-US/mimo-v2.5) | Xiaomi, 2026 | Text, image, video, and audio in. Text out, with a 1M context and tool use. | [Specs](https://mimo.mi.com/models/en-US/mimo-v2.5) |
| [MiMo-V2-Omni](https://mimo.xiaomi.com/mimo-v2-omni) | Xiaomi, 2026 | Image, video, and audio perception, with tool calls and perception-to-action use. No technical report found. | [Page](https://mimo.xiaomi.com/mimo-v2-omni) |

#### MiniCPM Series

OpenBMB's on-device omni line. MiniCPM-o 4.5 is the full-duplex generation and is also listed under [Full-duplex Audio-Visual Models](#full-duplex-audio-visual-models).

| Model | Venue | What it does | Links |
| --- | --- | --- | --- |
| [MiniCPM-o 4.5](https://arxiv.org/abs/2604.27393) | Cui et al., arXiv 2026 | Sees, listens, and speaks at the same time. Omni-Flow puts inputs and outputs on one timeline, including proactive reminders. | [Code](https://github.com/OpenBMB/MiniCPM-o) |
| [MiniCPM-o 2.6](https://huggingface.co/openbmb/MiniCPM-o-2_6) | OpenBMB, 2025 | Vision, speech, and multimodal live streaming in one model. | [Code](https://github.com/OpenBMB/MiniCPM-o) |

#### Other Open Models

Open models outside the series above. Each takes more than one modality and returns one answer.

| Model | Venue | What it does | Links |
| --- | --- | --- | --- |
| [Nemotron 3 Nano Omni](https://arxiv.org/abs/2604.24954) | NVIDIA, arXiv 2026 | Open model for vision, audio, video, and text, built on a sparse MoE backbone. | |
| [LongCat-Flash-Omni](https://arxiv.org/abs/2511.00279) | Meituan LongCat Team, arXiv 2025 | Text, image, audio, and video in, with speech out, on a shortcut-connected MoE. Covers offline understanding and real-time audio-visual interaction. | [Code](https://github.com/meituan-longcat/LongCat-Flash-Omni) |
| [OmniVinci](https://arxiv.org/abs/2510.15870) | Ye et al., ICLR 2026 | Open omni-modal understanding of image, video, audio, and text, with explicit vision–audio alignment. | [Project](https://nvlabs.github.io/OmniVinci/) |
| [Ola](https://arxiv.org/abs/2502.04328) | arXiv 2025 | Aligns image, video, and audio in stages. Video connects the other modalities. | [Code](https://github.com/Ola-Omni/Ola) |
| [Baichuan-Omni-1.5](https://arxiv.org/abs/2501.15368) | arXiv 2025 | Later model in the Baichuan-Omni line. | |
| [VITA-1.5](https://arxiv.org/abs/2501.01957) | arXiv 2025 | Later model in the VITA line. | |
| [Baichuan-Omni](https://arxiv.org/abs/2410.08565) | arXiv 2024 | Open omni model trained in stages, with an audio tokenizer and audio output. | |
| [VITA](https://arxiv.org/abs/2408.05211) | arXiv 2024 | Open interactive omni model. Vision and speech are trained in sequence. | |
| [VideoChat](https://arxiv.org/abs/2305.06355) | Li et al., arXiv 2023 | Chat-centric video understanding. A learnable interface connects video models to a language model. | [Code](https://github.com/OpenGVLab/Ask-Anything) |

### Duplex Audio Models

Spoken models that can listen and speak at the same time.

| Model | Venue | What it does | Links |
| --- | --- | --- | --- |
| [Moshi](https://arxiv.org/abs/2410.00037) | Défossez et al., arXiv 2024 | Full-duplex speech-to-speech dialogue. The model and the user are two parallel audio streams, so overlap and interruption are part of the model. | [Code](https://github.com/kyutai-labs/moshi) |
| [Sesame CSM](https://github.com/SesameAILabs/csm) | Sesame, 2025 | Conversational speech generation from text and prior audio. The open weights generate speech. They do not themselves run a speech-to-speech duplex dialogue. | [Code](https://github.com/SesameAILabs/csm) |
| [Realtime-Venus-Audio](https://arxiv.org/abs/2609.13814) | Venus Team, arXiv 2026 | Spoken full-duplex model in the Realtime-Venus system. It handles interruption, backchannels, other-directed speech, and background speech. | |
| [Jarvis-Audio](https://arxiv.org/abs/2610.23804) | Wang et al., arXiv 2026 | Audio instance of the Jarvis harness. It runs unchanged on three full-duplex speech models and checks each new utterance against background tasks that the user may refine or cancel. | [Code](https://github.com/AmphionTeam/Jarvis) |

## Omni Evaluation

Benchmarks for whether a model has the capability, rather than whether a demo sounds fluent.

### Simplex Omni Evaluation

The model receives the input, including a stream up to the query time, and returns one answer. This does not require simultaneous speaking and listening.

| Paper | Venue | What it evaluates | Links |
| --- | --- | --- | --- |
| [StreamingBench](https://arxiv.org/abs/2411.03628) | Lin et al., arXiv 2024 | Streaming video QA: real-time visual, omni-source, and contextual understanding. | [Code](https://github.com/THUNLP-MT/StreamingBench) |
| [Video-MME](https://arxiv.org/abs/2405.21075) | Fu et al., CVPR 2025 | Video QA across short, medium, and long videos, with subtitles and audio. | [Project](https://video-mme.github.io/home_page.html) |
| [OVO-Bench](https://arxiv.org/abs/2501.05510) | Li et al., CVPR 2025 | Timestamped online video QA: backward tracing, real-time perception, and forward responding. | [Code](https://github.com/JoeLeelyf/OVO-Bench) |
| [AV-Odyssey Bench](https://arxiv.org/abs/2412.02611) | Gong et al., arXiv 2024 | Audio-visual questions that require both modalities. | [Code](https://github.com/AV-Odyssey/AV-Odyssey) |
| [OmniBench](https://arxiv.org/abs/2409.15272) | Li et al., NeurIPS 2025 | Joint reasoning over image, audio, and text. | [Project](https://m-a-p.ai/OmniBench/) |
| [UNO-Bench](https://arxiv.org/abs/2510.18915) | Chen et al., arXiv 2025 | Uni-modal and omni-modal tasks under one ability taxonomy. | [Code](https://github.com/meituan-longcat/UNO-Bench) |
| [Daily-Omni](https://arxiv.org/abs/2505.17862) | Zhou et al., arXiv 2025 | Audio-visual QA that requires cross-modal temporal alignment. | [Code](https://github.com/Lliar-liar/Daily-Omni) |
| [WorldSense](https://arxiv.org/abs/2502.04326) | Hong et al., arXiv 2025 | Real-world video QA in which both audio and vision are required. | [Project](https://jaaackhongggg.github.io/WorldSense/) |
| [AVUT](https://arxiv.org/abs/2503.19951) | Yang et al., EMNLP 2025 | Audio-centric video understanding. Questions are filtered so text alone is not enough. | [Code](https://github.com/lark-png/AVUT) |
| [Video-Holmes](https://arxiv.org/abs/2505.21374) | Cheng et al., arXiv 2025 | Complex video reasoning that connects clues scattered across a clip. | [Code](https://github.com/TencentARC/Video-Holmes) |
| [OmniMMI](https://arxiv.org/abs/2503.22952) | Wang et al., CVPR 2025 | Streaming understanding and proactive reasoning. The same paper releases M4-IT. | [Project](https://omnimmi.github.io/) · [M4-IT](https://huggingface.co/datasets/ColorfulAI/M4-IT) |
| [ViSpeak](https://arxiv.org/abs/2503.12769) | Fu et al., ICCV 2025 | Responding to instructions carried in the visual stream. Includes ViSpeak-Bench. | [Code](https://github.com/HumanMLLM/ViSpeak) · [Bench](https://github.com/HumanMLLM/ViSpeak-Bench) |
| [Omni Demand Understanding](https://arxiv.org/abs/2609.21392) | Chen et al., arXiv 2026 | Whether the latest turn is a demand for the assistant, and what that demand is once visual, acoustic, and dialogue context are filled in. No-demand scenes score false triggers. | [Project](https://odubench.github.io) · [Data](https://huggingface.co/datasets/qc316/odubench) |
| [OmniCompass](https://arxiv.org/abs/2610.18829) | Liu et al., arXiv 2026 | When, where, and what in a video. A vision track and an audio-visual track, each asked with text alone and with text plus an image. | [Project](https://omnicompass.netlify.app/) · [Code](https://github.com/PolyU-VCLab/OmniCompass) |
| [OmniVChat](https://arxiv.org/abs/2609.21465) | He et al., arXiv 2026 | Native audio-visual dialogue. The question is inside the user's audio and video, and the model returns one text reply. A tiered rubric scores dialogue state, entity alignment, identity, grounding, and emotion, with a human-recorded set for transfer from synthetic clips. | [Code](https://github.com/HarlandZZC/OmniVChat) · [Data](https://huggingface.co/datasets/Harland/OmniVChat) |

### Duplex Omni Evaluation

The model keeps listening while it can speak, and decides both when to respond and what to say.

| Paper | Venue | What it evaluates | Links |
| --- | --- | --- | --- |
| [Omni-DuplexEval](https://arxiv.org/abs/2605.17360) | He et al., arXiv 2026 | Full-duplex interaction: continuous description and proactive reminders, scored on content and timing. | [Code](https://github.com/OpenBMB/Omni-DuplexEval) |
| [OmniPro](https://arxiv.org/abs/2605.18577) | Zhao et al., arXiv 2026 | Proactive response on audio-visual streams. Online mode lets the model choose when to speak. | [Project](https://ruixiangzhao.github.io/OmniPro) · [Data](https://huggingface.co/datasets/omniproact-bench/OmniPro) |
| [OmniInteract](https://arxiv.org/abs/2605.26485) | Lu et al., arXiv 2026 | Native online audio-visual interaction, including interruption and nested turns, without future content. | [Code](https://github.com/Lucky-Lance/OmniInteract) |
| [VideoFDB](https://arxiv.org/abs/2605.30256) | Mazumdar et al., arXiv May 2026 | Full-duplex conversation on real video calls. The agent is scored on perceiving and producing nonverbal cues such as nods, gaze, and gestures. | [Project](https://research.nvidia.com/labs/amri/projects/video-fdb/) · [Data](https://huggingface.co/datasets/nvidia/video-full-duplex-benchmark) |
| [OmniAssistBench](https://arxiv.org/abs/2608.21360) | Sun et al., arXiv 2026 | Real-time video assistance along a fixed path. Event-triggered tasks ask the model to wait, and to stay quiet, until the requested moment. | [Project](https://xianyunsun.github.io/OmniAssistBench/) · [Code](https://github.com/XianyunSun/OmniAssistBench) |

### Audio Duplex Evaluation

Spoken full-duplex evaluation. The model can speak and listen at the same time. Scores cover turn-taking, when not to respond, and whether a spoken task is completed.

| Paper | Venue | What it evaluates | Links |
| --- | --- | --- | --- |
| [Full-Duplex-Bench v1.0](https://arxiv.org/abs/2503.04721) | Lin et al., arXiv 2025 | Pause handling, backchanneling, smooth turn-taking, and user interruption. Cases are selected and scored by rules. The model is expected to respond. | [Code](https://github.com/DanielLin94144/Full-Duplex-Bench) |
| [Full-Duplex-Bench v1.5](https://arxiv.org/abs/2507.23159) | Lin et al., arXiv 2025 | Cases where the model should not respond: background speech, talking to someone else, and user backchannels. GPT-4o labels respond and resume against a per-task expectation. | [Code](https://github.com/DanielLin94144/Full-Duplex-Bench) |
| [Full-Duplex-Bench v2](https://arxiv.org/abs/2510.07838) | Lin et al., ACL 2026 | Real-time multi-turn dialogue. A GPT-Realtime examiner follows a goal structure and speaks with the model live. | [Code](https://github.com/DanielLin94144/Full-Duplex-Bench) |
| [Full-Duplex-Bench v3](https://arxiv.org/abs/2604.04847) | Lin et al., arXiv 2026 | Voice-agent tool use through mock APIs in travel, finance, housing, and e-commerce, on real human speech with disfluencies. | [Code](https://github.com/DanielLin94144/Full-Duplex-Bench) · [Demo](https://daniellin94144.github.io/FDB-v3-demo/) |
| [AICC Bench](https://arxiv.org/abs/2612.30293) | Cha, arXiv 2026 | Whether a spoken follow-up needs a new search given the assistant’s earlier results, and whether the caller hears a correct answer before speaking again. | [Data and code](https://huggingface.co/datasets/sungguk/aicc-bench) · [Demo](https://sunggukcha.github.io/aicc-bench/) |
| [DuplexSpeechBench-IFEval](https://arxiv.org/abs/2609.03423) | Mathur and Manocha, arXiv 2026 | Conditioning levels change how tightly a persona constrains behavior. Each role has a persona, and the score checks whether the model follows it. | [Project](https://dsb-ifeval.github.io) |
| [τ-Voice](https://arxiv.org/abs/2603.13686) | Ray et al., arXiv 2026 | Full-duplex voice agents on grounded tasks. Scores both task completion and the duplex interaction. | [Code](https://github.com/sierra-research/tau2-bench) |
| [Real-Time Voice AI Hears but Does Not Listen](https://arxiv.org/abs/2606.26083) | Bartelds et al., arXiv 2026 | Whether realtime voice systems act on tone, not only words: distress, fear, sarcasm, accent, and age. | [Project](https://real-time-voice.github.io/) |

### Audio Simplex Evaluation

Turn-based audio evaluation. The model receives a complete clip or a spoken question and returns one answer. Tasks cover general audio reasoning and spoken question answering.

| Paper | Venue | What it evaluates | Links |
| --- | --- | --- | --- |
| [MMAU](https://arxiv.org/abs/2410.19168) | Sakshi et al., ICLR 2025 | Speech, environmental sound, and music. Questions mix information extraction with multi-step reasoning. | [Code](https://github.com/Sakshi113/MMAU) · [Project](https://mmaubench.github.io/) |
| [MMAU-Pro](https://arxiv.org/abs/2508.13992) | Kumar et al., AAAI 2026 | Harder audio questions on in-the-wild recordings: long clips, several clips at once, spatial audio, and open-ended answers. | [Code](https://github.com/sonalkum/MMAUPro) · [Project](https://sonalkum.github.io/mmau-pro/) |
| [MMAR](https://arxiv.org/abs/2505.13032) | Ma et al., NeurIPS 2025 | Deep reasoning over speech, sound, music, and their mixture. Each question has a written rationale. | [Code](https://github.com/ddlBoJack/MMAR) · [Data](https://huggingface.co/datasets/BoJack/MMAR) |
| [MMSU](https://arxiv.org/abs/2506.04779) | Wang et al., ICLR 2026 | Spoken-language understanding on real recordings: phonetics, prosody, syntax, semantics, and paralinguistics. | [Code](https://github.com/dingdongwang/MMSU) · [Project](https://ddw.github.io/mmsu_homepage/) |
| [VoiceBench](https://arxiv.org/abs/2410.17196) | Chen et al., TACL 2026 | A voice assistant answers spoken instructions covering knowledge, instruction following, and safety. AlpacaEval is the open-ended subset. The subset also named MMSU is a spoken MMLU-Pro quiz, separate from the MMSU benchmark above. | [Code](https://github.com/MatthewCYM/VoiceBench) |
| [UltraEval-Audio](https://arxiv.org/abs/2601.01373) | Shi et al., ACL 2026 | One harness for audio understanding and generation. Spoken QA here includes Llama Questions, Speech TriviaQA, and Chinese Speech CMMLU. | [Code](https://github.com/OpenBMB/UltraEval-Audio) |

### Speech Generation Evaluation

The model generates the speech. Scores cover whether the words are correct and whether the voice matches a reference speaker or a requested style.

| Paper | Venue | What it evaluates | Links |
| --- | --- | --- | --- |
| [Seed-TTS-eval](https://arxiv.org/abs/2406.02430) | Anastassiou et al., arXiv 2024 | Zero-shot voice cloning in English and Mandarin. A reference clip sets the speaker. Scores are recognition error and speaker similarity. The Mandarin hard set uses tongue twisters and repetitions. | [Code](https://github.com/BytedanceSpeech/seed-tts-eval) |
| [VStyle](https://arxiv.org/abs/2509.09716) | Zhan et al., arXiv 2025 | Spoken instructions in Chinese and English ask for a change in timbre, prosody, role, or empathy. An audio model judges content, style, and naturalness. | [Code](https://github.com/alibaba/vstyle) · [Project](https://junzhan2000.github.io/VStyle.github.io/) |

## Real-world Omni Agents

Systems that keep an omni model in an ongoing interaction.

### Voice Agents

Spoken dialogue: listening, speaking, turn-taking, noise, overlap, and long conversations.

The table includes products used in daily life, and voice-agent companies that have scaled or drawn wide attention.

| Product | Field | What it does | Now |
| --- | --- | --- | --- |
| [Ello](https://www.ello.com/) | Education | Listens to a child and teaches reading and math one to one. Speech from children is a core problem. | Active. The product now covers reading and math for ages 4–9. |
| [BoldVoice](https://www.boldvoice.com/) | Language | Pronunciation coach for non-native English speakers, with feedback while the user speaks. | Series A in Jan 2026. Over 5 million downloads. |
| [Aurelian](https://www.ycombinator.com/companies/aurelian) | Public safety | Answers non-emergency calls for 911 centers. A detected emergency is transferred to a person, with the details already collected. | Live in centers, handling thousands of non-emergency calls a day. |
| [Sully](https://www.sully.ai/) | Clinics | Clinic agents for reception, notes, and coding. They read the record and write approved work back. | Active. Used to recover abandoned patient calls and clinic documentation. |
| [Sonia](https://soniahealth.com/) | Mental health | Voice or text support for mental health. It is not a licensed therapist and not for a crisis. | Active consumer app. HIPAA-compliant, with memory across conversations. |
| [Beyz](https://beyz.ai/) | Hiring | Listens during an interview or meeting and shows the candidate a live answer structure, including on phone screens. | Active since 2024. Also has mock interviews and meeting notes. |
| [Opalite Health](https://www.ycombinator.com/companies/opalite-health) | Healthcare | Real-time medical interpreter so a visit does not wait for a human interpreter. Also drafts the visit note. | In daily use across 10+ US states. |
| [Evergrove](https://www.evergrovelabs.com/) | Workers' compensation | Voice agents that coordinate care after a workers' compensation claim, so rehab is not stuck on phone, fax, and email. | On track for more than 500,000 calls a year. |
| [Elite](https://www.ycombinator.com/companies/elite) | Clinics | Answers clinic calls and finishes scheduling, triage, refills, and intake in the EHR. | Founded 2026. Team of 2. Early. |
| [Vapi](https://vapi.ai/) | Infrastructure | Developer platform for building and deploying phone agents. | Series B in May 2026, $50M. Over 1 billion calls, and over 1 million developers. |
| [Bland](https://www.bland.ai/) | Customer calls | Phone, SMS, and chat agents for complex customer conversations. | Series C in June 2026, $50M. Total funding above $100M. |
| [HappyRobot](https://www.happyrobot.ai/) | Enterprise operations | Began as a voice agent for freight brokers. Now runs operations across voice, email, documents, and the web. | Series C in Aug 2026, $150M, about a $1.2B valuation. Customers include DHL and Uber. |
| [Avoca](https://www.avoca.ai/) | Home services | Answers calls and books jobs for home-service businesses. | More than $125M raised by April 2026, at a $1B valuation. On track to book $1B in jobs this year. |
| [Phonely](https://www.phonely.ai/) | Inbound calls | Inbound agents that answer, route, and book appointments. | Series A in April 2026, $16M. |

### Audio-Visual Agents

Agents that see and hear together: meetings, embodied perception, and reference to objects or events in a live scene.

These products use video, a camera, or a shared screen in the interview or the call. The research interviewers watch, then ask the next question. Tavus talks face to face and reads the person while the call is going.

| Product | Field | What it does | Now |
| --- | --- | --- | --- |
| [Conveo](https://conveo.ai/) | User research | Video interviews. Follow-ups use speech, tone, facial expression, gestures, objects on camera, and the shared screen. | Series A, $50M. More than 400 enterprises, including Google, Unilever, and Canva. |
| [Outset](https://outset.ai/) | User research | Video interviews. Visual Intelligence reads facial expressions and what is on screen or in the scene, then probes after the answer ends. | Series B in Dec 2025, $30M. Customers include Microsoft, Uber, and Nestlé. |
| [Listen Labs](https://listenlabs.com/) | User research | Interviews that watch the shared screen and ask about what the person actually clicked or opened. Sessions also keep video and audio. | Series B in Jan 2026, $69M. About $100M raised. More than one million interviews. Customers include Microsoft, Perplexity, and Robinhood. |
| [Trooly](https://www.trooly.ai/) | User research | 45-minute interviews. The next question follows what the person said. Sessions keep full video, and the agent reads tone and expression. | Seed round in July 2026, nearly $20M. Public beta in North America. |
| [Tavus](https://www.tavus.io/) | Sales, care, learning | Face-to-face agents for sales, intake, learning, and recruiting. During the call it reads expression, gaze, and tone. | Deployed as managed agents and as an API. |

## RSI

A system uses its own data, training schedule, and evaluation to improve the next run.

The data-loop papers are on the [RSI](05-rsi/README.md) page.
