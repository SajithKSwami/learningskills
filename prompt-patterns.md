# Prompt Patterns Library
Copy-pasteable prompts organized by use case. Fill in [brackets].

---

## Starting a Complex Task

### Full 4MAT Scaffold
```
Context: This output is for [audience]. The goal is [outcome]. It matters because [stakes].

Facts locked in:
- [constraint 1]
- [constraint 2]

Task: [specific action] for [specific case X]. Show your reasoning step by step.

Focus only on [scope]. Ignore [what to exclude].

Before producing a final answer, propose two approaches and explain the tradeoff.
I'll tell you which to develop.
```

### Lightweight Context Setup (WHY + WHAT)
```
Before you respond, here's the context:
- Audience: [who]
- Goal: [what outcome]
- Key constraint: [non-negotiable]
Keep this in mind throughout. Confirm you've captured it.
```

---

## Improving a Response Already Given

### Actor-Critic (shallow or first-draft output)
```
Now act as a critic of your previous response.
Identify the three weakest points or logical gaps.
Rewrite the response to address each one. Mark what changed.
```

### Error Correction (specific mistake)
```
There's an error in [section/step]: you assumed [X].
The correct assumption is [Y] because [reason].
Revise only that section. Keep everything else unchanged.
```

### Deepen with Elaboration
```
Explain that back to me in plain language as if I've never encountered this topic.
Then give me a concrete analogy from [an unrelated field] to confirm you've understood it.
```

---

## Creative & Strategic Problems

### Cross-Domain Interleaving
```
Analyze this problem from two perspectives simultaneously:
1. [Field A — e.g., ecology, jazz, urban planning]
2. [Field B — e.g., game theory, surgery, improv comedy]
What principles from each suggest about the best approach?
```

### Stress-Test the Answer (What If)
```
What are the three conditions under which your answer would be completely wrong?
Now rewrite your recommendation to be robust to at least two of those conditions.
```

### Weak Assumption Reversal
```
What is the single most important assumption underlying your answer?
Now rewrite the answer with that assumption removed or reversed.
```

---

## Long Conversation Management

### Consolidation Reset
```
Pause. Before continuing, summarize:
1. Our core goal
2. Key decisions locked in
3. Active constraints
4. What still needs to be resolved
Use this as your working memory for everything that follows.
```

### Attention Filter
```
From this point forward: focus only on [specific scope].
Do not reference [topic X]. Ignore [Y dimension] entirely.
```

---

## Wrapping Up a Session

### Reflection Debrief
```
Reflect on the work we just did together.
- What in our approach worked well?
- Where did the reasoning require the most correction?
- What prompt or constraint would have gotten us here faster?
- What should we do differently next time?
```

### Save as Seed Prompt
```
Distill everything we've established — goal, constraints, decisions, tone —
into a single system prompt I can paste at the start of our next conversation
to pick up exactly where we left off.
```

---

## Specialized Patterns

### For Writing Tasks
```
[WHY] This piece is for [audience]. Tone: [register]. Goal: [what reader should feel/do].
[WHAT] Key points that must appear: [list]. Must avoid: [list].
[GENERATION] Draft three opening paragraphs with different hooks. I'll choose one to develop.
```

### For Code Tasks
```
[WHY] This code runs in [environment] for [user type] doing [task].
[WHAT] Constraints: [language, library, performance requirement].
[HOW] Write the function. Add inline comments explaining non-obvious choices.
[CRITIC] Review your own code for edge cases and security issues before I see it.
```

### For Analysis Tasks
```
[WHY] I need to make a decision about [X] by [deadline]. Audience: [stakeholders].
[WHAT] Data available: [list]. Assumptions I've already made: [list].
[INTERLEAVE] Analyze this using both [framework A] and [framework B].
[WHAT IF] What would change if [key variable] were 2x larger / smaller?
```
