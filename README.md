# InGrow skills

Skills that teach Claude Code, Cursor, Codex or any agent how InGrow works and how to run it: finding and qualifying accounts, and running outreach from your own LinkedIn and email.

Every skill runs on [InGrow](https://tryingrow.com), one API and MCP server for live data from LinkedIn, X, Glassdoor, job boards, website traffic, tech stacks, SEC filings and more. Prices and rate limits are never copied into a skill. They live in [llms-full.txt](https://tryingrow.com/llms-full.txt), generated from the same source the API bills from.

## Set up

The fastest way is to give your agent this line:

```text
Set up InGrow for me: https://tryingrow.com/llms.txt
```

It asks for your API key, adds the InGrow MCP server and installs these skills into your agent.

To do it by hand:

1. Create an API key in the [InGrow dashboard](https://app.tryingrow.com) under Developer → API keys.
2. Add InGrow as an MCP server with your key in the `x-api-key` header. The commands for each agent are in [llms.txt](https://tryingrow.com/llms.txt).
3. Add the skills.

Claude Code, for every project:

```bash
git clone https://github.com/InGrow-AI/ingrow-skills.git
mkdir -p ~/.claude/skills && cp -R ingrow-skills/skills/* ~/.claude/skills/
```

Codex CLI: copy the folders into `~/.codex/skills/`. Claude.ai and Claude Desktop: upload each skill folder as a zip in Settings → Capabilities → Skills.

Other agents: each skill is a plain Markdown file. Paste `SKILL.md` into the agent's custom instructions, project instructions or rules.

## Skills

| Skill | What it does |
| --- | --- |
| [How InGrow works](skills/how-ingrow-works/SKILL.md) | The Studio, account health, the company and prospect flow, outreach accounts and add-ons, the data APIs, and where live prices and rate limits are. Read it first. |
| [Find and qualify accounts](skills/find-and-qualify-accounts/SKILL.md) | Find companies that fit the Studio, write each one's why-now and account health score, and add them to the pipeline. |
| [Run outreach](skills/run-outreach/SKILL.md) | Review the queue, accept or reject prospects in bulk, turn add-ons on or off, schedule messages and prioritize accounts. |

## Contributing

Add a skill or improve one. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
