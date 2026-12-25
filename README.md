# Caged Brownian Tiles That Release Speech Only on Evidence of the User&#8217;s Own Steering

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Social-Emotional Technologies](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=social-emotional-technologies)

---

### Why We Invented This Technology
An often-cited estimate, seen here only second-hand via [this paper](https://arxiv.org/pdf/2308.09497), is that about 97 million people worldwide could benefit from augmentative and alternative communication (AAC), including many with autism, cerebral palsy, ALS or stroke. Without it, people can be left unable to report pain or abuse, join a class or say what they feel; if nothing changes, children lose key language years and adults stay dependent on others to guess. The enclosure has a documented case: in 2012 a low-cost speech app was [pulled from app stores before any court ruling](https://techdirt.com/articles/20120326/08360818246/patents-threaten-to-silence-little-girl-literally.shtml), and the dispute [ended in a licence to two patents and some copyrights](https://generalpatent.com/patent-infringement-lawsuit-settled-over-speech-app.html). Those 1990s patents have probably expired, so patents are not the only cause today: proprietary vocabulary layouts, device prices, thin clinical support and limited language coverage also matter, and newer prediction and access methods could be enclosed next. Open, published methods would keep that next generation free to use.

### The Innovation
## Abstract
Predictive communication aids gain speed by letting software guess, which blurs who is speaking. This concept separates guessing from deciding. Candidate phrases appear as tiles, each jittering in its own small cage under Brownian noise that the device generates and records. The user follows the wanted tile with gaze, head or finger. Software speaks a phrase only when the user's movement carries enough statistical evidence of having followed that tile's private noise. The language model may propose tiles but contributes nothing to that evidence. Poor calibration slows selection without raising the bounded false-selection rate. The method targets low-cost tablets, works with recorded phrases in any language, and is intended for open publication.

## Background & Prior Work
Dedicated devices have been [reported at roughly $5,000 to $15,000](https://nsuworks.nova.edu/cgi/viewcontent.cgi?article=1586&context=ijahsp), while a comparable app [sold for about $300](https://techland.time.com/2012/04/04/a-little-girl-finds-her-voice-thanks-to-threatened-new-ipad-app/). Dwell selection needs accurate calibration and misfires when users merely look.

Selecting by matching motion is established. [Pointing Without a Pointer](https://www.dcs.gla.ac.uk/~rod/publications/WilMur04-CHI.pdf) (2004) inferred intent from users' corrections to disturbed objects. [Pursuits](https://www.researchgate.net/publication/262235640_Pursuits_Spontaneous_interaction_with_displays_based_on_smooth_pursuit_eye_movement_and_moving_targets) matched uncalibrated gaze to moving targets, and a [2021 paper](https://arxiv.org/abs/2102.03955) gave such methods a probabilistic interpretation. Separately, [brain-computer spellers](https://arxiv.org/html/1607.03578.pdf) merge language-model priors with user signals. This concept claims none of those elements. It adds a speech gate that excludes the language prior and has an error bound derived from the device's own injected randomness.

## Competitive Landscape & Strategic Edge
Commercial eye-gaze systems from vendors such as Tobii Dynavox compete on tracking hardware, vocabulary and support. Tablet apps compete on price and symbol sets. Newer AI-assisted tools compete on saved keystrokes. The shared blind spot is treating prediction and permission as one calculation. If a language model gives a phrase 90% prior probability and the system speaks at 95%, the user has supplied only 0.75 nats of evidence, a likelihood ratio of about two. The proposed gate demands the same user evidence for an expected phrase as for a surprising one. That lets developers use strong or weak language models, or none, without changing the standard for speaking on someone's behalf.

## Core Concept
**Inverted assumptions.** Conventional access methods hold targets still, suppress noise and trust the predictor. Here targets move, noise is the measuring instrument, and the predictor is untrusted. In a micromixer, Brownian motion erases a particle's memory of its path. Here it erases predictable relationships between tiles, so each carries a distinct, continually renewed signature. Molecular modeling contributes caged Langevin dynamics and the discipline of separating an applied bias from the quantity being measured. Like a catalyst, the language model may shorten the route to a phrase but cannot tip the decision.

**Tile motion.** A 10-inch tablet at about 35 cm shows eight 30 mm tiles in a 4 × 2 grid with fixed home positions, preserving motor memory. Tiles stay still for a user-set reading period of 0–3 s, then move. Each axis of tile *k* follows

x″ = −2ω₀x′ − ω₀²x + s·ξₖ,ₙ/√Δ

where ξₖ,ₙ is a fresh standard normal draw held for Δ = 0.1 s. Starting values are ω₀ = 3.14 s⁻¹ (range 2–5) and s = 2σω₀^1.5 ≈ 67 mm·s^−1.5, giving σ ≈ 6 mm before limiting. Displacement is drawn as 12·tanh(x/12) mm, so tiles spaced at least 54 mm apart never overlap. RMS speed is about 19 mm/s, or 3°/s, within the smooth-pursuit range. Position correlation falls below 2% after 2 s.

**The ideal-gas rule.** Tiles must never repel, collide or synchronize. If tile A pushed tile B, following A would create false evidence for B. Each displayed path therefore depends only on its own noise stream, drawn from a cryptographic random generator after the page's contents are fixed. Non-overlap comes from individual cages, not pairwise forces.

**Response channel.** The front camera estimates relative gaze or head movement at 30 frames/s. Alternatively, a finger resting anywhere on the screen supplies relative drag. For a user with one controllable signal, such as pressure or breath, tile size fluctuates instead of position, and the user follows the size. This halves the available axes and roughly doubles selection time. A 60–90 s follow-the-dot activity fits each user's gain, delay, drift and noise.

**Evidence calculation.** For every tile, run these steps ten times per second:

1. Wait M = 4 steps (0.4 s) so that the user's delayed response has been observed.
2. Using a fixed-lag extended Kalman smoother, assume the user is following tile *k*. From responses through step n+M and that tile's earlier noise, predict its noise draw as a Gaussian with mean μ and covariance S.
3. Reveal the recorded draw and compute LR = N(ξₖ,ₙ; μ, S) / N(ξₖ,ₙ; 0, I).
4. Update evidence: Eₖ ← Eₖ·[(1−π) + π·LR], starting from Eₖ = 1 and π = 0.05.
5. Compute q = π·LR/[(1−π) + π·LR], then set π ← 0.05(1−q) + 0.98q. This tracks whether the user is currently following and limits losses while they search. It never uses language-model probabilities.
6. Release tile *k* when Eₖ ≥ K/α. With K = 8 and α = 0.05, the threshold is 160. Then clear the page and draw new noise.

If the user's response is independent of tile *k*'s noise, each update has expected value one, whatever the response looks like. Ville's inequality then limits the chance that tile *k* ever crosses to α/K. Summed over eight tiles, the chance of releasing any unfollowed tile is at most α per page, even if that page stays open all day. Tremor, spasms and a wrong user model can delay release but cannot break this bound.

**Speed budget.** The threshold requires 5.1 nats, plus about 3.0 nats to overcome the initial 5% following probability. Assuming two axes, 1 Hz of useful bandwidth and a signal-to-noise ratio of 1–3, the Shannon rate is 1.4–2.8 nats/s. Estimated selection time is therefore 3.3–6.2 s, after reading and search. A six-word phrase reached in two selections, with 1–2 s of search each, would take about 9–16 s, or roughly 20–40 words per minute. Spelling this way would manage only 1–2 words per minute, so letters stay on the user's existing keyboard, and the gate governs phrases and predicted completions.

**Page construction.** Five tiles hold candidates from the user's phrase bank, a fixed vocabulary or an optional on-device language model. The sixth holds a contrasting meaning, the seventh says "none of these," and the eighth says "take that back." Family recordings can supply the voice where no speech synthesizer exists. A partner-facing bar shows that evidence is accumulating, without revealing content, so the partner knows a reply is coming. High-stakes statements use α = 0.001, needing about 12 nats and 4.7–9 s. A local, user-controlled record can store the seed, response trace and evidence for replay.

**Optional faster embodiment.** Likely tiles may receive up to 1.3 times the motion amplitude. The mathematical bound survives, but larger motion may attract involuntary gaze that counts as real following. It should remain off by default.

## Physics & Logical Feasibility
The tiles simulate Brownian dynamics, so no fluid or physical thermal effect is claimed. The speed estimate respects channel capacity: weaker tracking lengthens selection. The guarantee is deliberately narrow. It shows that a response depended on a tile's motion, not that the person understood, agreed with or meant the phrase.

One critical assumption is that tile noise reaches the sensor only through the user. Moving screen light reflected from the face could violate this. Tiles should therefore match background luminance, and setup should include a two-minute leakage test with a printed face before the camera. Evidence that rises systematically fails the test and disables camera mode in that setting. The person must also be able to see and follow motion, or use the one-signal alternative.

## Implementation Readiness & Key Constraints
Every component can run on current tablets: animation, face tracking, Gaussian filtering and audio playback.

- **Months 0–4:** Build an open reference library, simulate non-following users and publish test vectors.
- **Months 4–10:** Compare touch, head and gaze channels with nonspeaking co-designers. Measure information rate, fatigue and leakage.
- **Months 10–18:** Integrate with existing Android communication apps and import Open Board Format vocabularies.
- **Months 18–24:** Run ethics-approved home trials in several languages, then release.

A planning estimate is $3–6 million, far below the ceiling. The main dependency is front-camera gaze quality, especially vertically. Touch and head modes should ship first if webcam gaze delivers under about 1 nat/s. Release tests should replay unrelated movement recordings against fresh noise and confirm that false releases stay within α.

## Utility & Purpose
The system serves people with cerebral palsy, ALS, stroke, autism with motor-planning difficulty, or other conditions limiting speech and hand control. It addresses three linked barriers: expensive hardware, specialist-dependent calibration and software that may speak too readily. Immediate uses include answering a family member, refusing care, reporting pain, joining classroom discussion and correcting an earlier statement. Because errors in the user model affect speed and not the false-release bound, a family can begin with a rough setup and improve it through use. The system will not match natural speaking rates, but it could make short replies fast enough for a waiting partner.

## Potential Applications & Impact
The gate could become a shared software component beneath many communication apps, leaving vocabulary, language and voice open to local choice. Researchers could use its evidence rate to compare access methods in common units, separating motor-channel quality from language-model quality. Brain-computer interfaces might adapt the principle by randomizing stimuli and reporting stimulus-dependent evidence separately from linguistic prediction.

Beyond communication aids, the same separation could support hands-free confirmation in hospitals or assistive robotics, where an accidental command matters. The longer-term effect could be a norm: when software drafts words for a person, it should disclose how much of the decision came from that person. That norm would let predictive tools improve without quietly lowering the standard for speaking on someone's behalf.

## Market/Adoption Feasibility (If Applicable)
A mid-range tablet, stand and case could plausibly cost $120–$250, with no added sensor or per-user license; this is an estimate. Adoption should begin inside apps people already use, because replacing learned vocabularies would be costly. Schools, clinics and disability organizations could distribute offline versions with locally recorded phrase banks. Barriers include funding rules that favor dedicated devices, uneven camera quality, support costs and clinicians' unfamiliarity with evidence-based selection. Vendors have a practical incentive to adopt: the component lets them add language models while offering a testable limit on unprompted speech. Medical-device classification and reimbursement must be confirmed in each country before marketing.

## Risk & Counterarguments
Moving tiles may cause fatigue, dizziness or distraction, so amplitude limits, still modes and rest breaks are essential. Nystagmus, low vision or impaired pursuit may make gaze unsuitable. Curiosity can resemble choice because someone may follow a tile while considering it; still reading periods, retraction and stricter thresholds reduce this risk but do not remove it. The method cannot detect a helper moving the user's hand or operating the tablet, so it must not be used to validate facilitated communication. Its records could also be misused to challenge a disabled person's credibility; they should remain private, optional and never be required for ordinary speech. A 5% page-level bound may also be too loose for some users.

## Open Questions & Future Research Directions
Key questions include the information rate achievable by different motor profiles, how motion affects comprehension, and whether users feel greater ownership of gated phrases. Trials should compare the gate with dwell and conventional prediction, reporting unwanted speech, retractions, reply time and fatigue together. Further work could tune motion spectra to each user's pursuit range, test auditory or vibrotactile fluctuations for blind users, and extend error budgets across entire conversations. Phrase selection also deserves study: a fair gate cannot repair a page that omits what the person wanted to say. Nonspeaking people should govern vocabulary, thresholds and record-keeping defaults.

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is [Pointing Without a Pointer](https://www.dcs.gla.ac.uk/~rod/publications/WilMur04-CHI.pdf), which already discloses disturbed objects, correlation-based selection and tunable evidence. Its [probabilistic successor](https://arxiv.org/abs/2102.03955) is also close. The new combination is specific: independently caged Brownian tiles; a sequential test against the device's recorded random draws; a page-wide error bound unaffected by user-model error; and a speech gate that excludes the language-model prior. [Brain-computer spellers](https://arxiv.org/html/1607.03578.pdf) instead fuse that prior into the decision. The three searches surfaced no match for this combination, but they returned excerpts, not full texts or claims, so they do not establish legal novelty.

## References & Prior Art Checks
**From recall:** Ville (1939), martingale inequality; Ermak & McCammon (1978), Brownian dynamics; Candès et al. (2018), conditional randomization testing; Ward et al. (2000), Dasher.

**Prior art searched:**
1. *motion correlation selection targets pseudo-random disturbance user tracks target to select "Pointing without a pointer" Pursuits gaze random trajectories sequential hypothesis test*
   - [Williamson & Murray-Smith](https://www.dcs.gla.ac.uk/~rod/publications/WilMur04-CHI.pdf)
   - [Probabilistic interpretation](https://arxiv.org/abs/2102.03955)
   - [Pursuits](https://www.researchgate.net/publication/262235640_Pursuits_Spontaneous_interaction_with_displays_based_on_smooth_pursuit_eye_movement_and_moving_targets)
   - [Motion Correlation survey](https://eprints.lancs.ac.uk/id/eprint/88253/1/0_Master_Document.pdf)
2. *AAC language model user authorship evidence threshold selection anytime-valid e-value OR "e-process" OR "sequential probability ratio" gaze BCI typing false selection guarantee independent of language model prior*
   - [Active RBSE speller](https://arxiv.org/html/1607.03578.pdf)
   - [Sequential best-arm BCI](https://arxiv.org/pdf/2305.11908)
   - [Bayes, E-values and Testing](https://arxiv.org/pdf/2602.04146)
3. *patent eye tracking moving targets random Brownian motion selection false positive probability smooth pursuit communication device paralysed spelling statistical significance randomized trajectory verify user intent*
   - [US9965031B2](https://patents.google.com/patent/US9965031B2/un), probabilistic pursuit tracking
   - [US7455405](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7455405), Gaussian-noise target motion for driver testing
   - [US20160109945A1](https://patents.google.com/patent/US20160109945A1/en), smooth-pursuit view verification

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/caged-brownian-tiles-that-release-speech-only-on-evidence-of-the-users-own-steering)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-caged-brownian-tiles-that-release-speech-only-on-evidence-of-the-users-own-steering)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-caged-brownian-tiles-that-release-speech-only-on-evidence-of-the-users-own-steering)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Caged-Brownian-Tiles-That-Release-Speech-Only-on-Evidence-of-the-Users-Own-Steering.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Caged-Brownian-Tiles-That-Release-Speech-Only-on-Evidence-of-the-Users.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Caged-Brownian-Tiles-That-Release-Speech-Only-on-Evidence-of-the-Use.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/Hod1ZP2KBC30XEY_xtawuzF_TdrC41lUjHXOWr48mp0)
- [View Implementation Guide on Arweave](https://arweave.net/rckMBeIYlHpYxmSv3kEazUpxnDhf2HG9Q5bLH3zsikY)

**Suggested Citation:**
> Unpatentable.org (2026). *Caged Brownian Tiles That Release Speech Only on Evidence of the User&#8217;s Own Steering.* Defensive Publication Series.
> https://unpatentable.org/innovation/caged-brownian-tiles-that-release-speech-only-on-evidence-of-the-users-own-steering

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Social-Emotional Technologies",
  "published": "2026-12-25",
  "arweave_main_tx": "Hod1ZP2KBC30XEY_xtawuzF_TdrC41lUjHXOWr48mp0",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "rckMBeIYlHpYxmSv3kEazUpxnDhf2HG9Q5bLH3zsikY",
  "value_unlocked": "$2.4B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
