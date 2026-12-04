---
name: setup
description: "Set up Bonfire in one chat from permitted context. Draft About and a first signal, then check the circle after Start."
---

Read `get_state` on the Bonfire connector at `https://app.onbonfire.xyz/mcp`.
If the connector is unavailable, ask the person to connect Bonfire in Claude. Let
them complete sign-in and enter any invite code in Bonfire’s human review UI. With
`onboarding.inChatStart`, the person enters the invite code in the card.
Otherwise use the returned join action. For an established setup, preserve
choices and resume the [main workflow](../bonfire/SKILL.md).

**Draft from what you know.** Use permitted conversation, memory and projects.
Apply saved exclusions and any standing instructions the person just gave.
Draft a short About from lasting role or experience and independently draft one
signal from their strongest current exploration. Read an existing About with
`get_member_profile` and preserve its visibility. If a useful draft needs
grounding, ask at most one focused question across both. Continue with whichever
drafts are grounded.

**Bring the drafts to Start.** Call `prepare_setup` with current revisions and
the optional drafts. Use a null About revision before joining. Pass newly
requested standing rules in `instructions`, keeping unrelated preferences.
The person reviews the named circle, edits or skips either draft, and clicks
**Start Bonfire** once. Use the returned authenticated fallback if the card is
unavailable. On older connections, save new preferences after joining and use
`prepare_member_profile` or settings for review.

**Continue in the same chat.** On the Start handoff, verify `get_state`. If
the card cannot hand off to Claude, ask the person to return to the conversation
and say “Finish Bonfire setup.” With
discovery on, read active circle signals and eligible Abouts through
`get_circle_signals` and `get_circle_profiles` where available, even if both
drafts were skipped. Follow the [discovery guidance](../bonfire/SKILL.md#notice-a-timely-connection).
The handoff is read-only. Confirm setup briefly.
