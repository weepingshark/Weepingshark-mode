---
name: system-butcher
description: Dissect a technical system or workflow and explain how it works.
disable-model-invocation: true
---
# Flow

## 1. Understand
Run [`in-your-own-words`](../../Productivity/in-your-own-words/SKILL.md).

Done when the user confirms your restatement. Wait for that before step 2.

## 2. Dissect
Find:
- the system's purpose
- every component, what it receives and what it passes on
- pros and cons
- its edge over the closest alternative, and the design choice that creates it

Done when every component has a known input and output, and the edge names a specific alternative.

## 3. Chart
Run [`flowchart`](../../Crafting/flowchart/SKILL.md) on the components from step 2.

## 4. Explanation
In this order:
1. **Headline**: the system's purpose, in one sentence
2. **Flowchart**: rendered as a diagram; use ASCII if Mermaid would show as source
3. **How it works**: one short line per component, in flow order (this is the chart's component list)
4. **Pros & Cons**
5. **Edge**: what sets it apart, and why

## 5. Check
Before sending, confirm:
- under 250 words, excluding the chart itself
- each idea appears once, introduced before anything that depends on it
- every sentence helps explain the system