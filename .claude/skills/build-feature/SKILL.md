---
description: Build a feature using the planner, implementer and reviewer subagents
argument-hint: [feature request]
disable-model-invocation: true
---

Build this feature: $ARGUMENTS

1. Pick a short kebab-case name for the feature. Use the planner subagent to
   write a plan to plans/<name>.md.
2. Show me the plan summary and wait for me to approve it before continuing.
3. Use the implementer subagent to implement plans/<name>.md.
4. Use the reviewer subagent to review the implementation against
   plans/<name>.md. Pass on any deviations the implementer reported.
5. If the verdict is CHANGES NEEDED, send the reviewer's problems to the
   implementer, then review again. Stop after two rounds and tell me what's
   left.
6. When the reviewer approves, give me a short summary of what was built.
