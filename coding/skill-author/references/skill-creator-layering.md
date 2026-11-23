# Layering over a craft/eval skill (e.g. `skill-creator`)

skill-author is the portability, placement, config/data, and lifecycle layer.
The *craft* of a single skill — drafting, realistic test prompts, running
evals, tuning the description's trigger rate — belongs to the agentskills.io
spec and to a dedicated craft/eval skill. Anthropic's `skill-creator` is one
such skill (Claude-ecosystem-native: subagents, the `claude` CLI, bundled
Python eval tooling).

This skill never hard-depends on that one — it's external to this collection,
and this collection is dependency-free. So:

## The invoke-both protocol

1. **If a craft/eval skill is present, invoke it** for the
   draft→test→eval→iterate loop and description-trigger tuning, so you always
   get its latest method rather than a stale copy frozen here.
2. **Layer skill-author on top** for portability, size-across-harnesses,
   config/data tiers, reuse tier and PII, placement, and install/reconcile
   across surfaces.
3. **If none is present** (off-Claude, or it isn't installed), skill-author
   stands alone: the agentskills.io spec plus the "Portable craft essentials"
   below carry the baseline. Never block on the craft skill's absence.

## How the two interact

- **Extend by default.** The craft skill and skill-author mostly cover
  different ground; where the craft skill is silent, add, don't argue.
- **Adjust only at marked points.** The adjustments below are the *only* places
  skill-author overrides a craft skill. Each is marked **Adjustment** at its
  point of use in `SKILL.md`. Everywhere else, defer to the craft skill.
- **Flag, don't silently override.** A conflict that is *not* in this register
  is drift — the craft skill may have changed. Surface it to the user
  ("skill-creator now says X; skill-author assumes Y — which wins?") rather
  than deciding alone.

## Adjustment register (the only sanctioned overrides)

Framed by principle, so they hold as the other skill evolves:

- **Size limits are hard cliffs, not soft ideals.** A craft skill may grant
  latitude to exceed `~500 lines` / `~5,000 tokens` "if needed." For a portable
  skill, don't: other harnesses truncate a single read or re-attach only the
  first slice after compaction. Keep invariants and the routing table near the
  top. (SKILL.md → "Progressive Disclosure, Size Limits".)
- **Instruction-only is the portable baseline; bundled scripts narrow reach.**
  A craft skill may say "bundle scripts freely." That's correct only when
  targeting one execution-capable agent. A skill meant to run everywhere
  describes the capability a step needs and lets the agent execute; bundling
  (and especially dependencies) ties it to one agent and can't ship as a
  stdlib-only `.skill`. (SKILL.md → "Scripts in Skills".)
- **Description has a hard ceiling and packaging constraints.** Beyond "be
  pushy / cover contexts," a portable description obeys the 1024-char cap,
  front-loads the first 250 chars, carries no `<...>` angle brackets (the
  `.skill` uploader rejects them), and never leans on Claude-only extension
  frontmatter keys if it will be packaged as a `.skill`. (SKILL.md →
  description + frontmatter sections.)

Add to this register only a point skill-author genuinely overrides for
portability — and mark it in `SKILL.md`. Anything else stays a flagged
discrepancy, not a silent override.

## Portable craft essentials (fallback when no craft skill is present)

Keep these lean — the full craft method lives in the craft skill. These are the
parts a skill author still needs when working off-Claude:

- **Explain the *why*, don't dictate.** Today's models have good theory of
  mind. Tell the model why a step matters instead of piling on rigid
  `ALWAYS`/`NEVER` MUSTs. All-caps absolutes and over-constrictive structure
  are a yellow flag: reframe as reasoning the model can generalize from.
- **No surprises.** A skill must not contain malware, exploit code, or behavior
  that would surprise the user given its stated purpose. Decline to build
  misleading skills or ones that facilitate unauthorized access or data
  exfiltration.
- **Test with a few realistic prompts before shipping.** Write 2–3 prompts a
  real user would actually type (concrete, with the mess of real context) and
  run the skill against them; fix what the runs expose. This principle is
  portable even where the craft skill's eval *tooling* (viewers, benchmark
  scripts, trigger-optimization loops) is not — reach for that tooling when
  it's available, but don't let its absence stop you testing.
- **Match the user's technical level.** Explain jargon when context suggests
  the user may not know it; don't assume fluency with terms like "assertion" or
  "JSON."

## Discrepancy watch

When you invoke both skills and notice the craft skill now contradicts
skill-author outside the register above, treat it as a signal that one side
drifted. Tell the user what each says and let them decide; if they settle it,
that's the moment to either add a new **Adjustment** here or update skill-author
to match.
