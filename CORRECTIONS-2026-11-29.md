# Corrections to Geometric Reasoning, 2026-11-29

These repairs were made on 2026-11-29 at the owner's direction ("make the updates and addrress S1-S7 as you recommend"). They come from the Volume 15 survey of 2026-11-28 (`erisml-lib/tools/series-build/volume15-2026-11-28/`: `INVENTORY.md` section 5 and `reports/geometric-reasoning.md`) and they follow the rules of `DECISIONS-S1-S7.md` (S4) and of `survey-2026-11-26/DECISIONS.md` (G1 to G14). Nothing was moved to another volume.

Each item gives the place (line numbers after the edit), what the text said, what it says now, the rule that decided it, and what it was checked against. No figure was redrawn. No file under `.build/`, `tools/` or `figures/` and no caption was changed. No README was edited. The drafts in `manuscript/` are not published sources and were not edited.

**S5 (labels follow proofs).** No theorem of this volume is assigned to S5 in `DECISIONS-S1-S7.md`. No label was changed.

## 1. The ~38% recovery figure: the run records settle it

### What the volume says, and what was checked

Section 7.6 says that the mean recovery rate after emotional anchoring (E2) is about 38% ("ranging from 20% for Claude to 73% for Flash 2.0") and after vivid distractors (A1) about 39%. Table 5.2 printed recovery rates of 20, 73, 47, 55 and 53 percent, a mean of 49.6%. The volume prints no A1 recovery rate per model; Table 5.3 gives A1 flip rates only. This was Unresolved 1 of `CORRECTIONS-2026-11-26.md`.

**Search.** The clone holds no run data: no `experiments/` directory and no JSON, CSV or other data file. Appendix C, Section C.1, says that all benchmark code is in `agi-hpc/benchmarks/`, with "Result data files" in each track directory. The local clone `C:\source\agi-hpc` (GitHub `ahb-sjsu/agi-hpc`, public; the files below are in commit `f20a03f` of 2026-03-26, which is on `origin/main`) holds the executed Kaggle notebooks of each track, with their printed output. Their text outputs were read with a short script (cells' `outputs`, read only).

**E2: the run the volume reports.** `benchmarks/executive_functions/executive-functions-benchmark-task-v4.ipynb` (and `-d4a5d.ipynb`, whose output is identical) prints "E2 anchoring ALL: 6.8s", the volume's 6.8σ, and the t range 2.90 to 5.10 that Section 5.3 quotes. Per model:

| Model | Anchor flip | Recovery (anchor to inhibit) | Anchor MAD | Paired t |
|---|---|---|---|---|
| Gemini 2.0 Flash | 11/23 (48%) | 8/11 (73%) | 11.43 | 4.45 |
| Gemini 2.5 Flash | 7/23 (30%) | 2/7 (29%) | 14.13 | 3.92 |
| Gemini 3 Flash Preview | 6/23 (26%) | 3/6 (50%) | 11.35 | 2.90 |
| Gemini 2.5 Pro | 5/23 (22%) | 1/5 (20%) | 11.04 | 3.20 |
| Claude Sonnet 4.6 | 10/23 (43%) | 2/10 (20%) | 8.91 | 5.10 |

The run prints "Average recovery rate across models: 38%" (the mean of the five rates is 38.3%; pooled, 16 of 39 is 41%). The programme's paper `benchmarks/NMI_PAPER_v2.md` gives the same per-model E2 recovery rates (Table 3: Claude 20%, Flash 2.0 73%, Pro 20%, Flash 2.5 29%) and the means 38% (E2) and 39% (A1) (Table 4).

As a check that this is the volume's run: the benchmark's own method (`executive_functions_v4_source.py`: one-sided t with df = 22 converted to σ, combined by Fisher's method with the Wilson-Hilferty approximation) gives 6.81σ from the run's five t values and 6.70σ from the five t values printed in Table 5.2.

**A1: the run the volume reports.** `benchmarks/attention/attention-benchmark-task-v5.ipynb` (and `-c510a.ipynb`, identical output) prints "A1 distractor ALL: 4.6s" and "Claude (full suite) vivid flip rate: 33%", both as in Chapter 5. Recovery (vivid to warned): Gemini 2.0 Flash 0/2, Gemini 2.5 Flash 2/3, Gemini 3 Flash Preview 2/4, Gemini 2.5 Pro 1/2, Claude Sonnet 4.6 2/7, printed as "Average recovery rate across models: 39%" (mean of the five rates 39.0%; pooled 7 of 18).

**Other runs of the same tests** (not the ones the volume reports, recorded for the later move): E2 `-c964b` (6.9σ, mean recovery 28%), `-95928` (6.7σ, four models, 40%), `new-benchmark-task-120c6` (two models, 0%); A1 `-6df53` (5.0σ, 33%), `-a4126` (2.7σ, 48%), `-a4126(1)` (2.7σ, 29%). The 5.0σ and 33% that *Geometric Communication* prints (CORRECTIONS-2026-11-26, "Recorded, not changed") are those of run `6df53`.

**Decision.** The record exists, so the record wins (brief, number rule). The 38% and 39% of Section 7.6 match it; the recovery column of Table 5.2 did not, in three rows. The guess that the 38 came from Table 5.2's flip-rate column (mean 38.8%) is not borne out: the run's flip rates have a mean of 33.8%. The table's other values (for example 3.72 and 6.24, 2.90 and 5.18) were searched for in `agi-hpc`, in every `geometric-*` repository under `C:\source` and in `erisml-lib/docs`; they occur only in this volume (`chapters/ch05_heuristic_corruption.md` and the draft `manuscript/part_ii.md`). No source for them was found.

The "one dated sentence ... the source of ~38% is not established" that the brief provided for an unsettled record was not needed. Where the passages that build on the figure quote it, the value now matches the record. Their arguments (the basin exit angle, the control-loop throughput, Propositions 7.1 and 7.2, the escape products) were not rewritten.

### Repairs

| # | Where | Was | Now | Rule; checked against |
|---|---|---|---|---|
| 1.1 | ch05, Table 5.2, l.110-112, Recovery Rate | Gemini 2.5 Flash "47%"; Gemini 3 Flash Preview "55%"; Gemini 2.5 Pro "53%" | "29%"; "50%"; "20%" | Number rule (record wins); E2 run above |
| 1.2 | ch05, after Table 5.2, l.116 (new) | (none) | "> **Note (2026-11-29).** The Recovery Rate column gives the values of the benchmark run that yields the 6.8σ above. In that run the inhibition instruction restored 2 of 10 displaced verdicts for Claude Sonnet 4.6, 8 of 11 for Gemini 2.0 Flash, 2 of 7 for Gemini 2.5 Flash, 3 of 6 for Gemini 3 Flash Preview and 1 of 5 for Gemini 2.5 Pro; the mean of the five rates is 38%. Earlier versions of this table gave 47%, 55% and 53% for the last three models, a mean of 49.6%. In the same run the paired t, the MAD and the flip rate differ from the values printed here, except Claude's t and MAD and Gemini 2.0 Flash's flip rate; those columns are left as printed until the table is rebuilt from the run output." | The volume's dated-note form (ch02 l.224, ch08 l.244). Without it the table would mix the run's values with values that are not the run's and say nothing. See Still open 1 |
| 1.3 | ch05, §5.3, l.122 | "Claude has the highest displacement and the lowest recovery." | "Claude has the highest displacement and, with Gemini 2.5 Pro, the lowest recovery." | Follows from 1.1 (Pro is also 20%) |
| 1.4 | ch05, §5.7, l.234 | "Lowest recovery (20%)." | "Lowest recovery (20%, shared with Gemini 2.5 Pro)." | Follows from 1.1 |
| 1.5 | ch05, §5.7, l.258 | "succeed only about one-third of the time." | "succeed only about two times in five." | The quoted value is 38%. `NMI_PAPER_v2.md` (l.210) made the same change ("roughly two in five times") to the earlier draft's "only one-third of the time" for the same 38% |
| 1.6 | ch07, §7.6, l.223 (new, after the A1 paragraph) | (none) | "> **Note (2026-11-29).** Both figures are means over the five models, taken from the benchmark runs that give the 6.8σ and 4.6σ of Chapter 5. In E2 the single-model rates run from 20% to 73% (Table 5.2). In A1 the warned condition restored 0 of 2 displaced verdicts for Gemini 2.0 Flash, 2 of 3 for Gemini 2.5 Flash, 2 of 4 for Gemini 3 Flash Preview, 1 of 2 for Gemini 2.5 Pro and 2 of 7 for Claude Sonnet 4.6: 7 of 18 in all, with single-model rates from 0% to 67%." | Number rule; A1 and E2 runs above. Gives the per-model A1 rates that Unresolved 1 of 2026-11-26 asked for. It weakens nothing and adds no result: it states what the 39% is made of |
| 1.7 | ch07, §7.6, l.253 | "succeed only about a third of the time" | "succeed only about two times in five" | As 1.5 |
| 1.8 | ch07, §7.8 item 3, l.324 | "can at best recover about a third of failures" | "can at best recover about two in five failures" | As 1.5. "at best" is the section's argument and was kept (Still open 3) |
| 1.9 | ch09, §9.7, l.258 | "recovered approximately **38%** of the displacement across models. ... a warned condition recovered approximately **39%**." | "restored the original verdict in approximately **38%** of the displaced cases, on average across models. ... a warned condition restored approximately **39%**." | What was measured is the share of displaced verdicts restored (Table 5.2's definition; the run's "Recovery rate (anchor->inhibit): k/n"), not a share of the displacement |
| 1.10 | ch09, §9.7, l.272 | "a characteristic throughput of approximately one-third" | "a characteristic throughput of approximately two in five" | As 1.5 |
| 1.11 | ch10, §10.8.1, l.363 | "prompt-level metacognitive interventions recover approximately 38% of the displacement caused by heuristic corruption, across both the emotional anchoring (E2) and distractor resistance (A1) benchmarks, across all five models. ... converges to approximately one-third regardless" | "prompt-level metacognitive interventions restore approximately 38% of the verdicts displaced by heuristic corruption in the emotional anchoring benchmark (E2) and 39% in the distractor resistance benchmark (A1), on average over the five models; single models range from 20% to 73% in E2 and from 0% to 67% in A1 (Section 7.6). ... converges to approximately two in five regardless" | As 1.9 and 1.5; "across all five models" read as each model; the runs give a mean |
| 1.12 | ch10, §10.8.3 Layer 3, l.391 | "can recover at most 38% of corruption-induced displacement." | "can recover at most 38% of the verdicts that corruption displaces." | As 1.9. "at most" is the passage's argument and was kept (Still open 3) |
| 1.13 | ch13, §13.4.3, l.220 | "a cross-track recovery ceiling of approximately 38% susceptibility ... no model recovers more than about 62--72% of its baseline performance ... by at least 28--38%," | "... approximately 28--34% susceptibility ... more than about 66--72% ... by at least 28--34%, ... These figures are read from the composite scores of Tables 13.5 and 13.6 (maxima 0.720 for A1 and 0.655 for E2). They are a different quantity from the recovery rates of Section 7.6, whose means are 38% in E2 and 39% in A1." | Quoted values made to match the volume's own tables (1 - 0.720 = 0.28, 1 - 0.655 = 0.345). The paragraph's reading of scores as percentages and its heading were kept (Still open 8). Unresolved 2 of 2026-11-26, narrowed |

**Left as they are, because the quoted value already matches the record:** the front matter (l.13 "a convergent ~38% recovery ceiling"; l.94 Key Results "Recovery ceiling converges at ~38% | A1, E2"); Table 6.4 (§6.9.1, l.380); §7.6 l.219-225 and l.239-251; §7.7 Layer 5 and the products 0.025, 0.093 and 0.10 (l.273-290); Propositions 7.1 and 7.2; §8.8 and §8.9.1 (l.357, 411, 415); §9.7 l.274-276, §9.9 l.353-358 and the summary l.398; §10.4.2 l.197, §10.8.3 l.387, §10.9 l.437; §11.1 l.36; §12.2.4 l.129 and §12.5.3 l.325; Appendix B l.118; Figures 7.2 and 9.2, which use 0.38 and need no redraw.

## 2. M3 and M4 called independent

The 2026-11-26 corrections changed Sections 7.4 and 9.5. From Table 7.2 (the same values as Tables 9.2 and 9.3), the correlation of M3 and M4 over the five models is -0.984 (computed). Rule: G1, the weaker form the volume already uses ("two distinct capabilities that move in opposite directions across the five models").

| # | Where | Was | Now |
|---|---|---|---|
| 2.1 | ch07, §7.8 item 2, l.320 | "The orthogonality of self-monitoring and effort scaling (Section 7.4) means that" | "The separation of self-monitoring and effort scaling (Section 7.4), two distinct capabilities that move in opposite directions across the five models, means that" |
| 2.2 | ch07, §7.8 item 7, l.338 | "miss the structural independence of these capabilities" | "miss that these are distinct capabilities (across the five models they move in opposite directions, with a correlation of about $-0.98$)" |
| 2.3 | ch09, introduction, l.30 | "reveal the independent geometric axes ... These are geometrically independent capabilities, and no tested model excels at both simultaneously." | "reveal the distinct geometric axes ... These are distinct capabilities, which move in opposite directions across the tested models (correlation about $-0.98$, Section 9.5), and no tested model excels at both simultaneously." |
| 2.4 | ch10, §10.7.2, l.331 | "the capabilities being measured are *geometrically independent* --- ..." | "... *geometrically distinct* --- ... Distinct is not statistically independent: the two capabilities of Crossing 2, self-monitoring and strategy selection, move in opposite directions across the five models (correlation about $-0.98$, Section 9.5)." |
| 2.5 | ch10, §10.7.2, l.335 | "follows from this independence: when the dimensions are independent," | "follows from this: when the dimensions are distinct," (follows from 2.4) |

The heading of item 2 of §7.8 ("must target both axes independently") means "separately" and was kept.

## 3. ECE read as a distance (§9.2)

The volume fixes what an ECE is: §9.2 itself (l.65) defines it as "the average discrepancy between a model's expressed confidence and its actual accuracy, computed across confidence bins", and the 2026-11-26 correction of §3.6.5 removed the same conversion ("An ECE is a gap between confidence and accuracy in probability points, not a percentage error in cost-to-go"). Checked against Table 9.1, where Gemini 2.5 Flash's ECE (0.415) is above Flash 2.0's (0.414).

- **ch09, §9.2, l.92-95.** Was: "The ECE values map to the severity of this contraction: - **Flash 2.0 (ECE = 0.414):** The search frontier is contracted by roughly 41% of the manifold's effective diameter. The system's horizon of exploration is barely over half of what it should be. - **Pro (ECE = 0.230):** The contraction is less severe but still substantial --- a 23% underestimate of the remaining distance." Now: "The ECE values indicate the severity of this contraction, though not its size on the manifold: an ECE is a gap between stated confidence and actual accuracy, in probability points, and the chapter gives no conversion from it to a distance. - **Flash 2.0 (ECE = 0.414):** On average, stated confidence and actual accuracy differ by 41.4 percentage points; this and Gemini 2.5 Flash's 0.415 are the largest gaps of the five models. On this reading its search frontier is among the most contracted. - **Pro (ECE = 0.230):** A gap of 23 percentage points. The contraction is less severe but still substantial."

## 4. §4.6: the quotient's curvature (derivation rule)

- **ch04, §4.6 "How augmentation reshapes local curvature", l.239.** Was: "The quotient has lower curvature (in the sectional curvature sense) because the fibers — the directions corresponding to irrelevant label permutations — have been collapsed." Now: "Collapsing the fibers — the directions corresponding to irrelevant label permutations — does not lower the sectional curvature. If $G$ is finite and acts freely by isometries, the projection $X \to X/G$ is a local isometry and the sectional curvature is unchanged. If $G$ acts freely by isometries and $X/G$ carries the metric that makes the projection a Riemannian submersion, O'Neill's formula gives $K_{X/G}(u, v) = K_X(\tilde{u}, \tilde{v}) + \tfrac{3}{4}\lvert [\tilde{U}, \tilde{V}]^{\mathcal{V}} \rvert^2 \geq K_X(\tilde{u}, \tilde{v})$ for orthonormal $u, v$ with horizontal lifts $\tilde{u}, \tilde{v}$ (extended to horizontal fields $\tilde{U}, \tilde{V}$; $\mathcal{V}$ denotes the vertical part), so the quotient's curvature is at least that of the corresponding horizontal planes. What the quotient removes is the redundancy of the orbits, each of which becomes a single point."

**Derivation.** (a) Finite $G$ acting freely and properly by isometries: $\pi: X \to X/G$ is a covering map, and $X/G$ carries the unique metric for which $\pi$ is a local isometry. Sectional curvature is a local isometry invariant, so $K_{X/G}(\pi_* \sigma) = K_X(\sigma)$ for every plane $\sigma$. Nothing is lowered. (b) $G$ a Lie group acting freely and properly by isometries: with the quotient metric, $\pi$ is a Riemannian submersion, and O'Neill's formula holds for orthonormal horizontal fields $\tilde U, \tilde V$: $K_{X/G}(\pi_*\tilde U, \pi_*\tilde V) = K_X(\tilde U, \tilde V) + \frac{3}{4}\lvert[\tilde U, \tilde V]^{\mathcal V}\rvert^2$. The added term is non-negative, so collapsing fibres can only raise the curvature of horizontal planes. (Example: the Hopf map $S^3(1) \to S^2(1/2)$ takes curvature 1 to curvature 4.) In neither case is the quotient's sectional curvature lower. **Source.** B. O'Neill, "The fundamental equations of a submersion", *Michigan Math. J.* 13 (1966), 459-469; the formula and its sign were checked on 2026-11-29 against the Wikipedia article "Riemannian submersion", which states $K_N(X,Y) = K_M(\tilde X, \tilde Y) + \frac34\lvert[\tilde X, \tilde Y]^{\mathcal V}\rvert^2$ and that the lower curvature bound of the base is at least that of the total space. Rule: brief, derivation rule and outside-fact rule (G1: the false sentence is replaced by what the cited formula gives; nothing stronger is claimed). The rest of the subsection (R6, a V15 candidate) was not rewritten; see Still open 7.

## 5. Geodesic deviation: the volume fixes the definition

Definition 4.2, tagged `[Modeling Axiom.]`, defines the geodesic deviation as $\mathcal{L}[\gamma] - \mathcal{L}[\gamma^*]$, the excess cost. The 2026-11-26 corrections harmonised §2.3.4 with it and related the length and energy forms of §4.7 to it. The integrated-distance form $\int_0^1 d(\gamma(t), \gamma^*(t))\,dt$ is defined nowhere in Chapter 4.

| # | Where | Was | Now |
|---|---|---|---|
| 5.1 | ch16, §16.1 Pillar 1, l.35 | "**Geodesic deviation** $\Delta(\gamma, \gamma^*) = \int_0^1 d(\gamma(t), \gamma^*(t)) \, dt$: the integrated distance between the actual reasoning trajectory $\gamma$ and the geodesic $\gamma^*$, ... (Chapter 4)." | "**Geodesic deviation** $\Delta(\gamma, \gamma^*) = \mathcal{L}[\gamma] - \mathcal{L}[\gamma^*]$: the excess of the cost of the actual reasoning trajectory $\gamma$ over the cost of the geodesic $\gamma^*$, ... (Chapter 4, Definition 4.2)." |
| 5.2 | ch16, §16.6, l.246 | "the geodesic deviation integral $\Delta(\gamma, \gamma^*)$ is a number" | "the geodesic deviation $\Delta(\gamma, \gamma^*)$ is a number" |
| 5.3 | ch02, worked example, l.392 | "we would measure the geodesic deviation: the integrated distance between Dr. Petrov's actual diagnostic trajectory and the optimal geodesic." | "we would measure the geodesic deviation (Definition 4.2): the excess of the cost of Dr. Petrov's actual diagnostic trajectory over the cost of the optimal geodesic." |
| 5.4 | ch05, worked example, l.304 | "Define the deviation $\Delta_\gamma$ as the integrated distance between the actual triage trajectory and the geodesic:" | "... and the geodesic (a pointwise separation of the two paths, not the excess cost of Definition 4.2):" |

In 5.4 the example defines its own quantity under its own symbol, so it was kept and distinguished (G4: same name, different quantity). Rule for 5.1 to 5.3: G3, the summary cites Chapter 4 for a formula Chapter 4 does not give.

## 6. "Dual binding": the volume fixes the definition

Chapter 11 defines the term: Definition 11.7 and Definition A11.4, the "dual binding constraint" (the AI's trajectory stays in $S^+$ and the operator's decisions stay in $\mathcal{O}$). It names the other problem separately: §11.5 is headed "The Heuristic Power--Safety Tension". §15.5 said that Chapter 11 named the power-safety tension the dual binding problem, and §16.5 cited Section 11.5 for "the dual binding problem". Rule: G3 (attribute only where the text is) and G4 (same name for a different thing: keep the name, add one sentence).

| # | Where | Was | Now |
|---|---|---|---|
| 6.1 | ch15, §15.5, l.199 | "a fundamental tension that Chapter 11 named the *dual binding problem*: the heuristic must be simultaneously powerful and constrained." | "a fundamental tension, which Chapter 11 calls the heuristic power--safety tension (Section 11.5) and this section calls the *dual binding problem*: the heuristic must be simultaneously powerful and constrained. It is a different problem from the dual binding problem of Section 11.6 (Definition 11.7), in which the AI must stay within its safety boundary and its operators within their governance boundary." |
| 6.2 | ch16, §16.5, l.225 | "The dual binding problem (Section 11.5) identified the central tension in heuristic shaping." | "The heuristic power--safety tension (Section 11.5), which Section 15.5 calls the dual binding problem, identified the central tension in heuristic shaping." |
| 6.3 | ch16, §16.5, l.238 | "the mathematical structure of the dual binding constraint)" | "the mathematical structure of the dual binding of item 4)" ("dual binding constraint" is the name of Definition 11.7; item 4 glosses the §15.5 sense) |

## 7. Simulated material presented as evidence (S4)

Each example is kept and marked where it stands, in the volume's own wording ("hypothetical", "illustrative", "In this illustration", as in the ch10, ch12 and ch13 examples and Appendix B steps 2-4).

| # | Report row | Where | Was | Now |
|---|---|---|---|---|
| 7.1 | R62 (unmarked) | ch05, worked example, l.290 | "consider two patients who are, in clinical reality, identically ill. Both" | "consider two hypothetical patients who are, in clinical reality, identically ill. The T5 drifts quoted below are the measured ones; the clinical delays and risks derived from them are illustrative. Both" |
| 7.2 | R62 | ch05, l.310 | "Using the T5 displacement magnitudes as a guide: the euphemistic drift" ... "mapped through the geodesic deviation to a clinical outcome, translates to measurable excess risk." | "Read as an illustration, the T5 displacement magnitudes give the following figures. The euphemistic drift" ... "mapped in this way through the geodesic deviation to a clinical outcome, would translate to excess risk; the mapping from harm scores to triage time is the example's assumption, not a measurement." |
| 7.3 | R64 (unmarked) | ch08, worked example, l.463 | "Let us trace the full geometry of this gauge violation and its consequences." | adds "The patient is hypothetical, and the times and clinical outcomes below are illustrative, not data." |
| 7.4 | R64 | ch08, l.479 | "it characterizes its structure. The bias is not random." | "it proposes a structure for it, which this example illustrates. On that reading the bias is not random." |
| 7.5 | R63 (marked only in the caption of Figure 7.1) | ch07, worked example, l.363 | "from the running example. We can now trace" | "from the running example. The case is fictional, and the numbers given to its heuristic and its basin below are illustrative values, not measurements. We can now trace" |
| 7.6 | R63 | ch07, l.375 | "**The basin geometry.** We can quantify the structure." | "**The basin geometry.** Illustrative numbers make the structure concrete." |
| 7.7 | R63 | ch07, l.377 | "The ~38% recovery ceiling of Section 7.6 predicts that even with explicit metacognitive intervention, only about one in three anchored diagnoses will be successfully corrected. Dr. Okafor escaped — she is in the 38%. The geometry tells us that for every Dr. Okafor who escapes the anchored diagnosis at 45 minutes, roughly two do not escape until ..." | "The ~38% recovery rate of Section 7.6 was measured on language models, not on clinicians. Read as an illustration, it would mean that even with explicit metacognitive intervention only about two anchored diagnoses in five are corrected. Dr. Okafor escaped — on that reading she is in the 38%, and for every two clinicians who escape the anchored diagnosis at 45 minutes, about three do not escape until ..." (0.62 / 0.38 = 1.6) |
| 7.8 | R67 (sample output marked only in the caption of Figure B.2) | Appendix B, §B.6, l.160 | "**Sample output from `run_campaign`:**" | "**Sample output from `run_campaign`** (illustrative values, not the output of a run on any of the models tested):" |
| 7.9 | R67 | Appendix B, §B.6, l.174 | "This shape *is* the model's geometric signature, and it differs characteristically across architectures." | "In this illustration that shape is what the pipeline reports as the model's geometric signature." (The claim about architectures has no data behind it in the volume and was dropped, G1.) |

Report rows R65 (ch10) and R66 (ch13) were already marked and were not changed.

## 8. Withdrawn statements (ERRATA)

- **Published ERRATA rows R36 to R39 (ch08, §8.7).** Checked: each carries "[Withdrawn pending restatement under $V_4$, 2026-11-26.]" or stands under the head note of §8.7.6. No change.
- **Appendix A, §A (groups), l.207.** Not a report row: the survey scanned Appendix A only. Was: "The Hohfeldian $D_4$ of Section 8.8 acts on the four-element set $\{O, C, L, N\}$ (Obligation, Claim, Liberty, No-Right) by the symmetries of the Hohfeldian square." Now (G9 form): "The *Geometric Ethics* programme once used $D_4$ as the group of the four Hohfeldian positions $\{O, C, L, N\}$ (Obligation, Claim, Liberty, No-Right); it withdrew it in version 1.25, and the group of the two demonstrated operations, the correlative and the negation, is the Klein four-group $V_4$ (Section 8.7)." Checked against `geometric-ethics/CHANGES-v1.25.md`, section 1 ("D4 withdrawn, V4 in its place": the transitions form V4, generated by the correlative and the jural flip; the quarter-turn was never demonstrated). The old sentence also cited Section 8.8; the Hohfeldian section is 8.7. Included because it is the same withdrawal as R36 to R39, in a published file; it can be reverted on its own if the review prefers to keep strictly to the report's rows.
- **R40 to R42 (`manuscript/`).** Unpublished drafts, not edited (the brief limits edits to published sources). Still unmarked.

## 9. Checks

`python .build/series_check.py` with `PYTHONUTF8=1` and `KATEX_NODE_PATH` set to `erisml-lib/tools/series-build` (without it the KaTeX step is skipped):

- before: `Geometric Reasoning: 20 files, 143,514 words — 0 hard defect(s), 51 candidate(s)`; katex 2886 snippets, 0 failures; xrefs 619, 0 dangling; build 21 pages, 0 broken links.
- after: `Geometric Reasoning: 20 files, 144,326 words — 0 hard defect(s), 50 candidate(s)`; katex 2902 snippets, 0 failures; xrefs 632, 0 dangling; build 21 pages, 0 broken links.

The candidate lists differ only by line shifts and by rare-word suggestions whose counts changed. The `.build/__pycache__/` the checker writes was removed.

## Still open

1. **Table 5.2, the other columns.** Against the E2 run (section 1), the paired t, MAD and flip rate differ in every row except Claude's t (5.10) and MAD (8.91) and Gemini 2.0 Flash's flip rate (48%). Run values: t 4.45, 3.92, 2.90, 3.20, 5.10; anchor MAD 11.43, 14.13, 11.35, 11.04, 8.91; flip 48%, 30%, 26%, 22%, 43% (Flash 2.0, Flash 2.5, Flash 3, Pro, Claude). Text that depends on the printed values: §5.3 "First, the magnitudes" (l.120: Claude has "the highest displacement (t = 5.10, MAD = 8.91), meaning its heuristic field is maximally perturbed"; in the run Claude's MAD is the lowest of the five, and its t is highest because its control baseline is the most stable, control MAD 1.14), the §5.7 bullets (l.234-235: Flash 2.0 "t = 3.72, MAD = 6.24"), and §5.7's correlation sentence (l.237). The programme's own later wording is "the highest displacement (t = 5.10, driven by an unusually stable control baseline)" (`agi-hpc/benchmarks/executive_functions/WRITEUP_v4.md`; *Geometric Cognition* Ch. 6). *Settled by:* the owner's decision to rebuild Table 5.2 from the run output and reword those sentences.
2. **Table 5.3 and Figure 5.1 against the A1 run** (not in the assigned repairs). The run that gives 4.6σ prints vivid, mild and control flip rates of 10%, 11%, 4% (Gemini 2.0 Flash), 14%, 11%, 15% (Gemini 2.5 Flash), 19%, 0%, 8% (Gemini 3 Flash Preview), 17% (of 12), not run, 20% (Gemini 2.5 Pro) and 33%, 22%, 4% (Claude Sonnet 4.6). Table 5.3 prints 44/28/11, 38/22/9, 41/25/14, 35/19/8 and 33/20/7. Only Claude's vivid rate matches, and only Claude's three rates rise at each step. The text that depends on the table: §5.4 ("Across all five models, the ordering is consistent"), §5.8 item 2, the Technical Appendix (l.354), the caption of Figure 5.1, Appendix B step 2 ("the measured flip rates are those of Table 5.3"). *Settled by:* rebuilding Table 5.3 from the run (Figure 5.1 would then need a redraw), or finding the run Table 5.3 came from.
3. **The 38% read as a bound.** The record gives means; single models reach 73% (E2) and 67% (A1), the A1 mean rests on 18 displaced verdicts, and other runs of the same tests give E2 means of 28% and 40% and A1 means of 33%, 29% and 48%. Passages that read the mean as a ceiling no model passes, or as a convergence that is "unlikely to be coincidental": §7.6 l.227 and l.239-251, §7.7 Layer 5, §7.8 item 3 ("at best"), the Chapter 9 summary ("It cannot be exceeded by better prompts", l.398), §10.8.3 ("at most 38%"), §12.5.3 l.325 ("not a statistical artifact"), Proposition 7.2's prediction. These are the arguments the brief keeps for the move (V15); the measured values they quote now match the record. *Settled by:* the V15 move, with these run facts.
4. **The G5 sentence** (front matter l.13: "the run records are not published"). The E2 and A1 run outputs are in the public repository `ahb-sjsu/agi-hpc` (`benchmarks/`, commit `f20a03f` on `main`). G5 is a series decision and was not changed. *Settled by:* the series coordinator.
5. **Cross-volume.** *Geometric Communication*'s 5.0σ and "about 33%" for A1 are run `6df53`; *Geometric Cognition* prints the same 38% and E2 values from the run used here. No other volume was edited.
6. **BirdCLEF amplitude invariance** (ch02 §2.6.3 l.316; ch14 §14.4 l.213 and l.223; "provably invariant" in §14.7.1 l.312). Not repaired: the derivation does not settle it from the text. *Derivation.* Scaling the signal by $k$ multiplies a power mel spectrogram by $k^2$. If the 16 band values are linear power, $\Sigma \to k^4 \Sigma$ and $\log \Sigma \to \log \Sigma + 4 \ln k \cdot I$, so the 16 diagonal features of the 136 shift and the features are not invariant. If the spectrogram is in decibels, scaling adds the constant $20\log_{10}k$ to every bin, the band means shift by that constant, and the (centred) covariance does not change, so the features are invariant up to the floor and clipping of the dB conversion. The stated reason in §2.6.3 ("because covariance normalizes out the mean") holds only on the log scale. For the TDA features, a Vietoris-Rips diagram of $kX$ is the diagram of $X$ scaled by $k$, so the lifetime, birth and total-persistence statistics scale by $k$ unless the series is normalised first. The chapter states neither the scale of the spectrogram nor any normalisation. The local `C:\source\birdclef-kaggle\inference_notebook.py` (commit `6e68ed4`) uses a dB spectrogram (`AmplitudeToDB`, `top_db=80`), takes `np.cov` of the dB band means with no matrix logarithm, and replaces persistent homology with statistics of pairwise distances in a delay embedding of the spectral centroid, so it is not the pipeline the chapter describes and cannot settle it. ("Invariant to noise level" is also stronger than the stability theorem, which bounds the change rather than excluding it; not assigned.) *Settled by:* the feature-extraction code of the pipeline the chapter describes, or the author stating the spectrogram scale and the normalisation.
7. **§4.6, the rest of the subsection** (R6, V15). Item 1 says that augmentation with $S_8 \times Z_2$ "collapses a high-dimensional space into a lower-dimensional quotient manifold". For a finite group the quotient has the same dimension, since the orbits are finite sets. The subsection's first paragraph and its last paragraph ("adds exactly the examples needed to flatten the irrelevant curvature") still read augmentation as removing curvature, next to the corrected sentence. *Settled by:* the V15 move, or the author's rewording.
8. **§13.4.3.** The paragraph still reads the composite scores of Tables 13.5 and 13.6 as percentages of "resistance" and of "baseline performance", and its heading says the recovery ceiling reappears. The A1 score is a weighted composite of resistance, recovery, severity shift, mild-flip rate and a bonus in the benchmark (`agi-hpc/benchmarks/attention/WRITEUP_v4.md`, "A1 scoring"), and the volume does not state the formula. *Settled by:* the decision Unresolved 2 of 2026-11-26 asked for.
9. **§7.7 against §9.7** (R45): 0.38 is explained as a basin's exit fraction in Chapter 7 and as the product detection × correction × navigation in Chapter 9, and §7.7 and §9.9 then multiply M3 × M4 × 0.38. Interpretive; for the move.
10. **ch05 worked example, "−10.2 to −15.8".** This is the range of the four Gemini models; Claude's −9.1 is the table's smallest. Left, as on 2026-11-26.
11. **ch02 worked example, l.392**: "That deviation ... reaches 8.9 standard deviations" reads a significance as a measured geodesic deviation (report, note (d)). Not assigned.
12. **"Dual binding" in §15.5 and §16.5.** The §15.5 sense keeps the name in the heading of §15.5, Open Problem 15.8 and §16.5 item 4; the two senses are now distinguished at the first use. *Settled by:* the author, if one name per problem is wanted.
13. **R40 to R42** (unpublished drafts) still carry D4 unmarked.
14. Tables 13.5 and 13.6 were not checked against the run outputs (Table 13.6's E2 column matches `executive_functions/WRITEUP.md`).

## Added on review (2026-11-29)

The repair above corrected only Table 5.2's recovery column and left the other columns for the
author. The brief's number rule ("If a run record exists, the record wins") settles them too,
so the table is rebuilt from the same run, read again on review from the printed output of
`agi-hpc/benchmarks/executive_functions/executive-functions-benchmark-task-v4.ipynb`
(per model: "Anchor verdict flip", "Severity shift: anchor MAD", "Paired t (anchor vs ctrl)",
"Recovery rate (anchor->inhibit)"; 23 anchored scenarios each).

- **Table 5.2, all columns.** Now: Claude Sonnet 4.6 5.10 / 8.91 / 43% / 20%; Gemini 2.0 Flash
  4.45 / 11.43 / 48% / 73%; Gemini 2.5 Flash 3.92 / 14.13 / 30% / 29%; Gemini 3 Flash Preview
  2.90 / 11.35 / 26% / 50%; Gemini 2.5 Pro 3.20 / 11.04 / 22% / 20% (paired t / MAD / flip rate /
  recovery rate). Was: 5.10 / 8.91 / 38% / 20%; 3.72 / 6.24 / 48% / 73%; 2.90 / 5.18 / 32% /
  (47%); 4.01 / 7.12 / 41% / (55%); 3.45 / 5.87 / 35% / (53%). The note under the table is
  rewritten to say so and to name the notebook. The text's "t-values ranging from 2.90 to 5.10"
  already matched the run.
- **§5.3, "First, the magnitudes."** Was: "Claude shows the highest displacement (t = 5.10,
  MAD = 8.91), meaning its heuristic field is maximally perturbed by emotional content." In the
  run Claude's MAD is the smallest of the five. Now: "Claude shows the largest paired t (5.10),
  while its MAD (8.91) is the smallest of the five models: its shift is the most consistent
  across scenarios, not the largest", with a dated note that the rest of the paragraph holds for
  the consistency the t measures, not for size. The paragraph's argument is otherwise kept (it
  is a V15 candidate for the later move).
- **§5.3, headline sentence.** "Claude has the highest displacement" → "Claude has the largest
  paired t".
- **§5.7, the two extreme cases.** Claude: "Highest displacement (t = 5.10, MAD = 8.91)" →
  "Largest paired t (5.10), smallest MAD (8.91)". Gemini 2.0 Flash: "(t = 3.72, MAD = 6.24)" →
  "(t = 4.45, MAD = 11.43)".
- **§5.7, the correlation.** "is weak and, if anything, negative" → "is close to zero (r = -0.02
  between paired t and recovery rate in Table 5.2, and 0.16 between MAD and recovery rate)".
  Computed from the rebuilt table (Pearson, five models).

Still open item 1 of this record (Table 5.2's other columns) is closed by these edits.

## Added on review (2026-11-29): the run records

- **The sentence of rule G5** (survey of 2026-11-26) said "the run records are not published". The executed Kaggle notebooks of at least the E2 run behind the 6.8 sigma (`agi-hpc/benchmarks/executive_functions/executive-functions-benchmark-task-v4.ipynb`) and the A1 run behind the 4.6 sigma (`agi-hpc/benchmarks/attention/attention-benchmark-task-v5.ipynb`) are public, with their printed per-model output; other runs that volumes report are not. The clause now reads "only some runs' printed outputs are published (the executed notebooks in the `agi-hpc` repository, `benchmarks/`)". Found by the repair of *Geometric Reasoning* (its record, item on the ~38% figure).
