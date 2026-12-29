# The Pass: agent instructions

A kitchen display for GitHub issues and pull requests. It shows who is on each ticket, whether it is moving, and whether it is going stale. Read `PRODUCT.md` before you change behaviour and `DESIGN.md` before you change how it looks.

## Two apps

| Where | What | Role |
| --- | --- | --- |
| repo root (`src/`, `api/`) | Vite + React kiosk with Vercel functions | The live demo and the behaviour reference |
| `pass/` | Rails 8 + Hotwire kiosk on SQLite | The rewrite. It must match the root app |

When you change a rule for freshness, progress, covers or layout in `src/lib/`, change its Ruby twin in `pass/lib/kitchen/` in the same pull request.

## Check your change

```bash
npm ci
npm run verify                              # lint, typecheck, tests, build
cd pass && bundle install && bin/rails test # only when pass/ changed (Ruby 3.2.3)
```

CI runs both on every pull request. The Vite app runs with `npm run dev`; `/` needs no GitHub account.

## Rules the code does not state

- The kiosk is the homepage. No marketing landing page.
- The heat pulse on waiting and stale tickets is deliberate. Keep it when you polish.
- Progress means a commit, a review, a CI conclusion, a comment from a person or a status label change. Bot comments, Projects field edits and description edits do not count.
- When no claim comment names an agent, show an empty chip. Never guess who is on a ticket.
- Claim your own ticket so the board can show you: add the comment in `docs/heartbeat.md` to the issue or pull request.
- This repository is separate from Fuse On. Leave its Basecamp, merge queue and nightly promote process out.

## Skills

Skills pinned here win over your defaults.

| Job | Skill |
| --- | --- |
| Any work | `using-superpowers` first |
| Creative work | `brainstorming` → spec in `docs/superpowers/specs/` |
| Implementation plan | `writing-plans` → `docs/superpowers/plans/` |
| Isolated workspace | `using-git-worktrees` |
| Production code | `test-driven-development` (throwaway shotgun HTML is the only exception) |
| Execute a plan | `subagent-driven-development` (preferred) or `executing-plans` |
| After each task | `requesting-code-review` / `receiving-code-review` |
| Before claiming done | `verification-before-completion` |
| Finish the branch | `finishing-a-development-branch` |
| Bugs | `systematic-debugging` |
| Independent parallel work only | `dispatching-parallel-agents` |
| New skill in this repo only | `writing-skills` |
| Design vocabulary | Impeccable (`npx impeccable install`). Commands: typeset, layout, colorize, animate, quieter, bolder, distill, clarify, adapt, onboard, harden, optimize, polish, audit |
| Visual alternatives | gstack `/design-shotgun` → `/design-html` → `/plan-design-review` |
| After watched use | gstack `/plan-ceo-review` |
| After the wedge is chosen | gstack `/plan-eng-review` |
| Hosted URL | gstack `/qa` `/review` `/ship` |
| Product judgment | `user-feedback-system`, `continuous-discovery`, `jtbd-building`, `zero-to-launch`, `positioning-craft`, `metrics-frameworks`, `growth-embedded`, `ai-startup-building`, `strategic-build`, `ship-decisions` |

Do not pin Beautiful UI as a competing taste skill. Steal Task Rows / Tool Chips / Approval Card craft only.
