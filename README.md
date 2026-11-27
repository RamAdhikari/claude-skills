# claude-skills

Agent skills by [@RamAdhikari](https://github.com/RamAdhikari) for infrastructure, security and automation work. Each skill is a folder with a `SKILL.md`: plain Markdown instructions that an AI agent loads when the request matches the skill's description.

## Skills

| Skill | What it does | Needs |
| --- | --- | --- |
| [wiz-server-report](skills/wiz-server-report/SKILL.md) | "give me report about SRV01": Wiz coverage, installed software, vulnerabilities (KEV first), CIS host-configuration compliance, open issues, top 5 actions | Wiz MCP server (`https://mcp.app.wiz.io`) |
| [observe-windows-events](skills/observe-windows-events/SKILL.md) | "check event logs for SRV01", "why did SRV01 reboot": finds the Windows event dataset, searches Application and System logs, reboot timeline, known event IDs, noise filtered, multi-server correlation, errors before/after each Ansible config-enforcement run, reusable OPAL | Observe MCP server (`https://CUSTOMERID.observeinc.com/v1/ai/mcp`) |

## Install

**Claude Code** (all skills, for your user):

```bash
git clone https://github.com/RamAdhikari/claude-skills.git
mkdir -p ~/.claude/skills
cp -R claude-skills/skills/* ~/.claude/skills/
```

For one project, copy a skill folder into `<repo>/.claude/skills/` instead.

**claude.ai**: zip a skill folder (for example `cd skills && zip -r wiz-server-report.zip wiz-server-report`) and upload it in the skills section of Settings.

**Other agents**: point them at the skill's `SKILL.md` as instructions.

## Adding a skill

1. Create `skills/<name>/SKILL.md` with front matter:
   ```markdown
   ---
   name: <name>
   description: When to use it, with example phrasings. One sentence, no angle brackets.
   ---
   ```
2. Keep secrets, hostnames, tenant IDs and internal URLs out of the repo: it is public.
3. Add a row to the table above.

## License

MIT
