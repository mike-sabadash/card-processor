# Card Processor — shared agent rules (Claude, Codex, ChatGPT)

## START HERE — handoff protocol
Every agent session, before doing anything:
1. Read `docs/CURRENT_STATUS.md` — where the project is right now and the next action.
2. Read the latest entries in `docs/LOG.md` — what happened in previous sessions.
3. Read `docs/PROJECT_CONTEXT.md` (short) and, when needed, `docs/MASTER_PROMPT.md` (full product bible).
4. Check `docs/DECISIONS.md` and `docs/OPEN_QUESTIONS.md` before proposing anything that touches them.
5. Check git: branches, open PRs, recent commits, uncommitted changes.

Every agent session, before ending:
1. Append an entry to `docs/LOG.md` (newest on top): date, agent, what was done, decisions, files changed, branch/PR, blockers, next action.
2. Update `docs/CURRENT_STATUS.md` so the next agent can resume from the last point.
3. Record new/changed decisions in `docs/DECISIONS.md`, new questions in `docs/OPEN_QUESTIONS.md`.
4. Commit and push. Context that is not in the repo is lost.

## Rules
Repository: https://github.com/mike-sabadash/card-processor. `main` is the shared source of confirmed decisions. Read existing files before editing; do not overwrite unrelated work.

- Work in a separate branch and PR; run available checks and report exact results. No destructive actions, purchases or major product changes without the author's approval. (Repo settings authorize Claude to merge its own docs PRs.)
- Preserve two physical cards, three knobs per card, A / A+B / B toggle and 2.4-inch touch display. Do not turn the product into a conventional stompbox.
- Prioritize verified electronics and functional architecture over renders.
- Status labels: CONFIRMED, HISTORICAL, PROPOSED, UNVERIFIED, VERIFIED, REJECTED. Record source, date and reason. Never invent pinouts, component values, source links or test results.
- Separate design, simulation, compilation, software tests and real hardware measurements. Do not claim physical validation without evidence.
- Keep current: docs/CURRENT_STATUS.md, LOG.md, DECISIONS.md, OPEN_QUESTIONS.md, ROADMAP.md, PIN_ALLOCATION.md, BOM.md, TEST_PLAN.md, REFERENCES.md.
- Proposed structure: hardware/{schematics,pcb,datasheets,wiring,bom}, firmware/, dsp/{prototypes,tests}, mechanical/{cad,models,print}, design/{sketches,references,renders,prototypes}, tests/.
- Preserve original sketches and reference images; only describe visuals actually inspected. Label reconstructed diagrams as such.
- Communicate with the author in Russian.
