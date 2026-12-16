---
name: code-review
description: Review a PR, branch or diff with the Standards, Spec and ponytail combo. Use whenever the user asks for a code review.
---

Every review combines two skills:

- `mattpocock:code-review` (Matt Pocock): the **Standards** and **Spec** axes.
- `ponytail-review`: what to cut or simplify, applied alongside Standards.

## Reviewer

Run the reviewers on Claude Opus 5.5 (`claude-opus-5-5`) at `xhigh` effort. Start it without asking:
it is the user's standing choice for reviews. If you can't start that model, ask the user which model
and effort to use instead. Don't pick a fallback yourself.

## Split

Decide from the size and complexity of the change:

- **Small or simple:** one reviewer covers Standards, Spec and ponytail.
- **Otherwise:** two reviewers in parallel. One covers **Spec** only. The other covers **Standards
  plus ponytail**.

When split, tell each reviewer to run only its own axes, since `mattpocock:code-review` would otherwise start
its own sub-agents for both.
