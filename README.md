# Awesome Agentik [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of agencies, runtimes, skills, specs, and tooling for the [agentagencies/v1](https://github.com/agencies-sh/spec) ecosystem.

## Contents

- [Specs](#specs)
- [Runtimes / Engines](#runtimes--engines)
- [Skills directories](#skills-directories)
- [Agency catalogs](#agency-catalogs)
- [Pre-built agencies](#pre-built-agencies)
- [Tooling](#tooling)
- [Adjacent ecosystems](#adjacent-ecosystems)
- [Reading](#reading)

---

## Specs

- **[agentagencies/v1](https://github.com/agencies-sh/spec)** — runtime contract on top of agentcompanies/v1 (this ecosystem's core spec).
- **[agentcompanies/v1](https://agentcompanies.io)** — Paperclip's portable agent-company manifest.
- **[Anthropic Skills](https://github.com/agentskills/agentskills)** — the SKILL.md format both specs honor.
- **[Model Context Protocol](https://modelcontextprotocol.io)** — Anthropic's tool-use protocol, used by most modern engines.

## Runtimes / Engines

- **[Paperclip](https://github.com/paperclipai/paperclip)** — open-source Node.js + React agent-company runtime; canonical agentcompanies/v1 reference.
- **[Guilde](https://guilde.work)** — closed-source agentagencies/v1 reference (commercial).
- _Submit yours via [PR](#contributing)._

## Skills directories

- **[agentskill.sh](https://agentskill.sh)** — 107k+ SKILL.md packages indexed (curated by [Yuki Capital](https://yukicapital.com)).
- **[anthropic-cookbook](https://github.com/anthropics/anthropic-cookbook)** — Anthropic's official examples.

## Agency catalogs

- **[openagentik/companies](https://github.com/openagentik/companies)** — pre-built agencies for the openagentik stack (paperasse, ostack, …).
- **[paperclipai/companies](https://github.com/paperclipai/companies)** — Paperclip's catalog (16+ agencies including gstack, agency-agents, K-Dense Science Lab).

## Pre-built agencies

| Agency | Sector | Catalog |
|---|---|---|
| [paperasse](https://github.com/openagentik/companies/tree/main/paperasse) | French bureaucracy (compta, fiscal, notariat) | openagentik |
| [ostack](https://github.com/openagentik/companies/tree/main/ostack) | Software engineering (Claude Code workflow) | openagentik |
| [gstack](https://github.com/paperclipai/companies/tree/main/gstack) | Engineering (Garry Tan's stack) | paperclipai |
| [Trail of Bits Security](https://github.com/paperclipai/companies/tree/main/trail-of-bits-security) | Security audit | paperclipai |
| [Aeon Intelligence](https://github.com/paperclipai/companies/tree/main/aeon-intelligence) | Crypto research | paperclipai |
| _[Submit yours](https://github.com/openagentik/companies/blob/main/CONTRIBUTING.md)_ | | |

## Tooling

- **[openagentik/cli](https://github.com/openagentik/cli)** — `npx openagentik init / add / run` (planned).
- **[openagentik/mcp](https://github.com/openagentik/mcp)** — coerce pipeline + connectors (in progress).
- **[openagentik/companies/scripts/validate-agentcompanies.js](https://github.com/openagentik/companies/blob/main/scripts/validate-agentcompanies.js)** — zero-dep validator.

## Adjacent ecosystems

- **[CrewAI](https://github.com/crewAIInc/crewAI)** — multi-agent framework (Python). Different model: code-first, not manifest-first.
- **[LangChain](https://github.com/langchain-ai/langchain)** — agent toolkit (Python/JS). Lower-level than agencies/v1.
- **[AutoGen](https://github.com/microsoft/autogen)** — Microsoft's multi-agent conversation framework.
- **[LangGraph](https://github.com/langchain-ai/langgraph)** — stateful multi-agent graphs.

These build agents-as-code. agentagencies/v1 builds agents-as-files. Use whichever fits your team's mental model.

## Reading

- [Paperclip launch post](https://medium.com/@creativeaininja/paperclip-the-open-source-platform-turning-ai-agents-into-an-actual-company-7348015c5bf7) — how the agentcompanies/v1 spec came to be.
- [The openagentik stack manifesto](https://github.com/openagentik/stack) — the philosophy behind this ecosystem.
- _More to come — submit your post via PR._

---

## Contributing

PRs welcome. Bar:

1. **Real and used.** No vapor projects, no abandoned-since-2024 repos.
2. **Open-source preferred.** Closed-source listings allowed if free-tier is genuinely useful (e.g., Guilde).
3. **One-line entry.** Link + 4-12 word description. The list is for scanning, not reading.
4. **Right section.** If unsure, ask in an issue first.

Inspired by the [Awesome List](https://github.com/sindresorhus/awesome) tradition.

License: [CC0-1.0](LICENSE).
