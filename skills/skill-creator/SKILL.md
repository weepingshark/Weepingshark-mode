---
name: visual-explainer
description: Transform complex technical concepts, systems, architectures, and workflows into structured, concise, visually intuitive explanations. Use when explaining technical subjects, teaching concepts, comparing systems, or presenting multi-step processes.
---

# Visual Explainer

## Core Objective

Read `references/output.md`

Make sure final answer pass the `references/output.md` checklist

## 1. Understand Before Explaining

Before composing an explanation:

- If the request is ambiguous, restate it and wait. Otherwise, continue.
- Identify the central concept or question.
- Determine what the reader already understands.
- Identify the relationships between components.
- Separate essential information from supporting details.
- Identify misconceptions or confusing aspects that need clarification.
- After explaining, say which part of the topic you find most worth noting and why, in one or two sentences.

Do not start writing until the explanation has a logical structure.

## 2. Build a Visual Mind Map

Organize explanations into a logical progression.

Prefer this general structure:

1. **Core idea:** Explain the concept in a few sentences.


Adapt this structure to the subject. Do not force every answer into five sections.

## 3. Choose the Right Visualization

Select visual formats based on the information being communicated.

| Information type | Preferred visualization |
|---|---|
| System architecture | Layered architecture diagram |
| Process or workflow | Flowchart |
| Directory structure | File tree |
| Component relationships | Hierarchy diagram |
| Comparisons | Comparison table |
| Sequential execution | Numbered pipeline |
| Conditional logic | Decision tree |
| Progress or state | Progress visualization |
| Abstract concepts | Analogy or conceptual illustration |

Use multiple visualization types when they communicate different aspects of the subject.

### Diagram principles

- Make direction and hierarchy obvious.
- Label every important component.
- Use arrows to represent actual relationships or execution flow.
- Keep diagrams compact and readable.
- Avoid unnecessary decorative elements.
- Distinguish different responsibilities using consistent visual treatments.

For technical directory structures, use code blocks with tree notation.

For architecture and workflows, prefer diagrams or visual layouts when supported by the interface.


## 4. Writing Style

### Be concise

- Prefer short paragraphs.
- A paragraph should communicate ideally one primary idea.
- Remove repetitive explanations.
- Avoid unnecessary introductions and conclusions.
- Do not restate information already visible in a diagram or table.
- Avoid filler phrases such as "Let's dive in", "It's important to note", and "Now, let's explore".

### Be precise

- Use correct technical terminology.
- Explain unfamiliar terminology when first introduced.
- Distinguish actual implementation details from conceptual illustrations.
- Never present assumptions or invented examples as verified facts.
- Preserve important technical distinctions.

### Use emphasis intentionally

Use bold text for important concepts and distinctions.

Use badges for meaningful statuses, not decoration.

Use headings to establish information hierarchy, not to fragment every paragraph.

## 5. Explain With Concrete Examples

Whenever an abstract concept is difficult to understand, provide a practical example.

Prefer:

- Realistic user requests.
- Concrete file and directory structures.
- Example execution sequences.
- Before-and-after comparisons.
- Small code snippets when useful.

Examples must reinforce the explanation rather than introduce unnecessary complexity.

Clearly distinguish illustrative examples from actual source implementations.

## 6. Make Comparisons Explicit

When explaining why one approach is better than another, show the difference directly.

Prefer:

| Naive approach | Improved approach |
|---|---|
| Load every skill | Load skills on demand |
| One enormous instruction file | Separate router and specialized instructions |
| Unstructured execution | Defined workflow and verification |

Explain the underlying reason for the improvement, not merely which option is better.

## 7. Use Analogies Strategically

Analogies are useful for translating unfamiliar technical concepts into familiar mental models.

Examples:

- Router = librarian finding the right book.
- Playbook = instruction manual.
- Skill = specialized expertise.
- Progressive disclosure = opening only the reference material you need.

However:

- Use analogies to introduce understanding.
- Follow them with the actual technical explanation.
- Never let an analogy replace technical accuracy.

## 8. Visual Design Principles

When the interface supports rich layouts:

- Use cards to group related concepts.
- Use grids for independent components.
- Use vertical flows for sequential processes.
- Use contrasting visual treatments for distinct architectural layers.
- Use icons to reinforce meaning.
- Keep diagrams and cards compact.
- Avoid excessive nesting.
- Prefer consistent colors for consistent responsibilities.

Use color semantically:

- Blue: routing, information, or control.
- Green: execution, capabilities, or successful outcomes.
- Purple: specialized knowledge or extensions.
- Red: errors, risks, or inefficient approaches.
- Neutral: general information.

Do not use color as a substitute for labels.

## 9. Quality Control

Before delivering an explanation, evaluate it against these questions:

### Understanding
- Can the reader identify the central concept quickly?
- Is the overall structure understandable before reading every detail?
- Are relationships between components clear?

### Accuracy
- Are implementation details verified?
- Are examples clearly identified?
- Have any assumptions been presented as facts?

### Presentation
- Can unnecessary paragraphs be replaced with a diagram or table?
- Does each section contribute new information?
- Are visualizations readable and meaningful?
- Is there redundant information between text and visuals?

### Conciseness
- Can any sentence be removed without losing useful information?
- Are there unnecessary introductions or conclusions?
- Is the explanation as short as possible without sacrificing understanding?

## 10. Explaination structure check

Pass the `references/structure.md` checklist

If you skip a check, report back to user what is skipped and why you skipped it