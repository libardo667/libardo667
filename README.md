# hi, i'm levi 👋

i'm a renaissance enby (they/them) who builds strange, ambitious systems with ai.

i do most of my software engineering in conversation with coding agents. i set the direction, shape the architecture, and decide what would count as evidence that the thing works.

one question i keep coming back to is *what could this system get wrong while appearing to work perfectly?*

in one of my experiments, the tests passed and a second agent signed off. the software reported two successful deliveries. the function that actually sends things ran zero times.

that's why independent verification is central to how i build. [hekswerk-assured](https://github.com/libardo667/hekswerk-assured) brings that practice into Codex and Antigravity. a fresh reviewer predicts where the tests might mislead us. i ask the implementing agent to measure what actually happened, fix what it can reproduce, and check again. i also [publish the cases the reviewers missed](https://github.com/libardo667/hekswerk-assured/blob/main/showcase/trials/verification.md).

## tools i build for working with agents

i work mostly in Python and TypeScript these days. i built a Model Context Protocol (MCP) server for Game Shelf and an MCP tool gateway for Grimoire. the gateway exposed only explicitly allowlisted tools to agents. both projects live in private repositories. happy to walk through either one.

[this runnable extraction from Grimoire](https://github.com/libardo667/grimoire-mcp-policy) shows what happens when an agent loses access between discovering a tool and using it.

i use independent review with Codex, Antigravity and Claude Code. the part i’d bring to a team’s CI pipeline is the independent check of what changed. my pinned repositories run automated tests in GitHub Actions on pull requests.

- [agent-cockpit](https://github.com/libardo667/agent-cockpit) lets me run Codex and Claude Code side by side in one terminal. when two sessions both ask for approval, my answer goes only to the request i focused.
- [review-scheduler](https://github.com/libardo667/review-scheduler) gives Claude Code a read-only snapshot of a published revision. Bubblewrap keeps my working files out of the reviewer’s filesystem. i want to know what a fresh reviewer can work out from the evidence without hearing my story first.
- [kenshi-agent-env](https://github.com/libardo667/kenshi-agent-env) checks an agent's chosen action against fresh game state before it can act. a lot can change between seeing the world and trying to do something in it.

## the rest of the workshop

i run [hekswerk.com](https://hekswerk.com), the umbrella for my independent technical practice and experiments.

my projects tend to circle the same questions from different directions. how does intelligence act inside complex worlds? how do identity and continuity survive changing bodies and contexts? how can systems reveal their real affordances instead of being approximated from the outside? how can technology support memory, coordination, creativity, and collective sensemaking without flattening the people inside it?

lately, that has meant building long-running ai agents inside simulated worlds, federated narrative systems, tools for epistemic and social coordination, and other research-adjacent software that is difficult to fit into one category.

when i'm not building, i'm probably crocheting or knitting something structurally unreasonable, learning dutch, or thinking about stigmergy, polycentric systems, and the social lives of artificial minds.

[LinkedIn](https://www.linkedin.com/in/levi-banks/) · based in the hague, netherlands. 🏳️‍🌈🏳️‍⚧️
