# Related Jira work item commands with ACLI

These commands gather context for comments or perform separately authorized actions. The shared rules in [acli.md](acli.md) (auth check, `2>/dev/null`, explicit `--fields`) apply here too. Each command that changes Jira (transition, attachment delete, worklog writes) runs only after the user explicitly authorizes that specific action; posting a comment does not authorize them. Use the Jira REST API only for the gaps listed below, where acli has no command.

## View

```sh
acli jira workitem view GM-12345 --fields key,summary,status,description,assignee,parent,issuelinks --json 2>/dev/null | jq -c
```

The issue key is positional. Use `--fields` to limit returned fields, `--json` for machine-readable output, or `--web` for browser navigation. Read the description and related issues only as needed.

## Search

```sh
acli jira workitem search --jql 'project in (GM, GP) ORDER BY updated DESC' --fields key,summary,status --limit 20 --json 2>/dev/null | jq -r '.[] | "\(.key) \(.fields.status.name) \(.fields.summary)"'
acli jira workitem search --jql 'project = GM' --count
```

Use JQL or `--filter` with a verified filter ID. Choose `--limit` for bounded reads or `--paginate` when all matches are needed. The `--json` output is a top-level array of work items (`.[]`), not an object with `.issues`. `--fields` accepts only `key`, `issuetype`, `summary`, `status`, `assignee`, `priority`, `reporter`, `creator`, `labels`, and `description`; other names such as `updated` or `project` fail with "field is not allowed". Sorting by them in JQL still works. Read any other field with `view`.

## Transition

```sh
acli jira workitem transition --key GM-12345 --status "In Progress" --json 2>/dev/null | jq -c
```

Read the current status first. `No allowed transitions found for given status` means the workflow has no direct path from that status to the target; pick an allowed intermediate status with the user's approval or report the limitation. Read the issue afterward to confirm the new status. The documented command also supports JQL and filter targeting, `--yes` and `--ignore-errors`; avoid bulk targeting or bypassing confirmation unless specifically authorized.

## Attachment

```sh
acli jira workitem attachment list --key GM-12345 --json 2>/dev/null | jq -c
```

`attachment list` needs `--key`; the key is not positional here. acli supports list and delete only. To download, get attachment IDs from `view --fields attachment --json` and fetch `GET /rest/api/3/attachment/content/{id}` with the user's Jira credentials. An attachment ID is not automatically an ADF media ID. Delete only with a verified ID.

## Worklog

```sh
acli jira workitem view GM-12345 --fields worklog,timetracking --json 2>/dev/null | jq -c
```

acli 1.3.42 has no `worklog` subcommand: `acli jira workitem worklog …` prints the parent help, and `worklog add --key` fails with "unknown flag". Read time through `view --fields worklog,timetracking`. To record authorized, verified time, `POST /rest/api/3/issue/{key}/worklog` with a body such as `{"timeSpent":"1h"}`, after checking existing entries so a retry does not log twice.

## Official references

- [Work item command index](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem.md)
- [Search](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-search.md)
- [Transition](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-transition.md)
- [Attachment commands](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-attachment.md)
- [Attachment list](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-attachment-list.md)
- [Jira worklog REST reference](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-worklogs.md)
- [Jira attachment REST reference](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-attachments.md)
