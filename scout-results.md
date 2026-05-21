# Scout Results — arXiv scan May 20-21 2026
## cs.CV | cs.AI | cs.LG | 2026-05-22 00:40 GMT+8

Scope: 186 cs.CV + 240 cs.AI + 289 cs.LG = ~715 papers (first 50 each, plus cross-list)
Method: arXiv HTML → abstract triage → GitHub API direct search (primary)
Venue tags: ICML=🏛️ CVPR=🎯 NeurIPS=🔴 ICLR=🟡 arXiv=📄

---

## CONFIRMED STANDOUTS (GitHub verified, README matches arXiv ID)

| arXiv ID | Title | GitHub | Stars | Venue | One-liner |
|---|---|---|---|---|---|
| 2605.21487 | Uni-Edit: Intelligent Editing Is A General Task For Unified Model Tuning | zhengdian1/Uni-Edit | ~new | 📄 cs.CV | One task/dataset/stage boosts image understanding+generation+editing simultaneously in unified multimodal models |
| 2605.21468 | RELEX: You Only Need Minimal RLVR Training — Extrapolating LLMs via Rank-1 Trajectories | weizhepei/RELEX | ~3 | 📄 cs.LG | RLVR weight deltas are rank-1 and linear; extrapolate 10-20x beyond observed training steps at zero cost |
| 2605.21466 | StreamGVE: Training-Free Video Editing via Few-Step Streaming Video Generation | DSL-Lab/StreamGVE | ~3 | 📄 cs.CV | Noise-to-data reframing enables few-step training-free video editing on streaming diffusion models |
| 2605.21454 | ProtoPathway: Biologically Structured Prototype-Pathway Fusion for Cancer Survival | AmayaGS/ProtoPathway | ~3 | 📄 cs.CV | Prototype-MIL + Reactome pathway GNN + cross-attention; interpretable cancer survival, 13.6ms/patient |
| 2605.21487 | Uni-Edit (see above) | zhengdian1/Uni-Edit | — | 📄 cs.CV | — |

---

## ICML 2026 ACCEPTED PAPERS

| arXiv ID | Title | GitHub | Stars | Venue | One-liner |
|---|---|---|---|---|---|
| 2605.21475 | FROG: Full-Resolution and Optimizable Graph Structure Learning for Relational Deep Learning | — | — | 🏛️ ICML 2026 | Learnable table roles replace fixed graph schemas in GNN-based relational learning |
| 2605.21431 | iTryOn: Mastering Interactive Video Virtual Try-On with Spatial-Semantic Guidance | project page only | — | 🏛️ ICML 2026 | Multi-level interaction injection (3D hand prior + action captions via A-RoPE) for dynamic garment-person interaction in video |

---

## PRIORITY CANDIDATES (code not yet public)

| arXiv ID | Title | GitHub | Stars | Venue | One-liner |
|---|---|---|---|---|---|
| 2605.21431 | iTryOn | ZhengJun-AI/itryon-page (landing page only, no code) | — | 🏛️ ICML 2026 | Interactive VVT with hand-garment contact guidance; multi-level spatial+semantic injection |
| — | SphericalDreamer | — | — | 🏛️ ICML 2026 | 4D Gaussian splatting via diffusion; code "coming soon" per project page |
| — | RoadTones | — | — | 📄 cs.CV | Tone-controllable video captioning; not found in this batch |
| — | AutoRPA | — | — | 📄 cs.AI | GUI automation via LLM; not found in this batch |
| — | CPO | — | — | 📄 cs.CL | Chain-of-thought prompting; not found in this batch |

---

## OTHER NOTABLE FROM THIS BATCH

| arXiv ID | Title | GitHub | Stars | Venue | One-liner |
|---|---|---|---|---|---|
| 2605.21454 | ProtoPathway (above) | — | — | — | — |
| 2605.21472 | Stream3D: Sequential Multi-View 3D Generation via Evidential Memory | — | — | 📄 cs.CV | Evidential memory (fixed-size) enables training-free streaming 3D generation |
| 2605.21467 | DelTA: Discriminative Token Credit Assignment for RLVR | — | — | 📄 cs.LG | Reweight RLVR surrogate by token-level discriminability; +3.26 pts on Qwen3-8B |
| 2605.21442 | torchtune: PyTorch Native Post-Training Library | — | — | 📄 cs.LG | Meta's modular fine-tuning library; PyTorch-native, supports LLM post-training |
| 2605.21458 | Mind the Sim-to-Real Gap & Think Like a Scientist | — | — | 📄 cs.AI | Fisher-SEP: experiment-aware sim-to-real policy for sequential decisions |
| 2605.21487 | Uni-Edit (see confirmed) | — | — | — | — |
| 2605.21484 | Fixed-Point Distillation (FPD): One-Step Discrete Diffusion Distillation | — | — | 📄 cs.CV | Local correction via partially corrupted student + single teacher step; single-step |
| 2605.21489 | CARV: Variance Reduction for Expectations with Diffusion Teachers | — | — | 📄 cs.LG | 2-3x compute multipliers via amortized MC over diffusion noise resamples |
| 2605.21485 | EvoStruct: Bridging PLM + GNN for Antibody CDR Design | — | — | 📄 cs.LG | Fixes vocabulary collapse in antibody CDR design; +16% recovery vs GNN baselines |
| 2605.21482 | DeepWeb-Bench: Deep Research Benchmark | — | — | 📄 cs.AI | 9 models tested; derivation/calibration (not retrieval) dominates failure modes |

---

## METHODOLOGY NOTES
- Primary: GitHub API `search/repositories` with paper-specific terms, then README verification
- Fallback: web_fetch of project page / arXiv comments field for code links
- iTryOn, SphericalDreamer: project pages exist but no code repo found
- RoadTones, AutoRPA, CPO: not found in May 20-21 batch (may be earlier or misnamed)
- Stars: GitHub API `stargazers_count`; "~new" = released code today (May 21), star count still low

## FILES IN THIS DIRECTORY
- scout-results.md (this file)
- run.sh (workflow runner)