# ACLI rules (verified on acli 1.3.42)

Apply to every acli command. Run `--help` only when `acli --version` differs or a flag fails as unknown.

- Run `acli jira auth status` first; expired sessions fail every command with `unauthorized`.
- Use `jira workitem …`. An unknown command such as `acli jira issue view` prints help and exits `0`, so exit code `0` does not prove it ran.
- Pipe read-only `--json` output as `2>/dev/null | jq -c`, with a jq filter for only the needed fields. `2>&1` mixes stderr progress into the JSON. Leave write commands unpiped so their errors and exit code stay visible.
- Give `view` explicit `--fields` with `--json`; `parent`, `issuelinks`, `attachment`, `comment`, and `worklog` appear only when named.
- Replace sample keys (`GM-12345`, `GP-12345`) and IDs with values verified on the intended site.
