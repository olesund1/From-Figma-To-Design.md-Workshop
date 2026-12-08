# Facilitator guide

Owner: David Hellman (repo `david-hellman/ai-upskilling-ds`, Figma master file). **Backup owner: not named yet. Name a person before another facilitator relies on this.**

Audience: AI-design consultants between assignments, 5-10 people, one facilitator. Goal: everyone has run Figma -> `DESIGN.md` -> code -> checks and seen the result in the browser.

## Timings

| Block | Time |
|---|---|
| Intro | 10 min |
| Hands-on core (steps 1-5) | about 25 min, designed to finish in about 20 |
| Stretch (Storybook) | optional |

Measured timings: *not yet recorded. Fill in after the first real run.*

## Before the session

- [ ] Preflight sent to participants the day before (`workshop/PREFLIGHT.md`). Optional 15-minute setup clinic offered.
- [ ] Last CI run on `solution` is green and under 35 days old. If not, trigger `monthly-check` manually (Actions -> run workflow) or run locally on `solution`: `npm ci && npm run build && npm run build-storybook && npm run lint:design`. GitHub may disable scheduled workflows after 60 days without repo activity, so check the workflow is still enabled.
- [ ] Smoke test on your own seat (at most 4 Figma reads): run the step 2 prompt from `PARTICIPANT.md`, then `npm run lint:design`. Confirms the Figma MCP and the alpha spec still behave.
- [ ] Send participants the Figma link in the invite and chat. Never commit the link or file key: the repo is public.
- [ ] Figma file is view-only, shared with the Netlight org, and in a team project. Check that a View seat can open it.
- [ ] Repo is public and `git clone https://github.com/david-hellman/ai-upskilling-ds.git` works without login.
- [ ] Pairs planned (a beginner with a more experienced person). Remote: breakout rooms.

## Intro outline (the source of truth; the optional deck follows it)

1. **The problem (2 min).** A design system that only lives in Figma is invisible to coding agents. They guess colors and invent components. Show the starter page (built without the design system) with screenshots or a recording, not live.
2. **The idea (3 min).** Make the design system machine-readable and checkable. Four columns: Figma (source) -> `DESIGN.md` (generated) -> code (served) -> checks (verified).
3. **The task (3 min).** The 30-minute path, the "Done when" convention, pairing, and the fallback. Run the first prompt (step 2) live on the projector.
4. **Pointers (2 min).** Where this goes at scale: custom MCP server, skills, drift guards (`design.md diff`), `design.md export` for deterministic token files.

## Figma read budget

View/Collab and free seats get **20 Figma reads per month** in total (limits as of 2026-12-07, may change; `whoami` and a few write tools are exempt). The core path makes 4 reads (1 `get_variable_defs`, 3 `get_design_context`), target at most 6, plus 1 in preflight. Someone who already used the MCP this month may have none left: send them to the fallback prompt. The fallback is complete.

Measured in a cold-read run on a Full seat (2026-12-08): 4 reads (`get_variable_defs` on 5:2; `get_design_context` on 4:37, 4:57, 5:81) plus 1 non-read (`create_session`). A View or free seat has not been tested yet.

## Known failures and fixes

| Problem | Fix |
|---|---|
| `npm` fails with `EPERM` on `~/.npm` (root-owned cache) | `sudo chown -R $(id -u):$(id -g) ~/.npm`, or use `npm --cache /tmp/npmcache ...` |
| Node too old (build error from Vite) | Install Node 22.12 or newer from nodejs.org. Only Node 26 has been tested so far. |
| Install is slow on shared wifi | Ask people to pre-install the day before. Storybook is only needed for the stretch step. |
| Out of Figma reads, or no access to the file | Fallback prompt (step 2). Everything the core path reads is in `fallback/`. |
| `get_design_context` asks for a skill or a session | Let the agent load it. It does not cost an extra read. |
| Lint is not clean on the first run | Expected: the first draft usually has `orphaned-tokens` warnings for accent and highlight. Paste the output into Claude and have it fix `DESIGN.md`. |
| Someone peeks at the answer | The golden `DESIGN.md` and finished code only exist on the `solution` branch. |

## Lint allow-list

None. The golden `DESIGN.md` has 0 errors and 0 warnings, and every color token is referenced by a component.

## Regenerating `fallback/`

Refresh whenever the Figma file changes. Prompt for Claude with the Figma MCP (Full seat):

> Read the master Figma file (the link is in your own notes, never in this repo): `get_variable_defs` on `5:2`, `get_design_context` on `4:37`, `4:57` and `5:81`. Rewrite `fallback/figma-snapshot.json` with the variables, the Button and Card variants (fills, text colors, radii, padding, type) and the Brand notes text, keeping the existing structure. Then save screenshots of nodes `5:2`, `4:37`, `4:57` and `5:81` to `fallback/screenshots/` as `tokens.png`, `button.png`, `card.png`, `brand-notes.png`.

Then update the golden `DESIGN.md` on `solution` and run `npm run lint:design` there.

## Validation record

*Fill in after the cold-read run:* Figma reads used; whether the agent opened `fallback/` or `solution` unprompted; whether the first lint run was clean; the real time taken; a run with a View or free seat.
