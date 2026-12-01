# Testing strategy: discussion context

Draft for `notes/testing-strategy/context.md` in `enekesabel/dev-env` (box only for now). Prepared 2026-12-01.
Links over copies: follow the links for the full text. X posts are `https://x.com/enekes_abel/status/<id>`.

## Purpose

This is a **discussion thread with Ábel, not a build**. The goal is to sharpen his testing strategy before any skill work.

- Read this file and the linked sources.
- Play the philosophy back in his own words, say where you think it is thin or inconsistent, and ask the questions at the bottom.
- Do **not** write or edit skills, open PRs, or change repos until Ábel steers. Notes in `notes/testing-strategy/` are fine if he asks for them.
- Voice: he argues from his own practice ("I keep…", "I'd suggest also…"), is anti-hype, wants specific examples over slogans, and disagrees with absolutes.

Access: `skills-private` is a private repo and `ayme-labs/ayme-videos` is a private org repo. If the thread cannot read them, it needs GitHub access (for example `gh` logged in on Ábel's Mac). Local copies of the video sources are on the box in `/workspace/test-lanes-video/`.

## 1. His testing philosophy, in his terms

Sources: Pulse's index `best-takes.md`, his own posts, and the alignment notes in `/workspace/dev-context/skills-alignment-2026-12-01.md`.

1. **No absolutes; test each requirement at the highest seam that can verify it.**
   E2E pierces the whole stack once per main user flow, success and failure paths (**depth**). Unit and component tests at the seams cover edge cases and conditions e2e can't reach without faking everything, such as a dropped WebSocket, a retried request or a read after a write (**breadth**). Integration tests sit at the infra adapters.
   - 13 Oct: [lanes thread finale](https://x.com/enekes_abel/status/2110075701378666835), "a testing matrix, rather than absolutes that inevitably have gaps"
   - 13 Oct: [concrete edge cases e2e can't cause](https://x.com/enekes_abel/status/2110024816350617838)
   - 26 Nov: [e2e covers checkout, unit tests the rounding rules](https://x.com/enekes_abel/status/2125937628432511144)
2. **Unit does not mean smallest unit.** With deep modules and ports and adapters you can test the whole application layer, "like writing e2e test but without the flaky part".
   - 23 Sep: [reply to Matt Pocock](https://x.com/enekes_abel/status/2102735673866224124)
3. **Pick the lane per requirement while writing the spec.** Define lanes (what each really runs and protects, what it mocks) and mark every requirement with the lane that should protect it.
   - 29 Sep: [first full formulation, "the problem is not unit tests, it's bloated slop verifying incidental behavior of shallow modules"](https://x.com/enekes_abel/status/2104979461611348430)
   - 28 Nov: [weak tests come from lack of upfront alignment](https://x.com/enekes_abel/status/2126775921260589448)
4. **Intent is agreed up front, in the product's language.** Agents understand code but not intent. If code and tests come from the same prompt, they just agree with each other and the agent grades its own homework.
   - 22 Nov: [code and tests from the same prompt agree with each other](https://x.com/enekes_abel/status/2124539263182086483)
   - 5 Sep: [if a test reads like the code, it protects the code](https://x.com/enekes_abel/status/2096121466861338711)
5. **Specs live as issues for history; intent lives as tests**, "the only docs that signal when they go stale".
   - 30 Nov: [specs as issues, intent as tests](https://x.com/enekes_abel/status/2127363515711184954)
6. **Good tests absorb change instead of mirroring it.** A test should only change when the thing it promises changes. A changed test should mean changed behavior, confirmed by a human, ideally not the agent that wrote the feature.
   - 5 Sep: [good tests absorb change](https://x.com/enekes_abel/status/2096121466861338711)
   - 17 Nov: [don't lock tests, review changed ones](https://x.com/enekes_abel/status/2122809495982395876)
7. **Promise / contract / mechanics / change surface.** Make the Promise explicit: what is the test protecting, and what kind of system evolution should make it change? A high-value test states a product capability; a typical one states a technical detail.
   - 23 Sep: [test review at spec time, "Make the Promise explicit"](https://x.com/enekes_abel/status/2102654572917309854)
   - Blog: "The Contract Your Test Didn't Mean to Sign" (below)
8. **Signals → state → promise, via a translation layer.** Assert the promise, not today's signal. Name the state once (a page object method, `expect.poll`, a `toHaveState` matcher) so the DOM can change without the test changing.
   - 31 Oct: [the "(Deleted)" suffix becomes a red badge; name the state once](https://x.com/enekes_abel/status/2116535042734227748)
   - Blog: "Signals Are Not Guarantees" (below)
9. **Evidence over the agent's word.**
   - Before and after for every surface the change touches (UI, API, CLI), so decisions the agent made on his behalf show up as behavior changes. 20 Nov: [reply to PovilasKorop](https://x.com/enekes_abel/status/2123753022924710267).
   - One agent implements, a separate QA agent checks the new paths live, then writes the e2e test from that live check. 12 Nov: [reply to BHolmesDev](https://x.com/enekes_abel/status/2120844508929671618).
   - Whatever the agent checked in the browser must not vanish with the session. 22 Oct: [reply to Ted3unty](https://x.com/enekes_abel/status/2113330929426989189).
   - He tries to turn every fixed repro into an e2e or component test.
10. **Formal models are for design time only.** Their edge cases become ordinary tests, and the model isn't kept next to the code.
    - 16 Nov: [rebuilt the recorder with formal verification for upfront planning](https://x.com/enekes_abel/status/2122353175755628987)
    - 1 Dec (per Pulse only; no post link found in his fetched posts): on Stately's model-based testing he pushed back. E2E is for piercing the stack, not client-only details, and MBT fits the app or domain layer. Treat this as unverified until a link is found.

Related: his AGENTS.md position (checkable rules become lint, hooks or tests and leave AGENTS.md; AGENTS.md stays a lean index) is covered in the alignment notes and is not the focus of this thread. It matters here for one reason: lane definitions are probably "checkable" and so should live in a mechanism, not in prose.

## 2. Blog posts (abelenekes.com)

| Post | Date | One-line thesis |
|---|---|---|
| [The Contract Your Test Didn't Mean to Sign](https://www.abelenekes.com/p/the-contract-your-test-didn-t-mean-to-sign) | 24 Apr 2026 | A test is a contract for a promise. Brittleness comes from the contract being anchored to a layer (UI) that changes at a different pace than the promise, so first ask what the test promises and when it should change. A UI-scope test and an application-scope test protect different things, and neither is better. |
| [Signals Are Not Guarantees](https://www.abelenekes.com/p/signals-are-not-guarantees) | 9 Apr 2026 | E2E tests often assert signals (spinner gone, badge visible) instead of the promise. Name the three layers, signals, state and promise, and translate signals to state once, in one place (`toHaveState`, async queries), so the test changes only when the guarantee changes. |
| [Convergence Mechanisms: Confidence in the Age of Agentic Engineering](https://www.abelenekes.com/p/convergence-mechanisms-confidence-in-the-age-of-agentic-engineering) | 15 May 2026 | Change got cheap, confidence did not. A system is requirements (theoretical plane) expressed through artifacts (physical plane), and agents only see the physical one. Harden convergence mechanisms one step at a time: write down an unwritten rule, move a stale instruction into a check, turn a repeated review comment into a test, point to the source of truth. |

Also exists: [When Change Becomes Cheaper Than Commitment](https://www.abelenekes.com/p/when-change-becomes-cheaper-than-commitment) (12 Feb 2026), not read for this package.
Drafts and outlines are in the private repo `enekesabel/writing`, under `published/2026-04-24-contract-your-test-didnt-mean-to-sign/`, `published/2026-04-09-signals-are-not-guarantees/` and `published/2026-05-15-convergence-mechanisms/`. It also holds unpublished testing ideas in `drafts/e2e-tests-deserve-an-architecture/`, `drafts/tests-know-more-about-your-product/` and `ideas/business-level-e2e-contracts/`.

## 3. Test lanes video

There are two videos, and the repo has no video files: they are not in git (`.gitignore`) and are rendered from code.

- **Repo:** private [`ayme-labs/ayme-videos`](https://github.com/ayme-labs/ayme-videos), branch `main`, folder [`videos/2026-11-test-lanes/`](https://github.com/ayme-labs/ayme-videos/tree/main/videos/2026-11-test-lanes). It holds `copy.js` (every word on screen), `scene.js` (the drawing), `render.mjs` (Playwright → ffmpeg, 1080×1350, 60 fps) and a README with a beat table.
- **Post:** 22 Nov 2026, [x.com/enekes_abel/status/2124530697746669605](https://x.com/enekes_abel/status/2124530697746669605): "Instead of deleting all your unit tests, try this. Two architecture concepts that make testing decisions trivial." The video is 59.8 s, silent, 4:5.
  - Topic: Horizontal Layers and Vertical Slices. One e2e path per feature is enough for a simple flow. For a branching flow like Signup, the cases become plain-language requirements, and each requirement gets a lane (e2e for depth, component, unit and integration for breadth).
- **Companion video:** `videos/2026-11-testing-matrix/`, post 25 Nov, [x.com/enekes_abel/status/2125672381792600394](https://x.com/enekes_abel/status/2125672381792600394): "Instead of deleting uselesess tests written by AI stop creating them in the first place!" It is 57.8 s. It shows the agent's pile of 16 signup test files, then four steps: write layers and lanes down once (in AGENTS.md), align on requirements, pick a lane per requirement, and end with a testing matrix and one file per lane.
- **Lane naming used in the videos:**

  | Lane | File suffix | Runs | Mocks |
  |---|---|---|---|
  | e2e | `*.spec.ts` | everything | nothing |
  | component | `*.component.test.tsx` | View | Application |
  | unit | `*.unit.test.ts` | Application | Infrastructure |
  | integration | `*.integration.test.ts` | Infrastructure | nothing |

- **Box copies:** `/workspace/test-lanes-video/` has both mp4s as posted (1080×1350) and the `copy.js` and README of each video in `source/`.
- The thread can't watch video. Use the written summary below (plus `copy.js`).

### Video summary

**Test lanes (22 Nov, 59.8 s, https://x.com/enekes_abel/status/2124530697746669605).** Code is seen as horizontal layers (View, Application, Infrastructure) and features as vertical slices through them ("Like a post", "Signup"). Each feature goes all the way down and back to the user; that path is what an e2e test covers, and each feature should have one. Simple flows: probably enough. Branching flows (Signup: invalid email/password, Google, Facebook, email already used, email provider down, user saved, email sent) need more. "Before implementing it, align on the requirements with your agent," then pick a lane per requirement:
- e2e (runs View+Application+Infrastructure): 1 Sign up with email and password, 1 test
- component (runs View, mocks Application): 2 Google, 3 Facebook, 4 invalid email, 5 invalid password, 4 tests
- unit (runs Application, mocks Infrastructure): 2-7 incl. already used email, sign up even if email can't be sent, 6 tests
- integration (runs Infrastructure): 8 account saved, 9 user gets an email, 2 tests
"e2e for Depth, piercing through the stack. Variations can be checked in isolation, for Breadth." Close: "Make your architecture explicit, spell out your requirements, and testing decisions become obvious."

**Testing matrix (25 Nov, 57.8 s, https://x.com/enekes_abel/status/2125672381792600394).** Opens with agent "slop tests" (signupForm.test.tsx, emailRegex.test.ts, passwordStrength.test.ts, userDto.test.ts... 42 to 106 tests) collapsing to 4 files / 15 tests: tests/signup.spec.ts (1), src/signup/view/SignupForm.component.test.tsx (5), src/signup/application/signup.unit.test.ts (7), src/signup/infrastructure/signup.integration.test.ts (2). Steps: (1) AGENTS.md "## Layers" (View src/**/view/, Application src/**/application/, Infrastructure src/**/infrastructure/); (2) AGENTS.md "## Test lanes": e2e *.spec.ts runs everything mocks nothing; component *.component.test.tsx runs View mocks Application; unit *.unit.test.ts runs Application mocks Infrastructure; integration *.integration.test.ts runs Infrastructure mocks nothing; (3) specs/signup.md with a requirements x lanes matrix agreed before building; (4) agent writes the tests each requirement asks for, "not one for every shallow module it just invented." Adding "Sign up with Apple" shows a new row filling component+unit. Close: "Agree on what to test up front, and your agent has no tests to make up."

Note: these were generated from the posted mp4s (the repo holds only render source in ayme-labs/ayme-videos videos/2026-11-test-lanes and 2026-11-testing-matrix; copy.js has every caption verbatim).


## 4. Existing skill work: `test-design` in skills-private

Private repo [`enekesabel/skills-private`](https://github.com/enekesabel/skills-private). Skill path `skills/test-design/` (`SKILL.md`, `references/design.md`, `principles.md`, `review.md`). It is not in dev-env, and `skills.txt` does not pull from skills-private.

- [#8](https://github.com/enekesabel/skills-private/pull/8), branch `test-design-update`, open, 23 Sep: completion criteria, proportional review output and batching for big suites. Changes `skills/test-design/references/review.md`. Mergeable, no CI, no review.
- [#13](https://github.com/enekesabel/skills-private/pull/13), branch `test-design-findings`, draft, stacked on #8, last push 19 Oct: a test's Promise read from its name and describe path only; every issue needs a concrete failure scenario and must survive refutation; three finding kinds (misses a bug, breaks without cause, misleads); a new Spec Coverage section; output ranked worst-first. It also contains [`skills/test-design/references/scratch.md`](https://github.com/enekesabel/skills-private/blob/test-design-findings/skills/test-design/references/scratch.md), his 303-line working notes on test anatomy, lanes and examples.
- [#10](https://github.com/enekesabel/skills-private/pull/10), closed unmerged on 27 Sep, branch `claude/project-thread-6mhflp`: adds [`skills/test-design/references/suite.md`](https://github.com/enekesabel/skills-private/blob/claude/project-thread-6mhflp/skills/test-design/references/suite.md), a suite-level workflow with a lane map (Real / Mocked / Can promise / Cannot promise), one anchor test plus feature tests, a screenshot lane, a manual test for judgment, and gap analysis. It is the closest thing to his lane posts inside a skill and never reached main.

### Known drift against his X philosophy

1. **Scope conflict.** His own `scratch.md` lists what he doesn't want the skill to do: dictate test architecture, deal with testing strategy, deal with test lanes, and check whether all cases are covered (spec completeness). Yet #13 adds Spec Coverage and closed #10 added lanes and gap analysis. His X posts put lanes and spec-time requirements in the spec stage, not at review time.
2. **No before/after evidence.** No run on a real suite, no Evidence section, no CI. His later PRs (for example agentic-playwright #2) all have one.
3. **Missing highest-seam rule.** Nothing says "pick the highest seam that can verify the requirement".
4. **Missing signals → state → promise example** (`toHaveState` / `expect.poll`), though the vocabulary of Promise, Contract and Mechanics is already his.
5. **#13 ships private `scratch.md`.** It should not ship in the PR.
6. **No "unit ≠ smallest unit" guidance** tied to deep modules and ports and adapters.
7. Size discipline: `principles.md` is about 17.5 KB, large compared with his AGENTS.md cuts in ayme.

## 5. Architecture references

- Branch [`codebase-architecture`](https://github.com/enekesabel/dev-env/tree/codebase-architecture) in `enekesabel/dev-env`: [`skills/codebase-architecture/scratch.md`](https://github.com/enekesabel/dev-env/blob/codebase-architecture/skills/codebase-architecture/scratch.md), 19 Oct draft. It is about how the system shows up in the code: vertical slices and horizontal layers made explicit and enforced by rules, not one forced folder tree; stereotypes such as ports and adapters, core and use cases.
  - **Evolution ladder:** first an **application interface**, so you can test the real app end to end; then **explicit composition**, which opens up the lower test seams (unit and component at the application layer).
  - It stops mid-sentence and has no checks yet. This is the highest-seam testing idea applied to architecture.
- Finished sibling: [`skills/system-architecture/`](https://github.com/enekesabel/dev-env/tree/main/skills/system-architecture) in dev-env (how the system runs: C4 zoom levels, 4+1 lenses).
- The lane videos assume this architecture: View / Application / Infrastructure layers under vertical feature slices, with folders like `src/signup/{view,application,infrastructure}`.

## 6. Open questions to start the discussion

1. **Where do lanes belong: spec time, review time, or both?** His `scratch.md` says the test-design skill shouldn't handle lanes or spec coverage, but his X posts say to pick lanes while writing the spec. Is lane choice a separate spec-time skill (starting from #10's `suite.md`), and does test-design then only judge an existing test against its declared lane?
2. **How is "highest seam that can verify it" decided?** The posts give examples (checkout via e2e, rounding via unit) but no rule. Is it a decision procedure, such as "cheapest lane that can fail for this reason", and how would an agent apply it to a requirement it has never seen?
3. **What do the lane definitions depend on?** The videos assume View / Application / Infrastructure layers and fixed file suffixes. What does the strategy say for a repo without that architecture, and is the ladder in `codebase-architecture` (application interface first, then explicit composition) a prerequisite?
4. **Which parts of the strategy can be a mechanism instead of prose?** By his own rule, checkable things leave AGENTS.md. Candidates: lane names as file suffixes with a lint or CI check, a matrix check that every spec requirement maps to a test, the `toHaveState` matcher. What stays as judgment in a skill?
5. **How much evidence is enough for a requirement?** He wants before and after per surface, and the QA agent's live check turned into e2e. When is a live check enough without a durable test, and what does the "anchor test" in #10 add to that?
6. **Who guards intent when the agent writes the tests?** Test cases are agreed in the spec in product language. How does the agent check its tests against that spec without grading its own homework? Is a separate reviewer agent, or a human changing a test, part of the policy?
7. **What would make this skill finished?** The drift list suggests: run it on one real suite (ayme's e2e or `ayme-testing-recipes`), add the highest-seam rule and a signals → state → promise example, drop Spec Coverage and `scratch.md` from #13. Is that the right first slice, or should he start from the strategy (a one-page statement) and let the skills follow?
