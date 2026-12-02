# All Chores empty state invites adding a Chore

Status: ready-for-agent

## Problem Statement

A household that opens All Chores before adding any Chore sees only "No Chores yet." It says what's missing but not what to do next. The Overview ("Nothing to do yet. Add a Chore to get started.") and Areas ("No Areas yet. Add one, such as the kitchen or the garden.") both say what to do next, so All Chores is the odd one out.

## Solution

When there are no Chores (not counting Archived ones), All Chores' Active view says: "No Chores yet. Add one with New Chore, such as wiping the kitchen counters." It points at the New Chore button the shell already shows on every screen.

## User Stories

1. As a household member opening All Chores for the first time, I want the empty list to tell me how to add a Chore, so that I know what to do next.
2. As a household member, I want the empty state to name the New Chore button by its label, so that I can find it at phone and desktop width.
3. As a household member, I want an example Chore in the text, so that I see what a Chore is.
4. As a household member with only Archived Chores, I want the Active view to invite adding a Chore too, so that it doesn't look broken.
5. As a household member viewing Archived, I want its empty state ("Nothing is Archived.") unchanged, so that it doesn't tell me to add something Archived.
6. As a household member, I want the wording to use the glossary's terms (Chore, never task or todo), so that the app speaks one language.

## Implementation Decisions

- Only the All Chores screen's Active list changes: its empty-state text becomes "No Chores yet. Add one with New Chore, such as wiping the kitchen counters."
- The text stays a plain paragraph styled as now. No new button inside it: the shell's New Chore button (the header button at desktop width, the floating one below md) is the way to add.
- The Archived view's empty state stays "Nothing is Archived."
- No API, domain or data change.

## Testing Decisions

- A good test renders the screen as a user sees it and asserts on visible text, not on component structure.
- The All Chores screen test, with the test API returning no Chores, asserts the new text is shown in the Active view, and that the Archived view still shows "Nothing is Archived."
- A second case, with the test API returning no active Chores and one Archived Chore, asserts the Active view shows the new text. Prior art: the existing All Chores and Areas screen tests, which render through the test API.
- No seed change: an empty database is the state, and `./serve` on a fresh database before `./seed` shows it (or the API with no Chores).
- No agent-test change: no new control or action.

## Out of Scope

- The Overview's and Areas' empty states.
- A button or link inside the empty state.
- Any empty-state illustration.
- What an assistant reads through the agent bridge: it exposes controls, and the empty state is a plain paragraph with none.

## Further Notes

Written as the smallest visible change to take one batch through `build` and `open-pr` after the factory re-init.
