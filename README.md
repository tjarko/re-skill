# re-skill

An open-source Claude Code skill that manages updates for git-cloned skills. It scans for installed skills, checks for upstream changes, preserves your local customizations during upgrades, and always backs up before touching anything.

## The Problem

Skills installed via `git clone` into `~/.claude/skills/` have no built-in update mechanism. When a skill author pushes a new version, you must manually:

1. Remember which files you customized (e.g., wrapping commands with `doppler run` for secrets injection)
2. Back up your changes
3. Pull the update
4. Reapply your customizations
5. Hope nothing conflicts

This is tedious and error-prone. re-skill automates the entire flow.

## Installation

```bash
git clone https://github.com/tjarko-github/re-skill.git ~/.claude/skills/re-skill
```

The skill will be available immediately in Claude Code.

## Usage

**Check all installed skills for updates:**
```
/re-skill
```

**Check a specific skill:**
```
/re-skill my-skill-name
```

On first run, re-skill will:
1. Scan `~/.claude/skills/` for git-cloned skills
2. Detect any local modifications you've made
3. Ask you to describe your customizations so it can track them
4. Create a registry at `~/.config/re-skill/registry.json`

On subsequent runs, it checks for upstream updates and walks you through applying them safely.

## Features

- **Auto-discovery** — finds all git-cloned skills in `~/.claude/skills/` automatically
- **Customization tracking** — remembers what you changed and why
- **Backup by default** — always copies the full skill directory before any update
- **Safe updates** — uses `git stash` / `git stash pop` to preserve local changes
- **Conflict resolution** — interactive resolution when upstream and local changes collide
- **Marketplace migration** — checks if a skill has become available as an official plugin
- **Graceful degradation** — if one skill fails, the rest still get processed

## How It Works

### Discovery

re-skill scans `~/.claude/skills/*/` for directories containing `.git`. For each one, it detects the remote URL, current commit, default branch, and any local modifications.

### Registry

State is tracked in `~/.config/re-skill/registry.json`:

```json
{
  "version": 1,
  "lastGlobalCheck": "2026-02-08T16:00:00.000Z",
  "skills": {
    "example-skill": {
      "source": "https://github.com/author/example-skill.git",
      "currentCommit": "abc1234...",
      "defaultBranch": "main",
      "lastChecked": "2026-02-08T16:00:00.000Z",
      "installedAt": "2026-01-15T12:00:00.000Z",
      "customizations": [
        {
          "file": "SKILL.md",
          "description": "Added doppler run wrapper for secrets injection"
        }
      ]
    }
  }
}
```

### Update Flow

1. `git fetch` to check for new commits
2. Show changelog and ask for confirmation
3. Back up the entire skill directory to `~/.config/re-skill/backups/<name>/<timestamp>/`
4. `git stash` (if local changes exist)
5. `git pull`
6. `git stash pop` (reapply local changes)
7. Resolve any conflicts interactively
8. Update the registry

### Backups

Every update creates a full copy of the skill directory at:
```
~/.config/re-skill/backups/<skill-name>/<timestamp>/
```

Backups are never deleted automatically. If an update goes wrong, you can always restore from the backup.

## Edge Cases

- **No git remote** — registered as "local-only", update checks skipped
- **Dirty working directory with untracked files** — warns before pulling
- **Merge conflicts on stash pop** — interactive file-by-file resolution
- **Network errors** — reports error, skips skill, continues with others
- **Deleted skill directory** — offers to remove stale registry entry
- **Branch detection** — tries `origin/main`, then `origin/master`, then asks the remote

## Contributing

Contributions are welcome. Please open an issue or pull request.

## License

MIT
