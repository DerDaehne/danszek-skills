---
description: Designing a test for behaviour when an optional module is missing loads the testing skill.
tags: [trigger, testing]
max_turns: 4
allowed_tools: [Read, Glob, Grep, Skill]
---

Our app falls back to a plain list when the optional charting module is not installed. I want a test that proves the fallback works. How should I set that test up so that it really proves it?
