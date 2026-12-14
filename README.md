# Mini-Game Acceptance Skills

Battle-tested acceptance checklists for shipping a WeChat mini-game with AI agents, distilled from real delivery failures. The core lesson: **restrictions written as prose don't hold — every rule must become a measurable acceptance item with a pass line, or it will be violated and nobody will catch it.**

## What's inside

- **`skills/minigame-build-acceptance/`** — the acceptance pass for every new build: document-logic checks *and* mockup-fidelity checks (neither is dispensable), measurable art rules (equal-ratio scaling only with reported sx/sy, zero touch-edge pixels, measured spacing ≥16px/24px, completeness per page), motion-design acceptance items (duration tiers, tap feedback ≤150ms, easing direction, overshoot budget), and the rule that completion claims require fresh same-round evidence paired claim-by-claim.
- **`skills/game-pack-delivery-gate/`** — the final delivery gate: re-read counts against the actual package, verify archive integrity and filename encoding, and emit a READY / CONCERNS / NOT READY verdict before anything reaches the user.

## Why this exists

These skills came out of shipping a casual WeChat mini-game for office workers with a small multi-agent team (design, code, art, review). Early builds passed self-checks while shipping visible defects — stretched base plates, edge-hugging titles, silently lost animations. The fix was procedural: slice-first art workflow, measurable acceptance items, delegated work verified from disk rather than self-reports, and a hard delivery gate. This repo is that procedure, written so an AI agent (or a human) can run it.

MIT licensed.
