# Build and check the ADF file

Write the bare ADF document (`{"type":"doc","version":1,"content":[…]}`) to a UTF-8 file such as `comment.adf.json`. ACLI takes the bare document; the REST API wraps it under `body`. Keep the file out of version control.

## Elements

| Content | Element |
| --- | --- |
| Summary label | `text` with `strong` mark |
| Evidence | `text` with `link` mark |
| Several checks | `bulletList` / `orderedList` |
| Redacted error excerpt | `codeBlock` |
| Same attributes across several rows | `table`, only when the renderer supports it |

Default set: `paragraph`, lists, `hardBreak`, `codeBlock`, marks `strong`/`em`/`code`/`link`. For any other element, look it up in [adf-nodes.md](adf-nodes.md) first. Full JSON examples: [examples.md](examples.md).

## Check

```sh
python3 -m json.tool comment.adf.json > /dev/null
```

Validate against the [ADF JSON schema](https://go.atlassian.com/adf-json-schema), or the [structure reference](https://developer.atlassian.com/cloud/jira/platform/apis/document/structure.md) when no validator exists. Done when the JSON parses, validates, and has no empty text nodes, placeholders, example URLs, or links without real evidence behind them.
