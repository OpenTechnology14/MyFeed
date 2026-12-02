# Technical notes

One entry per pull request, newest first: what changed, why, the trade-offs and any migration notes. User-visible changes go in `CHANGELOG.md`, not here.

<!-- Example:

## PR #123: Add retry to export job

**What:** Added retry logic using exponential backoff up to 5 times.

**Why:** Export jobs occasionally fail due to transient network issues.

**Trade-offs:** Increased execution time in failure cases; added dependency on retry library.

**Migration notes:** None, backward compatible.

-->

## PR #2: Repair decision reasoning (2026-11-22, Codex)

**What:** Corrected the four T3-UI-01 gates against the original public proposal, retaining both source options per gate and all four open states. Added a dated public landscape inventory and strategic/technical classification.

**Why:** The earlier backfill turned a placement risk into a prohibition, misattributed two suggestions to the source, and overstated cost, timing and authority guarantees. The original table records no recommendations; all four suggestions are the backfill author's.

**Trade-offs:** The full reasoning explicitly carries unknown costs, estimates and dependency evidence rather than supplying unsupported certainty. The inventory identifies older public inputs outside this four-gate repair; classification grants no approval. Independent review is pending.

**Migration notes:** Documentation only. No runtime, stored data or product-rule changes.
