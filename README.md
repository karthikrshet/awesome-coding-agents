# Awesome Coding Agents [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source AI coding agents, terminal agents, IDE agents, autonomous SWE agents, harnesses, code-context tools and benchmarks.

[![GitHub stars](https://img.shields.io/github/stars/karthikrshet/awesome-coding-agents?style=flat)](https://github.com/karthikrshet/awesome-coding-agents/stargazers) [![Last commit](https://img.shields.io/github/last-commit/karthikrshet/awesome-coding-agents)](https://github.com/karthikrshet/awesome-coding-agents/commits) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md) [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

Coding agents have moved from autocomplete to tools that read a codebase, run tests and open pull requests on their own. This list collects the open-source agents and the tooling around them, from terminal agents to harnesses, context engines and the benchmarks used to compare them.

**61 hand-picked projects**, reviewed and updated every week. If this list saves you time, star it so other developers can find it too.

## Contents

- [Terminal Agents](#terminal-agents)
- [IDE Agents](#ide-agents)
- [Autonomous SWE Agents](#autonomous-swe-agents)
- [Harnesses and Orchestration](#harnesses-and-orchestration)
- [Code Context and Memory](#code-context-and-memory)
- [SDKs for Building Agents](#sdks-for-building-agents)
- [Safety and Review](#safety-and-review)
- [Benchmarks](#benchmarks)
- [Learn](#learn)
- [Related Lists](#related-lists)
- [More Awesome Lists](#more-awesome-lists)
- [Contributing](#contributing)

## Terminal Agents

- [claude-code](https://github.com/anthropics/claude-code) - Anthropic's agentic coding tool that lives in your terminal.
- [codex](https://github.com/openai/codex) - OpenAI's coding agent for the terminal.
- [gemini-cli](https://github.com/google-gemini/gemini-cli) - Google's open-source Gemini agent for the terminal.
- [opencode](https://github.com/anomalyco/opencode) - Open-source coding agent that works with many models.
- [aider](https://github.com/Aider-AI/aider) - AI pair programming in your terminal with git integration.
- [goose](https://github.com/aaif-goose/goose) - Extensible agent that installs, edits, runs and tests code.
- [crush](https://github.com/charmbracelet/crush) - Glamorous terminal coding agent from Charm.
- [qwen-code](https://github.com/QwenLM/qwen-code) - Open-source coding agent for terminal, IDE and browser.
- [plandex](https://github.com/plandex-ai/plandex) - Coding agent designed for large projects and real tasks.
- [pi](https://github.com/earendil-works/pi) - Agent toolkit with a coding agent CLI and unified LLM API.
- [openinterpreter](https://github.com/openinterpreter/openinterpreter) - Coding agent for open models.
- [oh-my-pi](https://github.com/can1357/oh-my-pi) - Coding agent with the IDE wired in.

**[Back to top](#contents)**

## IDE Agents

- [cline](https://github.com/cline/cline) - Autonomous coding agent as IDE extension, CLI or SDK.
- [continue](https://github.com/continuedev/continue) - Open-source coding agent for your IDE.
- [kilocode](https://github.com/Kilo-Org/kilocode) - All-in-one agentic engineering platform.

**[Back to top](#contents)**

## Autonomous SWE Agents

Agents that take an issue and come back with a pull request.

- [OpenHands](https://github.com/OpenHands/OpenHands) - AI-driven development platform for autonomous software agents.
- [SWE-agent](https://github.com/SWE-agent/SWE-agent) - Takes a GitHub issue and tries to fix it automatically.
- [mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent) - A 100-line agent that solves GitHub issues.
- [open-swe](https://github.com/langchain-ai/open-swe) - Open-source asynchronous coding agent.
- [kestrel](https://github.com/karthikrshet/kestrel) - Multi-agent system that understands repos, solves issues, runs tests and opens PRs.
- [claude-code-action](https://github.com/anthropics/claude-code-action) - Run Claude Code in GitHub Actions on issues and PRs.

**[Back to top](#contents)**

## Harnesses and Orchestration

Layers that add agents, skills, hooks and workflows on top of a coding agent.

- [saarthi](https://github.com/karthikrshet/saarthi) - Harness with 81 agents, 174 skills, 102 commands, hooks and memory for coding agents.
- [superpowers](https://github.com/obra/superpowers) - Skills framework and methodology for coding agents.
- [aiskills](https://github.com/karthikrshet/aiskills) - 22 skills that make Claude Code, Codex, Cursor and Gemini CLI work like a careful senior engineer.
- [oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) - Teams-first multi-agent orchestration for Claude Code.
- [multica](https://github.com/multica-ai/multica) - Shared team workspace for multiple coding agents.
- [agent-orchestrator](https://github.com/OrchestratorInc/agent-orchestrator) - Plan, run and supervise fleets of agents from task to merged PR.
- [deer-flow](https://github.com/bytedance/deer-flow) - Long-horizon agent harness that researches, codes and creates.
- [gstack](https://github.com/garrytan/gstack) - Review, QA and command guards for agent-written code.
- [claude-code-router](https://github.com/musistudio/claude-code-router) - Route a coding agent across different models.
- [t3code](https://github.com/pingdotgg/t3code) - Control Claude Code, Codex and more from any computer or phone.
- [herdr](https://github.com/herdrdev/herdr) - Runtime for running and managing coding agents.
- [agents](https://github.com/wshobson/agents) - Agents, skills and commands written once and adapted to many coding agents.
- [cc-connect](https://github.com/chenhg5/cc-connect) - Bridges local coding agents to Slack, Telegram, Discord and other chat apps.
- [codex-plugin-cc](https://github.com/openai/codex-plugin-cc) - Use Codex from inside Claude Code to review code or delegate tasks.
- [Orkas](https://github.com/Orkas-AI/Orkas) - Desktop workspace that coordinates local Claude Code, Codex and OpenCode sessions with a shared project plan.

**[Back to top](#contents)**

## Code Context and Memory

Help agents understand large codebases without wasting tokens.

- [codegraph](https://github.com/colbymchenry/codegraph) - Pre-indexed code knowledge graph that syncs on changes.
- [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) - Local code intelligence connecting code, docs and infra.
- [CodeGraphContext](https://github.com/CodeGraphContext/CodeGraphContext) - MCP server and CLI that indexes code into a graph database.
- [code-review-graph](https://github.com/tirth8205/code-review-graph) - Persistent local map of your codebase for review.
- [coderag](https://github.com/karthikrshet/coderag) - Codebase RAG with AST parsing, hybrid search and file-and-line citations.
- [claude-mem](https://github.com/thedotmack/claude-mem) - Persistent context across agent sessions.
- [headroom](https://github.com/headroomlabs-ai/headroom) - Compresses tool outputs and logs before they reach the model.
- [tokray](https://github.com/karthikrshet/tokray) - X-ray for coding agents that finds wasted tokens and prompt-cache misses and tracks savings.
- [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) - Chrome DevTools for coding agents.
- [SocratiCode](https://github.com/giancarloerra/SocratiCode) - Codebase intelligence for very large repos with hybrid search and dependency graphs.

**[Back to top](#contents)**

## SDKs for Building Agents

- [claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) - Build agents on the same loop that powers Claude Code.
- [openai-agents-python](https://github.com/openai/openai-agents-python) - Lightweight framework for multi-agent workflows.
- [agents-cli](https://github.com/google/agents-cli) - CLI and skills that help coding assistants build and deploy agents on Google Cloud.

**[Back to top](#contents)**

## Safety and Review

- [shellfirm](https://github.com/kaplanelad/shellfirm) - Stops risky terminal commands from agents.
- [agentlint](https://github.com/mauhpr/agentlint) - Checks an agent's proposed file changes and shell commands.
- [agent-trace](https://github.com/Siddhant-K-code/agent-trace) - Shows what an agent's session proved before you merge.
- [open-code-review](https://github.com/alibaba/open-code-review) - Hybrid code review tool used at Alibaba's scale.

**[Back to top](#contents)**

## Benchmarks

- [SWE-bench](https://github.com/SWE-bench/SWE-bench) - Can models resolve real GitHub issues?
- [Repo2RLEnv](https://github.com/huggingface/Repo2RLEnv) - Turns repositories into verifiable environments for coding agents.
- [SanityHarness](https://github.com/lemon07r/SanityHarness) - Lightweight harness to evaluate any coding agent.
- [agent-reliability](https://github.com/karthikrshet/agent-reliability) - Stateful evals, fault injection and CI gates for tool-using agents.

**[Back to top](#contents)**

## Learn

- [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) - Build a nano Claude Code-style harness from scratch.
- [claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) - Practices for agentic engineering.
- [claude-howto](https://github.com/luongnv89/claude-howto) - Visual, example-driven guide to Claude Code.

**[Back to top](#contents)**

## Related Lists

- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) - Resources for Claude Code.

**[Back to top](#contents)**

## More Awesome Lists

Other curated lists from the same maintainer:

- [Awesome Tech Jobs India](https://github.com/karthikrshet/awesome-tech-jobs-india) - open AI, data and software jobs in India, updated every day.
- [Awesome MCP Security](https://github.com/karthikrshet/awesome-mcp-security) - open-source tools, scanners, gateways, guardrails and guides for securing Model Context Protocol (MCP) servers, AI agents and agent skills.
- [Awesome AI Agent Reliability](https://github.com/karthikrshet/awesome-ai-agent-reliability) - open-source tools for making AI agents reliable in production.
- [Awesome Claude Skills](https://github.com/karthikrshet/awesome-claude-skills) - Claude skills, Claude Code plugins and agent skills (SKILL.md) for engineering, design, writing, marketing, research, security and fundraising.
- [Awesome Indian Payments](https://github.com/karthikrshet/awesome-indian-payments) - open-source SDKs, tools and resources for building payments in India.
- [Awesome Open Source Projects](https://github.com/karthikrshet/awesome-open-source-projects) - open source projects by the curator and the community, where anyone can add their own.
- [Awesome Local Emulators](https://github.com/karthikrshet/awesome-local-emulators) - tools that run clouds, databases, payment gateways and AI APIs on your own machine.
- [Awesome Final Year Projects](https://github.com/karthikrshet/awesome-final-year-projects) - projects that computer science students can run, study and build on.
- [Awesome Indian Language AI](https://github.com/karthikrshet/awesome-indian-language-ai) - speech, translation and language model tools for Indian languages.

## Contributing

Know a project that belongs here? Pull requests are welcome. Star this repository first, read the [contributing guide](CONTRIBUTING.md), then add one line in the right section. Please also follow the author, [karthikrshet](https://github.com/karthikrshet), to see new lists and updates.

**The rules in short**

- Open source, maintained, and the install steps work.
- The line is true, and it says if an account, a payment or a hosted service is needed.
- Safe: no malware, no hidden instructions and no secret data collection.
- Say if the project is yours.
- No spam, no fake stars and no paid places. The [GitHub rules](CONTRIBUTING.md#github-rules) apply to everyone.

Found a broken link or an archived project? [Open an issue](https://github.com/karthikrshet/awesome-coding-agents/issues/new/choose).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

Curated by [Karthik Rajesh Shet](https://github.com/karthikrshet) ([karthikshet.com](https://karthikshet.com)). To the extent possible under law, the curator has waived all copyright to this list.
