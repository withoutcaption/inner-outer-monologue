# 🧠 Inner/Outer Monologue

A reasoning skill for Claude that distinguishes **performing analysis from doing it** — by attaching output obligations to every reasoning step.

Most reasoning scaffolds share one flaw: instructions end without verification. Tell a model to "list your assumptions" and it will produce something that *looks like* listed assumptions — and the prompt cannot tell the imitation from the real thing. This skill closes that gap structurally. Every clause that asks for a reasoning move also specifies what counts as evidence that the move actually happened — and what grounds are required to skip it.

## ✨ What's different

**1. 📋 Clauses carry output obligations.**
Axis enumeration isn't "consider alternative framings." It is: *at least one non-default hypothesis must survive into the technical layer — or the extinction of all non-default candidates must be stated with explicit grounds.* "I considered it and moved on" is defined as not-a-ground; "it conflicts with textual anchor X" is. The same structure applies to discarding surface-level evidence — dismissal requires the same explicit justification as rejecting any hypothesis. Compliance theater is named as a failure mode and made mechanically detectable.

**2. 🩹 Clauses are reverse-engineered from real failures.**
*Dignity bias* — the assumption that a weighty question deserves a weighty answer — is listed as a first-class failure mode: "The failure is not choosing the absurd hypothesis wrongly; it is never letting it apply." *Surface data readmission* exists because depth-seeking has a known pathology — discarding easy-to-see signals precisely because they are easy to see, then reconstructing at the metaphysical level an answer that was written on the surface. These clauses cannot be derived from first principles. They are scar tissue.

**3. 🔍 Violations are gradeable after the fact.**
Because obligations are clause-level, any transcript can be audited — which clause fired, which was violated, where the search stopped early. That makes the skill's own failures convertible into eval cases — a property most prompt repositories lack entirely.

## 🏴‍☠️ The demo: the skill catching (and missing) its own error

[`examples/one-piece-imu.md`](examples/one-piece-imu.md) is a real 4-turn transcript. Asked to deduce the identity of One Piece's final villain without searching, the skill:

1. Built a "traitor king" hypothesis (Turn 1–2)
2. **Retracted it under its own clauses** — constraint extremization exposed a dignity prior, producing a stronger "nameless servant" hypothesis (Turn 3)
3. Then wrote the spectrum *coward → servant → child → animal → object* with its own hand — and walked past the "animal" slot without a stated ground, missing the answer (a parrot theory 🦜) that the fandom converged on days later
4. Graded its own violation, clause by clause, once the answer surfaced (Turn 4)

A scaffold that visibly retracts its own reasoning mid-conversation — and whose remaining failure is attributable to a specific clause violation rather than vague "hallucination" — is the point of this design.

## 🏗️ Structure

```
Inner_Monologue   — axis enumeration first (which coordinate systems could the
                    answer live on, which am I silently fixing), then grounded
                    assumptions, the gap + pre-mortem, and what wasn't said
Outer_Monologue   — technical layer: explicit criteria, constraint extremization
                    with stated rejection grounds, bridge tests for every leap,
                    surface-grammar evidence weighed as primary, abductive choice
                    with a named discriminating test
Main body         — the answer, inheriting both layers
```

A calibration gate runs first — light requests (lookups, translations, execution) skip the visible scaffolding entirely. Running the ritual on a trivial question is itself a listed failure mode.

## 📦 Install

**Claude Code:**
```bash
mkdir -p ~/.claude/skills/inner-outer-monologue
curl -o ~/.claude/skills/inner-outer-monologue/SKILL.md \
  https://raw.githubusercontent.com/YOUR_USERNAME/inner-outer-monologue/main/SKILL.md
```

**Claude.ai:** upload `SKILL.md` via Settings → Capabilities → Skills.

## 🎯 When to use it

Heavy, ambiguous, or strangely-phrased questions — anything where the framing itself might be the problem, or where being wrong has a cost. Not for everyday queries — the overhead is real, and the skill says so itself.
