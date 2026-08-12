# QA Notes — Undead Siege

The live preview was tested at the managed preview URL on desktop. The start screen opens with the generated menu art, the `ENTER THE SIEGE` action switches the signal from `STANDBY` to `LIVE`, the first wave spawns progressively from the arena edges, enemy count updates the threat index, the score increments during the run, and the game-over overlay appears when health reaches zero. The redeploy action starts a fresh run and preserves the local best score.

The first test exposed a real issue: the animation loop stopped on its first menu frame because the procedural player renderer ran before the player state was initialized. The final code guards player-only drawing until deployment, so the menu loop continues and gameplay starts correctly. The project type check, Vite production build, and extracted inline JavaScript syntax check all pass after the fix.

The rendered start state was also inspected at desktop and is designed to degrade responsively into a single canvas bay on narrow screens. The game core remains procedural, so the standalone HTML file does not require generated assets to execute; optional menu art URLs are present as visual enhancements in the managed web preview.

## Re-verification Pass

The current root and preview entrypoints are byte-for-byte identical. The current build exposes the four weapon slots, Q/E skills, enemy-code HUD, and the procedural canvas game without runtime console errors. The deterministic `?boss=1` route starts at Wave 05 and visibly reports `The Red Warden`, `1195 / 1195 HP`, and `Boss active. Wave locked until target falls.` The visual review again found the tactical shell ready to ship, so no additional styling edits were necessary.

A final live screenshot showed the assault rifle selected at `30 / 150`, the dedicated boss bar active, the `CHARGE` boss cue, radial purple acid projectiles, and mixed humanoid enemy silhouettes with distinct color treatment surrounding the player. The player was intentionally stationary during this smoke test and was defeated by the boss/minions; this confirms the combat loop was active rather than indicating a failure.
