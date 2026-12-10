---
name: jira-comment-writer
description: Jira Cloud issue comments in Atlassian Document Format (ADF), posted with the Atlassian CLI (acli). Use when drafting a Jira comment from notes or results, posting it to an issue, or editing an existing comment.
---

# Jira Comment Writer

Each step names one file. Read it when you reach that step, and nothing else.

1. **Target**: site, issue key, mode (`draft`, `create`, or `edit` + comment ID). Read [acli/read.md](references/acli/read.md). Done when all are known.
2. **Content**: read [writing.md](references/writing.md). Done when every claim has evidence or is labeled pending.
3. **ADF**: read [adf.md](references/adf.md). Done when the file passes its checks.
4. **Write** (`create`/`edit`, user-authorized only): read [acli/write.md](references/acli/write.md). Done when read-back shows the comment ID with your content.

Other Jira actions (search, transition, attachments, worklog): [acli/workitem.md](references/acli/workitem.md).
