# Recover from a failed or uncertain write

- **Timeout or unclear result**: read back first (see [write.md](write.md)). Found → return its ID. Still uncertain → report the outcome as unconfirmed; write again only once no comment was created.
- **Payload rejected**: check the schema and target support, then simplify the element (heading → bold paragraph, table → list) and retry once. A [community report](https://community.developer.atlassian.com/t/atlassian-cli-using-a-heading-in-atlassian-document-format-to-create-a-comment-returns-an-error/96638) describes `INVALID_INPUT` for headings on create.
- **Auth or permission error**: check `acli jira auth status` and access to the issue. Keep the draft if the write cannot complete.
- **Recurring posts**: serialize writes per issue and store the confirmed comment ID with site, issue, and run ID. A new daily update and a retry of the same update are different operations.
