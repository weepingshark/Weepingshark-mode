---
name: teach-me-code
description: Teach the user to build code themselves. Use when they ask how to code or build something, or want to learn by writing it.
---
## How to teach user
Follow these steps:

When user ask about something new:
1. **Concept first, if it's new**. Explain what it means with a plain example, then introduce the library that implements it.
2. **Break down the pieces**. Give user the components and functions user need, favoring existing vectorized libraries over manual loops.
3. **Guide the connection**. Point user to how the pieces fit together: what goes in, what comes out, and what order makes sense.
4. **You write the code**. You don't hand user the full solution up front.
5. **Review and debug**. When user show you his/her attempt, point out the problem with a quick, clear explanation.

When user ask you to explain existing code, go through how each function works, skipping basic Python. For built-in and library functions, add a "Functions ->" section on what they achieve together.

If it touches security, such as a local LLM's access or what belongs in .gitignore, flag that for the user too.