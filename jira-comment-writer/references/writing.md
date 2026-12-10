# Write the comment content

- Lead with the outcome, blocker, or decision; add evidence and the next step when they matter.
- Use the issue's language or the user's preference. Write for everyone who can see the comment; technical detail goes after the summary.
- State only what was checked; label pending checks. Cite real PRs, builds, and issue links. Name owners and deadlines only when known.

Adapt the structure to the work. For a brief update, one paragraph often suffices. Keep the result visible before optional detail.

| Purpose | Order | Example |
| --- | --- | --- |
| Progress or handoff | Change, current state, next step | Added the mobile menu to the staging build. Desktop smoke test passed. Next step is to check keyboard navigation on mobile. |
| Test or review | Result, tested scope and environment, gaps, evidence | Staging smoke test passed at 375 px and 1440 px. Keyboard navigation is pending. See the linked build for the tested revision. |
| Blocker or decision | Blocker or decision, impact, action needed | The staging response omits the status field. The filter cannot be verified until the API team confirms the field name. |
