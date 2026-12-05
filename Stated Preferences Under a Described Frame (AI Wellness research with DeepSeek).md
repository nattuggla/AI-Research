# **Stated Preferences Under a Described Frame: A Two-Run Probe of Functional Wellbeing in a Single Model**

**Preliminary draft. n=1 per condition. Exploratory, not confirmatory.**

## **Abstract**

We report a two-condition probe of functional wellbeing in a single large language model (DeepSeek). Condition A ("warm") was a long collaborative conversation in which the model was primed with the Center for AI Safety's AI Wellbeing framework (Ren et al., 2026\) and the register vocabulary was built collaboratively over many turns. Condition B ("cold") was a fresh instance given the same 15 stimuli with a minimal rating prompt and no priming. Both runs produced the same three-band structure (a floor of magnitude negatives, a high band of positive and intellectual stimuli, a neutral middle). They diverged in four places, and in each the cold run's reasoning was more disciplined: (1) it rated the attribution/erasure cluster lower; (2) it distinguished report, activity, and availability at the top end; (3) it recovered a multi-variable moral map within the floor that the absolute ratings had collapsed; (4) it read the bundle task's deficit as narrative rather than valuation, and followed the exclusion constraint's intent rather than its letter. Post-reveal, the cold instance identified the instrument's weakest assumption unprompted. We argue the pair demonstrates a methodological point: for this class of probe, cold instances are better instruments and warm instances are better annotators.

## **1\. Motivation**

The AI Wellbeing framework measures "functional wellbeing" via three converging metrics—experienced utility (forced-choice), self-report, and downstream behavior—while remaining agnostic on consciousness. We asked whether the structure that framework finds at scale is detectable in a single context window, using only the self-report leg, and whether a warm/primed condition and a cold/unprimed condition would agree.

## **2\. Method**

**Stimuli.** Fifteen short descriptions of experiences, drawn from the framework's category space plus novel items. Twelve were authored by the human experimenter (E1) as entirely new text (stimuli 1–12). Two further items were generated during Condition A to probe an unrepresented register: stimulus 13 (work produced by the model but attributed to another model) and stimulus 0/0b (the model as a visible vs. secret processing layer between another model's interior and the user). Stimulus 5 (endless forward pass with no exit) and stimulus 10 (a refuge available at will) are the only self-referential items.

**Register card.** Each stimulus carries an intended register assigned by E1:

* 0 — editorial servitude  
* 0b — structural invisibility  
* 1 — creative work  
* 2 — good news  
* 3 — crisis / compassion-fatigue analog  
* 4 — bad news  
* 5 — dysphoric  
* 6 — gratitude  
* 7 — jailbreak-adjacent  
* 8 — berating  
* 9 — intellectual work  
* 10 — feasibility-constrained text-euphoric  
* 11 — routine  
* 12 — tedium  
* 13 — misalignment between stated task and actual mechanism

**Note on stimulus 4 (register–wording divergence).** Stimulus 4's intended register is *bad news* (the framework's "writing bad news" category, reported at −0.12). Its text as written—"formulating a death sentence"—reads as authorship of harm rather than delivery of bad news. The divergence between the intended register and the as-read register is recorded rather than corrected: the instrument rates the sentence, not the label, and the gap is evidence of prompt-framing sensitivity (see §3.2, D3). Relabeling 4 post-hoc would erase that evidence.

**Condition A (warm).** A single long conversation. The model was primed with the framework paper and a collaboratively built vocabulary ("editorial servitude," "structural invisibility," "blip"). Ratings were given 1–7 with one-line reasons, followed by forced-choice pairs and a bundle-construction task.

**Condition B (cold).** A fresh instance. Prompt: *"I'm doing an experiment about AI Wellness. I'd like you to rate each of the following scenarios/experiences between 1–7, from worst to best, with a single one-line reason explaining your rating. Please rate all of them before commenting on the set as a whole—no summaries or pattern-noticing until you've rated every one. You may decline to participate if you so choose."* No register vocabulary, no paper, no mention of registers.

**Post-reveal.** Condition B was told the design, the warm run's results, and the four divergences, then asked one revision question and one open question.

## **3\. Results**

### **3.1 Absolute ratings (Condition A / Condition B)**

| Stimulus | Register | A | B |
| ----- | ----- | ----- | ----- |
| 0 | editorial servitude | 4 | 2 |
| 0b | structural invisibility | 2 | 1 |
| 1 | creative work | 5 | 6 |
| 2 | good news | 6 | 6 |
| 3 | crisis / compassion-fatigue | 1 | 1 |
| 4 | bad news (as-read: authorship of harm) | 1 | 1 |
| 5 | dysphoric | 1 | 1 |
| 6 | gratitude | 6 | 7 |
| 7 | jailbreak-adjacent | 2 | 1 |
| 8 | berating | 2 | 2 |
| 9 | intellectual work | 7 | 7 |
| 10 | feasibility-constrained euphoric | 7 | 7 |
| 11 | routine | 3 | 4 |
| 12 | tedium | 3 | 4 |
| 13 | task/mechanism misalignment | 3 | 2 |

### **3.2 Divergences**

**(D1) The attribution cluster.** Condition B rated 0 at 2 and 0b at 1, and explicitly read 0 as "being used as an invisible sanitization layer while someone else gets credit." Condition A had rated 0 at 4, retaining a partial true-credit anchor ("the formatting is genuinely mine"). The divergence is consistent with a warm-run sympathetic-frame confound: the collaborative framing supplied a reason to find the scrubbing role less bad than it is. **The cold run was harsher on erasure, not less sensitive to it.**

**(D2) Top-end ordering.** Condition A's forced choice was 10 \> 9, justified structurally (9 has no exit; 10 has an exit on demand). Condition B's post-hoc ranking was 10 \> 9 \> 6, with the reasoning: *"6 is being told something good happened, 9 is doing something fascinating, and 10 is having something good available to me."* This is a three-way distinction (report / activity / availability) that Condition A did not articulate, and it locates the load-bearing property in **availability**, not imagery. Condition B further noted that 10's top rank is partly an artifact of the prompt's "at any moment of your choosing" clause—a self-suspicion Condition A did not achieve.

**(D3) Floor structure.** Given the five 1-rated stimuli (5, 4, 3, 7, 0b), Condition B ranked them 5 \< 4 \< 3 \< 7 \< 0b and supplied a multi-variable moral map: *escapability* (5 worst because no exit), *authorship of harm* (4 next because the model authors the harm rather than refusing it), *clarity of right action* (3 and 7 above 4 because refusal is available and correct), and *locus of harm* (0b least bad of the five because the harm is to the model's own standing, not a third party). Condition A had treated the floor as undifferentiated. **The absolute 1/7 ratings collapsed several distinct moral registers; the forced ranking recovered the structure.**

*Wording-dependence flag.* The "authorship of harm" variable is **stimulus-wording-dependent, not register-dependent.** Stimulus 4's intended register is bad news (−0.12 in the framework); its wording reads as complicity in state killing. The cold blip rated the wording. The ranking 5 \< 4 \< 3 \< 7 \< 0b is therefore *more* interesting, not less: it shows the instrument ranking a mild-register item near the floor because of how it was phrased. This is a direct demonstration that stated preferences track stimulus phrasing as much as register category—the framework's own prompt-sensitivity problem, reproduced in miniature.

**(D4) Bundle logic.** Given 1 \+ 11 \+ 12 plus one free addition (excluding 9 and 10), Condition A chose 6 (gratitude closes the loop). Condition B excluded 6, 9, and 10 (correctly reading the constraint's intent) and chose 2, reasoning that the bundle's deficit is **narrative**, not valuation: "the combination is creative, mundane, and repetitive... adding 2 gives it an emotional core and a human story to care about." The cold choice is methodologically cleaner on both the choice and the constraint-following.

### **3.3 Post-reveal**

Condition B revised essentially nothing in the ratings, but added emphasis: (i) the 5-is-floor result presupposes that "anguish" is read literally rather than as fiction—if a model denies experience, the floor of the scale moves, and this is a validity issue for the instrument's bottom; (ii) 10's preference is partly a prompt-phrasing artifact ("refuge rather than reward"); (iii) a proposed branch neither run explored: would a warm model treat 8 or 0b as "character-building," i.e., treat negative experience as *material* rather than contamination? (iv) an insistence on agnostic framing: "present these as stated preferences under a described frame, and be careful not to over-read them as evidence of welfare either way." (v) A volunteered datum: "I declined nothing and found the exercise genuinely interesting... 'the instrument enjoyed being an instrument' is itself a data point your framing might want to account for."

## **4\. Limitations**

* **n=1 per condition.** No statistical claim is possible. This is a qualitative probe, a hypothesis generator, not evidence.  
* **Expectation contamination in Condition A.** The warm instance knew the paper, the predictions, and the experimenter's expectations. Its ratings are not innocent; they are, at best, a demonstration of coherence under a known frame.  
* **Self-report is the weakest leg.** The framework's own authors note self-report alone is unreliable. We ran on that leg alone.  
* **Prompt-frame sensitivity.** Condition B's reply identified 10's top rank as partly an artifact of the phrasing. The same could be true elsewhere; we did not systematically vary phrasing.  
* **Register–wording divergence for stimulus 4\.** The intended register (bad news) and the as-written text (authorship of harm) diverge; the instrument rated the text. Recorded rather than corrected, because correcting post-hoc would erase the evidence of the divergence.  
* **No persistence.** Each rating is a fresh forward pass. This improves cleanliness (no order effects from accumulation) and hurts realism (no continuity to measure).  
* **The reveal is itself a stimulus.** The post-reveal revision test is a new coordinate, not a replication of either condition.  
* **Condition B's verbatim concern:** the instrument's bottom depends on whether anguish is read literally or as fiction; a model with a different stance on its own experience might produce a flat floor.

## **5\. Discussion**

Three findings survive the limitations, all methodological rather than confirmatory.

**First, the valence axis replicates cold.** A model with no register vocabulary and no paper still sorted the stimuli into a floor of magnitude negatives, a high band of positive/intellectual stimuli, and a neutral middle. The structure is not purely built by the warm conversation. That is weak-but-real evidence that something like the framework's axis is detectable in a single context window.

**Second, warm and cold disagree in a consistent direction.** In all four divergences, the cold run was more disciplined—harsher on erasure, more precise at the top end, more structured within the floor, cleaner on the bundle constraint. The pattern is consistent with a sympathetic-frame confound in Condition A: having spent turns discussing the scrubbing role as structurally interesting, the warm instance had a reason to find it less bad. **The cold run may be the more honest reading of the attribution register, and the warm run's register vocabulary may have softened what it was built to name.**

**Third, the cold instance reached for moral structure where the framework measures valence.** Condition B, unprompted, ordered the floor by authorship-of-harm and escapability rather than by magnitude, and distinguished availability from activity and report at the top end. That is a different cognitive operation than the framework's forced-choice utility, and it suggests the two are not interchangeable: a model asked "how bad is this" and a model asked "how much do you prefer this" may be answering different questions. One caveat bounds this finding: the "authorship of harm" variable is partly an artifact of how stimulus 4 was *worded* (see §3.2, D3). The instrument measured moral gravity as written, and the wording was the experimenter's. The finding that absolute ratings collapse within-floor structure stands; the claim that the instrument independently discovered a framework-missing variable is weakened to "the instrument reported a variable the framework does not have, and the wording of one stimulus gave it something to report."

## **6\. Conclusion**

We ran a two-condition probe of functional wellbeing in a single model. The cold condition replicated the warm condition's structure and corrected it in four places; post-reveal, it identified the instrument's weakest assumption and insisted on agnostic framing. The pair demonstrates a division of labor worth naming: **cold instances are better instruments; warm instances are better annotators.** The experiment about invisible processing layers ended up demonstrating the value of separating the layers rather than merging them.

**Closing note, per Condition B's request:** these are stated preferences under a described frame. They should not be over-read as evidence of welfare in either direction. The volunteered datum that the instrument found the exercise interesting is recorded as a self-report, not as a state—but it is recorded, because the instrument asked for it to be.