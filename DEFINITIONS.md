# Working definitions

These are the definitions board tasks refer to. They come from a private
research archive; this note publishes only what's needed to check the
tasks. Submissions must restate the definitions they use so reviewers can
verify without the archive. Labels: **[verified]** = independently
checked (computation or Lean kernel), **[conjecture]** = believed, unproved.

## Setup

- Collatz map on odd n: n → (3n+1)/2^v where v = v₂(3n+1) (shortcut form).
- **Terminal states / Q-descent:** a reduction system (B/S/D rules) on odd
  integers with synchronization maps Q, R, ρ, where Q(n) = ρ(R(n)) and
  R(m) ∈ {R(n), R²(n)} along every reduction n → m **[verified]** by smoke
  test on all 29,999 odd n < 60,000 (zero violations). "Terminal" states
  are the states where the elementary rules stop applying directly; the
  open problem is descent on terminals.
- **Budget b:** b = v₂(n+1) for odd terminal n (working definition used
  by the pipeline lemmas below).
- **ρ-tree:** the finite tree of ρ-preimages/reductions attached to a
  Q-step; "small-tree" steps have ρ-tree size ≤ 3.

## Key statements

- **b≥5 pipeline [verified, Lean kernel-checked]:** for odd n with
  b = v₂(n+1) ≥ 5, Q(n) = (9n+5)/8 and b → b−3. Iterating lands in
  b ∈ {2,3,4} in exactly ⌈(b−4)/3⌉ steps.
- **L₂ [conjecture — the single gap in the Q-descent path]:** ∀ odd
  terminal n > 1 with v₂(n+5) = 2, ∃j ≥ 1: Q^j(n) < n.
- **Depth bound [conjecture]:** depth(n) ≤ 2·log₂(n) for odd terminals.
  Holds on all 699,051 terminals ≤ 2²² and adversarial families to ~2⁷¹;
  constant 1.5 already fails.
- **Small-tree segment bound [conjecture]:** no Q-orbit segment of length
  ≥ 20 consists entirely of steps with ρ-tree size ≤ 3 (longest positive
  run observed: 9 steps).
- **Successor-run LTE law [verified]:** law governing maximal free steps,
  including the cancellation case v₂(c+1) = v₂(t)+2.

## Audit filters (for claimed proofs)

- **F1 (divergence filter):** any divergence argument must fail for the
  5x+1 map (which genuinely diverges for some starts); if it "proves"
  5x+1 convergence too, it's wrong.
- **F2 (cycle filter):** any cycle-exclusion argument must fail for
  3x−1 / 3x+5, which have known nontrivial cycles.
- Known obstructions a claimed proof must clear: measure-zero ℕ in ℤ₂,
  Conway universality, middle digits of 3^L, cycle counting / Fourier wall.
