hi, i'm bosco. i build small open-source tools for ai coding agents, for the problems i keep hitting when i hand real work to claude code, codex and cursor.

**start here: the core of my own agent stack** (the rest of what i use is in the table below)

- [mcp-commonplace](https://github.com/boscofoulsham/mcp-commonplace): one shared memory for every ai agent i use (a remote mcp server on cloudflare workers)
- [operator-skills](https://github.com/boscofoulsham/operator-skills): agent skills for founder's-associate work, each one tested: does it trigger, does it help, is it safe to install
- [markscheme](https://github.com/boscofoulsham/markscheme): the eval loops that score my agents' work against real outcomes
- [write-like-me](https://github.com/boscofoulsham/write-like-me): makes my agents write like me and flags any fact i didn't give them
- [hands-off](https://github.com/boscofoulsham/hands-off): ensures my agents handle all mundane steps in a workflow and only ask for me when they absolutely have to
- [scout](https://github.com/boscofoulsham/scout): the pipeline agent behind my outreach: watches companies, catches signals early, drafts, tracks follow-ups and never sends without me
- [longrun](https://github.com/boscofoulsham/longrun): a long-running agent harness: a planner writes a contract for done, parallel workers build, and an independent evaluator decides what ships
- [app-taste](https://github.com/boscofoulsham/app-taste): a skill that makes my agents build app screens that look designed, plus a checker that screenshots and tests the result

every tool ships through a verification loop: independent review rounds, clean-room installs and mutation tests, repeated until no serious findings are left.

| tool | what it does | try it |
|---|---|---|
| [rulecop](https://github.com/boscofoulsham/rulecop) | checks whether your agent actually followed the rules in CLAUDE.md, AGENTS.md and GEMINI.md, and blocks it when it didn't | `npx rulecop init` |
| [graveyard-shift](https://github.com/boscofoulsham/graveyard-shift) | lets claude code or codex work through the night: when it hits a usage limit it waits for the reset and resumes the same session | `npx graveyard-shift run` |
| [burnwhy](https://github.com/boscofoulsham/burnwhy) | traces every token in a claude code or codex session to a cause and suggests fixes for the big ones | `npx burnwhy --demo` |
| [memfresh](https://github.com/boscofoulsham/memfresh) | finds stale facts, contradictions and silent truncation in your agents' memory and instruction files | `npx memfresh` |
| [scratch-that](https://github.com/boscofoulsham/scratch-that) | checkpoints your working tree on every agent turn, with a one-command undo | `npx scratch-that` |
| [mcp-same-page](https://github.com/boscofoulsham/mcp-same-page) | write your mcp servers once and sync them into every coding agent's config | `npx mcp-same-page` |
| [skill-ab-eval](https://github.com/boscofoulsham/skill-ab-eval) | tells you whether an agent skill actually helps, with proper stats and a readme badge | `npx skill-ab-eval` |
| [popquiz-ai](https://github.com/boscofoulsham/popquiz-ai) | a pre-commit hook that asks you 3 questions about the diff your agent wrote | `npx popquiz-ai` |
| [loop-breaker](https://github.com/boscofoulsham/loop-breaker) | a circuit breaker for agent loops: step, time, token and cost limits, plus loop detection | `pip install agent-loop-breaker` |
| [toolfix](https://github.com/boscofoulsham/toolfix) | a proxy that repairs broken tool calls from local models so coding agents stop stalling | `uvx toolfix` |

most of my own outreach is run by ai agents. in their first two weeks they made some mistakes i'd rather they didn't, so every one of them is now a test: [outreach-evals](https://github.com/boscofoulsham/outreach-evals).

and for strategy work: [uk-expansion-dashboard](https://github.com/boscofoulsham/uk-expansion-dashboard), a live dashboard ranking 20 e-commerce markets on where a uk dtc brand should expand next

elsewhere: [linkedin](https://www.linkedin.com/in/boscodfoulsham)
