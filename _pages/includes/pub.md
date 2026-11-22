# 📝 Selected Publications
*( `*` indicates equal contribution. Full list of 30+ papers on [Google Scholar](https://scholar.google.com/citations?user=I6EjtN0AAAAJ). )*

## 🚀 Post-Training & Coding Agents
*A systematic research line exploring how to scale verifiable software/terminal environments, diagnose realistic engineering bottlenecks, and internalize desirable agentic behaviors during post-training.*

- `Preprint 2026` **[AutoMaster: Autonomous Post-Training by Making the Same Model a Better Teacher](https://arxiv.org/abs/2611.26510)**  
  **Guoxin Chen\***, Shuang Sun\*, Fanzhe Meng\*, Xinyu Tang, Ruihua Song, Wayne Xin Zhao.  
  [[Project]](https://aweai-team.github.io/AutoMaster/) · [[Code]](https://github.com/RUCAIBox/AutoMaster) · [[Models]](https://huggingface.co/collections/RUC-AIBOX/automaster) [![](https://img.shields.io/github/stars/RUCAIBox/AutoMaster?style=social&label=Stars)](https://github.com/RUCAIBox/AutoMaster)  
  *↳ Shapes teacher rollouts via natural-language skills (Skill-FT) in an autonomous two-loop pipeline, achieving +1.42–8.99 pp over Vanilla SFT across Terminal, Search, and SWE tasks and internalizing behaviors without test-time prompts.*

- `EMNLP 2026` **[Immersion in the GitHub Universe: Scaling Coding Agents to Mastery (ScaleSWE)](https://arxiv.org/abs/2602.09892)**  
  Jiale Zhao\*, **Guoxin Chen\***, Fanzhe Meng\*, Minghao Li, Daixuan Cheng, Wayne Xin Zhao, Ruihua Song, Kai Jia, et al. [[Code]](https://github.com/AweAI-Team/ScaleSWE) [![](https://img.shields.io/github/stars/AweAI-Team/ScaleSWE?style=social&label=Stars)](https://github.com/AweAI-Team/ScaleSWE)  
  *↳ Curates 100,000 verified Dockerized SWE environments across 5,200 repositories from 6M pull requests, lifting Qwen3-30B-A3B to 64.0% on SWE-bench Verified.*

- `Preprint 2026` **[CalibForge: Adversarial Solver Calibration for Scaling Learnable Terminal Tasks](https://arxiv.org/abs/2608.06352)**  
  Fanzhe Meng\*, **Guoxin Chen\***, Jiale Zhao, Shuang Sun, Wayne Xin Zhao, Ruihua Song, Kai Jia, et al. [[Code]](https://github.com/AweAI-Team/CalibForge) [![](https://img.shields.io/github/stars/AweAI-Team/CalibForge?style=social&label=Stars)](https://github.com/AweAI-Team/CalibForge)  
  *↳ Synthesizes 5,431 solver-calibrated executable terminal tasks via multi-solver disagreement, driving +23.97–30.04 pp transfer gains across Terminal-Bench 2.1, SWE-bench Pro, and Doc2Repo.*

- `Preprint 2026` **[DeNovoSWE: Scaling Long-Horizon Environments for Generating Entire Repositories from Scratch](https://arxiv.org/abs/2606.10728)**  
  Jiale Zhao\*, **Guoxin Chen\***, Fanzhe Meng, Wayne Xin Zhao, Ruihua Song, Ji-Rong Wen, Kai Jia.  
  *↳ Scales 4,818 sandboxed 0-to-1 whole-repository generation environments (~46× NL2Repo), boosting Doc2Repo resolve rate from 5.8% to 47.2%.*

- `Preprint 2026` **[Toward Autonomous Long-Horizon Engineering for ML Research (AiScientist)](https://arxiv.org/abs/2604.13018)**  
  **Guoxin Chen**, Jie Chen, Lei Chen, Jiale Zhao, Fanzhe Meng, Wayne Xin Zhao, Ruihua Song, Cheng Chen, Ji-Rong Wen, Kai Jia.  
  *↳ Builds a hierarchical ML research-engineering agent coordinating over durable project state via a File-as-Bus workspace, reaching 81.82% Any Medal on MLE-Bench Lite.*

- `Preprint 2026` **[BeyondSWE: Can Current Code Agent Survive Beyond Single-Repo Bug Fixing?](https://arxiv.org/abs/2603.03194)**  
  **Guoxin Chen\***, Fanzhe Meng\*, Jiale Zhao\*, Minghao Li, Daixuan Cheng, Huatong Song, et al.  
  *↳ Evaluates coding agents on 500 executable instances across cross-repo fixes, domain repair, dependency migration, and doc-to-repo generation, alongside SearchSWE.*


## 🌲 Tongyi DeepResearch & Long-Horizon Agents [![](https://img.shields.io/github/stars/Alibaba-NLP/DeepResearch?style=social&label=Code+Stars)](https://github.com/Alibaba-NLP/DeepResearch)
- `Technical Report` **[Tongyi DeepResearch Technical Report](https://arxiv.org/abs/2510.24701)** — Tongyi DeepResearch Team (**Core Contributor**).
- `ICLR 2026` **[IterResearch: Rethinking Long-Horizon Agents with Interaction Scaling](https://arxiv.org/abs/2511.07327)** — **Guoxin Chen**, Zile Qiao, Xuanzhong Chen, et al.
- `Technical Report` **[WebResearcher: Unleashing Unbounded Reasoning Capability in Long-Horizon Agents](https://arxiv.org/abs/2509.13309)** — Zile Qiao\*, **Guoxin Chen\***, Xuanzhong Chen\*, Donglei Yu\*, et al. (**Core Contributor**).
- `ICLR 2026` **[AgentFrontier: Expanding the Capability Frontier of LLM Agents with ZPD-Guided Data Synthesis](https://arxiv.org/abs/2510.24695)** — Xuanzhong Chen, Zile Qiao, **Guoxin Chen**, et al.


## 🧠 Reasoning RL, Tool Learning & Alignment
- `ICLR 2026` **[ReForm: Reflective Autoformalization with Prospective Bounded Sequence Optimization](https://arxiv.org/abs/2510.24592)** — **Guoxin Chen**, Jing Wu, Xinjie Chen, Wayne Xin Zhao, Ruihua Song, Chengxi Li, Kai Fan, Dayiheng Liu, Minpeng Liao.
- `ICML 2025` **[C-3PO: Compact Plug-and-Play Proxy Optimization to Achieve Human-like Retrieval-Augmented Generation](https://arxiv.org/abs/2502.06205)** — **Guoxin Chen**, Minpeng Liao, Peiying Yu, Dingmin Wang, Zile Qiao, Chao Yang, Wayne Xin Zhao, Kai Fan.
- `ICLR 2025` **[Learning Evolving Tools for Large Language Models (ToolEVO)](https://arxiv.org/abs/2410.06617)** — **Guoxin Chen**, Zhong Zhang, Xin Cong, et al.
- `NeurIPS 2024` **[AlphaMath Almost Zero: Process Supervision without Process](https://arxiv.org/abs/2405.03553)** — **Guoxin Chen**, Minpeng Liao, Chengxi Li, Kai Fan. [![](https://img.shields.io/github/stars/MARIO-Math-Reasoning/Super_MARIO?style=social&label=Code+Stars)](https://github.com/MARIO-Math-Reasoning/Super_MARIO)
- `EMNLP 2024` **[Step-level Value Preference Optimization for Mathematical Reasoning (SVPO)](https://arxiv.org/abs/2406.10858)** — **Guoxin Chen**, Minpeng Liao, Chengxi Li, Kai Fan.
