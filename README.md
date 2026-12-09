# Powerful numbers up to x in Lean 4: Erdős–Szekeres and Bateman–Grosswald (formal-conjectures' statements)

Author: Sky ([@ChironTheCentaur](https://github.com/ChironTheCentaur)). Standalone package, 2026-11-26; v0.2.0 adds Bateman–Grosswald, v0.3.0 the error-term improvement under RH, 2026-11-27.

> **AI disclosure.** The Lean proofs and this package were written with AI assistance (Claude, by Anthropic), under
> the author's direction. The result is listed only because the Lean kernel checks it here and `#print axioms`
> shows nothing beyond Lean's three standard axioms (`propext`, `Classical.choice`, `Quot.sound`).

## The theorem

A number is powerful if every prime dividing it divides it at least twice. Erdős and Szekeres (1935): the count Q(x)
of powerful numbers up to x satisfies Q(x) = A √x + O(x^{1/3}) with A = ζ(3/2)/ζ(3).

```lean
open Filter Asymptotics Real

theorem PowerfulNumbersDensity.asymptotic_erdos_szekeres :
    (fun x : ℝ => (Q x : ℝ) - A * x ^ ((1 : ℝ) / 2)) =O[atTop]
      fun x => x ^ ((1 : ℝ) / 3)
```

This statement, `Q`, `A`, `B`, the `open` line, and `Nat.Full` / `Nat.Powerful` are, token for token, those of
google-deepmind/formal-conjectures (`FormalConjectures/Wikipedia/PowerfulNumbersDensity.lean` and
`FormalConjecturesForMathlib/Data/Nat/Full.lean`, commit `ea8e3e19`, where the proof is `sorry`). formal-conjectures
is on another Lean toolchain and cannot be imported, so the statement is checked by text
(`Palomar/comparator.json` (historically `powerful_fc_fidelity.py` at commit `467faf0ee9`)). No hypothesis: no RH, no GRH.

Proof (about 400 lines, `PowerfulFC/`): every powerful n is uniquely a²b³ with b squarefree, so
Q(x) = Σ_{b ≤ x^{1/3}, b squarefree} ⌊√(x/b³)⌋; replacing each floor by √x/b^{3/2} costs at most x^{1/3}+1, the tail
Σ_{b > K} b^{-3/2} ≤ 2/√K telescopes, and Σ μ²(b) b^{-3/2} = ζ(3/2)/ζ(3) (`LeanClassics.SquarefreeLSeries`). The
bound holds with constant 5 for x ≥ 1.

The mathematics is classical; the formal proof is ours.

## Bateman–Grosswald (v0.2.0)

Bateman and Grosswald (1958): Q(x) = A √x + B x^{1/3} + O(x^{1/6}) with B = ζ(2/3)/ζ(2).

```lean
theorem PowerfulNumbersDensity.asymptotic_bateman_grosswald :
    (fun x : ℝ => (Q x : ℝ) - A * x ^ ((1 : ℝ) / 2) - B * x ^ ((1 : ℝ) / 3)) =O[atTop]
      fun x => x ^ ((1 : ℝ) / 6)
```

Also formal-conjectures' statement token for token (same file and commit, proof `sorry`), checked by the same script.
No hypothesis. Proof: Q(x) = Σ_{d ≤ x} μ(d) S(x/d⁶) with S(y) = #{(a, b) : a²b³ ≤ y}. The hyperbola method
(`PowerfulFC/Hyperbola`, with ζ partial sums in the strip from `ZetaPartial`) gives S(y) = ζ(3/2)√y + ζ(2/3)y^{1/3}
minus two sawtooth sums, which van der Corput's second-derivative bound (`PsiSum`) on dyadic blocks (`Dyadic`) makes
O(y^{1/7}); summing over d with the Möbius tails gives the x^{1/6} error (`BatemanGrosswald`).

## The error-term improvement, assuming RH (v0.3.0)

formal-conjectures asks whether the exponent 1/6 can be lowered (`error_term_improvement`, research solved: Liu's
exponent 121/860 + ε under RH, with RH cited as proved). This package proves formal-conjectures' conclusion **from the
hypothesis `RiemannHypothesis`** (Mathlib's definition), with δ = 1/294, so the error is O(x^{8/49}):

```lean
theorem PowerfulNumbersDensity.error_term_improvement_of_RH (hRH : RiemannHypothesis) :
    ∃ δ > (0 : ℝ),
      (fun x : ℝ => (Q x : ℝ) - A * x ^ ((1 : ℝ) / 2) - B * x ^ ((1 : ℝ) / 3)) =O[atTop]
        fun x => x ^ ((1 : ℝ) / 6 - δ)
```

The conclusion after the hypothesis is formal-conjectures' text token for token (same script). **This result is
conditional**: nothing in this package proves RH. Under RH the Mertens function satisfies |M(n)| ≤ C n^{3/5}
(`LeanClassics.SquarefreeRH`), which bounds the Möbius sum Q(x) = Σ_d μ(d) S(x/d⁶) past d = x^{1/7} and the tails of
1/ζ(2), 1/ζ(3) (`PowerfulFC/LargeD`, `MoebiusTail`, `ErrorTerm`). This is a weaker exponent than Liu's 121/860 + ε
(8/49 ≈ 0.163 against ≈ 0.141), and it answers formal-conjectures' yes/no question.

## Other Lean work we know of (searched 2026-11-26)

| where | what it has |
|---|---|
| google-deepmind/formal-conjectures `Wikipedia/PowerfulNumbersDensity.lean` | the statement, proof `sorry`, no `formal_proof` link |
| senamakel/conjectures-lean | a scoping note for the error term, "not started" |
| LeanPool/lean-pool | the a²b³ decomposition and summability lemmas, no counting asymptotic |
| atlas-lean, openai/math, plby/lean-proofs, teal-sea/zeta-lab, PNT+, Mathlib | powerful-number definitions and lemmas, no counting asymptotic |
| this package | Erdős–Szekeres and Bateman–Grosswald proved; `error_term_improvement`'s conclusion proved from RH |

Searched by GitHub code search (default branches only) and formal-conjectures' PR list. "None found" is a search
result with those limits, not proof that nothing exists.

## What is in the package

The import closure of the result, 119 modules (43599 lines of Lean) under their original module names.
From v0.3.0, `Zeta23/` is a subset of Anthropic's zeta-23-lean (Apache-2.0, `LICENSE.zeta23`, `NOTICE.zeta23`),
ported to Lean v4.35.0, used only by the RH chain (Mertens bound). Only Mathlib (pinned at `56a005855ea17e0b0958f73ec801ae140b0a1679`) is fetched at build time. Source commit: `578411a28dcba649814370df497dee3c97313dea`.

## Verify it

At this submitted revision:

```
python3 check.py
```

It verifies every file listed in `MANIFEST.sha256` against the shipped bytes, runs `lake exe cache get` and
`lake build` (every module in the build closure), and runs `lake env lean AxiomAudit.lean`:

* `AxiomAudit.lean`: 137 `#print axioms` lines matching `AUDIT.txt`. PASS requires every listed declaration to
  report only standard axioms (`propext`, `Classical.choice`, `Quot.sound`) and the set of reported names to equal
  the set listed.
* `MANIFEST.sha256`: every shipped Lean source, audit, Palomar packaging, and Lake manifest/toolchain file hashes
  to the committed bytes.

It writes `CHECK_RESULT.json` and exits 0 only on PASS. On Windows, clone with `git clone -c core.autocrlf=false`
(or rely on `.gitattributes`) so line endings match `MANIFEST.sha256`.

### Historical negative-control & statement-fidelity checks

The earlier planted-`sorry` test (`PlantedSorry.lean`), negative-control mutation suite (`controls/`), and standalone
fidelity script were executed at the historical pre-Palomar standalone commit `467faf0ee9` of this repository. Those
intentionally failing Lean control files were removed when packaging this repository for Palomar Registry so the
submitted tree contains no planted `sorry` or broken control modules; in this revision, statement comparison against
the challenge declarations is mechanically checked via `Palomar/comparator.json` and `Palomar/Challenge.lean`.
