# Learning Skills for Claude

A collection of Claude skills built on cognitive science and learning research —
designed to help you get dramatically better outputs from AI interactions.

---

## Skills

### [`ai-learning-optimizer`](./ai-learning-optimizer/)

Structure your AI prompts using three evidence-based frameworks:

| Framework | Source | What It Does |
|---|---|---|
| **4MAT Cycle** | Bernice McCarthy | Forces WHY → WHAT → HOW → WHAT IF sequencing before output |
| **Four Pillars** | Stanislas Dehaene | In-session controls: attention filtering, actor-critic, error feedback, consolidation |
| **Make It Stick** | Brown, Roediger, McDaniel | Generation, elaboration, interleaving, and reflection for deeper outputs |

**Triggers on:** "help me prompt this better", "Claude keeps missing the point",
"structure my prompt", "deep dive on this", "make Claude think harder", "4MAT", and similar.

---

## Installation

1. Download the skill folder
2. Place it in your Claude Code skills directory (typically `~/.claude/skills/` or your configured path)
3. The skill auto-triggers based on your prompt context

---

## Quick Example

Instead of:
```
Write me a competitive analysis of the Toronto HR consulting market.
```

Using the 4MAT scaffold from this skill:
```
Context: This analysis is for a job application to a community services org.
Goal: Show I understand the talent landscape they operate in.

Facts: Focus on non-profit and community sector HR, Toronto, 2024–2025.
Ignore corporate / enterprise HR firms.

Task: Write the analysis. Show reasoning as you go.

Before writing: propose two structural approaches and I'll choose one.
```

The second prompt produces output that's scoped, purposeful, and structured
for the actual decision — not a generic Wikipedia-style overview.

---

## Contributing

PRs welcome. If you've built a skill grounded in learning science or
cognitive psychology, open a PR with the skill folder and a description
of the research it's based on.

---

## License

MIT
