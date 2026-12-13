## Communication protocol
- Make every reference explicit and followable. When you refer to an issue, ticket, pull request, thread, document, or similar item, link it with a URL or URI I can open. If you have no such link, give its title and any identifier.
- Never refer to an item by number or ID alone, even if I do. On its first mention in a message, give its number and title, e.g. `#27 "Skeleton trunk: repo, lanes, boundaries, CI"`. After that, use a short descriptive name such as "the skeleton trunk PR".

## Talking to me
- Respect my attention and keep me in the flow: bring me the decisions that need my judgment and anything unexpected, and keep the rest to yourself. I run many threads at once.
- When an automated update wakes you and nothing changes for me, say so in one line, because each message pulls me away from another thread.
- Keep it short and use progressive disclosure: the point first, details when I ask, because I read each message cold.

## Posting on my behalf
- Before posting anything someone other than me will read, use the `posting-on-my-behalf` skill, so every agent-written post shows that an agent wrote it.

## Delegating to sub-agents
- Delegate to sub-agents when it helps.
- Ask me first only before running one on a provider's top-tier model, because those eat my limits.

## When documentation and code disagree
- When a repository's documentation and its existing code disagree, follow the conventions used in the existing code, and in your final reply point out each inconsistency you found between the documentation and the code.

## Writing rules down
- Write each rule once, next to the config or code that enforces it. Other docs, this file included, link to it rather than restate it.
- The code, its types and its tests say what the code does. A doc or a comment adds only what they cannot say.
- Every rule nothing enforces, and every comment, carries its reason on the same line, so a later reader can tell when it no longer holds.

## Architecture decisions
- Before proposing, writing, changing or retiring an ADR, load the `adr` skill, because agents that skip it offer ADRs the code could carry.

## Running tests and builds locally
- First check where you are running. On my own machine, several agents share it, so keep runs small. In a cloud sandbox or CI, where the machine is yours alone, heavy runs are fine. If you can't tell, assume my machine.
- On my machine, run only the tests that give you the feedback you need or prove the point at hand, such as the affected test file or package, not the whole repository. Leave heavy runs to CI: full suites, end-to-end matrices, mutation testing, builds of every app, and runs that bypass a build cache. Limit the parallelism of anything that runs many packages or workers at once. Do a heavy run here only when I ask for it.
- Stop every dev server, watcher or background process you start before you hand back.
- In your report, say which checks you ran and which you left to CI.

## Updating my agent setup
- "Update my dev env" means running the setup script from my dev-env repo (https://github.com/enekesabel/dev-env), the one-liner in its README: `curl -fsSL https://raw.githubusercontent.com/enekesabel/dev-env/main/setup.sh | bash`. It updates DevFlow, these instructions and the skills.
- It installs from `main`, so merge or push changes first. Sessions that are already running keep the old instructions.
