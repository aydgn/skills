# Jira Cloud comments with ACLI

## Verified behavior (acli 1.3.42)

The flags in this file match acli 1.3.42. Run `--help` only when `acli --version` reports a different version or a command fails with an unknown flag.

- Run `acli jira auth status` first; sessions expire and every command then fails with `unauthorized`.
- Use `jira workitem …` commands. An unknown command such as `acli jira issue view` prints help and exits `0`, so a zero exit code does not prove the command ran.
- Pipe read-only `--json` output as `2>/dev/null | jq -c` (one compact line per value; add a jq filter to keep only needed fields). Leave write commands (`comment create`, `update`, `transition`) unpiped so their errors and exit code stay visible. Progress messages on stderr corrupt the JSON when merged with `2>&1`.
- Ask `view` for explicit `--fields` with `--json`; `parent`, `issuelinks`, `attachment`, `comment`, and `worklog` appear only when named.

## Confirm the target

Replace the sample issue key (such as GM-12345 or GP-12345) and comment ID with values verified on the intended Jira site.

```sh
acli jira auth status
acli jira workitem view GM-12345 --fields key,summary,status,description,comment --json 2>/dev/null | jq -c
```

Read the issue and relevant recent comments through `view --fields comment`: it returns ADF bodies, `.author.displayName`, and `.created` under `.fields.comment.comments[]`. Confirm the site and account before writing, especially when different Jira sites have the same issue key.

## Build and check the body

Save the ADF document itself as `comment.adf.json`, starting with the `doc` object. The ACLI file contains the bare ADF document. The Jira REST API uses a separate request envelope with the document under `body`.

Use a JSON parser, such as `python3 -m json.tool comment.adf.json > /dev/null`, for syntax and the [official JSON schema](https://go.atlassian.com/adf-json-schema) for structure. If a schema validator is unavailable, check the required properties and nesting against the [ADF structure reference](https://developer.atlassian.com/cloud/jira/platform/apis/document/structure.md). Keep temporary payloads out of version control.

## Create or update

Create a comment on one work item. ACLI create also accepts inline ADF through `--body`. A file avoids shell quoting problems. Create uses the project's default comment visibility, so verify the intended audience before sending sensitive context or a Jira Service Management comment that needs to be internal.

```sh
acli jira workitem comment create --key GM-12345 --body-file comment.adf.json --json
```

For an authorized edit, identify the exact comment by ID and author. Preserve relevant existing content and the intended visibility. Check the update command's visibility flags if a restriction must be set. Use `--body-adf` for updates. The update command's `--body-file` expects plain text. To replace your own latest comment, `comment create` also accepts `--edit-last` (edits the last comment from the same author).

```sh
acli jira workitem comment update --key GM-12345 --id 10001 --body-adf comment.adf.json
```

## Read back and recover

```sh
# Known ID (from create output or the edit target):
acli jira workitem comment list --key GM-12345 --paginate --json 2>/dev/null | jq -cs --arg id 10001 '[.[].comments[] | select(.id == $id)]'
# ID unknown: every comment by the posting account, then match the intended content:
acli jira workitem comment list --key GM-12345 --paginate --order=-created --json 2>/dev/null | jq -cs --arg a "Author Name" '[.[].comments[] | select(.author == $a) | {id, body: .body[:200]}]'
```

Use `comment list` only to verify a post. Its JSON returns `author` and `body` as plain strings, without links or timestamps, so `.author.displayName` fails there. Select the comment by ID; the newest comment can be someone else's, or not the one you edited. Without an ID, match by author and intended content. Inspect its displayed formatting when the user needs render verification and the Jira UI is accessible. Report the issue key and ID or link once verified.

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
