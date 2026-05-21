# Scalpel Review — 0522-AM scout-results.md

**Reviewer:** Scalpel
**Date:** 2026-05-22 00:50 GMT+8
**File reviewed:** `/home/kas/.openclaw/workspace-domain/research/autonomous-research-window-0522-am/scout-results.md`

---

## PER-PAGE VERDICTS

### Confirmed GitHub Standouts

**1. Uni-Edit (2605.21487)**
- [KEEP] GitHub repo `zhengdian1/Uni-Edit` confirmed real — matches arXiv ID, HF links in README, code released May 21. ~new stars are plausible for a same-day release. One-liner ("one task/dataset/stage boosts image understanding+generation+editing simultaneously in unified multimodal models") accurately reflects the README claim. No inflation detected.

**2. RELEX (2605.21468)**
- [KEEP] GitHub repo `weizhepei/RELEX` confirmed real — matches arXiv ID exactly, HF link + Twitter link in README. ~3 stars is plausible for a brand-new repo. One-liner ("RLVR weight deltas are rank-1 and linear; extrapolate 10-20x beyond observed training steps at zero cost") is accurate to the README. The reproduction scripts are explicitly described.

**3. StreamGVE (2605.21466)**
- [KEEP] GitHub repo `DSL-Lab/StreamGVE` confirmed real — matches arXiv ID, project page linked. ~3 stars plausible. One-liner ("noise-to-data reframing enables few-step training-free video editing on streaming diffusion models") matches the README framing.

**4. ProtoPathway (2605.21454)**
- [KEEP] GitHub repo `AmayaGS/ProtoPathway` confirmed real — matches arXiv ID exactly, HF links in README. ~3 stars plausible for a fresh repo. One-liner ("Prototype-MIL + Reactome pathway GNN + cross-attention; interpretable cancer survival, 13.6ms/patient") is a fair distillation. The 13.6ms/patient claim is specific and looks defensible.

---

### No-Code Candidates

**5. FROG (2605.21475)**
- [DEMOTE] No GitHub code. One-liner ("learnable table roles replace fixed graph schemas in GNN-based relational learning") sounds plausible for an ICML submission, but **venue tag is unverified**. Scout tags it as "ICML 2026" with no evidence provided. ICML 2026 acceptance notifications have NOT gone out as of May 22 AM (ICML 2026 submission deadline was Jan/Feb 2026, notifications typically Apr-May 2026 — possible but not confirmed from this paper's metadata alone). Demote to "no code, venue unconfirmed."

**6. iTryOn (2605.21431)**
- [PHANTOM — per instructions] Scout flagged this as "ICML 2026 accepted" but the scout-results.md itself lists it under "Priority Candidates (code not yet public)" — the venue tag is speculative. Per task instructions: mark as phantom.

---

### Explicitly Phantom (confirmed NOT in this batch)

**7. RoadTones — [PHANTOM]** "not found in this batch" — correctly flagged by Scout. No arXiv ID, no evidence. Phantom.

**8. AutoRPA — [PHANTOM]** "not found in this batch" — correctly flagged by Scout. Phantom.

**9. CPO — [PHANTOM]** "not found in this batch" — correctly flagged by Scout. Phantom.

**10. SphericalDreamer — [PHANTOM]** Listed with "code 'coming soon'" — project page only, no code, no arXiv ID found in batch. Phantom pending arXiv ID confirmation.

---

### Other Notable — No Independent Verdicts

The "Other Notable" section (Stream3D, DelTA, torchtune, Mind the Sim-to-Real Gap, Fixed-Point Distillation, CARV, EvoStruct, DeepWeb-Bench) is a raw dump with zero GitHub verification or one-liner accuracy checks. These are NOT flagged as standouts so no verdict — but the methodology note section shows Scout's fallback strategy (web_fetch of project pages / arXiv comments) was applied here. No complaints from me as long as they stay in "notable" and not "confirmed standout."

---

## OVERALL BATCH QUALITY

**[Mediocre]**

4 confirmed GitHub-verified standouts with accurate one-liners. All stars are plausible. No obvious hallucinations in the four confirmed repos.

The batch is dragged down by:
- **Venue tag inflation**: FROG and iTryOn labeled "ICML 2026" with no metadata evidence
- **Phantom contamination**: iTryOn appears under both "ICML 2026 Accepted" and "Priority Candidates", suggesting Scout may have originally listed it as confirmed, then demoted it but didn't clean up the table
- **Duplicate entry**: Uni-Edit appears twice in the main table
- **No code = not a standout** — FROG should not be in the main confirmed table without GitHub

---

## SYSTEMATIC METHODOLOGY ISSUES

1. **Venue tags are unverified.** Claiming "🏛️ ICML 2026" requires checking the paper's metadata, author responses, or conference official program — not just assuming from the batch timing. If ICML 2026 acceptances aren't public yet, this is misinformation.

2. **Project page ≠ code.** iTryOn and SphericalDreamer have landing pages but zero code. They should not be in the "confirmed" table at all.

3. **Duplicate entry for Uni-Edit.** Easy fix but sloppy.

4. **"Other Notable" section is undifferentiated.** Nine papers listed with zero selectivity signal — it's a dump, not a curation. This is a missed Scalpel opportunity; even non-standouts deserve a one-line reason for inclusion or exclusion.

5. **GitHub stars not fetched for "Other Notable".** The methodology note says GitHub API is primary, but for these 9 papers no API call was made or reported. Did Scout try and fail, or not try?

---

## SUMMARY FOR DOMAIN

4 confirmed Keep (Uni-Edit, RELEX, StreamGVE, ProtoPathway). All GitHub-verified, one-liners accurate, stars plausible.

6 papers correctly identified as phantom or not-in-batch (iTryOn, RoadTones, AutoRPA, CPO, SphericalDreamer, and the duplicate Uni-Edit entry).

1 demotion: FROG — no code, venue tag unverified.

Batch quality: Mediocre. The 4 confirmed standouts are solid; everything else is noise or inflation. Scout should not be tagging papers as "ICML 2026 accepted" without evidence.