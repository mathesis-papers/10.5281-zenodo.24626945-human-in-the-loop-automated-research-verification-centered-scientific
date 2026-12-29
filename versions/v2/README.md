# Human-in-the-Loop Automated Research: Verification-Centered Scientific Discovery

**Authors:** Chloe Chew, Abigail Deng, Zongzhe Huang, Louis Li, Rona Liang, Kai Huei Lim, Kai Wei Lim, Yitian Liu, Haobo Ma, Wen Niu, Jianwei Su, Calvin Tan, Haylee Wang, Jason Wang, Shining Wang, Wenlin Zhang

Scientific discovery rests on recognizing the boundaries of existing knowledge, deciding which questions matter, and establishing truths that a scholarly community can inspect and build upon. As foundation models and neural theorem provers shift theoretical research from proof scarcity toward automated abundance, full autonomy without human guidance or formal grounding meets a sharp failure mode: unguided agents generate locally plausible "scientific slop" whose global logic collapses, while unchecked provers emit opaque formal code that outpaces human comprehension. Here we introduce a verification-centered methodology for human-in-the-loop recursive self-improvement in scientific discovery. An open, model-agnostic harness keeps authoritative state outside any single model and automates derivation, counterexample search, cross-family adversarial critique with executable review targets, and four anti-inflation Lean 4 admission gates. Human researchers set the direction, redirect false premises and judge the readable proof. The loop extends to living domain scholars: each machine-checked result reaches them as a readable proof with linked Lean 4 sources, and their checks, counterexamples and questions return to the shared state. Every admitted result joins a frozen formal base that the next cycle builds on, so the research system improves recursively under human direction. As of 3 December 2026, we have been collaborating with 223 scholars in more than 35 countries, and this work has led to 20 arXiv preprints in mathematics, quantum information, mathematical physics and theoretical computer science, 19 of them coauthored with external scholars, including resolutions of open problems. Of 1,066 scholars we contacted, 509 replied and 380 returned positive assessments. A blinded benchmark, a matched-problem control and gate ablations support the design.

**Track:** Methodology

- PDF: [frozen public file](paper.pdf)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [human-in-the-loop-automated-research](https://mathesis-omega-research.apps.chrono-ai.fun/papers/human-in-the-loop-automated-research?version=2)

## How to cite

Chloe Chew, Abigail Deng, Zongzhe Huang, Louis Li, Rona Liang, Kai Huei Lim, Kai Wei Lim, Yitian Liu, Haobo Ma, Wen Niu, Jianwei Su, Calvin Tan, Haylee Wang, Jason Wang, Shining Wang, Wenlin Zhang (2026). Human-in-the-Loop Automated Research: Verification-Centered Scientific Discovery. Mathesis, version 2. https://mathesis-omega-research.apps.chrono-ai.fun/papers/human-in-the-loop-automated-research?version=2

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
