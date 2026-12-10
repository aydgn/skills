# Jira Cloud comments with ACLI

## Confirm the target

Use the installed CLI's help output when a flag or command differs from the examples. Replace the sample issue key (such as GM-12345 or GP-12345) and comment ID with values verified on the intended Jira site.

```sh
acli --version
acli jira auth status
acli jira workitem view GM-12345 --json
acli jira workitem comment create --help
acli jira workitem comment update --help
```

Read the issue and relevant recent comments before drafting. Confirm the site and account before writing, especially when different Jira sites have the same issue key.

## Build and check the body

Save the ADF document itself as `comment.adf.json`, starting with the `doc` object. The ACLI file contains the bare ADF document. The Jira REST API uses a separate request envelope with the document under `body`.

Use a JSON parser, such as `python3 -m json.tool comment.adf.json > /dev/null`, for syntax and the [official JSON schema](https://go.atlassian.com/adf-json-schema) for structure. If a schema validator is unavailable, check the required properties and nesting against the [ADF structure reference](https://developer.atlassian.com/cloud/jira/platform/apis/document/structure.md). Keep temporary payloads out of version control.

## Create or update

Create a comment on one work item. ACLI create also accepts inline ADF through `--body`. A file avoids shell quoting problems. Create uses the project's default comment visibility, so verify the intended audience before sending sensitive context or a Jira Service Management comment that needs to be internal.

```sh
acli jira workitem comment create --key GM-12345 --body-file comment.adf.json --json
```

For an authorized edit, identify the exact comment by ID and author. Preserve relevant existing content and the intended visibility. Check the update command's visibility flags if a restriction must be set. Use `--body-adf` for updates. The update command's `--body-file` expects plain text.

```sh
acli jira workitem comment update --key GM-12345 --id 10001 --body-adf comment.adf.json
```

## Read back and recover

```sh
acli jira workitem comment list --key GM-12345 --order=-created --json
```

Capture the returned comment ID when available. Match the stored comment by ID or by author and intended content. Inspect its displayed formatting when the user needs render verification and the Jira UI is accessible. Report the issue key and ID or link once verified.

- For recurring posts, serialize writes to the same issue when the runner supports it. If it tracks runs, store the confirmed comment ID with the Jira site, issue, and run or event ID. Posting a new daily update and retrying the same update are separate operations.
- After a timeout or other uncertain result, read recent comments first. Use `--paginate` if the relevant result may be beyond the first page. If you find the comment, return its ID. If the available evidence leaves the first write uncertain, report the outcome as unconfirmed.
- After an explicit payload rejection, check the schema and target support. Simplify the affected elements where possible, such as a bold paragraph for a heading or a list for a table, then retry once the first attempt is confirmed to have created no comment. A [community report](https://community.developer.atlassian.com/t/atlassian-cli-using-a-heading-in-atlassian-document-format-to-create-a-comment-returns-an-error/96638) describes `INVALID_INPUT` with headings on create. Treat it as a reported behavior and verify your CLI and Jira environment.
- For permission or authentication errors, verify the active account and access to the issue. Preserve the draft if you cannot complete the write.

## Other comment commands

Inspect `acli jira workitem comment --help` for create, list, update, delete and visibility. Use the create, list and update workflow above. Inspect `delete --help` and `visibility --help` for version-specific flags; never delete comments or change visibility without explicit authorization.

## Official references

- [Auth status](https://developer.atlassian.com/cloud/acli/reference/commands/jira-auth-status.md)
- [View work item](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-view.md)
- [Create comment](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-comment-create.md)
- [List comments](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-comment-list.md)
- [Update comment](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-comment-update.md)
- [Jira Cloud REST API comment operations](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-comments.md)
- [Comment commands](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-comment.md)
