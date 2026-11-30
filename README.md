# Agent Toolkit

A personal collection of reusable skills and extensions for LLM agents.

## Skills

| Skill | What it does | Requirements |
| --- | --- | --- |
| [Good Morning](skills/good-morning/SKILL.md) | Combines Slack, Jira, and Gmail into one prioritized brief and saves it to an Obsidian daily note. | Connected sources and a configured, writable Obsidian vault. |
| [LinkedIn Job Match](skills/linkedin-job-match/SKILL.md) | Reviews LinkedIn jobs posted in the past 24 hours, compares them with a candidate profile, and saves matches to TickTick. | Chrome browser control, a candidate profile, and connected TickTick tools. |
| [Meeting Notes](skills/meeting-notes/SKILL.md) | Extracts highlights and action items from meeting transcripts and appends them to the meeting date's Obsidian daily note. | A transcript and a configured, writable Obsidian vault for saving. |

To install a skill, copy its entire directory to the skills location documented by your agent client. You can also open a checkout in your agent and ask it to follow the `SKILL.md` directly.

```text
Follow skills/linkedin-job-match/SKILL.md to find matching LinkedIn roles
and save them to TickTick. Ask me for my current resume or profile.
```

Skills use the [Agent Skills format](https://agentskills.io/specification). Client-specific metadata lives alongside the skill when needed. Browser and service access come from the agent's runtime.

## Repository layout

| Directory | Contents |
| --- | --- |
| [`skills/`](skills/) | One standalone skill per directory, with a `SKILL.md` entry point. |
| [`plugins/`](plugins/README.md) | Client-specific bundles with manifests and installation instructions. |
| [`mcp-servers/`](mcp-servers/README.md) | Model Context Protocol server implementations and setup instructions. |
| [`workflows/`](workflows/README.md) | Multi-step workflows that compose skills and tools. |

Keep credentials and personal inputs in the agent's runtime or in ignored local files. See [AGENTS.md](AGENTS.md) for conventions when adding an entry.
