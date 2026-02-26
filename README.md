# 📋 patchnotes

**Smart cross-repo changelog generator.** Scans all git repos in your workspace, categorizes commits, and generates beautiful patch notes.

## Why?

When you have 20+ repos, you lose track of what changed. `patchnotes` gives you a single, organized view of all activity across your entire workspace — grouped by repo, category, or date.

## Features

- 🔍 **Auto-discovers** all git repos in your workspace (up to 3 levels deep)
- 🏷️ **Smart categorization** — parses conventional commits + heuristic fallback
- 📊 **Multiple views** — group by repo, category, or date
- 📄 **3 output formats** — terminal (color), markdown, JSON
- 👥 **Author filtering** — focus on one contributor
- 📈 **Built-in stats** — category breakdown, top repos, author activity
- ⚡ **Zero dependencies** — pure bash + git + coreutils

## Installation

```bash
# Clone
git clone https://github.com/Samael27/patchnotes.git
cd patchnotes

# Make executable and add to PATH
chmod +x patchnotes
ln -s "$(pwd)/patchnotes" ~/bin/patchnotes
```

## Usage

```bash
# This week's changes (default)
patchnotes

# Today's changes
patchnotes -p day

# Last 14 days, grouped by category
patchnotes -p 14d -g category

# Monthly changelog in markdown
patchnotes -p month -f markdown

# Save to file
patchnotes -p week -f markdown -o CHANGELOG.md

# JSON for automation
patchnotes -p week -f json | jq '.commits | length'

# Show active repos
patchnotes repos -p week

# Show authors
patchnotes authors -p month

# Just stats
patchnotes stats -p month
```

## Commands

| Command | Description |
|---------|-------------|
| `generate` | Generate changelog (default) |
| `repos` | List discovered repos with commit counts |
| `authors` | List active authors |
| `stats` | Show commit statistics |
| `help` | Show help |

## Options

| Option | Description | Default |
|--------|-------------|---------|
| `-w, --workspace DIR` | Workspace root directory | cwd |
| `-p, --period PERIOD` | Time period: `day`, `week`, `month`, `Nd` | `week` |
| `-f, --format FORMAT` | Output: `terminal`, `markdown`, `json` | `terminal` |
| `-o, --output FILE` | Write to file | stdout |
| `-a, --author NAME` | Filter by author | all |
| `-g, --group-by MODE` | Group: `repo`, `category`, `date` | `repo` |
| `--include-merges` | Include merge commits | off |
| `--no-stats` | Hide summary statistics | shown |
| `--no-skip-empty` | Show repos with 0 commits | hidden |
| `--max-repos N` | Max repos to scan | 50 |

## Commit Categories

Supports [Conventional Commits](https://www.conventionalcommits.org/) with heuristic fallback:

| Category | Icons | Detected by |
|----------|-------|-------------|
| Features | 🚀 | `feat:`, "add", "create", "implement" |
| Bug Fixes | 🐛 | `fix:`, "bug", "patch", "resolve" |
| Security | 🔒 | `security:`, "cve", "vuln", "auth" |
| Performance | ⚡ | `perf:`, "optimize", "speed", "cache" |
| Refactoring | ♻️ | `refactor:`, "restructure", "simplify" |
| Documentation | 📖 | `docs:`, "readme", "comment", "typo" |
| Tests | 🧪 | `test:`, "spec", "coverage" |
| Dependencies | 📦 | `deps:`, "bump", "upgrade", "npm" |
| Style | 🎨 | `style:`, "format", "lint", "prettier" |
| CI/Build | 🔧 | `ci:`, `chore:`, "pipeline", "docker" |
| Releases | 🏷️ | "deploy", "release", "publish" |
| Removed | 🗑️ | "remove", "delete", "deprecat" |

## Examples

### Terminal output (default)
```
╔════════════════════════════════════════════════════════════╗
║  📋 Patch Notes — this week                               ║
╚════════════════════════════════════════════════════════════╝

┌─ my-api (4 commits)
│  🚀 Features
│    abc1234  Add user authentication endpoint (2026-02-25, 5 files)
│    def5678  Implement rate limiting (2026-02-24, 3 files)
│  🐛 Bug Fixes
│    ghi9012  Fix null pointer in user lookup (2026-02-23, 1 files)
│  📖 Documentation
│    jkl3456  Update API docs with new endpoints (2026-02-22, 2 files)
└──
```

### Markdown output
```markdown
## my-api (4 commits)
### 🚀 Features
- `abc1234` Add user authentication endpoint _(2026-02-25)_
- `def5678` Implement rate limiting _(2026-02-24)_
### 🐛 Bug Fixes
- `ghi9012` Fix null pointer in user lookup _(2026-02-23)_
```

### JSON output
```json
{
  "generated": "2026-02-26T03:00:00+01:00",
  "period": "week",
  "stats": { "totalRepos": 20, "activeRepos": 5, "totalCommits": 15 },
  "commits": [
    { "hash": "abc1234...", "repo": "my-api", "category": "feature", ... }
  ]
}
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PATCHNOTES_WORKSPACE` | Default workspace path | cwd |
| `NO_COLOR` | Disable color output | unset |

## Requirements

- Bash 4+
- Git
- Standard Unix tools (find, sort, wc, date, awk, sed)

## License

MIT
