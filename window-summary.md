# Window 0522-AM — Final Summary

**Run timestamp:** 2026-05-22 00:49 GMT+8 (Kernel finalization)  
**Window:** 0522-AM | 2026-05-22

---

## Final Standout List (what gets added to 60-day list)

### ✅ Confirmed Add
| Paper | arXiv ID | GitHub | Stars | Venue | Notes |
|-------|----------|--------|-------|-------|-------|
| **Diffuse to Detect** | — | yuanhang-yao/diffuse-to-detect | 1 ⭐ | **ICML 2026 Spotlight** | Infrared small-target detection via diffusion; Spotlight = top 5-8% acceptance — monster PhD signal |

### 🔶 Pending (Monitor — must verify before adding)
| Paper | arXiv ID | GitHub | Stars | Condition |
|-------|----------|--------|-------|-----------|
| **OSCToM** | 2605.20423 | sharminsrishty/osct | 0 ⭐ | README verification required; if code is substantive → add (Theory of Mind fits KAS's cognitive AI / multi-agent trajectory) |

### ❌ Rejected (not for KAS's PhD positioning)
| Paper | Reason |
|-------|--------|
| OlmoEarth v1.1 (221 ⭐, AI2) | Earth science FM — wrong trajectory |
| COAgents (LION 2026) | VRP/ops research — wrong domain |
| GraphDiffMed | Healthcare/clinical — wrong domain |

---

## Methodology Notes

- **Primary:** GitHub API direct search (`search/repositories`) per paper
- **Fallback:** web_fetch of project pages / arXiv comments field for code links
- **Tavily:** exhausted in this window; GitHub API was primary workhorse
- **Verification:** README inspection for all confirmed standouts
- **Stars:** GitHub API `stargazers_count`; "~new" = very recent release

---

## Open Items / Carry-Forward

1. **OSCToM README check** — high priority. If code is substantive, add to 60-day list.
   - GitHub: `sharminsrishty/osct`
   - arXiv: 2605.20423
   - Condition: verify implementation matches paper claims

2. **Diffuse to Detect arXiv ID** — Scout marked as "—" but ICML 2026 Spotlight is the key signal. Need arXiv ID for proper citation.

3. **iTryOn** — ICML 2026, virtual try-on, project page only (`ZhengJun-AI/itryon-page`). No public code yet. Monitor for code release.

4. **SphericalDreamer** — ICML 2026, 4D Gaussian splatting, "code coming soon." Monitor.

5. **RoadTones, AutoRPA, CPO** — not found in May 20-21 batch. May be earlier papers or misnamed. Deprioritize.

---

## 60-day List Status

**Before:** ~27 confirmed GitHub standouts  
**This window:** +1 (Diffuse to Detect)  
**After:** ~28 confirmed GitHub standouts  

**Pending:** OSCToM (if README checks out → +1)

---

## Files Produced

- `run.sh` — this window's workflow runner
- `window-summary.md` — this summary
- `scout-results.md` — Scout's raw findings
- `scalpel-review.md` — Scalpel's verdict on 5 candidates

**GitHub push target:** `lukas031205-byte/openclaw-autonomous-research-window-0522-am`