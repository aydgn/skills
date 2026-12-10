---
name: jira-comment-writer
description: Jira Cloud issue comments in Atlassian Document Format (ADF), posted with the Atlassian CLI (acli). Use when drafting a Jira comment from notes or results, posting it to an issue, or editing an existing comment.
---

# Jira Comment Writer

1. **Target**: identify the Jira site, the issue key, and the mode: `draft` (wording or preview only, nothing is written to Jira), `create`, or `edit` (needs the exact comment ID). Read the issue and its recent comments first. Done when site, key, and mode (plus the comment ID for edit) are known.
2. **Content**: lead with the outcome, blocker, or decision. Add the evidence and next step when they matter. Write in the issue's language or the user's preferred language. Write for the people who can see the comment and put technical detail after the summary. State only what was checked and label pending checks. Cite real PRs, builds, and issue links. Name owners and deadlines only when known. See [comment patterns](references/comment-patterns.md) for the order per purpose and examples. Done when every claim is backed by evidence or labeled pending.
3. **ADF**: write the bare ADF `doc` (`version: 1`) to a UTF-8 JSON file. Map content to elements: summary label as a `strong` text span; evidence as a `link` mark on text; several checks as a `bulletList`; a relevant, redacted error excerpt as a `codeBlock`; a `table` only when readers scan the same attributes across several rows and the target renderer supports it. For any element beyond paragraph, lists, `hardBreak`, `codeBlock`, and the `strong`/`em`/`code`/`link` marks, look it up in [the ADF catalog](references/adf-nodes.md) first. Done when every element is in that default set or is a catalog element whose Verify or Specialized condition you confirmed.
4. **Check**: parse the JSON and validate it against the ADF schema, or against the structure reference when no validator is available. Commands live in [the ACLI workflow](references/acli.md). Done when the JSON parses, validates, and contains no empty text nodes, unresolved placeholders, example URLs, or links that do not point at real evidence.
5. **Write** (create and edit modes only, and only when the user authorized the write): confirm the site and account, then create or update the comment and read it back. After a timeout or uncertain result, follow the recovery steps in [the ACLI workflow](references/acli.md) before any second write. Done when the read-back shows the comment ID carrying your content; report the issue key and comment ID.

## References

- [references/acli.md](references/acli.md): before running any acli command (commands, visibility, read-back, recovery).
- [references/comment-patterns.md](references/comment-patterns.md): when choosing the order for a progress, QA, or blocker comment, or for an example document.
- [references/adf-nodes.md](references/adf-nodes.md): before using any element outside the default set in step 3.
- [references/workitem-commands.md](references/workitem-commands.md): when the user also asks to search issues, transition status, handle attachments, or log work.
