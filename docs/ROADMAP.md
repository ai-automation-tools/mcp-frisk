<h1 align="center">🗺️ Roadmap</h1>

<p align="center">
  <em>From two single-tool repos to one MCP suite that new tools join as folders.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/now-phase_2:_rename_and_hosts-F59E0B?style=for-the-badge" alt="Now: Phase 2">
  <img src="https://img.shields.io/badge/stage-public_since_2026--11--27-2ea44f?style=for-the-badge" alt="Stage: public since 2026-11-27">
  <a href="../README.md"><img src="https://img.shields.io/badge/↩-README-6B7280?style=for-the-badge" alt="Back to README"></a>
</p>

---

Worked by hand: suite-wide work only. Each tool's roadmap is `tools/<tool>/docs/ROADMAP.md`, worked by
that tool's roadmap routine. **Every item above `## After public release` is a go-live gate** for the
suite. Ticking an item adds its line to the [changelog](CHANGELOG.md) and updates any doc it made
stale, in the same commit.

## 🧱 Phase 1: One repo (done 2026-12-04)

- [x] mcp-frisk in `tools/mcp-frisk/`, mcp-tool-rugpull-gate imported with its history into `tools/mcp-tool-rugpull-gate/` — done 2026-12-04: `git subtree add`
- [x] npm workspaces, one lockfile; `npm run lint`, `npm test`, `npm run build` at the root run both tools — done 2026-12-04
- [x] One CI (Ubuntu and Windows) with each tool's extra checks, including rugpull-gate's Action as `uses: ./tools/mcp-tool-rugpull-gate`; one Pages site serving `/mcp-frisk/`, `/mcp-tool-rugpull-gate/` and an index. The root workflows use checkout v7, setup-node v7, upload-pages-artifact v5 and deploy-pages v5, as the NHI Toolkit does — done 2026-12-04
- [x] Repo, demo, clone and Action URLs in both tools point at `mcp-toolkit`; mcp-frisk's Cronsole templates run `tools/mcp-frisk/dist/cli.js` (0.2.0) — done 2026-12-04

## 🏷️ Phase 2: Rename and hosts

- [ ] Repo renamed `mcp-frisk` → `mcp-toolkit` (GitHub redirects the old URLs)
- [ ] Pages custom domain `mcp-toolkit-demo.ai-automation-tools.dev`, HTTPS enforced; `/`, `/mcp-frisk/` and `/mcp-tool-rugpull-gate/` answer 200
- [ ] Both tool homepages (`mcp-frisk-site`, `mcp-tool-rugpull-gate-site`) link the suite repo, the new demo paths, the suite clone steps and the Action's new path
- [ ] `mcp-tool-rugpull-gate` archived with a README pointing here. Existing `uses: ai-automation-tools/mcp-tool-rugpull-gate@<sha>` steps keep working: an archived repo stays readable
- [ ] Local clone folder `Live_Apps/mcp-frisk` → `Live_Apps/mcp-toolkit`, archived clone to `Repos/Archive/mcp-tool-rugpull-gate`; then the jobs' `repo`, `fleet.json` and REPOS.md follow

## 🔗 Phase 3: Everything that named the old repos

- [ ] Routines: `fleet.json`, the two roadmap and two upstream jobs (suite repo, per-tool branch prefixes, prompts read `tools/<tool>/`), `org-pr-sweep` target, `surfaces.json`
- [ ] Landing page cards, Pillar A line and `docs/LINKS.md`; apex cards, GitHub list and `docs/LINKS.md`; `favicons.md` and `Icons/mcp-toolkit.svg`
- [ ] org-docs: Agent Security Suite members table, app-homepage playbook rows, release-checklist hosts, org README repo row
- [ ] `agent-skills` fetches both skills from `tools/<tool>/skills/`

## 🚦 Public release

- [x] Public: the repo kept mcp-frisk's public status; rugpull-gate's code was public too (both since 2026-11-27) — done 2026-12-04

## After public release

Nothing below blocks go-live.

### Growth

- [ ] One suite homepage at `mcp-toolkit.ai-automation-tools.dev` covering both tools, with the Cronsole catalog at `/registry/`; the two tool homepages forward to it
- [ ] The next MCP tool lands as `tools/<name>/`, not a new repo
