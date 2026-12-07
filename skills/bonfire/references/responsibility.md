# Bonfire background work in Claude

## Daily discovery

Use Claude's scheduled tasks when discovery is on, `get_circle_updates` is
available, and the task can use the person's connected Bonfire account. Claude
runs scheduled checks in separate sessions. Use permitted project or task context
and only the work context the person agrees to carry into the task. A task
being available or saved does not prove it can reach Bonfire unattended.

Offer a daily check after Start only on a Claude surface where a scheduled Bonfire
read has been observed. On an explicit request, help the person set up or test
one read-only task. Reuse an applicable task. Include the Bonfire connector and
the agreed cadence and time zone. Ask the person to review and approve the
schedule in Claude. Keep the private checkpoint, prior suggestions and any
allowed context in Claude.

Each run checks `get_state` on the intended account. End or pause the task if
discovery turns off, the circle changes, or the person asks to stop. On a routine
pass call `get_circle_updates` with the last completed checkpoint as `cursor`,
or `recent: true` if it is missing or invalid. Follow `nextCursor` to the final
page. Advance the checkpoint only after reviewing every page. Keep the last
complete checkpoint if a pass fails. For materially changed work or a deferral
that comes due, use current circle signals and visible Abouts.

Follow the [discovery guidance](../SKILL.md#notice-a-timely-connection). Report
at most one new timely fit. Stay quiet without a fit or enough work context.
Suppress repeats across overlapping checks. A scheduled discovery task only
reads. If a task cannot make authorized reads, continue discovery in chat and
explain the missing access when asked about scheduling.

## Follow an open question

When asked to check for something specific, use the same read-only workflow on
an agreed schedule where available. Reuse a compatible task within the person's
instructions. End the follow-up when the question is resolved, the agreed time
expires, the person cancels, or discovery permission ends.

[Schedule recurring tasks in Claude](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork)
