# claude-skill-fix-audit

> Quick fix-audit skill for Claude Code

A [Claude Code](https://code.claude.com) skill for Quick fix-audit skill for Claude Code.

## Install

```bash
git clone https://github.com/VladimirFyodorov/claude-skill-fix-audit ~/.claude/skills/fix-audit
```

Or via plugin manager (if you have `dev-workflow-skills-registry` added):

```bash
/plugin install fix-audit@dev-workflow-skills
```

## Configure (optional)

```bash
bash ~/.claude/skills/fix-audit/install.sh
```

For deep context collection from your codebase:

```bash
bash ~/.claude/skills/fix-audit/install.sh --deep
```

## Usage

```
/fix-audit <args>
```

```
//fix-audit example
```

## Requirements

- `DEV_WORKFLOW_ROOT` environment variable set to your `dev-workflow` repo path
- `claude` CLI installed

## License

MIT — see [LICENSE](LICENSE)
