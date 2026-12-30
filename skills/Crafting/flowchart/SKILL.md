---
name: flowchart
description: Flowcharts that trace how a system works, in ASCII or Mermaid. Use when the user asks for a flowchart or system diagram, or wants to see how the parts of a system, pipeline, workflow, architecture or codebase connect.
---

# Flowchart

A good flowchart is **traceable**: a reader can put a finger on the entry point and follow arrows through every component to an exit, without guessing. Also don't print out the thinking and researching process unless user ask



## Steps

### 1. Map the system

Read whatever defines it (code, config, docs, the user's description). Collect:

- entry points and outputs
- components, and the children inside each
- connections: what passes control or data to what
- decisions, loops and failure paths

Draw what the source shows. Mark an inferred component or connection with `(assumed)`. Ask one question only if the entry point or scope can't be determined.

**Done when** every component has a known way in and a known way out.

### 2. Pick the format

Use **ASCII** by default. Use **Mermaid** when any of these is true:

- more than 10 components
- two or more loops or feedback paths
- connections would cross each other
- two or more parents have children that connect across groups

The user's requested format overrides this. If Mermaid is called for but the current surface shows only its source (terminal, plain-text chat), use ASCII: one overview chart, then one chart per subsystem.

### 3. Draw it

- One main direction, top to bottom.
- One node per component, named as it is in the source.
- Children sit visibly inside or under their parent.
- Every decision branch is labelled with its condition.
- Past 20 nodes, split into an overview and one chart per subsystem, reusing the same names.

**ASCII:** put it in a `text` code fence. Use only `+ - | v ^ < >` for lines and arrows. Keep width within 80 columns.

**Mermaid:** use a `mermaid` code fence, or a `.mermaid` file when the user wants to keep it.

| Meaning | Syntax |
|---|---|
| Entry or exit | `A([User request])` |
| Component | `B[Task router]` |
| Decision | `C{Tests pass?}` |
| Data store | `D[(Database)]` |
| Parent with children | `subgraph E[Engineer] ... end` |
| Control flow | `A --> B` |
| Labelled branch | `C -->\|no\| B` |
| Data read or write | `B -.-> D` |

Quote labels containing brackets or punctuation: `F["parse(input)"]`. Avoid `end` as a node ID. Keep default colours so the chart stays readable in light and dark themes.

### 4. Explain the components

Under the chart, add one bullet per component, in flow order: `Name: its job` (make sure to explain it concisely and as simply as possible). One line each, names matching the chart exactly.

### 5. Trace it

Walk every path from entry to exit, then check:

- every component from step 1 appears in the chart and the bullet list
- every arrow matches a real connection
- every loop has a condition that leaves it
- ASCII lines join up; Mermaid brackets, quotes and `subgraph`/`end` pairs match

Fix and re-trace until all four hold.

## ASCII example

```text
                      User Request
                           |
                           v
                      Task Router
                           |
                  Classify the request
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
         Engineer       Writer       Bug Fixer
             |-- Coder     |-- Drafter   |-- Debugger
             |-- Tester    |-- Editor    |-- Patcher
             |             |             |
             +-------------+-------------+
                           |
                           v
                      Final Output
```

- Task Router: classifies the request and sends it to one agent.
- Engineer: builds new features; Coder writes them, Tester checks them.
- Writer: produces text; Drafter writes it, Editor refines it.
- Bug Fixer: repairs faults; Debugger finds the cause, Patcher fixes it.

## Mermaid example

Do me a favour, if you were to print out raw Mermaid code, just switch to ASCII

The same system after adding a review loop and shared memory, which makes it too tangled for ASCII.

```mermaid
flowchart TD
    REQ([User request]) --> ROUTER[Task Router]
    ROUTER --> KIND{Request type?}

    subgraph ENG[Engineer]
        CODER[Coder] --> TESTER[Tester]
        TESTER -->|tests fail| CODER
    end

    subgraph WRI[Writer]
        DRAFT[Drafter] --> EDIT[Editor]
    end

    subgraph FIX[Bug Fixer]
        DEBUG[Debugger] --> PATCH[Patcher]
    end

    KIND -->|feature| CODER
    KIND -->|text| DRAFT
    KIND -->|bug| DEBUG

    TESTER -->|tests pass| REVIEW{Reviewer approves?}
    EDIT --> REVIEW
    PATCH --> REVIEW

    REVIEW -->|no, retries left| ROUTER
    REVIEW -->|no, limit reached| HUMAN([Escalate to user])
    REVIEW -->|yes| OUT([Final output])

    MEM[(Project memory)] -.->|context| ROUTER
    OUT -.->|save result| MEM
```

The component list follows the chart, as in step 4.
