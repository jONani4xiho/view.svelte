# treemap_tforms

We kept copying the same lint and style rules between repos. treemap_tforms keeps those rule sets in one place and syncs them into each project on demand — usable by humans and agents alike.

## Install
```bash
npm install -g treemap_tforms
```

## Commands
```bash
treemap_tforms init                     # set up in the current repo
treemap_tforms sync --force             # pull latest rule sets
treemap_tforms get "typescript style"   # search rules
```

Config lives in `.treemap_tforms/config.json`. Sources can be a local folder or a Git repo.

MIT License.
