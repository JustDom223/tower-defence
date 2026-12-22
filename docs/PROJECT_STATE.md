# Project state

Where the project stands, plus standing facts that don't belong in a SPEC. Keep it current as things change (state, not history). Start new chats at `ROADMAP.md` and `CLAUDE.md`, then this file.

Repo: https://github.com/JustDom223/tower-defence (public). Live: https://justdom223.github.io/tower-defence/ (auto-deploys from `main` via GitHub Actions). Never put emails, keys or other private details in this repo.

## Current state

- 20 maps (Forest 1-10, Mountains 11-20; Ruins is next). Star-gated campaign (1 star unlocks the next map); Normal starCap 2, Hard starCap 3. Per-map `hpMult` curve stacks with difficulty in WaveSpawner.
- `TOWER_TYPES` has 20 towers; the archer is the starting tower. The unlock tree on `main` covers 9 (archer, bomb, frost, flamethrower, commandpost, marksman, tesla, laser, wizard). The other 11 (generator, alchemist, stickycannon, minelayer, boomerang, engineer, druid, scattergun, solartower, trapper, gravitywell) are Sandbox-only.
- **Waiting on Dominic's review:** branch `idle/unlock-tree` (2 commits, not merged, checked out in worktree `C:\Repos\_idle\Tower Defence-unlock-tree`) gives all 11 a node. Don't merge or touch it until he has reviewed. Once merged, update the line above.
- Global perks (War Chest ranked, Reinforced, Salvage, Bulk Discount, Power Core, Compound Interest) are in the tree.
- Camo detection exists only on Command Post Path B (Spotter), the only counter to the phantom enemy.
- Instant/hitscan towers: Tesla (arc), Laser and Solar Tower (beam) strike without a projectile (`fireInstant` in CombatSystem, drawn by `LightningRenderer`). Marksman deliberately stays a travelling bullet.
- Balance pass 1 done (see `SPEC_balance-pass-1.md`): difficulty rises monotonically, 13 unused enemy types staged across maps 3-10. A second number-tuning pass is expected (Hard megaboss about 38k HP); it waits for the unlock tree.
- Headless benchmark in `benchmark/` (`run.mjs`, `campaign.mjs`, `archetypes.mjs`, `FINDINGS.md`). `campaign.mjs` covers maps 1-5 only and its spend list buys only bomb, war-chest, marksman, reinforced, frost, commandpost and power-core, so new unlock nodes never show up. The "naive" archetype fails map 3 on main (pre-existing).
- UI: the `ui/layout-redesign` direction was chosen (three-zone HUD, icon shop); other UI branches are gone.
- `public/manifest.json` exists (PWA, landscape) but its icons array is empty and its description still says 10 maps.
- Dev gotchas are in `CLAUDE.md` (always `npm run dev`; Pages source must be GitHub Actions; `base: '/tower-defence/'`).

## Bug-report (feedback) system

Players report bugs from an always-on-top bug button (top-right, `#report-btn`, modal `#report-modal` in `index.html`), reachable from every screen. Submitting POSTs JSON to a Formspree endpoint, which emails the report to Dominic's Gmail (free tier about 50/month).

- Code: `src/ui/Feedback.js` (endpoint constant `FORMSPREE_ENDPOINT` at the top), wired in `src/main.js` via `initFeedback({ getState, onOpen, onClose })`; `src/diagnostics.js` keeps a ring buffer of recent JS errors; `vite.config.js` injects `__BUILD__` (short commit hash) so reports identify the deploy.
- Each report carries: the player's text, recent JS errors, save snapshots (`tower-defence-v1` checkpoint and `tower-defence-profile-v1` profile), tower loadout, run duration, loop speed, enemies alive, env (dpr, pointer type, fullscreen, language, online, JS heap), `ctx.uiLayers` (shown/display/z-index/opacity/pointer-events/position/rect for each overlay, topmost first) and `ctx.layout` (body classes, `#game-container` transform and rect). This finds "wrong layer covering the game" bugs without a screenshot.
- Not built: P2 (last ~25 action breadcrumbs, triage fields, report id) and P3 (downscaled canvas screenshot; watch Formspree's payload limit).
- Unconfirmed: whether a real test report was ever sent. Formspree's first real submission triggers a one-time activation email, so Dominic should send one from the live site.
- Claude cannot pull reports from Formspree. To get one, Dominic pastes it, or Claude searches Gmail for the Formspree email when asked.

## Mobile / phone UX

In progress. The game is a fixed 1280x720 landscape canvas, CSS-scaled by `scaleGame()` (inline script at the bottom of `index.html`), which sets a transform on `#game-container` and a `--ui-scale` property (1/scale). DOM UI stays physically consistent through `body.mobile-scaled` rules using `calc(Xpx * var(--ui-scale))`; that class applies only when `scale < 0.95 && min(vw,vh) < 500`. `#rotate-screen` prompts to rotate in portrait.

- iOS Safari has no Fullscreen API. The only iOS route is Add to Home Screen as a standalone PWA (`public/manifest.json`). The fullscreen toggle feature-detects; on iOS the in-game `#hud-fs` is hidden and the menu `#map-fs` becomes an "Add to Home Screen" hint.
- Touch targets (`#report-btn`, `#map-fs`, `#map-sandbox`) are at least 44px under `mobile-scaled`.
- Tower range preview while placing is prominent (translucent fill, cyan valid / red invalid, updates live under a dragging finger). The finger still hides the tile; the offset-ghost idea is in the DESIGN docs.
- Lesson: anything that must work on the menu cannot be wired inside `main()` after `await awaitMapSelect()` (that is why `setupFullscreen()` is top-level in `src/main.js`).
- Roadmap for the wider effort: `DESIGN_mobile-ui.md`, `DESIGN_mobile-ui-review.md` (shortlist with `[ ] Keep?` boxes for Dominic to tick) and `SPEC_mobile-ui-research.md` (touch placement, HUD decluttering, tower panel on small screens). Dominic still has to pick which to take forward.

## Past bugs worth remembering

- Restart Map sets `sessionStorage.restartIntent` and reloads; `awaitMapSelect()` returned early without hiding `#map-select`, so the game ran under a menu overlay. `main()` now hides it once a run begins. The end-screen "Try Again" still reloads to the menu instead of replaying the same map and difficulty (not built).
- Sound after a round was stacked `enemy-death` oscillators from AoE volleys, not a stuck loop. Fixed by a per-sound throttle in `src/audio/AudioManager.js` (`THROTTLE`) and bomb-explode playing only on `hitAny`.
- "Piercing Shot not working" was closed as not a bug (archer Path A tier 3, `pierce: 1`). If reported again, ask for a repro first.

## Future idea: shot-based upgrades fork

A FORK, not for `main`. **Do not build it until Dominic says the fork is ready** (he'll start it once the current cash-based balance/feature work has matured).

- Idea: each tower counts how much it has worked; upgrades unlock at milestones instead of costing gold (e.g. 10 shots unlocks the tier-1 pick from path A or B, 100 shots tier 2, thresholds escalate). The A/B choice stays; pacing comes from usage. Possibly a deeper tree than 4 tiers. Confirmed with Dominic 2026-06-18.
- Where it maps in code: today 2 paths x 4 tiers, cash-bought and path-exclusive. `canBuyUpgrade` and `applyTier` in `src/systems/UpgradeSystem.js`; UI and affordability in `src/ui/GameUI.js`; tier costs in `src/data/towers.js`. The fork adds a counter on the tower (incremented in `CombatSystem.updateCombat` for projectile towers and in `fireInstant` for instant ones), swaps the cash gate for a threshold gate, and shows "unlocked at N" in the upgrade panel. Tower build cost stays cash.
- Assessment: worth prototyping; a good phone fit (fewer, deeper, self-levelling towers). Caveat: shot-gating is passive and won't add interaction by itself; pair it with active/tappable tower abilities if that is the goal.
- Design caveats: don't gate on raw shots (fire rates differ, so use kills or damage dealt, or scale by fire rate); count hits/kills to prevent farming empty air; decide how early-vs-late towers diverge; keep cash for placing towers (hybrid); tune thresholds to wave length; prototype cheap first (counter + threshold gate on one map with existing towers, about a day) before redesigning all 20 towers.
