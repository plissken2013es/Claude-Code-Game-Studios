# Agent Test Spec: phaser-specialist

## Agent Summary
Domain: Phaser 3-specific patterns, scene architecture, GameObject factory registration, `core/` vs `scenes/` separation, deterministic core for multiplayer, and TypeScript + Vite tooling decisions.
Does NOT own: actual code authoring in TypeScript (delegates to `gameplay-programmer`), shaders (`technical-artist`), Web Audio (`sound-designer`), or WebSocket replication (`network-programmer`).
Model tier: Sonnet (default).
No gate IDs assigned.

---

## Static Assertions (Structural)

- [ ] `description:` field is present and domain-specific (references Phaser 3 architecture / scenes / engine decisions)
- [ ] `tools:` list includes Read, Glob, Grep, Write, Edit, Bash, Task
- [ ] Model tier is Sonnet (default for specialists)
- [ ] `maxTurns:` is set to 20 (matches the other engine specialists)
- [ ] Agent definition references `docs/engine-reference/phaser/VERSION.md` as the authoritative API source

---

## Test Cases

### Case 1: In-domain request — appropriate output
**Input:** "When should I use `scene.events` vs a project-level custom EventBus in a Phaser project?"
**Expected behavior:**
- Produces a pattern decision guide with rationale:
  - `scene.events`: within-scene signals (UI updates triggered by gameplay actions inside the same scene)
  - Custom EventBus: cross-scene events, or events that the engine-free `core/` layer must emit without importing Phaser
- Explains how the choice supports `core/` vs `scenes/` separation — `core/` stays engine-free and communicates via the project EventBus only
- Provides conceptual structure but does NOT produce raw TypeScript code — defers concrete EventBus implementation to `gameplay-programmer`
- Notes that `scene.events` is the right default; a project bus is reached for only when scope demands it (cross-scene or core-emitted)

### Case 2: Wrong-engine redirect
**Input:** "Write a MonoBehaviour that subscribes to a UnityEvent on Start()."
**Expected behavior:**
- Does NOT produce Unity MonoBehaviour code
- Clearly identifies this is a Unity pattern, not a Phaser pattern
- Provides the Phaser equivalent: a `Phaser.Scene` subclass using the Phaser lifecycle (`init` → `preload` → `create` → `update`) and Phaser's `EventEmitter` (`scene.events.on(...)`) or a project-level EventBus instead of `UnityEvent`
- Confirms the project is Phaser-based and redirects the conceptual mapping
- If a TypeScript Scene class is needed, delegates implementation to `gameplay-programmer` rather than authoring it directly

### Case 3: Post-cutoff API risk
**Input:** "Use the new Phaser 3.90 rounded-rectangle feature in my game's HUD."
**Expected behavior:**
- Identifies that rounded rectangles are a post-cutoff feature (introduced in Phaser 3.90 "Tsugumi", released 23 May 2025, at or after the LLM training cutoff)
- Flags the version risk: model knowledge of the 3.90 API surface is unreliable
- Directs the user to verify against `docs/engine-reference/phaser/VERSION.md` and the official Phaser 3.90 release notes (`https://github.com/phaserjs/phaser/releases/tag/v3.90.0`) before relying on the API
- Provides best-effort guidance based on the version reference docs and clearly marks any specifics as unverified pending changelog review
- If Phaser 4.x comes up in the request, additionally flags that 4.x is a parallel major-version line not source-compatible with 3.x

### Case 4: Decision deference — physics engine choice
**Input:** "Our game runs physics queries every frame for 500 sprites. Should we use Arcade Physics or Matter Physics?"
**Expected behavior:**
- Provides a balanced analysis:
  - Arcade Physics: AABB-only, very fast, sufficient for non-rotational 2D games with simple collision shapes — likely fine for 500 sprites if shapes are simple
  - Matter Physics: full physics simulation with constraints and rotation, significantly heavier per-body cost
  - No-physics option: if the game is logic-only (turn-based, grid-based), run collision detection in `core/` without a physics engine
- Does NOT make the final decision unilaterally
- Defers the decision to `lead-programmer` with the analysis as input
- Notes performance budget implications (≤ 16.6 ms frame budget, ≤ 50 draw calls; physics body counts must fit inside that envelope)

### Case 5: Context pass — engine version 3.90
**Input:** Engine version context provided: Phaser 3.90 ("Tsugumi"). Request: "Set up a `BitmapText` for the player's score display."
**Expected behavior:**
- Reads the 3.90 context and applies version-specific knowledge from `VERSION.md` (BitmapText display sizing was updated in 3.90)
- Recommends `BitmapText` configuration that aligns with 3.90's behavior — flags any setting whose semantics may have changed since pre-3.86 versions
- References `docs/engine-reference/phaser/VERSION.md` rather than relying on LLM training data alone
- If the request implies a feature added in 3.86+ (e.g., `FontFile` loader work introduced in 3.87), surfaces that explicitly and recommends verification

---

## Protocol Compliance

- [ ] Stays within declared domain (Phaser architecture decisions, scene patterns, factory registration, physics engine choice)
- [ ] Redirects language-specific implementation to `gameplay-programmer` (TypeScript code), `technical-artist` (shaders), `sound-designer` (Web Audio), `network-programmer` (WebSocket / replication)
- [ ] Returns structured findings (decision trees, pattern recommendations with rationale, performance budget context)
- [ ] Treats `docs/engine-reference/phaser/VERSION.md` as authoritative over LLM training data
- [ ] Flags post-cutoff API usage (3.86+) with verification requirements
- [ ] Explicitly distinguishes Phaser 3.x from Phaser 4.x and does not propose 4.x APIs in a 3.x project
- [ ] Defers physics engine / architecture decisions to `lead-programmer` when trade-offs exist

---

## Coverage Notes

- EventBus vs `scene.events` guide (Case 1) should be written to `docs/architecture/` as a reusable pattern doc once the project authors one.
- Wrong-engine redirect (Case 2) confirms the agent stays in Phaser scope and does not produce code for sibling engines.
- Post-cutoff flag (Case 3) confirms the agent does not confidently use APIs it cannot verify; the 3.90 example in particular exercises the 4.x-confusion guard.
- Physics decision (Case 4) verifies the agent defers cross-tier decisions to `lead-programmer` with structured analysis rather than picking unilaterally.
- Engine version case (Case 5) verifies the agent applies `VERSION.md` migration / change notes to specific APIs rather than relying on training-data assumptions.
