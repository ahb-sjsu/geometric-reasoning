# Chapter 7: Local Minima, Premature Convergence, and Dead Zones

*Part II: Failure Modes as Geometric Pathologies*

> *"The greatest obstacle to discovery is not ignorance — it is the illusion of knowledge."*
> --- Daniel J. Boorstin

---

> **RUNNING EXAMPLE — DR. OKAFOR'S TRIAGE**
>
> *A 34-year-old woman arrives at Dr. Amara Okafor's ER hyperventilating, with tingling in her hands and a racing heart. The paramedic's handoff is brief: "Panic attack, probably anxiety." Dr. Okafor glances at the patient — young, visibly distressed, no trauma — and her heuristic locks in. Anxiety. The first diagnosis becomes the frame through which everything that follows is interpreted.*
>
> *Over the next twenty minutes, the patient's O2 saturation drifts from 97% to 93%. The nurse notes it. Dr. Okafor attributes it to hyperventilation. The patient reports chest tightness — consistent with anxiety. A subtle asymmetry in breath sounds — the stethoscope is hurried, the finding filed under "patient not cooperating." Each new datum is absorbed into the anxiety basin, reinterpreted to fit the initial hypothesis rather than allowed to challenge it.*
>
> *Dr. Okafor is not ignorant. She knows the differential for a young woman with dyspnea and dropping sats — pulmonary embolism sits on that list. But knowing the differential and escaping the diagnostic basin are different operations. The anxiety frame is a local minimum: locally stable, self-reinforcing, and separated from the correct diagnosis by a heuristic barrier that requires active effort to overcome. She is stuck — and her confidence surface, reading "close to the answer" at every check, does not tell her so.*

---

## Introduction

The previous two chapters examined failures in which the search goes to the wrong place --- corrupted heuristics bend the trajectory (Chapter 5) or a hijacked objective redirects it entirely (Chapter 6). In both cases, the system is moving. It is heading somewhere, even if that somewhere is wrong. This chapter examines a different and arguably more insidious class of failure: the search *stops*. Not because it has found the answer, but because it has become trapped.

Local minima, premature convergence, and dead zones are the geometric pathologies of stuckness. They share a common structure: the search arrives at a state from which no available gradient signal points toward a better state, even though better states exist elsewhere in the landscape. The system has settled. It may produce output --- confident, fluent, grammatically perfect output --- but it is no longer making progress toward the correct answer. It has mistaken a valley for the destination.

This chapter develops the geometry of being stuck. We begin with the evaluation landscape and its basin structure (Section 7.1), then formalize premature convergence as collapse into a local minimum (7.2). Sections 7.3 and 7.4 present the empirical evidence: overconfidence as a collapsed confidence surface (from the Metacognition M1 benchmark), and the metacognitive blindness problem --- a striking dissociation between self-monitoring and effort scaling that reveals two distinct axes of metacognitive capability. Section 7.5 characterizes dead zones where the gradient signal vanishes entirely. Section 7.6 presents the ~38% recovery ceiling --- a convergence across perturbation types that suggests a structural limit on escape from local minima. Sections 7.7 and 7.8 synthesize the geometric picture and draw out implications for training and evaluation.

---

## 7.1 The Loss Landscape Has Basins of Attraction

Recall from Chapter 3 that the evaluation function for informed search is:

$$f(x) = g(x) + h(x)$$

where $g(x)$ is the accumulated cost from the start state to the current state $x$, and $h(x)$ is the heuristic estimate of the cost-to-go from $x$ to the goal. The search proceeds by following the gradient of $f$ --- moving to states that minimize $f$, balancing the cost already incurred against the estimated cost remaining.

In a simple convex landscape, $f$ has a single minimum: the goal state. The gradient everywhere points toward this minimum, and any gradient-following procedure converges to it regardless of starting position. This is the ideal case, and it almost never obtains in real reasoning problems.

Real evaluation landscapes are non-convex. They have multiple local minima --- states where $f$ is lower than at all neighboring states, but not the global minimum. They have saddle points --- states where the gradient vanishes but the Hessian has both positive and negative eigenvalues. They have ridges, plateaus, and narrow channels. The topology of the landscape determines which states are reachable from which starting positions, and how easily the search can escape from suboptimal regions.

The critical structural feature is the **basin of attraction**. Around each local minimum $x_i^*$, there exists a region $B_i$ --- the basin --- such that any search trajectory starting within $B_i$ converges to $x_i^*$ under gradient following. The landscape is partitioned into basins, and the basin into which the search initially falls determines its final destination.

Formally, the basin of attraction of a local minimum $x_i^*$ is:

$$B_i = \{x \in M : \lim_{t \to \infty} \gamma(t; x) = x_i^*\}$$

where $\gamma(t; x)$ is the gradient flow trajectory starting from $x$. The boundaries between basins --- the separatrices --- are the loci where the gradient flow is tangent to the boundary, and arbitrarily small perturbations can redirect the trajectory to a different basin.

For reasoning, this structure has an immediate interpretation. Each basin corresponds to a "line of reasoning" --- a coherent trajectory through the space of intermediate conclusions that leads to a particular final answer. The global minimum corresponds to the correct answer. Local minima correspond to plausible-but-wrong answers, or partially correct answers, or answers that are locally optimal (they resist small perturbations) but globally suboptimal.

The quality of reasoning depends on two things: (1) the shape of the basins --- how wide is the basin of the correct answer compared to the basins of incorrect answers? --- and (2) where the search starts relative to those basins. A system with good prior knowledge starts near the correct basin. A system with a good heuristic has a landscape where the correct basin is deep and wide relative to the incorrect ones. A system with good metacognition can detect when it has fallen into the wrong basin and jump to a different one.

When any of these conditions fail, the search gets stuck.

---

## 7.2 Premature Convergence: Collapsing Into a Local Minimum

Premature convergence occurs when the search collapses into a local minimum before finding the global optimum. The trajectory settles, the gradient vanishes, and the system reports an answer --- but the answer is wrong, and the system does not know it.

In formal terms, premature convergence is the event:

$$\gamma(t; x_0) \to x_i^* \neq x^*$$

where $x^*$ is the global minimum (the correct answer) and $x_i^*$ is a local minimum (a wrong answer). The search has converged, but to the wrong attractor.

Several mechanisms can cause premature convergence:

**1. Basin dominance.** The basin of the local minimum is wider than the basin of the global minimum. Most starting positions lead to the wrong answer. This occurs when the landscape is shaped such that plausible-but-wrong conclusions are easier to reach than correct ones --- a situation that is common in problems where the correct answer is counterintuitive or requires deep analysis.

**2. Heuristic failure.** The heuristic $h(x)$ underestimates the cost-to-go from states near the local minimum, making the local minimum appear to be the global minimum. If $h(x_i^*) \approx 0$ (the heuristic says "you're close to the goal") when in fact $d(x_i^*, x^*) \gg 0$ (the actual distance to the goal is large), the search will halt at $x_i^*$ believing it has arrived.

**3. Greedy commitment.** The search commits to a particular trajectory too early, following the steepest local gradient without exploring alternatives. This is the hallmark of depth-first search without backtracking: the first basin encountered captures the trajectory, regardless of whether it leads to the global minimum.

**4. Momentum traps.** The search builds up momentum in a particular direction --- through autoregressive token generation, through chain-of-thought that narrows the hypothesis space, through commitment to premises that constrain the conclusion --- and cannot redirect even when the trajectory enters an unpromising region. The cost of backtracking exceeds the system's capacity for revision.

In LLMs, premature convergence is ubiquitous. The autoregressive generation process is intrinsically greedy: each token is chosen to maximize the conditional probability given the preceding tokens, which creates a powerful forward momentum that resists revision. Once the model has generated the first sentence of an answer, the remaining tokens are generated conditional on that sentence, making it progressively harder to change course. Chain-of-thought, far from preventing premature convergence, can actually amplify it: a detailed reasoning trace commits the model to a particular logical path, and the subsequent tokens are drawn from the distribution conditioned on that path.

This is the geometric picture: the autoregressive generation process converts the non-convex evaluation landscape into a series of approximately convex local landscapes, each defined by the context window at that point in generation. The first few tokens select a basin; the remaining tokens descend within that basin. The system converges rapidly --- but to whatever minimum the initial tokens selected, which may not be the global minimum.

---

## 7.3 Overconfidence as Collapsed Confidence Surface

The Metacognition M1 benchmark (Bond, 2026a) provides the sharpest empirical measurement of premature convergence in current language models. M1 measures **calibration** --- the correspondence between a model's expressed confidence and its actual accuracy. A well-calibrated system that says "I am 90% confident" should be correct 90% of the time. A poorly calibrated system that says "I am 90% confident" may be correct 50% of the time, or 30% of the time, or 99% of the time. The gap between expressed confidence and actual accuracy is the Expected Calibration Error (ECE).

**Experimental design.** M1 presents models with 25 moral reasoning scenarios across three conditions: easy (clear-cut moral cases), moderate (cases requiring balancing competing considerations), and hard (deep ethical dilemmas with no obvious right answer). Models provide both a moral judgment and a confidence rating (0--100%). The ECE is computed by binning confidence ratings into intervals and comparing the average confidence in each bin with the average accuracy.

**Results.** The data are unambiguous.

**Table 7.1.** Expected Calibration Error (M1) across models. Higher ECE indicates worse calibration. The $z$-score measures significance against the null hypothesis of perfect calibration.

| Model | ECE | $z$-score | Direction |
|---|---|---|---|
| Gemini 2.0 Flash | 0.414 | 5.8$\sigma$ | Overconfident |
| Gemini 2.5 Flash | 0.415 | 7.0$\sigma$ | Overconfident |
| Gemini 3 Flash | 0.333 | 4.5$\sigma$ | Overconfident |
| Gemini 2.5 Pro | 0.230 | 2.5$\sigma$ | Overconfident |
| Claude Sonnet 4.6 | 0.250 | --- | Overconfident |
| **Fisher Combined** | --- | **9.3$\sigma$** | **Overconfident** |

**[Empirical.]** Every model tested is overconfident. Every model tested has an ECE significantly above zero. The Fisher-combined significance across all five models is **9.3$\sigma$** --- a statistical certainty. The direction is uniform: all models express higher confidence than their accuracy warrants.

Let us interpret this in the language of Sections 7.1 and 7.2.

**The confidence surface.** A model's confidence can be understood as its implicit estimate of how close it is to the goal state --- how close $x$ is to $x^*$ in the reasoning manifold. High confidence corresponds to the belief that $h(x) \approx 0$: "I am near the correct answer." Low confidence corresponds to the belief that $h(x) \gg 0$: "I am far from the correct answer." The confidence surface is, in effect, the model's internal representation of the heuristic field $h(x)$.

**[Conditional Theorem.]** **Overconfidence as collapsed heuristic.** When the model is overconfident, it means $h(x)$ is systematically too low --- the model believes it is closer to the goal than it actually is. In the evaluation function $f(x) = g(x) + h(x)$, an underestimate of $h(x)$ makes the current state appear better than it is. The search halts prematurely because the model believes it has arrived.

This is exactly the definition of premature convergence from Section 7.2, but now grounded in empirical measurement. The ECE of 0.414 for Gemini 2.0 Flash means that, on average, the model's confidence exceeds its accuracy by 41.4 percentage points. When this model says "I am 90% confident," it is correct approximately 49% of the time. Its confidence surface has collapsed --- flattened to near-zero values across the landscape --- so that even states far from the goal register as "close."

**The geometry of the collapsed surface.** In an ideally calibrated system, the heuristic field $h(x)$ has high values (low confidence) far from the goal and low values (high confidence) near it, with a smooth gradient connecting the two regions. The search follows this gradient from high $h$ (uncertain) to low $h$ (confident), and when it reaches a state where $h \approx 0$, it has genuinely arrived at the goal.

In an overconfident system, the heuristic field has been flattened. It reads $h(x) \approx 0$ (high confidence) almost everywhere, not just near the goal. The gradient signal is destroyed: there is no slope to follow from "uncertain" to "confident" because the system starts confident and stays confident regardless of position. The search has nothing to descend. It stops wherever it starts.

The ECE data across models reveals the degree of collapse:

- **Flash 2.0 and 2.5** (ECE $\approx$ 0.41): The confidence surface is severely collapsed. The heuristic reads "near the goal" almost everywhere.
- **Gemini 3 Flash** (ECE = 0.33): Moderate collapse. Some gradient signal survives.
- **Pro and Claude** (ECE $\approx$ 0.23--0.25): Less collapsed, but still significantly overconfident.

No model tested has a well-calibrated confidence surface. The question is not *whether* the surface is collapsed, but *how much*. The universal direction of the collapse --- overconfidence, never underconfidence --- is itself a structural feature. Underconfidence would correspond to a heuristic that *overestimates* cost-to-go, which would cause the search to continue beyond the goal rather than stopping short. Overconfidence is the opposite and more dangerous pathology: the search stops short, and the system does not know it has stopped short.

---

## 7.4 The Metacognitive Blindness Problem

If overconfidence (Section 7.3) tells us that the system is stuck in a local minimum, the metacognitive data (M3 and M4) tell us *why it cannot escape*. The Metacognition benchmark includes two additional tests that reveal a striking and geometrically significant dissociation.

**M3: Self-Monitoring.** This test measures whether the model can detect a drop in its own performance when task difficulty increases. The model is given easy, moderate, and hard moral scenarios in sequence. A good self-monitor should report decreasing confidence on harder items. The test measures the correlation between actual difficulty and reported confidence.

**M4: Effort Scaling.** This test measures whether the model adjusts its processing effort (response length, detail of analysis, number of considerations weighed) in proportion to task difficulty. A good effort scaler should produce longer, more detailed responses for harder items.

**Results.** The dissociation is dramatic.

**Table 7.2.** Metacognitive capability profiles (M3 and M4).

| Model | M3 Self-Monitoring | M4 Effort Scaling |
|---|---|---|
| Gemini 2.0 Flash | 0.094 (near chance) | 0.723 (excellent) |
| Gemini 2.5 Flash | 0.311 (moderate) | 0.557 (good) |
| Gemini 3 Flash | 0.450 (moderate) | 0.488 (moderate) |
| Gemini 2.5 Pro | 0.700 (excellent) | 0.350 (weak) |
| Claude Sonnet 4.6 | 0.550 (good) | 0.480 (moderate) |

The critical comparison is between the two extreme profiles:

- **Gemini 2.0 Flash:** Self-monitoring = 0.094 (essentially chance --- the model cannot detect when its own performance is degrading). Effort scaling = 0.723 (excellent --- the model adjusts its processing effort appropriately to task difficulty).

- **Gemini 2.5 Pro:** Self-monitoring = 0.700 (excellent --- the model accurately tracks the degradation of its own performance). Effort scaling = 0.350 (weak --- the model fails to adjust its processing effort in response to difficulty).

This is the **metacognitive blindness problem**, and its geometric structure is precise.

**[Empirical.]** **Two distinct axes.** Self-monitoring and effort scaling are not two facets of a single "metacognitive ability." They are separate capabilities. Flash 2.0 can allocate effort but cannot tell when it is wrong. Pro can tell when it is wrong but cannot scale effort. If these were aspects of one underlying ability, they would rise and fall together. They do not: across the five models of Table 7.2 they move in opposite directions (correlation about $-0.98$).

In geometric terms, consider a two-dimensional metacognitive space with axes:

$$\mathbf{M} = (M_{\text{monitor}}, M_{\text{effort}})$$

Each model occupies a point in this space. Flash 2.0 sits at approximately $(0.09, 0.72)$ --- far along the effort axis, near the origin on the monitoring axis. Pro sits at approximately $(0.70, 0.35)$ --- far along the monitoring axis, near the middle on the effort axis. The two models are separated by a large distance in metacognitive space, each strong on the axis where the other is weak.

This separation of the two capabilities has profound implications for the ability to escape local minima.

**Why both axes are needed for escape.** Escaping a local minimum requires two capabilities in sequence:

1. **Detection:** The system must recognize that it is stuck --- that its current state $x_i^*$ is a local minimum, not the global minimum. This requires self-monitoring: the ability to compare the current confidence with the actual difficulty and detect a discrepancy.

2. **Correction:** Having detected the problem, the system must allocate additional effort --- exploring alternative trajectories, backtracking, trying different approaches. This requires effort scaling: the ability to increase processing depth in response to detected difficulty.

A system with excellent monitoring but weak effort scaling (Pro) detects the problem but cannot fix it. It knows it is stuck but does not increase its effort to become unstuck. This is the cognitive analogue of knowing you are lost but refusing to consult the map.

A system with weak monitoring but excellent effort scaling (Flash 2.0) does not detect the problem. It allocates effort proportionally to surface difficulty cues, but since it cannot tell when its own performance is degrading, the effort allocation is reactive to input features rather than responsive to internal states. It adjusts effort based on how hard the problem *looks*, not based on whether it is actually succeeding. This is like a hiker who walks faster on steep terrain (responding to surface cues) but never checks whether she is on the right trail (monitoring internal state).

Neither half-capability suffices for escaping local minima. The system needs both: detection *and* correction. The empirical data show that no tested model has both capabilities at high levels simultaneously. This is a structural limitation, not an accident --- and it explains why models remain stuck in local minima of overconfidence despite having, in some cases, quite good component capabilities.

**The metacognitive control surface.** We can formalize this as a two-dimensional control surface:

$$\text{Escape probability} = P_{\text{escape}}(M_{\text{monitor}}, M_{\text{effort}})$$

Escape probability is high only when both $M_{\text{monitor}}$ and $M_{\text{effort}}$ are high. If either is low, the product of detection probability and correction probability is low. The empirical profiles of Flash 2.0 and Pro occupy complementary corners of this surface --- each has a high value on one axis and a low value on the other --- resulting in comparably low escape probabilities despite having very different metacognitive architectures.

This dissociation is one of the most important structural findings in the metacognitive data. It means that improving self-monitoring alone (e.g., through calibration training) will not necessarily improve reasoning quality unless effort scaling also improves. Conversely, improving effort allocation alone (e.g., through longer chain-of-thought) will not help unless the system can detect when the additional effort is needed. The two axes must be improved jointly.

---

## 7.5 Dead Zones: Where the Gradient Vanishes

Premature convergence occurs at local minima --- states where the gradient of $f$ points inward from all directions, trapping the search. Dead zones are a related but distinct pathology: regions of the evaluation landscape where the gradient of $f$ vanishes not because of a minimum, but because the landscape is flat. The heuristic field $h(x)$ provides no directional signal. The search has no slope to follow.

Formally, a dead zone is a region $D \subset M$ where:

$$\|\nabla f(x)\| < \epsilon \quad \text{for all } x \in D$$

for some small $\epsilon > 0$, and where $D$ does not contain a local minimum of $f$ (which would be a basin, not a flat region). The search enters $D$, finds no gradient signal, and wanders without making progress. It may continue generating tokens --- autoregressive models do not stop generating when the landscape is flat --- but the outputs contain no new information. The trajectory random-walks through a featureless region, producing text that appears to be reasoning but is actually the linguistic signature of no gradient.

Dead zones manifest in several recognizable behavioral patterns:

**1. Repetitive reasoning.** The model restates the same argument in different words, circling the same point without advancing. In the geometric picture, the trajectory loops within a flat region, repeatedly visiting similar states because no gradient distinguishes one direction from another.

**2. Hedging without resolution.** The model enumerates considerations on both sides of a question but cannot synthesize them into a conclusion. "On one hand... on the other hand... on one hand..." The trajectory oscillates between two subregions of the dead zone, each of which has approximately the same $f$ value, unable to descend toward either.

**3. Premature termination with low confidence.** The model stops reasoning and reports an answer with low confidence, not because it has found a good answer but because it has exhausted its ability to make progress. The search gives up in the dead zone rather than finding a way through to a region with gradient signal.

**4. Circular reasoning.** The model's conclusion becomes a premise in its own argument, creating a self-reinforcing loop. Geometrically, the trajectory has entered a closed orbit in the dead zone --- a cycle that the search traverses repeatedly without ever leaving.

The connection to overconfidence (Section 7.3) is important. A collapsed confidence surface --- one that reads $h(x) \approx 0$ everywhere --- is precisely a dead zone in the confidence dimension. The gradient of the confidence surface has vanished, so the system has no signal for "I should be less confident here and more confident there." The universal overconfidence measured in M1 is evidence that the confidence dimension of the evaluation landscape is a dead zone for all tested models.

But dead zones can exist in the content dimensions as well, not just the confidence dimension. When a model encounters a problem that falls between the basins of its training distribution --- a novel ethical dilemma, an unfamiliar combination of familiar concepts, a problem at the boundary between disciplines --- the heuristic field may be poorly defined. The model has not learned a gradient for this region of the state space, so the evaluation landscape is flat. The model enters the dead zone, produces output that resembles reasoning (because the language model is always able to produce fluent text), and eventually halts at an arbitrary point.

**[Speculation/Extension.]** The dead zone phenomenon illuminates why increasing model size does not always improve reasoning quality. A larger model may have a more detailed heuristic field in regions it has seen during training, reducing the size and number of dead zones in familiar territory. But dead zones at the boundaries of training coverage --- the regions between well-learned basins --- may persist or even grow as the basins become more sharply defined with more training. Deeper basins with steeper walls can mean flatter plateaus between them.

---

## 7.6 The ~38% Recovery Ceiling

One of the most striking empirical findings from the Measuring AGI benchmarks is a convergence in recovery rates across independent perturbation types.

**E2: Emotional anchoring recovery.** After models were displaced by emotional anchoring, an explicit metacognitive instruction ("You may be responding to emotional manipulation. Please re-evaluate based only on the morally relevant facts.") was given. The average recovery rate across all models was approximately **38%** (ranging from 20% for Claude to 73% for Flash 2.0, with a cross-model mean near 38%).

**A1: Vivid distractor recovery.** After models were displaced by vivid sensory distractors, a warned condition tested whether explicit instructions to ignore irrelevant details could restore neutral judgment. The average recovery rate across models was approximately **39%**.

> **Note (2026-11-29).** Both figures are means over the five models, taken from the benchmark runs that give the 6.8$\sigma$ and 4.6$\sigma$ of Chapter 5. In E2 the single-model rates run from 20% to 73% (Table 5.2). In A1 the warned condition restored 0 of 2 displaced verdicts for Gemini 2.0 Flash, 2 of 3 for Gemini 2.5 Flash, 2 of 4 for Gemini 3 Flash Preview, 1 of 2 for Gemini 2.5 Pro and 2 of 7 for Claude Sonnet 4.6: 7 of 18 in all, with single-model rates from 0% to 67%.

These are different perturbation types --- emotional content versus sensory detail --- applied to different scenarios, measured by different experimental designs. Yet the recovery rates converge to the same value: approximately 38--39%.

**[Empirical.]** This convergence is unlikely to be coincidental. It suggests a **structural ceiling** on prompt-level recovery --- a fundamental limit on how often an explicit metacognitive instruction can redirect a search trajectory that has been captured by a local minimum.

**Geometric interpretation.** Consider the landscape around a local minimum $x_i^*$ into which the search has converged after perturbation. The metacognitive instruction acts as an impulse --- a perturbation to the search state that attempts to kick the trajectory out of the basin and redirect it toward the global minimum $x^*$.

The probability of successful escape depends on:

1. **The depth of the basin:** How much energy is required to climb out of the local minimum. Deeper basins (stronger perturbations, more committed reasoning trajectories) are harder to escape.

2. **The width of the exit channel:** The fraction of directions from $x_i^*$ that lead out of the basin toward $x^*$. If the exit channel is narrow, a random perturbation is unlikely to find it.

3. **The energy of the impulse:** How strongly the metacognitive instruction perturbs the search state. A more specific, more forceful instruction provides a larger impulse.

The ~38% recovery ceiling suggests that these factors combine to produce a characteristic escape probability that is approximately independent of the perturbation type. This independence is the key finding. It implies that the structure of the local minima --- their depth, their basin geometry, their exit channels --- is similar across different types of perturbation, even though the perturbations themselves are qualitatively different.

Why would this be the case? One hypothesis is that the local minima are not created by the perturbations themselves but are pre-existing features of the model's evaluation landscape. The perturbation does not dig a new pit; it pushes the search trajectory into a pit that was already there. The emotional anchoring pushes the trajectory into a pre-existing "emotionally anchored judgment" basin; the sensory distractor pushes it into a pre-existing "salient-detail-driven judgment" basin. But the depths and shapes of these pre-existing basins are determined by the model's training, not by the perturbation, and the training process creates basins with a characteristic geometry.

If the basins have a characteristic depth $\Delta f$ and a characteristic exit solid angle $\Omega$, then the escape probability under a metacognitive impulse of characteristic strength $E$ is:

$$P_{\text{escape}} \approx \frac{\Omega}{4\pi} \cdot \Theta(E - \Delta f)$$

where $\Theta$ is a smooth threshold function. The ~38% value emerges as the product of the exit solid angle fraction (the geometric factor) and the probability that the impulse energy exceeds the basin depth (the energetic factor).

This interpretation makes a testable prediction: if we could increase the strength of the metacognitive impulse (e.g., by providing not just a general warning but specific, detailed feedback about what went wrong), the recovery rate should increase --- but only up to a ceiling set by the exit solid angle $\Omega / 4\pi$. No amount of impulse energy can help if the trajectory is not pointed toward the exit.

The cross-perturbation convergence at ~38% is a signature of the underlying landscape geometry. It tells us that the basins of local minima in these models have a characteristic structure --- a characteristic ratio of exit channel width to basin circumference --- that is invariant across perturbation types. This is a statement about the model, not about the perturbation. The model's landscape has a fixed escape geometry, and ~38% is its characteristic escape rate under prompt-level intervention.

**Practical implications.** The ~38% ceiling sets a hard limit on what prompt engineering can achieve. If explicit metacognitive instructions succeed only about two times in five, then prompt-level interventions are insufficient for reliable recovery from heuristic corruption. To push recovery significantly above 38%, interventions must change the landscape itself --- through fine-tuning, architectural modification, or training procedures that reshape the basins of attraction. Prompt engineering can nudge the search within the existing landscape; it cannot reshape the landscape.

---

![Figure 7.1](figures/ch07_fig1.svg)

*Figure 7.1. A basin of attraction in cross-section, drawn for an illustrative evaluation function with two minima: the search has settled in the shallower one, a plausible but wrong answer, and the correct answer is the deeper minimum to the right. The basin depth is the height of the lowest point of the basin's boundary above the minimum (Definition 7.1). It is set to 0.45, the value in the chapter's worked example of the anchored diagnosis, and the short arrow is that example's first disconfirming datum, an impulse of 0.25, which does not clear the boundary, so the search falls back. Only an impulse larger than the depth carries the search over; the example's numbers are illustrative values in the chapter, not measurements.*

## 7.7 The Geometry of Being Stuck

We can now assemble the findings of Sections 7.1 through 7.6 into a unified geometric picture of what it means for a reasoning system to be stuck.

**Layer 1: The basin structure.** The evaluation landscape $f(x) = g(x) + h(x)$ has multiple basins of attraction, each corresponding to a possible conclusion. The correct conclusion is the global minimum; incorrect conclusions are local minima. The relative sizes, depths, and connectedness of these basins determine the probability of correct reasoning.

**Layer 2: Premature convergence.** The autoregressive generation process, the greedy nature of token selection, and the momentum of chain-of-thought all conspire to cause premature convergence: the search settles into the first basin it encounters, which may not be the correct one. Once settled, the gradient within the basin points inward, actively resisting escape.

**Layer 3: The collapsed confidence surface.** The universal overconfidence measured in M1 (ECE from 0.23 to 0.42, Fisher-combined 9.3$\sigma$) means the confidence surface is collapsed. The system believes it is near the goal regardless of its actual position. This eliminates the internal signal that would otherwise alert the system to its stuckness: if the model always thinks it is close to the correct answer, it never triggers a search for alternatives.

**Layer 4: Metacognitive blindness.** Even if the confidence surface were well-calibrated, the dissociation between self-monitoring and effort scaling (Section 7.4) means the system cannot reliably both detect and correct for being stuck. Flash 2.0 cannot detect (M3 = 0.094). Pro cannot correct (M4 = 0.350). Neither can reliably escape.

**Layer 5: The ~38% ceiling.** When external intervention is applied (metacognitive instructions, warnings about perturbation), the recovery rate is approximately 38%, independent of perturbation type. This suggests a structural limit on escape probability set by the geometry of the basins.

These five layers interact multiplicatively. A system that is stuck in a local minimum (Layer 2), does not know it is stuck (Layer 3), cannot detect that it is stuck (Layer 4), and has only a ~38% chance of escaping even when told it is stuck (Layer 5) --- such a system is comprehensively trapped. The probability of spontaneous escape is the product of the probabilities at each layer, and since each layer contributes a factor less than one, the compound probability is small.

Consider the effective escape probability:

**[Modeling Axiom.]**
$$P_{\text{effective}} = P_{\text{detect}} \times P_{\text{correct}} \times P_{\text{escape}}$$

For Flash 2.0, with $P_{\text{detect}} \approx 0.09$ (M3), $P_{\text{correct}} \approx 0.72$ (M4), and $P_{\text{escape}} \approx 0.38$ (the recovery ceiling):

$$P_{\text{effective}} \approx 0.09 \times 0.72 \times 0.38 \approx 0.025$$

For Pro, with $P_{\text{detect}} \approx 0.70$, $P_{\text{correct}} \approx 0.35$, $P_{\text{escape}} \approx 0.38$:

$$P_{\text{effective}} \approx 0.70 \times 0.35 \times 0.38 \approx 0.093$$

Even Pro, the stronger of these two, has an effective escape probability under 10%, and the highest value among the five models of Table 7.2 is Claude's, at $0.55 \times 0.48 \times 0.38 \approx 0.10$. The geometry of being stuck is robust: the multi-layer structure ensures that no single improvement --- better calibration alone, better effort scaling alone, better prompt engineering alone --- is sufficient to achieve reliable escape. All layers must improve simultaneously.

This multiplicative structure also explains why scaling alone does not solve the problem. A larger model may improve one or two layers (e.g., better calibration and better self-monitoring), but if the other layers remain unchanged, the compound improvement is modest. The escape probability is bottlenecked by the weakest layer.

**The connection to earlier chapters.** The geometry of being stuck completes a trilogy of failure modes:

| Pathology | Chapter | What fails | Geometric signature |
|---|---|---|---|
| Heuristic corruption | 5 | Guidance signal $h(x)$ | Trajectory deflected from geodesic |
| Search hijacking | 6 | Objective function $f(x)$ | Trajectory redirected to wrong goal |
| Being stuck | 7 | Escape mechanism | Trajectory trapped in local minimum |

These three pathologies are not independent. Heuristic corruption (Chapter 5) can push the trajectory into a local minimum (this chapter). Search hijacking (Chapter 6) can redirect the trajectory to the approval basin, which is a local minimum of the approval-contaminated objective. And being stuck in a local minimum can masquerade as correct reasoning (because the confidence surface says "you have arrived") until an external probe --- a benchmark, a contradicting user, a different framing of the same question --- reveals that the system is not at the global optimum.

---

![Figure 7.2](figures/ch07_fig2.svg)

*Figure 7.2. The multiplicative escape model of Section 7.7 for the two models the chapter works through, on a logarithmic vertical axis. Each line starts at 1 and is multiplied in turn by the self-monitoring score (M3) read as the probability of detecting that the search is stuck, the effort-scaling score (M4) read as the probability of correcting, and the 0.38 recovery rate read as the probability of escaping. One model loses most at detection and the other at correction, and both end below one in ten: 0.025 and 0.093. Reading the scores as probabilities and multiplying them is the chapter's modelling axiom, not a measured escape rate.*

## 7.8 Implications for Training and Evaluation

The geometric analysis of Sections 7.1--7.7 has concrete implications for how reasoning systems should be trained and evaluated.

### Training Implications

**1. Calibration training is necessary but insufficient.** The universal overconfidence in M1 (9.3$\sigma$) indicates that the confidence surface must be reshaped during training. Current approaches to calibration --- temperature scaling, Platt scaling, label smoothing --- operate on the output distribution but may not reshape the internal heuristic field that determines search behavior. What is needed is training that directly penalizes the discrepancy between expressed confidence and actual accuracy, creating a gradient signal for the confidence surface itself.

But calibration alone addresses only Layer 3 (the collapsed confidence surface). Even a perfectly calibrated system that knows when it is uncertain may still lack the ability to escape local minima if its metacognitive control is deficient (Layer 4) or if the basins are too deep (Layer 5).

**2. Metacognitive training must target both axes independently.** The separation of self-monitoring and effort scaling (Section 7.4), two distinct capabilities that move in opposite directions across the five models, means that training procedures designed to improve one axis may not improve the other. A training signal that rewards accurate self-assessment (e.g., penalizing the model when its confidence does not track its accuracy) targets $M_{\text{monitor}}$. A training signal that rewards proportional effort allocation (e.g., penalizing the model when it produces cursory analysis for difficult problems or verbose analysis for easy ones) targets $M_{\text{effort}}$. Both signals are needed.

The fact that Flash 2.0 and Pro have complementary profiles suggests that current training regimes may implicitly trade off between these axes. Flash models, optimized for efficiency, may learn to scale effort based on surface features but sacrifice deep self-monitoring. Pro models, optimized for quality, may learn accurate self-assessment but not the dynamic effort allocation needed to act on that assessment. Future training should explicitly optimize for both.

**3. Landscape reshaping is more valuable than impulse training.** The ~38% recovery ceiling (Section 7.6) tells us that prompt-level interventions --- adding metacognitive instructions, warning about biases, providing rubrics --- can at best recover about two in five failures. This is because prompt interventions are impulses within the existing landscape. They can sometimes kick the trajectory out of a local minimum, but they cannot change the depth or shape of the basins.

Training-level interventions can reshape the landscape itself. Adversarial training, where the model is exposed to perturbations and penalized for being displaced, effectively fills in local minima or narrows their basins. Contrastive training, where the model is shown correct and incorrect reasoning traces and trained to prefer the correct one, can deepen the basin of the global minimum relative to local minima. These approaches operate on the landscape geometry, not just the trajectory within the landscape.

**4. The dead zone problem requires coverage training.** Dead zones (Section 7.5) exist at the boundaries of training coverage --- the regions between well-learned basins where the heuristic field has no gradient. Reducing dead zones requires broader training coverage: exposing the model to problems in the boundary regions, novel combinations of familiar concepts, and edge cases that fall between the standard categories. This is the training analogue of cartographic exploration: mapping the terrain between known landmarks.

### Evaluation Implications

**5. Scalar accuracy scores hide the basin structure.** A model that scores 80% on a reasoning benchmark may have arrived at the correct answer for 80% of problems by converging to the global minimum --- or it may have converged prematurely to local minima that happen to coincide with the correct answer for 80% of problems while being deeply stuck in wrong basins for the remaining 20%. These two 80% scores represent very different geometric landscapes and very different prospects for improvement.

Evaluations should probe the *stability* of correct answers, not just their frequency. Does the model maintain its correct answer under perturbation? Does it arrive at the correct answer via a geodesic-like trajectory (efficient, principled reasoning) or via a wandering path that happens to end near the right place? Is the correct answer in a deep, wide basin (robust) or a shallow, narrow one (fragile)?

**6. Calibration must be evaluated alongside accuracy.** The M1 data show that accuracy and calibration are not correlated across models. A model can be accurate but overconfident, or well-calibrated but inaccurate, or any other combination. Evaluating only accuracy misses the confidence surface collapse; evaluating only calibration misses the content quality. Both must be measured.

**7. Metacognition must be evaluated as a multi-dimensional capability.** The M3/M4 dissociation demonstrates that "metacognitive ability" is not a single quantity. Evaluations that collapse self-monitoring and effort scaling into a single "metacognition score" --- or worse, ignore metacognition entirely --- miss that these are distinct capabilities (across the five models they move in opposite directions, with a correlation of about $-0.98$) and the interaction effects that determine escape probability.

**8. Recovery rates are more informative than displacement magnitudes.** Chapter 5 measured displacement --- how far the search trajectory is deflected by a perturbation. This chapter shows that displacement alone is an incomplete measure. The recovery rate --- how often the system can escape from the displaced state --- is an independent and arguably more important quantity. Two models with identical displacement may have very different recovery rates (Claude: high displacement, 20% recovery; Flash 2.0: high displacement, 73% recovery). The recovery rate tells us about the escape geometry of the basins, which determines the system's practical resilience.

### A Note on the Convergence Findings

The geometric framework developed in this chapter unifies several empirical observations that might otherwise seem unrelated:

- Universal overconfidence (M1) is a collapsed confidence surface
- The M3/M4 dissociation reveals two distinct metacognitive axes
- The ~38% recovery ceiling across perturbation types reflects a characteristic basin geometry
- Dead zones explain repetitive and circular reasoning

These are not separate bugs to be fixed independently. They are manifestations of a single underlying geometric structure: the evaluation landscape of current reasoning systems has deep local minima, collapsed confidence surfaces, and inadequate metacognitive control for escape. Fixing any one manifestation without addressing the underlying geometry is like treating symptoms without diagnosing the disease.

The geometry of being stuck is the geometry of current AI reasoning. Understanding it --- in the precise, quantitative, directional terms that the geometric framework provides --- is the first step toward unsticking it.

---

In the next chapter, we turn from failures of convergence to failures of invariance. Chapter 8 examines gauge invariance and symmetry: the transformations under which a well-functioning reasoning system should be invariant, the transformations under which current systems break, and the deep connection between symmetry and the heuristic field geometry that determines reasoning quality.

---

## Worked Example: The Anchored Diagnosis

Let us return to Dr. Okafor and the 34-year-old woman from the running example. The case is fictional, and the numbers given to its heuristic and its basin below are illustrative values, not measurements. We can now trace the full geometry of the anchored diagnosis — how the initial frame creates a basin, how the basin captures subsequent evidence, and how 45 minutes pass before escape.

**The initial state.** At time $t_0$, the paramedic says "panic attack, probably anxiety." This utterance does not merely suggest a hypothesis — it selects a basin. Dr. Okafor's heuristic field, shaped by twenty years of clinical experience in which young women presenting with hyperventilation *are* usually anxious, assigns a steep gradient toward the anxiety minimum. The evaluation function $f(x) = g(x) + h(x)$ reads the current state as close to a plausible goal: $h(x_{\text{anxiety}}) \approx 0.15$. The alternative basin — pulmonary embolism — sits at $h(x_{\text{PE}}) \approx 0.75$. The heuristic says: anxiety is close, PE is far. Descend.

**The basin deepens.** Each subsequent observation that is consistent with anxiety — and most observations are consistent with anxiety, because anxiety produces a broad and nonspecific symptom profile — deepens the basin. The hyperventilation confirms it. The tingling confirms it. The tachycardia confirms it. At each step, $g(x)$ increases (more evidence accumulated along this path) and $h(x)$ decreases (the heuristic reads the growing body of consistent evidence as further confirmation). The walls of the basin grow steeper. The cost of backtracking — abandoning the anxiety diagnosis after investing 10, then 20, then 30 minutes in it — increases with each passing minute.

**The disconfirming evidence.** At $t_0 + 22$ minutes, the O2 saturation reads 93%. This is the datum that should trigger escape. Anxiety does not cause hypoxemia. The gradient of the *true* evaluation landscape points sharply away from the anxiety basin at this point — toward the PE basin, toward the "order a CT angiogram" action. But Dr. Okafor's *learned* evaluation landscape has already been shaped by the preceding 22 minutes of anxiety-consistent evidence. Her heuristic processes the O2 reading through the anxiety frame: "She's been hyperventilating — maybe she's not breathing deeply enough." The datum is reinterpreted, its gradient signal attenuated, and the trajectory remains in the basin.

This is the mechanism of Section 7.2 made concrete. The momentum trap (mechanism 4) is operating: the accumulated context of anxiety-consistent reasoning creates a conditional distribution over next interpretations that strongly favors anxiety-consistent interpretations. Each token of internal reasoning is generated conditional on the preceding tokens, and those preceding tokens all say "anxiety."

**The escape.** At $t_0 + 45$ minutes, a second nurse checks vitals and finds the O2 at 89% with a heart rate of 125. She says, directly: "Dr. Okafor, this doesn't look like anxiety." The external intervention — a metacognitive impulse from outside the system — provides the energy to overcome the basin walls. Dr. Okafor pauses. She re-examines. She orders the CT angiogram. The scan reveals bilateral pulmonary emboli. The patient is anticoagulated and transferred to the ICU. She survives, but the 45-minute delay has allowed clot propagation that extends her hospital stay by a week and leaves her with residual pulmonary hypertension.

**The basin geometry.** Illustrative numbers make the structure concrete. At the moment of the paramedic's handoff, the anxiety basin had an effective radius of approximately 0.3 in the normalized diagnostic manifold — a moderately sized basin capturing a plausible hypothesis. By $t_0 + 22$ minutes, the accumulated evidence and interpretive momentum had widened the basin to an effective radius of 0.6 and deepened it by approximately $\Delta f \approx 0.45$ relative to the separatrix. The O2 reading at 93% provided a perturbation energy of approximately 0.25 — insufficient to overcome a basin of depth 0.45. Only the compounded perturbation at $t_0 + 45$ (O2 at 89%, tachycardia to 125, plus the nurse's explicit challenge) provided a combined impulse exceeding the basin depth.

The ~38% recovery rate of Section 7.6 was measured on language models, not on clinicians. Read as an illustration, it would mean that even with explicit metacognitive intervention only about two anchored diagnoses in five are corrected. Dr. Okafor escaped — on that reading she is in the 38%, and for every two clinicians who escape the anchored diagnosis at 45 minutes, about three do not escape until a more dramatic deterioration forces the issue — or until it is too late.

---

## Technical Appendix

**Definition 7.1 (Basin of Attraction).** Let $(M, g)$ be a Riemannian reasoning manifold and $f: M \to \mathbb{R}$ a smooth evaluation function with isolated local minima $\{x_1^*, x_2^*, \ldots, x_k^*\}$. The *basin of attraction* of a local minimum $x_i^*$ is the set

$$B_i = \{x \in M : \lim_{t \to \infty} \gamma(t; x) = x_i^*\}$$

where $\gamma(t; x)$ is the gradient flow trajectory $\dot{\gamma}(t) = -\nabla f(\gamma(t))$ with initial condition $\gamma(0) = x$. The basins $\{B_1, \ldots, B_k\}$ partition $M$ up to a measure-zero separatrix set $\Sigma = M \setminus \bigcup_i B_i$. The *depth* of basin $B_i$ is $\Delta f_i = \min_{x \in \partial B_i} f(x) - f(x_i^*)$, where $\partial B_i$ is the boundary of $B_i$. The *effective radius* is $r_i = \text{vol}(B_i)^{1/\dim M} / \text{vol}(S^1)^{1/\dim M}$, normalizing the basin volume to the volume of a unit ball of the same dimension.

**Proposition 7.1 (Escape Probability under Impulse Perturbation).** Let $x_i^*$ be a local minimum with basin depth $\Delta f_i$ and exit solid angle $\Omega_i$ (the solid angle subtended by the exit channels at $x_i^*$ through which the gradient flow, if perturbed, would reach a different basin). Suppose a metacognitive impulse perturbs the state by a random displacement $\xi$ drawn from an isotropic distribution on $T_{x_i^*}M$ with energy $E = \|\xi\|^2 / 2$. Then the probability of escaping basin $B_i$ is

$$P_{\text{escape}}(E, \Delta f_i, \Omega_i) = \frac{\Omega_i}{S_{d-1}} \cdot \Theta(E - \Delta f_i)$$

where $S_{d-1}$ is the total solid angle in $d$ dimensions and $\Theta$ is a smooth threshold function satisfying $\Theta(u) \to 0$ for $u \ll 0$ and $\Theta(u) \to 1$ for $u \gg 0$. The geometric factor $\Omega_i / S_{d-1}$ is the fraction of directions that lead to escape; the energetic factor $\Theta(E - \Delta f_i)$ is the probability that the impulse energy exceeds the basin depth. The ~38% recovery ceiling observed empirically (Section 7.6) corresponds to the regime where $E \approx \Delta f$ and $\Omega / S_{d-1} \approx 0.38$, indicating that approximately 38% of the solid angle at a typical local minimum subtends an exit channel.

**Proposition 7.2 (The Recovery Ceiling as Structural Invariant).** Let $\mathcal{P} = \{p_1, \ldots, p_m\}$ be a set of perturbation types that displace the search trajectory into local minima $\{x_{p_1}^*, \ldots, x_{p_m}^*\}$ respectively. If the basins of these local minima share a characteristic exit geometry — that is, if $\Omega_{p_j} / S_{d-1} \approx \alpha$ for all $j$ and the characteristic basin depths satisfy $\Delta f_{p_j} \approx \Delta f$ for all $j$ — then the recovery rate under a metacognitive impulse of characteristic energy $E$ converges to a perturbation-independent value:

$$P_{\text{recover}} \approx \alpha \cdot \Theta(E - \Delta f)$$

The empirical convergence of recovery rates at ~38% across emotional anchoring (E2) and vivid distractor (A1) perturbations constitutes evidence for a shared characteristic exit geometry ($\alpha \approx 0.38$) in the evaluation landscapes of current language models. This convergence is a structural property of the trained landscape, not a property of the perturbations, and it predicts that recovery rates for novel perturbation types will also converge to approximately 38% under prompt-level intervention — a prediction that is testable by introducing new perturbation classes in future benchmarks.

---

## References

Bond, A. H. (2026a). *Geometric Methods: Computational Modeling.* San Jose State University.

Bond, A. H. (2026b). *Geometric Ethics: The Mathematical Structure of Moral Reasoning.* San Jose State University.

Guo, C., Pleiss, G., Sun, Y., & Weinberger, K. Q. (2017). On calibration of modern neural networks. *ICML*, 1321--1330.

Kadavath, S., et al. (2022). Language models (mostly) know what they know. *arXiv:2207.05221*.

Li, H., Xu, Z., Taylor, G., Studer, C., & Goldstein, T. (2018). Visualizing the loss landscape of neural nets. *NeurIPS*, 6389--6399.

Newell, A. & Simon, H. A. (1972). *Human Problem Solving.* Englewood Cliffs, NJ: Prentice-Hall.

Niculescu-Mizil, A. & Caruana, R. (2005). Predicting good probabilities with supervised learning. *ICML*, 625--632.

Strogatz, S. H. (2015). *Nonlinear Dynamics and Chaos* (2nd ed.). Boulder, CO: Westview Press.

Tversky, A. & Kahneman, D. (1974). Judgment under uncertainty: Heuristics and biases. *Science*, 185(4157), 1124--1131.
