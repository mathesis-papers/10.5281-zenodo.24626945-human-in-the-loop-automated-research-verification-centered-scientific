# Human-in-the-Loop Automated Research: Verification-Centered Scientific Discovery

**Authors:** Chloe Chew, Abigail Deng, Zongzhe Huang, Louis Li, Rona Liang, Kai Huei Lim, Kai Wei Lim, Yitian Liu, Haobo Ma, Wen Niu, Jianwei Su, Calvin Tan, Haylee Wang, Jason Wang, Shining Wang, Wenlin Zhang

How can researchers build on one another's work with AI while a problem is still open? We describe a research process in which people choose the questions and judge the arguments, AI agents search for proofs and counterexamples, and Lean 4 checks formal submissions. A shared record preserves partial results and the questions they leave open. Each accepted proof becomes available for the next investigation. We evaluate this approach to human-in-the-loop recursive self-improvement through a blinded manuscript benchmark, a six-domain comparison, verification ablations and an audit of 25,375 completed pull requests. The programme brought together 223 scholars at institutions in 38 countries and regions for collaboration or research exchange. On 29 December 2026, the public Lean4Human catalogue held 5,176 verified results in mathematics and physics. We trace two paths through that record. Three accounts contributed successive bounds and the exact answer to a question about quantum noise. In two quantum games, an idea from the first problem led to a counterexample for the second, whose proof supplied lemmas for the first. Both cases show what researchers can learn from the steps leading up to an accepted proof.

**Track:** Methodology

- PDF: [frozen public file](paper.pdf)
- License: CC-BY-4.0
- Version: 4
- Mathesis record: [human-in-the-loop-automated-research](https://mathesis-omega-research.apps.chrono-ai.fun/papers/human-in-the-loop-automated-research?version=4)

## How to cite

Chloe Chew, Abigail Deng, Zongzhe Huang, Louis Li, Rona Liang, Kai Huei Lim, Kai Wei Lim, Yitian Liu, Haobo Ma, Wen Niu, Jianwei Su, Calvin Tan, Haylee Wang, Jason Wang, Shining Wang, Wenlin Zhang (2026). Human-in-the-Loop Automated Research: Verification-Centered Scientific Discovery. Mathesis, version 4. https://mathesis-omega-research.apps.chrono-ai.fun/papers/human-in-the-loop-automated-research?version=4

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
