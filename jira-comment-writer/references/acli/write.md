# Create, edit, and read back a comment

First apply [rules.md](rules.md). On a timeout, rejection, or auth error, read [recover.md](recover.md) before any second write.

## Create

```sh
acli jira workitem comment create --key GM-12345 --body-file comment.adf.json --json
```

`--body-file` takes the bare ADF document. Create uses the project's default visibility; confirm the audience before sending sensitive or internal (Jira Service Management) content.

## Edit

```sh
acli jira workitem comment update --key GM-12345 --id 10001 --body-adf comment.adf.json
```

Identify the exact comment by ID and author; keep relevant existing content and its visibility. Updates take ADF through `--body-adf`; update's `--body-file` is plain text. `comment create --edit-last` replaces your own latest comment. Delete or visibility changes need explicit authorization; check `delete --help` / `visibility --help` first.

## Read back

```sh
# Known ID (create output or edit target):
acli jira workitem comment list --key GM-12345 --paginate --json 2>/dev/null | jq -cs --arg id 10001 '[.[].comments[] | select(.id == $id)]'
# ID unknown: the posting account's comments, then match the intended content:
acli jira workitem comment list --key GM-12345 --paginate --order=-created --json 2>/dev/null | jq -cs --arg a "Author Name" '[.[].comments[] | select(.author == $a) | {id, body: .body[:200]}]'
```

`comment list` returns `author` and `body` as plain strings. Select by ID; the newest comment can be someone else's or not the one you edited. Report the issue key and comment ID.

Reference: [Create](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-comment-create.md), [Update](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-comment-update.md), [List](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-comment-list.md), [Comment commands](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-comment.md), [REST comments](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-comments.md).
