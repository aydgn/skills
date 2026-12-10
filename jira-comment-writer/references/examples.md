# ADF comment examples

Schema-valid examples for [writing.md](writing.md) patterns. Replace illustrative URLs with real evidence or omit them.

## Progress comment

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

## QA comment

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

## Blocker comment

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
