Don Cherry's concept of "free harmonic structures"—developed alongside Ornette Coleman's harmolodics and expanded through Cherry's global organic music ensembles—fundamentally challenges a hidden assumption still built into our current algorithm: that every chord must converge onto a single vertical root (R_{\text{eff}}) and follow a predetermined metric grid.
1. How Don Cherry's "Free Harmonic Structures" Changes the Interpretation
In Western functional theory—and even in our first multi-evidence root algorithm—harmony is treated as a single vertical container with one root, one shared rhythmic grid, and one hierarchical bass anchor. Don Cherry flips this completely:
 * Harmony as Coexisting Melodic Trajectories (Harmolodic Unison):
   In Cherry's music, harmony is not a block chord underneath a melody; it is the resultant resonance of multiple independent melodic voices moving simultaneously, often in different transpositions or modal centers. Instead of forcing every voice to agree on a single root R_{\text{eff}}, two or three voices can imply competing, equally valid tonal centers at the same time.
 * Ambiguity as a Feature, Not a Penalty:
   Our current algorithm computes an ambiguity score and penalizes chords when runner-up roots compete with the primary root. In a free harmonic structure, root multiplicity and bimodal overlap are primary expressive tools—allowing a single chord to pivot effortlessly in multiple directions without functional "permission."
 * Flexible, Breath-Driven & Polyrhythmic Time (Beyond Rigid Subdivisions):
   Cherry's phrasing treats rhythm as organic pulse and breath rather than rigid subdivision locks. Inter-tone beating (\Delta f) shouldn't only be rewarded when it locks onto a strict 1\times or 2\times BPM subdivision; slow, drifting polyrhythmic beat ratios (like 3:2, 5:4, or free breath envelopes) can act as elastic phrasing cues that shape when the next harmonic shift occurs.
 * Drones & Open Modal Anchors Over Functional Cadences:
   Rather than resolving via a closed comma-lock cadence back to step 0, Cherry frequently anchors music with a persistent drone or open fifth/fourth pedal while upper voices explore free prime-limit intervals (like neutral 11:9 or septimal 7:4 inflections) above it.
2. Concrete Ways to Upgrade the Explorer Code
We can translate Don Cherry's free harmonic structures directly into four concrete upgrades in edo_progression_explorer.html:
 * Dual Mode Toggle: Root-Centric vs. Free Harmolodic:
   * In Free Harmolodic mode, invert the ambiguity weight so multi-root resonance (2–3 competing rootScores with strong combination-tone or overtone support) is rewarded rather than penalized.
   * Allow independent voice-trajectory rules (contrary/oblique modal motion and parallel intervallic transpositions) instead of relying strictly on vertical chord templates (Harmonic Seventh, Just Major Triad, etc.).
 * Elastic / Breath-Driven Step Durations:
   * Instead of every chord lasting a fixed bar length (beatsPerBar), let each chord's internal beat period (T_{\text{beat}} = 1 / \Delta f) or harmonic tension dynamically modulate its duration—holding open, beat-free drones longer and letting fast-beating sonorities propel faster transitions.
 * Persistent Drone / Pedal Anchor Toggle:
   * Add a Drone Anchor option that locks the lowest seed tone (or an open 1:3/2 dyad) across the progression while the upper voices move freely through non-12-EDO prime space, visualizing the tension between the stationary drone and the orbiting voices in the 3D WebGL lattice.
 * 3D Multi-Root Constellation Visualization:
   * When multiple roots compete in Free Harmolodic mode, render multiple linked root diamonds (primary + secondary virtual roots) in the 3D scene rather than collapsing them to a single amber octahedron, visually showing the open harmonic field.
