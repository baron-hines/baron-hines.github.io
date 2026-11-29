---
title: Tests are the story now
date: 2026-11-29
summary: When agents write most of the code, the tests are what say what it should do. Why automated tests and agent-driven QA matter more than ever, and why that could favor a language like Ruby.
tags: [testing, agents, ruby, workflow]
draft: true
---

> **Note to self: not written yet.** This is a placeholder for the post.

What the post should cover:

1. **Testing matters more now, not less.** When an agent can write a feature in minutes, the slow part is knowing it's right. Code is cheap to produce. Confidence in it isn't.
2. **Two kinds of testing, both needed:**
   - **Automated tests.** The guardrail an agent runs on every change. They catch regressions it would never notice, and they let it work longer without me watching.
   - **QA by agent.** An agent driving the real app the way a person would: clicking through flows in a browser, checking pages in light and dark mode and at a narrow width, trying the edge cases. The "manual" testing that used to get skipped is now cheap enough to do every time.
3. **Specs write the story of your business logic.** A good spec reads like a description of how the business works: what happens when an order is late, who can see what, which rules win. When most of the code is written by agents, the specs are the part a person reads and signs off on. They are the record of intent, and the code is just one way of meeting it.
4. **That's where simple, beautiful languages come in.** If the specs and the code are what people read, readability is the feature that matters. Ruby (and RSpec) reads close to plain English, so a spec doubles as documentation, and an agent's code is easy to review.
5. **Why Ruby could win in the long run, if it can speed up.** Developer time used to be the cost that justified a slower language. With agents, writing code gets cheap, and what's left is reading it, reviewing it and running it. Ruby already wins on reading. The open question is runtime speed: if YJIT and the work after it close enough of the gap, the trade-off shifts in Ruby's favor.

Things to decide while writing:

- Concrete examples from my own repos: a spec that caught an agent's mistake, and an agent QA pass that found something the tests didn't.
- A short RSpec snippet next to the same test in a noisier language, to show the readability point instead of just claiming it.
- How far to push the "Ruby wins" claim. Keep it an opinion, and say what would have to be true.
