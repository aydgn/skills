# Jira comment patterns

Adapt the structure to the work. For a brief update, one paragraph often suffices. Keep the result visible before optional detail.

| Purpose | Order | Example |
| --- | --- | --- |
| Progress or handoff | Change, current state, next step | Added the mobile menu to the staging build. Desktop smoke test passed. Next step is to check keyboard navigation on mobile. |
| Test or review | Result, tested scope and environment, gaps, evidence | Staging smoke test passed at 375 px and 1440 px. Keyboard navigation is pending. See the linked build for the tested revision. |
| Blocker or decision | Blocker or decision, impact, action needed | The staging response omits the status field. The filter cannot be verified until the API team confirms the field name. |

Use a linked text span for evidence. Use a short list for several checks and a code block for a relevant, redacted error excerpt. Consider a table only when readers need to scan the same attributes across several rows and the target comment renderer supports it.

## Example progress comment

```json
{
  "type": "doc",
  "version": 1,
  "content": [
    {
      "type": "paragraph",
      "content": [
        {"type": "text", "text": "Staging ready. ", "marks": [{"type": "strong"}]},
        {"type": "text", "text": "The mobile menu is in the staging build."}
      ]
    },
    {
      "type": "paragraph",
      "content": [
        {"type": "text", "text": "Next step is to check keyboard navigation on mobile."}
      ]
    }
  ]
}
```

## Example QA comment

Replace the illustrative URL with the actual build link, or omit the link when evidence is unavailable.

```json
{
  "type": "doc",
  "version": 1,
  "content": [
    {
      "type": "paragraph",
      "content": [
        {"type": "text", "text": "Staging smoke test passed.", "marks": [{"type": "strong"}]}
      ]
    },
    {
      "type": "bulletList",
      "content": [
        {
          "type": "listItem",
          "content": [
            {"type": "paragraph", "content": [{"type": "text", "text": "Menu opens and closes at 375 px and 1440 px."}]}
          ]
        },
        {
          "type": "listItem",
          "content": [
            {"type": "paragraph", "content": [{"type": "text", "text": "Keyboard navigation is pending."}]}
          ]
        }
      ]
    },
    {
      "type": "paragraph",
      "content": [
        {
          "type": "text",
          "text": "Tested build",
          "marks": [{"type": "link", "attrs": {"href": "https://example.com/builds/42"}}]
        }
      ]
    }
  ]
}
```

## Example blocker comment

```json
{
  "type": "doc",
  "version": 1,
  "content": [
    {
      "type": "paragraph",
      "content": [
        {"type": "text", "text": "Blocked on the staging API.", "marks": [{"type": "strong"}]}
      ]
    },
    {
      "type": "paragraph",
      "content": [
        {"type": "text", "text": "The response omits the "},
        {"type": "text", "text": "status", "marks": [{"type": "code"}]},
        {"type": "text", "text": " field, so the filter cannot be verified."}
      ]
    },
    {
      "type": "paragraph",
      "content": [
        {"type": "text", "text": "Next step is to confirm the field name with the API team."}
      ]
    }
  ]
}
```
