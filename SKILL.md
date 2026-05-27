---
name: ai-learning-optimizer
description: >
  Structure prompts and guide AI interactions using cognitive science principles
  for dramatically better outputs. Based on the 4MAT learning cycle, Dehaene's
  Four Pillars of Learning, and the "Make It Stick" retention strategies.

  Use this skill whenever the user wants to:
  - Get deeper, more accurate, or more creative outputs from Claude
  - Structure a complex prompt for a high-stakes task
  - Debug why Claude keeps giving shallow or off-target answers
  - Run a full reasoning cycle on a hard problem (analysis, planning, writing, code)
  - Coach themselves to become a better AI collaborator
  - Apply the 4MAT cycle, active engagement, interleaving, elaboration, or reflection prompts

  Also trigger when the user says things like:
  "help me prompt this better", "Claude keeps missing the point",
  "how do I get a better answer", "improve my AI interactions",
  "structure my prompt", "deep dive on this topic", "think this through with me",
  "make Claude think harder", "4MAT", "make it stick".
---

# AI Learning Optimizer

Use this skill to structure any complex AI interaction using three evidence-based
frameworks from cognitive science. You don't need all three for every task —
read the situation and apply what fits.

---

## When to Apply Which Framework

| Situation | Primary Framework |
|---|---|
| Starting a new complex task from scratch | **4MAT Cycle** (build context before diving in) |
| Long conversation going off-track | **Four Pillars** (reset attention + consolidate) |
| Output is shallow, generic, or missing nuance | **Make It Stick** (generation + elaboration) |
| Creative or cross-domain problem | **Make It Stick** (interleaving) |
| Reviewing or wrapping up a session | **Make It Stick** (reflection) |

---

## Framework 1: The 4MAT Prompting Cycle

Run the user's task through four sequential phases. Each phase builds on the last.

### Phase 1 — WHY (Context & Meaning)
Establish purpose before anything else. Without it, all outputs are generic.

**Your job:** Surface the real goal, audience, and stakes.

Ask the user:
- Who will read or use this output?
- What changes in the world if this goes well?
- What's the single most important thing this needs to accomplish?

**Prompt pattern to use with Claude:**
```
Before we begin, here's the context: [audience], [ultimate goal], [why this matters].
Keep this purpose in view throughout your entire response.
```

### Phase 2 — WHAT (Facts, Constraints, Knowledge)
Ground Claude in concrete reality before asking it to create anything.

**Your job:** Feed the exact facts, data, constraints, and non-negotiables.

**Prompt pattern:**
```
Here are the specific facts and constraints you must work within:
- [fact / constraint 1]
- [fact / constraint 2]
Before continuing, confirm you've captured these and flag any gaps.
```

### Phase 3 — HOW (Application)
Now apply knowledge to the specific task. This is the doing phase.

**Your job:** Ask Claude to produce the actual artifact — draft, code, plan, analysis.

**Prompt pattern:**
```
Using the context and constraints above, now [write / build / solve / analyze] the
specific case of [X]. Show your reasoning as you go.
```

### Phase 4 — WHAT IF (Adaptation & Innovation)
Push past the first answer. Force creative extension.

**Your job:** Direct Claude to stress-test, adapt, or innovate on its own output.

**Prompt patterns:**
```
What if we applied this to [different industry / user type / constraint]?
What's the weakest assumption in your previous answer? Rewrite with that assumption removed.
How would an expert in [unrelated field] critique this approach?
```

---

## Framework 2: The Four Pillars of AI Guidance

Use these as in-session controls — apply them any time the conversation starts to drift or produce weak output.

### Pillar 1 — Attention (Filter the noise)
If Claude is pulling in irrelevant context or hedging too broadly:
```
Focus exclusively on [specific scope]. Ignore [what to exclude].
Do not reference [topic X] in your response.
```

### Pillar 2 — Active Engagement (Actor-Critic)
If Claude's first response is too passive or surface-level:
```
Act as a critic of your previous response. Identify the three weakest points
or logical gaps. Then rewrite your answer to address each one.
```
Use this after any response that feels "first draft" quality.

### Pillar 3 — Error Feedback (Precise correction)
When Claude makes a specific mistake, don't just say "wrong" or restart:
```
You made an error in [step / section / assumption]: you assumed [X].
The correct assumption is [Y] because [reason].
Revise only that section using this correction and keep everything else.
```
Precision feedback is far more effective than vague pushback.

### Pillar 4 — Consolidation (Compress the context)
Use this in long conversations before Claude's context gets noisy:
```
Pause. Summarize the following in bullet form:
1. The core goal we're working toward
2. The key decisions made so far
3. The constraints that are locked in
4. What still needs to be resolved

Use this summary as your working memory for the rest of our conversation.
```

---

## Framework 3: Make It Stick — Durable Output Strategies

### Strategy 1 — Generation (Problem first, template second)
Instead of handing Claude a template immediately, make it propose solutions first:
```
Here's the problem: [problem statement].
Propose three different approaches to solving this. Briefly explain the tradeoffs of each.
[After Claude responds] Now apply Approach [X] using this specific structure: [template].
```
The prior struggle produces significantly richer output than template-filling alone.

### Strategy 2 — Elaboration (Explain it back)
For dense material — documents, technical concepts, research:
```
Read this and explain it back to me in your own words.
Then create one concrete analogy comparing it to something from
a completely unrelated field to confirm deep comprehension.
```

### Strategy 3 — Interleaving (Cross-domain thinking)
For creative problems, strategic questions, or innovation tasks:
```
Analyze this problem through two lenses simultaneously:
1. [Domain A — e.g., evolutionary biology, game theory, architecture]
2. [Domain B — e.g., supply chain logistics, improv theatre, jazz improvisation]

What principles from each domain suggest about the solution?
```
Use uncommon domain pairings for the most generative results.

### Strategy 4 — Reflection (Session debrief)
At the end of any significant task or conversation:
```
Reflect on the process we just completed.
- What worked well in how we approached this?
- Where did the reasoning go off-track or require correction?
- What prompt structure or constraint would have gotten us here faster?
- What should we do differently next time?
```
Save Claude's answer as a system prompt seed for the next session.

---

## Quick Reference: Full Interaction Template

For high-stakes tasks, use this as a master prompt scaffold:

```
[WHY] Context: This is for [audience]. The goal is [outcome]. This matters because [stakes].

[WHAT] Facts & constraints locked in:
- [constraint 1]
- [constraint 2]

[HOW] Task: Please [specific action] for the specific case of [X].
Show your reasoning step by step.

[ATTENTION] Focus only on [scope]. Ignore [irrelevant dimension].

[GENERATION] Before using any template: propose two approaches and explain tradeoffs.
I'll then tell you which direction to develop fully.
```

---

## Applying This Skill in Conversation

When a user comes with a task, your role is to:

1. **Diagnose** — What's making this hard? Vague goal (→ WHY phase), missing facts
   (→ WHAT phase), shallow output (→ Actor-Critic or Generation), drift (→ Consolidate)?

2. **Prescribe** — Pick the one or two interventions that match the problem.
   Don't dump all frameworks on the user at once.

3. **Execute** — Either restructure their prompt using the patterns above, or
   walk them through the cycle interactively.

4. **Close** — Offer a Reflection prompt at the end of complex tasks so the
   user can save the learnings for next time.

See `references/prompt-patterns.md` for a copy-pasteable library of all prompt
patterns organized by use case.
