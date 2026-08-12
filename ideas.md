# Undead Siege — Design Direction

## Three Possible Approaches

### Theme Name: Field Manual / Industrial Survival
Very Brief Intro: A tactical operations console with worn graphite surfaces, oxidized teal, safety yellow and ember orange. The game feels like a field manual that has been kept alive under pressure.
Probability: 0.06

### Theme Name: Neon Evacuation Grid
Very Brief Intro: A high-contrast night-ops interface with luminous route marks and a colder electric palette. It emphasizes urgency, telemetry and quick reads over decoration.
Probability: 0.03

### Theme Name: Dust & Blood Arcade
Very Brief Intro: A warmer, poster-like arcade treatment with cream paper, faded crimson, ink-black silhouettes and chunky print textures. It frames each wave as a hand-inked survival vignette.
Probability: 0.08

## Chosen Approach: Field Manual / Industrial Survival

### Design Movement
Contemporary brutalist editorial design fused with industrial wayfinding systems and restrained tactical HUD conventions. The experience should look authored, functional and slightly weather-beaten rather than glossy or generic.

### Core Principles
1. **Readability under stress.** Health, stamina, ammo, wave and threat state must be visible in under a second.
2. **Function creates form.** UI modules use clipped corners, hard rules, stamped labels and asymmetrical offsets to suggest real equipment rather than decorative cards.
3. **Material over ornament.** Graphite, concrete grain and hazard markings create depth; no ornamental gradients or excessive glow.
4. **Every signal earns its color.** Acid-lime means player agency or readiness, ember-orange means danger or impact, oxidized teal means support and information.

### Color Philosophy
The base is near-black graphite to protect contrast and make the playfield feel like an illuminated operations board. Acid-lime is the ownable player color: it reads as live, sharp and slightly toxic without becoming neon spectacle. Ember orange is reserved for damage, active threats and wave pressure. Muted teal carries the restorative and tactical layer, so pickups and support information do not compete with danger signals.

### Layout Paradigm
Use a vertical command rail at the left edge, a wide centered canvas bay, and an offset operational strip on the right. The playfield itself remains the dominant object, but the surrounding UI behaves like a modular mission board: labels align to hard rails, metrics sit in uneven stacks, and the primary action is offset rather than centered in an empty hero layout.

### Signature Elements
1. A small **hazard chevron / crosshair emblem** repeated in the logo, wave marker and pickup callouts.
2. **Stamped micro-labels** such as `LIVE FEED`, `AMMO`, `THREAT INDEX` and `RECOVER` in a condensed uppercase typeface.
3. **Offset rule lines** and clipped-corner panels, with occasional ember-orange corner marks that feel like maintenance tape.

### Interaction Philosophy
Input should feel immediate, tactile and forgiving. Keyboard actions have no decorative delay; shooting responds on the same frame, reload feedback is a deliberate lockout, and damage briefly disrupts the HUD with a sharp orange pulse. Hover and focus states reveal information with small opacity and transform changes, never with large layout shifts.

### Animation
Use short, high-contrast motion: muzzle flashes are less than 90ms, hit sparks decay in under 220ms, pickup callouts rise and fade over 360ms, and the wave banner enters with a 180ms snap followed by a restrained hold. UI state changes should animate only transform and opacity. A low-amplitude danger pulse may run while health is critical. Respect `prefers-reduced-motion` by removing decorative pulses while keeping state changes and hit feedback legible.

### Typography System
Use `Barlow Condensed` for operational labels, metrics and headings because its narrow, industrial silhouette supports dense UI without sacrificing scale. Use `IBM Plex Mono` for controls, status readouts and explanatory text because the mechanical rhythm reinforces telemetry. Headings use uppercase with modest letter spacing; numbers use tabular-feeling monospace weight and strong contrast; supporting text stays sentence case and never competes with the canvas.

### Brand Essence
**Undead Siege is a browser-native survival drill for players who want fast, readable arena combat without a download or tutorial maze.** Personality adjectives: alert, resourceful, unsentimental.

### Brand Voice
Headlines are short, declarative and slightly procedural. CTAs sound like field instructions, not marketing. Microcopy names the consequence of an action.

Example headline: `HOLD THE LINE.`

Example CTA: `ENTER THE SIEGE`.

### Wordmark & Logo
The wordmark is a custom condensed stencil treatment with a single notch cut through the `U` and a crosshair interruption in the `G`. The emblem is a cracked hazard shield containing a minimal skull and one aiming notch; it must work without the wordmark and remain recognizable at favicon scale.

### Signature Brand Color
**Acid-lime #C7F000** — a high-visibility, ownable signal color that represents the player’s active agency against a nearly monochrome world.

## Asset References

The visual shell uses the generated project assets at `/manus-storage/undead-siege-logo_5cebaa8b.png`, `/manus-storage/undead-siege-menu_d96c14a4.png`, `/manus-storage/undead-siege-poster_df17f486.png`, and `/manus-storage/undead-siege-texture_4b4a998c.png`. The standalone `index.html` remains playable with procedural canvas graphics and does not require these assets to run.
