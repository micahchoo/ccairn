# ccairn

> Cairns are stone markers left by previous travelers showing the way through unfamiliar terrain. The `ccairn` family of Claude Code plugins applies the same idea to long, decision-dense Claude Code work — leave structured markers so your future self (or a fresh agent) can pick up the trail without re-discovering it.

This repo is the **family manifest**. The plugins themselves live in their own repos.

## The plugins

| Plugin | Axis | Fires on | Pain it removes |
|---|---|---|---|
| **[ccairn-handoff](https://github.com/micahchoo/ccairn-handoff)** | **Boundary** — at session edges | An *artifact* (`HANDOFF.md`) | Running out of context mid-session; losing decisions/rationale to native compaction's lossy summary. |
| **[ccairn-librarian](https://github.com/micahchoo/ccairn-librarian)** | **Steward** — between sessions | A *condition* (your `.claude/` has drifted) | Bloated CLAUDE.md, mystery skills you forgot you installed, scattered reference docs, untouched directory rotting in place. |

Future axes (roadmap, no plugin yet):

| Axis | What it would do | Why it doesn't exist yet |
|---|---|---|
| **Learner** (working title: `ccairn-cartographer`) | Cross-session pattern recognition — record-extractor → mulch records → suggested skills → cross-project learning. Ratchets meta-knowledge across sessions. | The pieces exist as scattered scripts/agents in standalone configs; needs a coherent product story before bundling. |

## Install order

Either order works — neither current plugin depends on the other. Common sequencing:

1. **ccairn-handoff first** if your immediate pain is *running out of context mid-session*.
2. **ccairn-librarian second** when you notice `.claude/` rot.

Both READMEs document what changes when both are installed (no overlap — different surfaces, different cadence).

## Shared conventions

Anything that calls itself `ccairn-*` honors these:

| Convention | Effect |
|---|---|
| `.claude/.ccairn-quiet` (project-local file) | Silences SessionStart nudges from any family plugin. Useful for throwaway scratch repos or projects another tool already manages. |
| Cairn metaphor in product names and docs | "Markers for the next traveler." Maintains thematic coherence across the family. |
| Optional integrations declared per-plugin | `mulch`, `seeds`, `qmd` MCP, `context` MCP — each plugin checks via `command -v` (CLIs) or attempts the call (MCPs) and **silently skips** if absent. No hard external dependencies. |
| `${CLAUDE_PLUGIN_ROOT}` for all internal paths | Plugins never hardcode `~/.claude/...` paths; they're portable across install locations. |

## Design philosophy

**Distinct cadences, distinct artifacts, no overlap.** The family resists becoming one mega-plugin because each axis has its own moment, its own user state, and its own unit of work:

- **boundary** = at the seam, write/read a single artifact
- **steward** = between trips, maintain the directory's hygiene
- **learner** = across trips, ratchet meta-knowledge

Mixing these into one plugin would mean either:
- shipping bloat that doesn't fire most of the time, or
- coupling cadences that should be independent (you don't want the librarian to nudge you in the middle of writing a HANDOFF.md).

Two-plus focused plugins with cross-recommendations beat one mega-plugin AND beat fragmented ones — see the strategy review on this in the [ccairn-handoff commit history](https://github.com/micahchoo/ccairn-handoff/commits/main) for the reasoning that produced this split.

## Family axes (the underlying model)

Plugins are placed on three orthogonal dimensions — pick which one you have a need for, install accordingly:

| Dimension | Question it answers | Current plugin |
|---|---|---|
| **When does the work happen?** | At a session edge / between sessions / across sessions | handoff (edge) · librarian (between) · *(none yet)* (across) |
| **What's the unit of attention?** | A single artifact / a directory's state / a corpus of records | handoff (artifact) · librarian (state) · *(none yet)* (corpus) |
| **What triggers it?** | An event you produced / a condition that drifted / a pattern that emerged | handoff (event) · librarian (condition) · *(none yet)* (pattern) |

If you find yourself wanting a behavior that doesn't fit cleanly on these axes, that's a signal — either it belongs in an existing plugin (extend it), or it suggests a new axis (open an issue here).

## Contributing / discussions

This umbrella repo is the right place for:

- Cross-plugin design questions ("should this convention live in handoff or librarian?")
- Roadmap proposals for new family members
- Discussions about shared conventions (the `.ccairn-quiet` flag, naming, the metaphor)

Per-plugin issues belong in the plugin's own repo.

## License

MIT (each plugin individually licensed; this manifest also MIT).
