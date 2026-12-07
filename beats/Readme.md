Incorporating inter-tone beating requires splitting acoustic beat phenomena by frequency regime, because two simultaneously sounding pitches f_1 < f_2 affect perception in two fundamentally different ways:
 * Rhythmic / Roughness Regime (\Delta f = \vert{}f_2 - f_1\vert{} roughly less than 20 Hz): Rather than fusing into a separate pitch, amplitude modulation creates audible beating pulses or sensory roughness. At slow rates (roughly 1–12 Hz), those beats act as an internal rhythmic pulse embedded inside the chord itself; at mid-range rates (roughly 15–70 Hz), they create gritty roughness that destabilizes consonance.
 * Phantom / Combination-Tone Regime (\Delta f = \vert{}f_2 - f_1\vert{} greater than ~20 Hz, or f_1 + f_2): When the beat / difference frequency crosses into the audible pitch range, the ear-brain system (and nonlinear acoustics) perceives a combination tone (most notably the first-order difference tone f_{\text{diff}} = \vert{}f_2 - f_1\vert{}, plus secondary tones like 2f_1 - f_2). This phantom tone can reinforce a chord's root, introduce a competing virtual root, or create dissonant clash if it lands between scale steps of the chosen EDO.
In non-12-EDO systems, where intervals sit closer to pure ratios (like 7:6, 9:7, 11:9, or 13:11), beating behavior changes dramatically from 12-EDO: a nearly pure ratio produces very slow beats (rhythmic pulse), whereas a slightly mistuned or non-harmonic interval produces faster beats or phantom tones that either anchor or destabilize the chord.
Revised Non-12-EDO Root Motion Algorithm
Given a target division N-EDO, a current chord C_t with frequencies \{f_1, f_2, \dots, f_k\}, and a pool of candidate next chords \{C_{\text{cand}}\}, choose the next chord (and root R_{t+1}) by scoring candidates across four coupled stages:
Step 1: Extract Internal Beat & Combination-Tone Signatures
For every pair (f_i, f_j) with f_j > f_i inside a candidate chord C:
 * Compute the beat / difference frequency \Delta f_{ij} = f_j - f_i.
 * If \Delta f_{ij} \le 12\text{ Hz} (Rhythmic Beat Band): Tag the pair as a rhythmic generator with beat period T_{ij} = 1 / \Delta f_{ij} seconds. If multiple pairs share a similar \Delta f, mark the chord as pulse-locked.
 * If 12\text{ Hz} < \Delta f_{ij} < 65\text{ Hz} (Roughness Band): Accumulate a roughness penalty (peaking around 25–40 Hz depending on register), unless the compositional goal deliberately seeks tension.
 * If \Delta f_{ij} \ge 65\text{ Hz} (Phantom Pitch Band): Map \Delta f_{ij} (and optionally 2f_i - f_j) to the nearest pitch / EDO step. Flag it as an acoustic phantom tone f_{\text{phantom}} capable of acting as a virtual bass/root or clashing with existing chord tones.
Step 2: Recompute Effective Acoustic Root (R_{\text{eff}})
Do not assume the bass note or lowest third is the root:
 * Start from the chord's harmonic/prime-limit candidate roots.
 * Boost any candidate root that aligns (within a small tolerance in cents or EDO steps) with a strong difference tone f_{\text{phantom}} or harmonic series fundamental of the chord.
 * Penalize a candidate root if a prominent difference tone lands as a harsh microtonal dissonance against the bass or melody, creating root ambiguity (unless deliberate ambiguity is desired).
Step 3: Couple Root Motion to Rhythmic & Metric Phase
Instead of treating rhythm and root motion as separate layers:
 * Metric Alignment: When moving from C_t to C_{\text{next}}, check whether C_{\text{next}} has a rhythmic beat frequency \Delta f whose period matches or subdivides the current tempo/meter (for example, a 4 Hz beat aligning with sixteenth-note subdivision at 120 BPM).
 * Beat-Rate Acceleration / Deceleration: Use changes in \Delta f across root motion as harmonic pacing—moving from a slow beat (calm, wide interval) to a faster beat or clear difference tone (heightened tension/drive) before resolving to a beat-free or root-reinforcing difference tone.
Step 4: Score Candidate Transitions (C_t \to C_{\text{next}})
Select C_{\text{next}} by maximizing a composite transition score:
 * S_{\text{prime}}: Alignment of root interval with the EDO's native harmonic generators (3, 5, 7, 11, \dots).
 * S_{\text{voice}}: Smoothness of parsimonious voice leading between C_t and C_{\text{next}}.
 * S_{\text{phantom-root}}: How strongly difference tones reinforce the target root R_{t+1}.
 * S_{\text{rhythm-lock}}: How well sub-12 Hz beat rates lock into the musical meter or intended rhythmic arc.
 * P_{\text{roughness}}: Unwanted mid-band beating/roughness penalty.
 * P_{\text{comma-drift}}: Uncompensated pitch drift from untempered commas (set low or inverted if intentional spiral modulation is desired).
Concrete Example: Applying the Algorithm
Suppose you are working in 22-EDO or 31-EDO and voice a dyad or trichord containing a septimal-like interval (close to 7:6 or 8:7):
 * In a low or mid-low register, a slight mistuning from a pure ratio produces a 3–6 Hz beating pulse—giving the chord an organic, throbbing sub-rhythm without needing percussion.
 * In a higher register, the exact same interval ratio yields a difference tone an octave or twelfth lower, which can act as a phantom root—allowing you to change the perceived root of a progression simply by shifting upper voices or slight microtonal tunings that alter the difference tone, rather than jumping the bass note.
