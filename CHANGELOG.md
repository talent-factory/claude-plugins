# Changelog

All notable changes to the Talent Factory Claude Plugins project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **core 3.3.0**: `antml-prompt-writer` skill — writes system prompts and meta prompts for Claude-based harnesses using AntML (function calling, thinking, citations, artifacts, sub-agent spawning, metaprompt method)
- **obsidian 1.5.0**: `today` and `weekly-review` use Plane instead of Linear (GraphQL over all projects, client-side filtering because the self-hosted edition has no PQL); `today` additionally reads Apple Reminders via `remindctl`. New config keys `plane_workspace`, `plane_url`, `reminders_lists`
- **project-management 2.8.0**: `/project-management:implement-task --plane` — Plane as third task provider next to filesystem and Linear. Resolves work items by identifier (e.g. `TF-792`) via the `plane-tf` MCP server, reads states from the Plane project at runtime, moves the item to "In Progress" and "In Review", and writes `Closes <identifier>` into the PR body. Project identifier is configured per repository in `CLAUDE.md` (`## Plane Integration`). New reference `references/implement-task/plane.md`
- **education 1.8.0**: `md-to-pdf` ConTeXt output — code blocks become a breakable framed table with grey background (replaces the shaded box, which overflowed the footer at page breaks); each code block gets a `Listing N: Titel` caption (title from the info string); table captions accept `: Titel` and `: Table: Titel` and render as `Tabelle N: Titel`, flush left; spacing around code blocks; unit tests for the transformations
- **education 1.7.0**: `md-to-pdf` profile `ffhs-thesis` for FFHS theses (ConTeXt) — layout after the FFHS thesis template (A4, 11 pt, Helvetica-compatible font, 1.5 line spacing, 3 cm side margins), title page from `[these]` in `md-to-pdf.toml`, roman front matter with arabic main text, table of contents and optional lists of figures and tables; validation of `[these]` and unit/end-to-end tests
- **education 1.6.0**: `md-to-pdf` skill — Markdown to PDF or ConTeXt source with configurable header/footer, font, and margins (CLI or `md-to-pdf.toml`), ConTeXt (default) or XeLaTeX engine, and automatic Mermaid rendering; adapted from the personal `md-to-pdf` skill and made plugin-relative via `${CLAUDE_PLUGIN_ROOT}`
- **dev-browser 1.0.0**: new plugin — browser automation on the Playwright Python API. Persistent-session profile (cookies/logins survive across runs), YAML accessibility-tree element discovery (`snapshot()`), screenshot capture, and network-interception scraping; honours an ambient `HTTPS_PROXY` and auto-detects a pre-installed Chromium, so it works out-of-the-box in Claude Code web. Self-contained `scripts/browser.py` helper with a network-free self-check. Reimplemented in Python (no Node/extension runtime); inspired by [SawyerHood/dev-browser](https://github.com/SawyerHood/dev-browser) (MIT)
- **core 3.2.0**: Ponytail minimalism suite — four skills adapted from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT): `ponytail` (always-on lazy-coding discipline with a seven-rung YAGNI/stdlib-first ladder and `lite`/`full`/`ultra` intensity), `ponytail-review` (diff review for over-engineering), `ponytail-audit` (repo-wide bloat audit), and `ponytail-debt` (`ponytail:` shortcut-comment debt ledger); invocation hints namespaced to `/core:ponytail*`, prose cross-reference repointed to the `humanizer` skill, repo-standard frontmatter added
- **obsidian 1.4.0**: shared validation module (`skills/_shared/scripts/validate.py` + `validation-rules.md`) — deterministic frontmatter, kind/type, dead-link, and asymmetric-link checks used by all wiki skills
- **obsidian 1.4.0**: write-time validation gate in `wiki-ingest` and `wiki-migrate-file` — malformed pages are blocked with a structured error before any vault write
- **obsidian 1.4.0**: contradiction propose-and-confirm workflow in `wiki-ingest` — conflicting claims are surfaced for user resolution before the page is committed
- **obsidian 1.4.0**: `wiki-think` skill — structured deep reasoning against the knowledge base in challenge / connect / socratic mode; optional `type: thinking` page output
- **obsidian 1.4.0**: `wiki-maintain` skill — non-interactive lint + deterministic auto-fix pass with written report; cron/launchd scheduling recipes provided
- **obsidian 1.4.0**: `wiki-lint` refactored to delegate all deterministic checks to the shared validation module (behavior unchanged)
- **git-workflow 2.3.0**: `hunk-review` skill for interactive terminal diff review sessions via the Hunk CLI — session discovery, hunk navigation, and batch inline commenting (adapted from [modem-dev/hunk](https://github.com/modem-dev/hunk), MIT)
- **obsidian 1.3.0**: `today` skill — prioritised daily briefing from TaskNotes, Google Calendar, Gmail, Linear, and GitHub; writes to today's Obsidian daily note
- **obsidian 1.3.0**: `weekly-review` skill — structured weekly retrospective with completed tasks, shipped code, meetings, wiki learnings, and Linear progress; preserves user-written Reflection section on re-runs
- **obsidian 1.3.0**: `project-pulse` skill — GitHub repository status snapshot categorised as Active / Dormant / Stalled; terminal output only
- **obsidian 1.3.0**: `ideas` skill — opportunity mining across wiki, GitHub portfolio, stakeholder notes, and market trends; writes a structured ideas document to the vault
- **obsidian 1.3.0**: `update_daily_note.py` script — configurable note create/update utility with `--vault`, `--daily-dir`, `--template`, `--section-heading`, and `--anchor` CLI flags; resolves config from CLAUDE.md keys and environment variables with auto-detection fallback
- **obsidian 1.3.0**: all four new skills use a unified CLAUDE.md configuration system (`obsidian_vault`, `obsidian_daily_dir`, `github_org`, etc.) with environment variable overrides and vault auto-detection
- **education 1.5.0**: `explain-code` skill — patient programming instructor that explains code structure and design decisions, adapts to student level (Beginner / Intermediate / Advanced), and generates exercises
- **gemini-bridge 1.1.0**: `analyze` skill — delegates large-context or multimodal analysis to Gemini 2.5 Pro with automatic Claude-vs-Gemini routing guidance
- **gemini-bridge 1.1.0**: `compare` skill — independent two-approach comparison via Gemini implementing the "propose with Claude, validate with Gemini" pattern
- **gemini-bridge 1.1.0**: `vision` skill — transforms screenshots, mockups, diagrams, and PDFs into code or documentation using Gemini's multimodal capabilities
- **code-quality 3.1.0**: `ruff-check` skill — lints and formats Python files via Ruff; activates on natural-language requests such as "lint my Python"
- **git-workflow 2.4.0**: `resolve-conflicts` skill — semantic merge conflict resolution with 10-step workflow, test validation, and structured report; activates on "I have merge conflicts"
- **project-management 2.7.0**: `document-handoff` skill — creates comprehensive pre-compact handoff documentation; activates on "prepare a handoff" or "context is getting too large"

### Changed

- **education 5.1.0**: result of the first `/marketplace-ops:plugin-review` run. The Swiss German and linter reference files of `markdown-syntax-formatter` are about two thirds shorter with the same rules, the implementation notes of `md-to-pdf` moved into a reference file, and a course-specific example became neutral. No change in invocations
- **obsidian 2.0.2**: `today` and `weekly-review` share one Plane GraphQL recipe (`_shared/plane-graphql.md`), the Reminders script moved to a reference file, the TaskNotes file-scan fallback of `today` is gone, and `ideas` shrank from 256 to 94 lines. No change in behaviour or invocations
- **core 6.0.0** (breaking): `check-commands` and `check-agents` (640 lines of prose) run a single script, `scripts/validate_frontmatter.py`, and only explain its findings; the `--fix` option of `check-agents` is gone. The rules follow this repository's own (commands: `description` and `allowed-tools` required, `name` and `usage` invalid; agents: `name`, `description`, `category`, `model` enum, `color`). Eight tests added
- **obsidian 1.6.0**: `today` and `weekly-review` no longer default to a specific Plane workspace (`tf`) or instance URL. `plane_workspace` has no default and the Plane step is skipped when unset; `plane_url` is optional (identifiers without a link). Example identifiers are `PROJ-123`. Migration: set `plane_workspace` and `plane_url` in `~/.claude/CLAUDE.md` or the environment
- **Repository workflow**: switched to **trunk-based development**. Retired the `develop` integration branch — `main` is now the single long-lived branch and the live marketplace source; all work lands via short-lived branches and Pull Requests to `main`. Updated branch protection, CI triggers (`validate-plugins.yml`, `branch-protection.yml`), `CLAUDE.md`, `CONTRIBUTING.md`, and `.github/BRANCH_PROTECTION_SETUP.md`. Rationale: a dedicated `develop` only pays off with batched, staged releases against a consuming environment, which this marketplace does not have.

### Removed

- **core 5.0.0** (breaking): `ponytail-review`, `ponytail-audit` and `ponytail-debt` are modes of one skill, `/core:ponytail review|audit|debt`; the mode details load from a reference file only when used. Always-on behaviour, levels and rules are unchanged
- **dev-browser** (breaking): plugin removed from the marketplace. Navigating, filling forms, screenshots and testing are covered by the Playwright MCP server, the Claude in Chrome extension and the built-in browser skill; the plugin's own differences (persistent profile, sandbox proxy detection, a 117-line helper script) did not justify a separate plugin. Last published version 1.0.0 stays in the Git history
- **education 5.0.0** (breaking): removed the command and skill `explain-code` and the agents `java-tutor` and `markdown-syntax-formatter` (generic tutoring and explaining, plus a duplicate of the skill). The `markdown-syntax-formatter` skill shrank from 207 to about 30 lines; `md-to-pdf` is unchanged. The marketplace no longer ships any agent. **obsidian 2.0.1**: the wiki skills call the formatter as a skill, not as an agent
- **development 3.0.0** (breaking): `init-project` removed. It listed files a current model creates unprompted, and its `develop` default contradicted the trunk-based workflow. The conventions (Gradle Kotlin DSL instead of Maven, Java 21, initial commit via `/git-workflow:commit`) move into the project's `CLAUDE.md`. `update-documents` stays
- **obsidian 2.0.0** (breaking): removed the skills `project-pulse` and `wiki-think`; `wiki-maintain` is now a wrapper over `wiki-lint`; invocation names in skill descriptions and in the cron recipes corrected to `/obsidian:<skill>`; one precedence rule for the wiki root (`wiki_root` in the vault's `CLAUDE.md`, else `obsidian_wiki_root`, else `Wiki`); `tasknotes` skill text cut from 169 to 40 lines. Scheduled jobs that call `/wiki:maintain` must use `/obsidian:wiki-maintain`
- **core 4.0.0** (breaking): removed the commands `check`, `run-ci`, `create-command`, `build-skill` and `package-skill`, the agents `command-expert` and `agent-expert`, and the four skill-builder agents with their README (about 3.6k lines). The official `skill-creator` plugin covers building and evaluating skills; the rest is default model behaviour. Kept: `check-commands`, `check-agents`, `humanizer`, `pdf-to-markdown`, `antml-prompt-writer`, the Ponytail skills
- **code-quality 4.0.0** (breaking): removed the agents `code-reviewer`, `python-expert` and `frontend-developer` (generic checklists; `/code-review` and `/security-review` cover reviews) and the duplicate `ruff-check` command. One skill remains, `/code-quality:ruff-check`
- **development 2.0.0** (breaking): `init-project` is one skill (the command, the `professional-init-project` skill and the `--with-skills` flag are gone). Removed about 2.4k lines of Python generators that neither the command nor the skill ever called, and the `java-developer` agent. `update-documents` stays
- **project-management 3.0.0** (breaking): all commands are skills with unchanged invocations. Removed the Linear provider (`--linear`, `--linear-issue`; Linear is archived), the `epic-orchestrator` agent, the Linear integration guide and about 10.7k lines of generic reference guides for PRDs, plans, estimation, agent mapping, quality gate and troubleshooting. What remains: the plan file formats, the Plane guide and six skills of 40 to 70 lines each. The plugin shrank from about 14k to about 0.5k lines
- **git-workflow 3.0.0** (breaking): `commit`, `create-pr` and `resolve-conflicts` are skills with the same invocations; the `--with-skills` flag and `commit --force-push` are gone. Removed the `professional-commit-workflow` and `professional-pr-workflow` skills with their Python scripts and validators (about 1.9k lines), the duplicated `references/` and `docs/` trees and the Linear path of `post-merge-cleanup` (Plane replaces it). The plugin shrank from about 13.4k to about 1k lines
- **education 4.0.0** (breaking): `md-to-pdf` options, `md-to-pdf.toml` keys and `[these]` fields renamed from German to English (`--kopf-links` to `--header-left`, `schrift` to `font`, `[these]` to `[thesis]`, `titel` to `title`, and so on; full table in the plugin README). Template placeholders renamed accordingly. Output text, error messages and Python function names stay German
- **education 3.0.0** (breaking): `md-to-pdf` profile `ffhs-thesis` renamed to the generic profile `thesis`. The FFHS name is no longer hard-coded in the template; a new optional `[these].institution` field takes it instead. Macros renamed (`\thesisVorspann`, `\thesisVerzeichnisse`). The FFHS preset moved to the private marketplace. Tests extended (29)
- **education 2.0.0** (breaking): `ffhs-lecture-slides` skill removed from the public marketplace together with its `.pptx` template, because it carries institutional branding and course outlines. It moved to the private marketplace. `md-to-pdf` and its `ffhs-thesis` profile stay for now
- **gemini-bridge**: plugin removed from the marketplace. Its two reasons no longer hold: Claude models now handle 1M-token contexts and native image/PDF input themselves, and the plugin's own routing rules ("use Gemini above ~150K tokens or for images") depended on the old limits. Users who enabled `gemini-bridge@talent-factory` should remove it from `enabledPlugins`. The last published version is 1.1.0 and stays available in the Git history.

### Fixed

- **obsidian 2.0.3**: the `asymmetric` rule of the wiki validator exempts hub and catalogue pages (`type: hub`) as the target of a `related:` link: no finding, no auto-fix, so `--auto-fix` no longer inflates hubs with back-references.
- **git-workflow 3.0.2**: `post-merge-cleanup` sends any message the caller asked for (for example a `rex send` report) before it removes the worktree it runs in, because afterwards every shell command is refused until the working directory is reset
- **git-workflow 3.0.1**: `post-merge-cleanup` runs its git commands as `git -C "$root"`, so it can remove the worktree the session itself works in (no directory change into the main directory), removes that worktree last, and uses `branch -D` without asking once step 3 found the merged PR (a squash merge always makes `-d` refuse)
- **project-management 2.8.2**: examples and defaults are generic: `PROJ-123` instead of company ticket IDs (`TF-792`, `TF-177`, ...), no company Plane URL in `implement-task`, and the document-handoff example no longer reuses a customer product's file names and wording
- **core 3.3.1**: `pdf-to-markdown` default model is `claude-opus-5-5`; `check-commands` examples use existing paths
- **project-management 2.8.1**: Plane guide and `implement-task` use the single `plane` MCP server with a `workspace` parameter instead of the retired `plane-tf` server; example identifiers genericised
- **git-workflow 2.4.2**: Default merge target of `resolve-conflicts` is `main` instead of `develop` (trunk-based development)
- **git-workflow 2.4.1**: commit messages and PR descriptions are written in English, matching the language policy in `CLAUDE.md` (the commands and the `professional-commit-workflow` skill instructed German); the commit type catalogue, fallback descriptions, and imperative conversion in `commit_message.py` were translated accordingly
- **obsidian 1.5.1**: `today` reads every page of each Plane project until `hasNextPage` is `false` (safety cap 20 pages) instead of stopping after 5 — open items on the last page were dropped; also handles the compact table result format and retries on HTTP 429
- **education 1.8.2**: `ffhs-lecture-slides` table header gradient spans the whole header row instead of restarting per cell; `md-to-pdf` SKILL.md frontmatter was invalid YAML (unquoted `description` containing a colon) and now uses a block scalar
- **education 1.8.1**: `md-to-pdf` SKILL.md prose translated from German to English (documentation only, no behaviour change)

- **CI**: `Security Scan` job — Trivy now runs from the `aquasec/trivy` Docker image, pinned by digest (v0.76.2), instead of `aquasecurity/trivy-action`, whose release download failed on the runners so the scan never ran; `certifi` and `gitpython` in `uv.lock` updated to fix the findings the scan then reported
- **CI**: `validate-plugins.yml` also triggers on `docs/**`, `README.md`, `CLAUDE.md` and `CHANGELOG.md`, so documentation-only PRs get the required status checks instead of staying blocked

- **education 1.7.1**: `md-to-pdf` ConTeXt output — code blocks use a monospaced font (`tt`), so indentation is kept, and the shaded frame around code blocks is removed, so the last code line no longer overlaps the footer at a page break

## [1.5.0] - 2026-05-01

### Added

- **obsidian**: LLM-Wiki workflow with four new skills — `wiki-ingest`, `wiki-lint`, `wiki-migrate-file`, `wiki-query`
- **obsidian**: Configurable `<wiki-root>` placeholder (default `Wiki/`) with vault-level `CLAUDE.md` overrides for `wiki_root` and `wiki_migration_cap`
- **obsidian**: Keywords `wiki`, `knowledge-base`, `llm-wiki`

### Fixed

- **education 1.8.1**: `md-to-pdf` SKILL.md prose translated from German to English (documentation only, no behaviour change)

- **core**: `pdf-to-markdown` skill — `convert_vision_api` referenced an undefined `end_page` in the header f-string, raising `NameError` after every Vision API run; fixed by computing `end_page` from `start_page + pages_converted - 1`
- **core**: `pdf-to-markdown` skill — `total_pages` was reused for both the converted slice and the full PDF length; now derived separately via `pdfinfo_from_path` so the header reads "Pages: 5-10 of 247" instead of "5-10 of 6"
- **core**: `pdf-to-markdown` skill — default Vision API model updated from the retired `claude-sonnet-4-20250514` to `claude-opus-4-7` for high-resolution image handling

### Plugin Versions

| Plugin | Version |
|--------|---------|
| git-workflow | 2.2.2 |
| project-management | 2.6.2 |
| code-quality | 3.0.2 |
| education | 1.4.0 |
| core | 3.1.3 |
| obsidian | 1.2.0 |
| development | 1.3.2 |
| gemini-bridge | 1.0.1 |

---

## [1.4.0] - 2026-03-28

### Added

- **education**: FFHS Lecture Slides skill for reveal.js and PowerPoint presentation generation
- **education**: Keywords for FFHS, presentations, and slides

### Plugin Versions

| Plugin | Version |
|--------|---------|
| git-workflow | 2.2.2 |
| project-management | 2.6.2 |
| code-quality | 3.0.2 |
| education | 1.4.0 |
| core | 3.1.3 |
| obsidian | 1.1.2 |
| development | 1.3.2 |
| gemini-bridge | 1.0.1 |

---

## [1.3.1] - 2026-03-13

### Changed

- **Marketplace version**: 1.3.1
- **Frontmatter standardization**: Normalized YAML frontmatter across all 38 agent and command files (field ordering, missing fields, data type corrections)
- **Language policy enforcement**: Translated 13 German reference and skill documentation files to professional English
- **Agent tools format**: Converted comma-separated tool strings to proper YAML arrays in 4 skill-builder agents
- **Category taxonomy**: Unified `develop` → `development`, `project-task-management` → `project`
- **Version synchronization**: Updated all README.md and docs/ files to match plugin.json versions

### Plugin Versions

| Plugin | Version |
|--------|---------|
| git-workflow | 2.2.2 |
| project-management | 2.6.2 |
| code-quality | 3.0.2 |
| education | 1.3.3 |
| core | 3.1.3 |
| obsidian | 1.1.2 |
| development | 1.3.2 |
| gemini-bridge | 1.0.1 |

### Fixed

- **education 1.8.1**: `md-to-pdf` SKILL.md prose translated from German to English (documentation only, no behaviour change)

- Git identity configuration in auto-tag GitHub Actions workflow
- Gemini Bridge command and agent frontmatter errors
- Silent None return in Gemini Bridge status endpoint
- `java-developer` agent: Moved `<example>` blocks from frontmatter description to body

---

## [2.6.0] - 2026-02-27

### Added
- **project-management**: New `/project-management:init-task` command for single-task creation with duplicate detection, ATOMIC validation, and mandatory Definition of Done
- **project-management**: Task template reference with extended metadata fields (Type, Plan, Definition of Done)
- **project-management**: Duplicate detection reference with cross-provider search (filesystem + Linear)
- **project-management**: Validation rules reference with ATOMIC criteria enforcement

---

## [Pre-2.6.0] - Earlier plugin history

### Added

- Initial project setup with OpenSource best practices
- Comprehensive documentation for contributors
- GitHub Actions workflows for CI/CD
- Branch protection guidelines and automation
- Security policy and vulnerability reporting process

### Plugins

#### project-management 2.5.0 (Minor Update)

- 🧠 Added plugin orchestration to `/project-management:implement-task` (Superpowers brainstorm, agent routing, quality gate)
- ⚡ Added skip options: `--skip-brainstorm`, `--skip-quality-gate`
- 📚 Added reference documentation: agent-routing, context-analysis, quality-gate
- Now includes 5 commands, 1 agent

#### git-workflow 2.2.0 (Minor Update)

- ✨ Added `/resolve-conflicts` command for intelligent merge conflict resolution
- 📖 Added comprehensive reference documentation (strategies, best practices, troubleshooting)
- 🧠 Smart merge strategy with semantic code analysis
- 🔀 Support for `smart`, `ours`, and `theirs` strategies
- 🧪 Automated test and lint validation after resolution
- Now includes 4 commands and 3 professional workflow skills

#### development 1.3.0 (Minor Update)

- ✨ Added `update-documents` skill for documentation synchronization
- 📄 Syncs content between CLAUDE.md, README.md, and docs/
- 🔍 Code block awareness to avoid false section detection
- 📝 Auto-creation of missing sections in target files
- Now includes 1 command, 1 agent, and 2 skills

#### core 3.1.0 (Minor Update)

- ✨ Added `pdf-to-markdown` skill for PDF to Markdown conversion
- 📄 Dual-mode support: fast (PyMuPDF) and vision (Claude Code analysis)
- 🔍 LaTeX umlaut correction (¨a → ä, ¨o → ö, ¨u → ü)
- 🇨🇭 Swiss German orthography (ß → ss)
- 📊 Table recognition and code block detection
- 📚 Added comprehensive guide in docs/guides/pdf-to-markdown.md
- Now includes 7 commands, 2 skills, and 2 expert agents

#### git-workflow 2.1.0 (Minor Update)

- ✨ Added `post-merge-cleanup` skill for automated branch cleanup after merge
- Now includes 3 skills total

#### obsidian 1.1.1

- 🔧 Patch release with minor improvements

#### education 1.3.1

- 🔧 Patch release with minor improvements

#### development 1.2.1

- 🔧 Java projects now always use Gradle Kotlin DSL (not Maven)
- 🔧 Initial commit uses `/git-workflow:commit`
- 📚 Clearer step-by-step instructions in skill

#### development 1.1.0 (NEW)

- New plugin for expert development agents and project initialization
- Added `java-developer` agent (moved from code-quality plugin)
- Added `/init-project` command (moved from core plugin)
- All documentation in professional English

#### code-quality 3.0.0 (Breaking Change)

- Breaking: Moved `java-developer` agent to development plugin
- Updated description and documentation

#### core 3.0.0 (Breaking Change)

- Breaking: Moved `/init-project` command to development plugin
- Updated documentation to English
- Now includes 7 commands, 1 skill, and 2 expert agents

#### git-workflow 2.0.0 (Major Update)

- ✨ Migrated comprehensive commands from dotfiles with full references
- ✨ Added `/pr-edit-history` command for PR description tracking
- ✨ Integrated professional-commit-workflow skill (~70% faster)
- ✨ Integrated professional-pr-workflow skill
- 📚 Added comprehensive reference documentation:
  - commit/best-practices.md - Commit quality guidelines
  - commit/commit-types.md - Complete emoji conventional commits
  - commit/pre-commit-checks.md - Automated validation details
  - commit/troubleshooting.md - Common issues and solutions
  - create-pr/code-formatting.md - Automatic formatting
  - create-pr/commit-workflow.md - Commit management in PRs
  - create-pr/pr-template.md - PR description structure
  - create-pr/troubleshooting.md - Common PR issues
- 🔧 Enhanced pre-commit checks for Java, Python, React, Documentation
- 🔧 Improved PR description generation from all commits
- 📖 Extensive README with examples, best practices, and troubleshooting

#### project-management 2.2.0 (Major Update)

- ✨ Added `/create-plan` command with Linear integration and task breakdown
- ✨ Added `/implement-task` command with git worktree workflow
- ✨ Added `/update-task` command for task status updates
- ✨ Enhanced `/create-prd` with comprehensive templates
- 📚 Added comprehensive reference documentation (13 files):
  - create-prd/best-practices.md - PRD quality guidelines
  - create-prd/sections-guide.md - Detailed section templates
  - create-prd/templates.md - Ready-to-use templates
  - create-plan/agent-mapping.md - Agent selection guidelines
  - create-plan/best-practices.md - Planning methodologies
  - create-plan/filesystem.md - File-based plan storage
  - create-plan/linear-integration.md - Linear API usage
  - create-plan/task-breakdown.md - Task decomposition
  - implement-task/best-practices.md - Implementation guidelines
  - implement-task/filesystem.md - Task file management
  - implement-task/linear.md - Linear integration
  - implement-task/troubleshooting.md - Common issues
  - implement-task/workflow.md - Complete workflow guide
- 🔗 Integrated Linear API for issue synchronization
- 🌲 Added git worktree support for isolated development
- 📖 Extensive README with workflow examples and Linear setup

#### core 2.1.0 (Major Update)

- ✨ Added `/check` command for project validation without commits
- ✨ Added `/create-command` for pattern-based command generation
- ✨ Added `/init-project` for OpenSource project initialization
- ✨ Added `/run-ci` for local CI execution with auto-fix
- 🤖 Added agent-expert agent for agent design and optimization
- 🤖 Added command-expert agent for CLI development
- 🤖 Added skill-builder agent system (4 specialized agents):
  - skill-elicitation-agent - Requirements gathering
  - skill-generator-agent - Code generation
  - skill-validator-agent - Testing and validation
  - skill-documenter-agent - Documentation creation
- 🎨 Added humanizer skill for text humanization and AI writing improvement
- 🔧 Enhanced `/check-commands` with best practices validation
- 🔧 Enhanced `/check-agents` with color attribute checking
- 🔧 Enhanced `/build-skill` with elicitation-driven development
- 🔧 Enhanced `/package-skill` with dependency checking
- 📖 Extensive README with 8 commands, 3 agents, and 1 skill

#### code-quality 2.0.0 (Major Update)

- ✨ Added `/ruff-check` command for Python linting with Ruff
- 🤖 Added code-reviewer agent for proactive code reviews
- 🤖 Added python-expert agent for idiomatic Python development
- 🤖 Added java-developer agent for modern Java/Spring Boot
- 🤖 Added frontend-developer agent for Next.js/React/Tailwind

#### education 1.1.0

- 🤖 Added markdown-syntax-formatter agent for Markdown formatting
- 📚 Converts visually formatted text to proper Markdown syntax
- ✅ Fixes formatting issues (lists, headings, code blocks, emphasis)

#### obsidian 1.0.1

- ✨ Initial release with TaskNotes Plugin API integration
- 🎯 Task management via natural language (German/English)
- 📝 List, create, update, and delete tasks in Obsidian
- 💡 Work recommendations based on task priorities
- 🔗 Direct integration with Obsidian vault via HTTP API
- 🛠️ CLI commands for task management
- 📖 Comprehensive documentation with setup guide

### Infrastructure

- GitHub Issue templates (bug report, feature request)
- Pull Request template with comprehensive checklist
- Automated PR labeling based on content and size
- Stale issue and PR management
- First-time contributor greeting workflow
- Branch protection validation workflow
- Plugin validation and testing workflow
- Security scanning integration
- Markdown link checking

### Documentation

- CODE_OF_CONDUCT.md with contact information
- SECURITY.md with security policies and reporting
- CONTRIBUTING.md with detailed contribution guidelines
- Plugin Development Guide (docs/PLUGIN_DEVELOPMENT.md)
- Branch Protection Setup Guide (.github/BRANCH_PROTECTION_SETUP.md)
- Enhanced .gitignore for better exclusions

### Configuration

- GitHub labeler configuration
- Markdown link check configuration
- Funding configuration (prepared for future use)

## Version Format

Versions follow semantic versioning (MAJOR.MINOR.PATCH):

- **MAJOR:** Breaking changes
- **MINOR:** New features, backwards compatible
- **PATCH:** Bug fixes, backwards compatible

## Categories

Changes are grouped by category:

- **Added:** New features
- **Changed:** Changes to existing functionality
- **Deprecated:** Features that will be removed
- **Removed:** Removed features
- **Fixed:** Bug fixes
- **Security:** Security improvements
- **Infrastructure:** CI/CD, tooling, and infrastructure changes
- **Documentation:** Documentation updates

## Links

- [GitHub Releases](https://github.com/talent-factory/claude-plugins/releases)
- [GitHub Milestones](https://github.com/talent-factory/claude-plugins/milestones)
- [Roadmap](https://github.com/talent-factory/claude-plugins#roadmap)

---

*For plugin-specific changelogs, see individual plugin README files.*
