---
name: jira-comment-writer
description: Draft, post, or update Jira Cloud issue comments with the Atlassian CLI (acli) and Atlassian Document Format (ADF). Use for progress updates, handoffs, test results, review findings, blockers, and decisions, or when a user asks to turn notes into a formatted Jira comment.
---

# Jira Comment Writer

1. Identify the Jira site, issue key, and whether the user wants a draft, a new comment, or an edit. Draft when the request is just for wording or a preview. For an edit, identify the exact comment ID.
2. Lead with the outcome, blocker, or decision. Add the evidence and next step when they matter. Match the issue's language or the user's preference. Write for the people who can see the comment and put technical detail after the summary. State what was actually checked and label pending checks. Cite real PRs, builds, or issue links. Attribute ownership and deadlines only when known.
3. Build a UTF-8 ADF JSON file. ADF represents rich text as a tree. Its root is a `doc` with `version: 1` and a `content` array. Nodes such as `paragraph` and `bulletList` give the document structure. Inline nodes carry text and marks such as `strong` or `link` format spans. Use paragraphs, lists, links, and bold labels for most comments. Choose richer elements only when their behavior in the target Jira comment surface is known.
4. Parse the JSON and check its structure before sending. Use the official schema when available. Check for empty text, unresolved placeholders, unsupported nesting, and broken evidence links. Jira and ACLI can accept a narrower set of elements than the schema.
5. For an authorized write, check the active Jira site and account and confirm the issue. Create with `--body-file` or update the exact ID with `--body-adf`. Read back the result. After an ambiguous failure, look for the intended comment before attempting another write.

## References

- [ACLI workflow](references/acli.md) for commands, verification, visibility, and retries.
- [Comment patterns](references/comment-patterns.md) for progress, QA, and blocker examples.
- [ADF catalog](references/adf-nodes.md) for official links, node structure, and compatibility guidance.
