# From MIP optimality to proof complexity

[中文说明](README.zh-CN.md)

> **Unverified research drafts.** I used GPT-Astra6.3 to discover the proposed results and develop their proofs. I have not independently verified the arguments. They may contain errors, and earlier work may already imply some of the claims.

## The question that led to these papers

If I know that a mixed-integer program has a feasible solution of a given cost, how much more can I do if I also know the solution itself?

Consider minimization with integer costs and an attainable value $U$. Two algorithms receive the same model and the same value. One also receives a feasible point with that value. Both must produce a better point or a proof that adding $c^\top x \le U-1$ makes the model infeasible.

The checker sees the same public inputs in both cases. On a fixed instance, the shortest acceptable proof is therefore the same. The open question behind these drafts is how access to the point affects the work of **finding** such a proof.

## Three manuscripts (R2)

1. **[A quasipolynomial simulation of Stabbing Planes by Cutting Planes on the Boolean cube](SP_CP_R2.pdf)** · 21 pages

   How expensive is it to convert a branching proof with large integer coefficients into a proof using single inequalities? Theorem 1 and §§2–3 are the main places to check the treatment of empty branches and total bit cost.

2. **[Assignment extraction from Cutting Planes and branching proofs of Resolution lower bounds](PAP_Extraction_R2.pdf)** · 20 pages

   When can a proof of a lower bound reveal a satisfying assignment? Theorems 1–2 propose two direct extraction algorithms. Theorem 17 in §10 proposes a way to use larger samples so that the same quartic position bound suffices for both branching trees and Cutting Planes.

3. **[Proving the last unit in cubic vertex cover](Cubic_Certificates_R2.pdf)** · 25 pages

   This is the starting point for readers interested in the original optimization question. Theorems 1 and 2 examine the difficulty of closing a one-unit gap after the first closure. Theorem 5 asks when a proof generator can dispense with the incumbent.

## Research process and feedback

I posed the optimization question and directed the investigation. GPT-Astra6.3 contributed substantially to the mathematical exploration, proof writing, search for counterexamples, literature comparisons, and finite tests. The drafts underwent AI-assisted critique. Independent peer review is still needed. I make no claim of priority or practical solver speedup.

Reports about a single step are welcome in Issues. Please include the manuscript title, page or theorem number, and the exact inference in question. For related work, a link and a specific theorem number would help.
