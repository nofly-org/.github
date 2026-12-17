<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nofly-org/agent/main/.github/assets/logo-dark.svg">
  <img alt="NoFly" src="https://raw.githubusercontent.com/nofly-org/agent/main/.github/assets/logo-light.svg" width="280">
</picture>

### Every AI action cleared before it runs.

Open-source security for AI coding agents.

</div>

**[NoFly](https://github.com/nofly-org/agent)** is a firewall for Claude Code, Cursor, Codex and 16 more coding agents.
It screens every tool call, tool result and prompt through the agent's own hooks, and checks a repo's MCP configs,
skills, slash commands, hooks and rules files before they load. The checks that matter most run on your machine, with
no account and no network.

```bash
npx @nofly/agent check      # is this repo safe to hand to an agent?
```

<img src="https://raw.githubusercontent.com/nofly-org/.github/main/profile/assets/check.gif" alt="nofly check on a repo with a malicious MCP server, a hidden instruction in CLAUDE.md and a committed API key" width="760">

- **Use it:** [Quickstart](https://github.com/nofly-org/agent#quickstart) · [In CI](https://github.com/nofly-org/agent#use-it-in-ci) · [npm](https://www.npmjs.com/package/@nofly/agent) · [中文](https://github.com/nofly-org/agent/blob/main/i18n/README.zh-CN.md) · [Español](https://github.com/nofly-org/agent/blob/main/i18n/README.es-ES.md)
- **Look it up:** the [NoFly List](https://app.nofly.ai/noflylist?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=noflylist) has security results for popular MCP servers, models and skills
- **For teams:** a [NoFly org](https://www.nofly.ai/?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=teams) adds org policy, AI fixes, deep scans and a dashboard on top of the open-source CLI
- **Harden your setup:** [Safe agent configs](https://github.com/nofly-org/secure-agent-configs) for Claude Code, Cursor, Codex, Gemini CLI and VS Code · [VS Code and Cursor extension](https://github.com/nofly-org/Nofly.Extensions) · [Browser Guard](https://github.com/nofly-org/Nofly.BrowserExtension)
- **Data:** [Agent advisories](https://github.com/nofly-org/agent-advisories), malicious and hijacked packages that coding agents install, in OSV format · [Agent security benchmark](https://github.com/nofly-org/agent-security-benchmark), test cases that score any scanner, NoFly included
- **Help build it:** [Good first issues](https://github.com/nofly-org/agent/contribute) · [Roadmap](https://github.com/nofly-org/agent/issues/49) · [Report a missed attack](https://github.com/nofly-org/agent/issues/new?template=detection_request.yml)
- **Research:** [We read 27,000 MCP servers from 9,400 public repos](https://github.com/nofly-org/mcp-config-study) and [what coding agents may do without asking in 56,000 public repos](https://github.com/nofly-org/agent-config-study), with the data and scripts
- **Read up:** [Awesome AI Agent Security](https://github.com/nofly-org/awesome-ai-agent-security), our curated list of tools, research and standards
- **Found a vulnerability?** Report it privately, as [SECURITY.md](https://github.com/nofly-org/agent/blob/main/SECURITY.md) describes.

[nofly.ai](https://www.nofly.ai/?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=footer)
