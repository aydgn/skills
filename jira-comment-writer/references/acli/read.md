# Read the target issue

First apply [rules.md](rules.md).

```sh
acli jira workitem view GM-12345 --fields key,summary,status,description,comment --json 2>/dev/null \
  | jq -c '{key, status: .fields.status.name, summary: .fields.summary, comments: [.fields.comment.comments[] | {id, a: .author.displayName, c: .created[:10]}]}'
```

Read comment bodies through `view --fields comment`: ADF bodies, `.author.displayName`, and `.created` under `.fields.comment.comments[]`. `comment list` is for verifying a post only (see [write.md](write.md)). Confirm the site and account before any write, since different Jira sites can share an issue key.

Reference: [View work item](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-view.md), [Auth status](https://developer.atlassian.com/cloud/acli/reference/commands/jira-auth-status.md).
