# Critical-thinking prompt set

Companion to *Software Engineering with AI*, Chapters 2.5, 8.4, 19.4, and 21.1 (v37, December 2026).
These prompts keep you in the "offloading" position on the spectrum and out of "surrender". Adapted from
Addy Osmani, "Critical thinking when agents do the work" (November 2026), and the Claude Code team's review guidance.

## 1. Hypothesis-first

Before you send the prompt, write one or two lines in your own words:

```
My guess: <what I think the answer / cause / design is>
What would prove me wrong: <the observation or test that would falsify it>
```

Then ask. Compare the agent's answer to your guess before accepting it.

## 2. Decisions and assumptions (PR template field, Chapter 21.1)

```
Before I open the PR, list every decision you made on my behalf in this session:
- defaults you chose (timeouts, limits, ordering, error behavior)
- anything you decided was out of scope, and why
- any requirement you reinterpreted when two of them conflicted
- assumptions about data shape, permissions, environment, or feature flags
One line each. Do not summarize what went well; list only the decisions.
```

## 3. Change report with a quiz (long sessions)

```
Write a short report on this change for the author: what changed, why, and where the risk is.
End it with five quiz questions about specific lines or decisions in the diff that I should be
able to answer if I understand this change. Do not include the answers.
```

## 4. Evidence before summary (Chapter 8.4)

```
Before your summary, show me the exact commands you ran to verify this change and their full
output. Then tell me what those checks prove and, separately, what they do not prove.
```

## 5. Did I miss anything?

Run in a fresh-context subagent, given only the original issue and the final diff:

```
Here is the original issue and the final diff. You have not seen the session that produced it.
What did we miss? Consider: requirements not met, edge cases, error paths, tests that would pass
even if the feature were wrong, and anything a maintainer would ask about in six months.
```

## 6. Interview me (intent debt, Chapter 19.4)

```
I want to delegate the task below, but I suspect my brief is incomplete. Before doing any work,
interview me: ask one question at a time about whatever you would otherwise have to guess
(audience, scope, out-of-scope items, definition of done, constraints). Stop when you could
write an agent-ready issue without assumptions, then write it.
```

Rule of thumb: if the second round of corrections hasn't gotten you there, stop tweaking and rewrite the prompt.

## 7. Counter-argument

Use a model from a different family when you can:

```
Here is my position and my reasoning. Argue the opposite as strongly as you honestly can.
Then list the two pieces of evidence that would most change my mind.
```
