<p align="center">
  <a href="https://www.vowise.com">
    <img src="https://www.vowise.com/email-logo.png" alt="Vowise" width="84" height="84" />
  </a>
</p>

<h1 align="center">Vowise</h1>

<p align="center">
  <strong>Turn voice into wisdom — Personal Voice Context, Judgment Layer &amp; Voice-to-Video for Humans and AI Agents.</strong>
</p>

<p align="center">
  <a href="https://www.vowise.com">Website</a> ·
  <a href="https://www.vowise.com/mcp/">Remote MCP Guide</a> ·
  <a href="https://www.vowise.com/agents/">Agent Integrations</a> ·
  <a href="https://www.vowise.com/tools/decision-xray/">60s Decision X-Ray</a> ·
  <a href="https://www.vowise.com/llms.txt">llms.txt</a>
</p>

---

## Open-Source Projects

### [vowise/vowise-agent](https://github.com/vowise/vowise-agent)
Zero-API-key **OAuth 2.1 Remote MCP** connector, cross-client **Agent Skill (`SKILL.md`)**, and lightweight MIT **CLI** (`@vowise/agent`) with zero external runtime dependencies.

- Connect Claude Code, Cursor, ChatGPT, Codex, Gemini CLI, and OpenClaw to your personal voice journals, Favorites, active Matters, Personal Judgment principles, and Voice-to-Video Content Studio.
- Remote MCP endpoint: `https://www.vowise.com/api/v1/agent/mcp`
- Install the skill in one command:
  ```bash
  npx skills add vowise/vowise-agent
  ```

### [vowise/personal-judgment-gate](https://github.com/vowise/personal-judgment-gate)
A `<10ms`, 0-token deterministic policy and tradeoff gate for AI agents, powered by versioned personal principles (`id@v`).

- Classifies proposed agent actions into **L1 (Silent Autonomy)**, **L2 (Opt-Out Countdown / Drift Warning)**, and **L3 (Hard Red-Line Stop)**.
- Detects weekly compute-budget drift automatically and integrates with Claude Code `PreToolUse` hooks or read-only Vowise snapshots.
- Zero external runtime dependencies, MIT licensed.

---

## Connect Your Agent in 60 Seconds

```bash
# Install the cross-client Vowise Agent Skill
npx skills add vowise/vowise-agent

# Add the hosted OAuth 2.1 Remote MCP server in Claude Code
claude mcp add --transport http vowise https://www.vowise.com/api/v1/agent/mcp

# Or install the Gemini CLI extension
gemini extensions install https://github.com/vowise/vowise-agent
```

Learn more at [vowise.com](https://www.vowise.com).
