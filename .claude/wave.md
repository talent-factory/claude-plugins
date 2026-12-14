# plane-wave

workspace: tf
base: main
branch: feature/{key}-{slug}
commit: /git-workflow:commit
pr-language: English
hotspots: .claude-plugin/marketplace.json, CHANGELOG.md
extra-steps: If the work changes commands or agents of a plugin, run /core:check-commands and /core:check-agents before the commit (mandatory per CLAUDE.md); on every plugin version bump, update the version in plugin.json and marketplace.json as well as in the plugin README (header and changelog) and docs/plugins/index.md, and add an entry to CHANGELOG.md
forbidden: no Co-Authored-By and no "Generated with" line in commits and PR texts; never merge; never run `gh workflow run`
