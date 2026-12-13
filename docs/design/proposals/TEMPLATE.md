# Design proposal template

Copy this file to a new, descriptively named file in `docs/design/proposals/` when a
proposal from `docs/readable/PROPOSAL_WORK_QUEUE.md` needs a visual or UX design
artifact. Keep this template generic and unfilled; put real content only in the copy.

## Proposal reference

- **PROP ID:** (link back to the exact row in `docs/readable/PROPOSAL_WORK_QUEUE.md`)
- **Status:** (proposed / in progress / implemented / blocked on owner decision)

## For the owner

- **Feature:** (one plain sentence, at most 30 words, in the owner's own words from the request; match the item's `feature` line in `agent-work/`)
- **Ambition:** (Small: one feature. Or Ambitious: plainly, what makes it bigger, so it takes longer.)
- **Wording:** (Your words, from the request. Or Plain summary; your original words were not found.)

## Code notes for agents

Everything below is for agents building it.

## Problem / context

(What user-facing problem or gap this design addresses. Reference the relevant Product
rules in root `CLAUDE.md` or the relevant `docs/readable/` matrix entries.)

## Visual / UX approach

(Describe the proposed layout, interaction, or flow. Note which existing MyFeed surface
it touches — e.g. reader, Customize filters, Connections, settings — and whether it is a
layout-preview-only mock or a real implementation target.)

## Tokens / components referenced

(Once `hybrid-creator-platform/design-system/tokens.yaml` and `components.md` are
published, reference the specific tokens/components used here, per
`docs/design/DESIGN-SYSTEM-POINTER.md`. Until then, note that values are local to
`src/styles.css` and say so explicitly rather than guessing at hub names.)

## Open questions

(Anything blocked on an owner decision, per the gating rule in
`.claude/skills/design/SKILL.md`. Do not invent an answer here.)

## Review sign-off

- **Reviewed by:**
- **Date:**
- **Outcome:**
