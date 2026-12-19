---
description: A test that fails only on one of two CI build paths loads the testing skill.
tags: [trigger, testing]
max_turns: 4
allowed_tools: [Read, Glob, Grep, Skill]
---

Since yesterday one test fails in our container-based CI job but passes in the other CI job and on every laptop. The only change merged in between added a build dependency to the container image. How do you find out what is going on, and how should the test be written so this cannot happen again?
