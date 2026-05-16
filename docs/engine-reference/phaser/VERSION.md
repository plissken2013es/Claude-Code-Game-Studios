# Phaser Engine — Version Reference

| Field | Value |
|-------|-------|
| **Engine Version** | Phaser 3.90 ("Tsugumi") |
| **Release Date** | 23 May 2025 |
| **Project Pinned** | 2026-05-16 |
| **Last Docs Verified** | 2026-05-16 |
| **LLM Knowledge Cutoff** | May 2025 |

## Knowledge Gap Warning

The LLM's training data covers Phaser reliably up to approximately 3.85.
Versions 3.86, 3.87, 3.88, and 3.90 are at or beyond the training cutoff
and the model's knowledge of API changes in those versions is unreliable.
Always cross-reference this directory and the official Phaser changelog
before suggesting Phaser API calls that target post-3.85 features.

**Phaser 4.x exists in parallel.** Phaser 4.0.0 was released in April 2025
as a ground-up WebGL renderer rebuild with breaking changes from 3.x. The
3.x and 4.x lines are maintained in parallel — 3.x as the stable line,
4.x as the new architecture. This project is pinned to **3.x**, so the
specialist must NOT propose 4.x APIs without an explicit migration
decision from `technical-director`.

## Post-Cutoff Version Timeline

| Version | Release | Risk Level | Key Theme |
|---------|---------|------------|-----------|
| 3.86 | 11 Oct 2024 | MEDIUM | Render target initialization, container transform optimization, pixel rounding fixes |
| 3.87 | 14 Nov 2024 | MEDIUM | New `FontFile` loader for TTF / OTF fonts; particle animation and tween optimizations |
| 3.88 | 11 Feb 2025 | MEDIUM-HIGH | World point transforms, array searching improvements, physics / tween / tilemap fixes |
| (3.89) | — | N/A | Version was skipped — Phaser jumped from 3.88 directly to 3.90 |
| 3.90 | 23 May 2025 | HIGH (pinned) | "Tsugumi" — rounded rectangles, angular distance utilities, BitmapText display sizing, Web Audio Firefox fallback support |
| 4.0.0 | April 2025 | HIGH (parallel major, breaking from 3.x) | Ground-up WebGL renderer rebuild — node-based rendering, unified filter system, GPU sprite layers |

### Risk Level rubric

- **LOW** — at or before LLM training cutoff; model knowledge usually reliable for ordinary use.
- **MEDIUM** — within ~6 months of the cutoff; partial reliability. Verify any non-trivial API before relying.
- **HIGH** — post-cutoff or major architectural change. Do not trust training-data recall. Verify against official sources for every API touched.

## Verified Sources

- Official docs: https://docs.phaser.io/
- API reference: https://docs.phaser.io/api
- Changelog (all releases): https://github.com/phaserjs/phaser/releases
- 3.90 release notes: https://github.com/phaserjs/phaser/releases/tag/v3.90.0
- 3.88 release notes: https://github.com/phaserjs/phaser/releases/tag/v3.88.0
- 3.87 release notes: https://github.com/phaserjs/phaser/releases/tag/v3.87.0
- 3.86 release notes: https://github.com/phaserjs/phaser/releases/tag/v3.86.0
- Examples: https://labs.phaser.io/

## Fallback for unverified APIs

If the specialist plans to suggest a Phaser API and the API:

- Was introduced in 3.86 or later, OR
- Is unfamiliar from training, OR
- Carries a `breaking-changes.md` warning

…then the specialist MUST use `WebSearch` (or `WebFetch` on the official
docs / changelog) to verify the API's current behavior before
recommending it. Trust verified results over training-data recall.

## Companion files (optional, may be added in follow-up PRs)

When present, the specialist consults these alongside `VERSION.md`:

- `docs/engine-reference/phaser/breaking-changes.md` — version-to-version
  transitions (e.g., 3.85 → 3.86) and migration notes
- `docs/engine-reference/phaser/deprecated-apis.md` — APIs that should
  not be used
- `docs/engine-reference/phaser/current-best-practices.md` — engine-
  current idioms validated against the pinned version
- `docs/engine-reference/phaser/modules/*.md` — per-domain reference
  (scenes, physics, audio, tweens, tilemaps, etc.)

None of these files are required for v1 of the Phaser specialist. They
are recommended as follow-up PRs and are flagged as optional in the
upstream proposal (#62).
