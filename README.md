# DEBRIEF-math-erdos524

A DEBRIEF mission record (protocol https://github.com/Nervous-Machine/DEBRIEF) for **The claimed solution of Erdős Problem #524 (the size of a random-sign polynomial on the interval from -1 to 1)**.

**Standing.** Certified 0. Accepted 0. Refuted 0. Open gaps 4. This record is at tier zero: the claim and its public artifacts are pinned, the checks still owed are listed, and nothing has been run or read yet. The first contribution is open.

This claim is on the public claims board, https://math-board.nervousmachine.com, which shows its stage, who has contributed, and what it needs next.

## The problem

For t in (0,1) with binary digits e_k(t), let M_n(t) be the maximum over x in [-1,1] of the absolute value of the sum over k from 1 to n of (-1)^(e_k(t)) x^k. What is the correct order of magnitude of M_n(t) for almost all t? The claimed answer gives both envelopes: the limsup of M_n(t) / sqrt(2 n log log n) is 1, and the liminf of M_n(t) / (sqrt(n) exp(-(3 pi^2/4)^(1/3) (log log n)^(1/3))) is a positive constant, for almost all t.

Source: https://www.erdosproblems.com/524 (posed: Erdős (1961)).

A third-party formalization of the problem statement exists: `FormalConjectures/ErdosProblems/524.lean` in github.com/google-deepmind/formal-conjectures at commit `017f9f77ee753c7a00de0171c9f73a19832b4e89` (blob `19548ba9ab19cffaead027b3dd0f9e984b90776e`). It is the natural reference for whether a claimant's Lean theorem states this problem.

## The claims

**Sigurd Høystad**, using not stated in the part of the repository this register read, submitted 2026-12-09 at https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-09-000027.

A Lean development of the Salem–Zygmund upper envelope and of a lower envelope with a deterministic positive constant, with a typeset paper in the repository. formal-conjectures stated the problem and linked this entry three days later.

Artifacts, pinned:

- a public repository: github.com/saasom/Erdos524 at commit e8cc36f25e1e074690e341a2b01b7348cf9f2dcf (2026-12-08); licence Apache-2.0 by its README; terms not read; 120 Lean files; has a lakefile

**B. Letwin and M. Sawhney**, using not stated in the sources this register read, submitted 2026-04 at https://arxiv.org/abs/2604.19294.

A paper, "On the maxima of Littlewood polynomials on [-1,1]", giving the lower envelope on a logarithmic scale. It is cited by formal-conjectures; the paper was not reachable from this register and was not read.

Artifacts, pinned:

- a web page: https://arxiv.org/abs/2604.19294

Status on the problem page as of 2026-12-28: listed as open, with a Lean formalisation recorded; not marked accepted by the site.

## What is owed

Each open gap is in `ASKS.md` with what closes it and who could act. In order:

1. **The Lean development has not been built or kernel-checked by anyone outside the claimant** (EG1): A rerun of the Lean build on an independent machine, written down first.
2. **Do the formal statements say what the problem asks?** (EG2): A reading of the formal statement against the problem as posed, by someone who did not write it.
3. **No independent mathematician has reported reading the proof, and there is no referee report** (EG3): Someone in the field reads it and says, under their name, what holds and what does not.
4. **The formal statement was written after the proof it links, and it fixes what 'order of magnitude' means** (EG4): a named reader states whether the two envelopes answer the problem as posed, and signs or refuses

## Contributing

- **Rerun** (if there is a Lean development): copy `prereg_rerun.yaml`, fill in your predictions, register it with `tools/prereg.py register` from the protocol repository and commit it *before* running anything. Run. Report with the **Rerun report** issue form; it becomes a `rerun` cycle under your name.
- **Read**: a trace (reading guide) does not exist yet. Writing one is itself a `trace` cycle. Once it exists, the **Semantic read** form takes signatures and refusals.
- **Anything else**: open a plain issue.

Rules and templates: https://github.com/Nervous-Machine/DEBRIEF/blob/main/CONTRIBUTING.md. Every contribution is one dated cycle under your own name and goes into `CITATION.cff` and the next release.

## Layout

```
ledger/erdos524.json   the ledger (protocol 0.1.0)
claim.yaml            the pinned claim this record was opened from
SCORECARD.md / ASKS.md  generated from the ledger
prereg_rerun.yaml     a pre-registration template for the first rerun (unregistered)
cycles/               contributed cycles, one file each
```

## Words

This record never calls the claim proved, verified or a theorem. It records what was claimed, what was checked by whom under what rule, and what is still open. Nothing here has standing until a cycle gives it one.
