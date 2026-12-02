# 01: All Chores empty state invites adding a Chore

Status: ready-for-agent

**What to build:** a household member who opens All Chores with no Chores (not counting Archived ones) reads "No Chores yet. Add one with New Chore, such as wiping the kitchen counters." in the Active view, so they know how to add one. The Archived view's empty state stays "Nothing is Archived." Spec: `.scratch/all-chores-empty-state/spec.md`.

**Blocked by:** None (can start immediately)

- [ ] With no Chores, All Chores' Active view shows "No Chores yet. Add one with New Chore, such as wiping the kitchen counters."
- [ ] With no active Chores and one Archived Chore, the Active view shows the same text.
- [ ] With no Archived Chores, the Archived view still shows "Nothing is Archived."
- [ ] The All Chores screen test covers all three, through the test API.
