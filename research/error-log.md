# Error Log

Misses become entries here with a **+48h re-attempt date**. Reinforcement is the part of the program that compounds — clear these on schedule. Mark `[x]` when re-attempted at ≥ full marks.

Format: `- [ ] (logged YYYY-MM-DD, re-attempt YYYY-MM-DD) [source] gap — the fix.`

---

## Open

### From quiz/0.md — mixed breadth diagnostic (attempt 1, ~28/100)

- [ ] (logged 2026-06-27, re-attempt 2026-06-29) [P2a prob] Confused likelihood with the estimator — MLE is the **argmax** of the likelihood: p̂ = X/n. Prove unbiased: E[X/n] = np/n = p.
- [ ] (logged 2026-06-27, re-attempt 2026-06-29) [P2b prob] Didn't apply a concentration inequality. Hoeffding: P(|X/n−p|≥ε) ≤ 2e^(−2nε²); solve 2e^(−2nε²) ≤ 0.05 at ε=0.01 → n ≥ ln(40)/(2ε²) ≈ 18,445.
- [ ] (logged 2026-06-27, re-attempt 2026-06-29) [P2c prob] Chernoff beats Chebyshev because of **exponential vs polynomial (1/n) tail decay** — not "doesn't need variance." Both shrink with n; Chernoff faster. Chebyshev n ≈ 50,000 vs Hoeffding ≈ 18,445.
- [ ] (logged 2026-06-27, re-attempt 2026-06-29) [P3 systems] Precise defs: serializability = equivalent to **some serial order of transactions**; linearizability = op appears atomic at a point between call & return, **respecting real-time order**.
- [ ] (logged 2026-06-27, re-attempt 2026-06-29) [P3a systems] Serializability ⟂ linearizability (different granularities/constraints). Must construct concrete read/write histories showing each without the other.
- [ ] (logged 2026-06-27, re-attempt 2026-06-29) [P3b systems] CAP's "C" = **linearizability**, NOT eventual consistency. CP = under partition, sacrifice Availability to keep linearizable reads (block/reject, don't serve stale). "Eventually equivalent" describes eventual consistency — the opposite.
- [ ] (logged 2026-06-27, re-attempt 2026-06-29) [P4a ML] L2 penalizes **weight magnitude** (∑wᵢ²) → lowers variance, slightly raises bias. Not about output percentages.
- [ ] (logged 2026-06-27, re-attempt 2026-06-29) [P4c ML] **Double descent**: past the interpolation threshold, more capacity *reduces* test error (second descent); classical U-curve is only the first descent — no contradiction.

## Cleared

(none yet)
