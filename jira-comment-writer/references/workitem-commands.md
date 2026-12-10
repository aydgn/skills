# Related Jira work item commands with ACLI

These commands gather context for comments or perform separately authorized actions. Check the installed version and each command's `--help` before use. Each command that changes Jira (transition, attachment delete, worklog writes) runs only after the user explicitly authorizes that specific action; posting a comment does not authorize them. Stay on ACLI and ask before switching to another interface.

## View

```sh
acli jira workitem view GM-12345 --fields key,summary,status,description,assignee,parent,issuelinks --json
```

The issue key is positional. Use `--fields` to limit returned fields, `--json` for machine-readable output, or `--web` for browser navigation. Read the description and related issues only as needed.

## Search

```sh
acli jira workitem search --jql 'project in (GM, GP) ORDER BY updated DESC' --fields key,summary,status --limit 20 --json
acli jira workitem search --jql 'project = GM' --count
```

Use JQL or `--filter` with a verified filter ID. Choose `--limit` for bounded reads or `--paginate` when all matches are needed. Output options include JSON and CSV; inspect the returned structure before parsing.

## Transition

```sh
acli jira workitem transition --key GM-12345 --status "In Progress" --json
```

Confirm the intended workflow status and read the issue afterward. The documented command also supports JQL and filter targeting, `--yes` and `--ignore-errors`; avoid bulk targeting or bypassing confirmation unless specifically authorized.

## Attachment

```sh
acli jira workitem attachment list --key GM-12345 --json
acli jira workitem attachment delete --help
```

The official ACLI attachment index documents list and delete only; do not assume upload or download exists. An attachment ID is not automatically an ADF media ID. Delete only with a verified ID.

## Worklog

```sh
acli jira workitem worklog --help
```

Worklog commands are not listed in the consulted official ACLI workitem index. If unavailable, report the limitation rather than inventing flags or silently switching to REST. Record only verified time; check existing entries before retrying a write.

## Official references

- [Work item command index](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem.md)
- [Search](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-search.md)
- [Transition](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-transition.md)
- [Attachment commands](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-attachment.md)
- [Attachment list](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-attachment-list.md)
- [Jira worklog REST reference](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-worklogs.md) (reference only, not an authorized fallback)
