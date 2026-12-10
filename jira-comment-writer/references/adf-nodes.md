# Atlassian Document Format reference

This catalog follows the [Jira Cloud ADF index](https://developer.atlassian.com/cloud/jira/platform/apis/document/structure.md) and covers its 32 nodes and 9 marks. Each entry links to its official Markdown reference. Where Jira Cloud's per-element page is unavailable, the link goes to Atlassian's ADF Builder reference.

Use the [ADF JSON Schema](https://go.atlassian.com/adf-json-schema) to validate structure and the [Document Builder](https://developer.atlassian.com/cloud/jira/platform/apis/document/playground/) to explore examples. The wider schema includes additional definitions. Schema validity establishes document structure. Acceptance and rendering depend on the ACLI operation and the target Jira comment surface.

- **Default** is a practical starting choice for routine comments.
- **Verify** means to check acceptance and rendering on the intended Jira site or use a simpler equivalent.
- **Specialized** means the element depends on a feature, app, or media resource. Use it only with confirmed support and real IDs.


## Root

| Element | Purpose and structure | Comment use |
| --- | --- | --- |
| [`doc`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/doc.md) | Document root. Set `version: 1` and put block nodes in `content`. | Default |

## Top-level blocks

| Element | Purpose and structure | Comment use |
| --- | --- | --- |
| [`blockquote`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/blockquote.md) | Quotation containing supported blocks such as paragraphs or lists. | Verify |
| [`bodiedSyncBlock`](https://developer.atlassian.com/platform/framework/adf-builder/reference/nodes/bodiedSyncBlock.md) | Source of synchronized content. Holds block content and uses `resourceId` and `localId`. | ADF Builder lists no Jira support. Omit from Jira comments. |
| [`bulletList`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/bulletList.md) | Unordered list with one or more `listItem` children. | Default |
| [`codeBlock`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/codeBlock.md) | Code block with unmarked text. Optional `language` controls syntax highlighting. | Default |
| [`expand`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/expand.md) | Collapsible section with a title and supported block children. | Verify. Keep the outcome visible outside the section. |
| [`heading`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/heading.md) | Heading with inline content and a `level` from 1 to 6. | Verify. Use a bold paragraph when ACLI create rejects it. |
| [`mediaGroup`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/mediaGroup.md) | Contains one or more `media` children. | Specialized |
| [`mediaSingle`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/mediaSingle.md) | Media container with layout attributes and a `media` child. | Specialized |
| [`orderedList`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/orderedList.md) | Numbered list of `listItem` children. Optional `order` sets the starting number. | Default |
| [`panel`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/panel.md) | Callout containing supported blocks. `panelType` controls the style. | Verify |
| [`paragraph`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/paragraph.md) | Text block containing inline nodes. | Default |
| [`rule`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/rule.md) | Horizontal divider with no children. | Verify |
| [`syncBlock`](https://developer.atlassian.com/platform/framework/adf-builder/reference/nodes/syncBlock.md) | Reference to synchronized content by `resourceId` and `localId`. It carries no body. | ADF Builder lists no Jira support. Omit from Jira comments. |
| [`table`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/table.md) | Table with `tableRow` children and optional layout attributes. | Verify. Use a list for broader readability. |
| [`multiBodiedExtension`](https://developer.atlassian.com/platform/framework/adf-builder/reference/nodes/multiBodiedExtension.md) | Extension container with multiple `extensionFrame` children. | ADF Builder assumes no Jira support. Omit from Jira comments. |

## Child blocks

| Element | Purpose and structure | Comment use |
| --- | --- | --- |
| [`blockTaskItem`](https://developer.atlassian.com/platform/framework/adf-builder/reference/nodes/blockTaskItem.md) | Child of a task list with paragraph or extension content and `localId` and `state` attributes. | ADF Builder lists no Jira support. Omit from Jira comments. |
| [`extensionFrame`](https://developer.atlassian.com/platform/framework/adf-builder/reference/nodes/extensionFrame.md) | Content holder inside `multiBodiedExtension`. | ADF Builder assumes no Jira support. Omit from Jira comments. |
| [`listItem`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/listItem.md) | List entry. Use a paragraph for its text and consult the reference for nested blocks. | Default inside a list |
| [`media`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/media.md) | Media reference with attributes such as `id`, `type` and `collection`. | Specialized. Requires an existing media reference. |
| [`nestedExpand`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/nestedExpand.md) | Collapsible child containing supported blocks. Use it inside a supported parent such as a table cell. | Verify |
| [`tableCell`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/table_cell.md) | Table data cell containing blocks. Optional attributes include `colspan` and `rowspan`. | Verify with its table |
| [`tableHeader`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/table_header.md) | Table header cell containing blocks, with optional cell attributes. | Verify with its table |
| [`tableRow`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/table_row.md) | Contains one or more `tableCell` or `tableHeader` children. | Verify with its table |

## Inline nodes

| Element | Purpose and structure | Comment use |
| --- | --- | --- |
| [`date`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/date.md) | Inline date whose `timestamp` is a string of milliseconds since the Unix epoch. | Verify |
| [`emoji`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/emoji.md) | Inline emoji with a `shortName` and optional `id` or fallback `text`. | Verify |
| [`hardBreak`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/hardBreak.md) | Inline line break with no children. | Default |
| [`inlineCard`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/inlineCard.md) | Smart Link using `url` or `data`. | Verify. A text link works without card resolution. |
| [`mention`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/mention.md) | Account mention with `id` and optional display `text`. | Verify the account and mention only when needed. |
| [`status`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/status.md) | Inline status label with `text` and `color`. | Verify. Include a readable label. |
| [`text`](https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/text.md) | Nonempty string in the `text` field. Can carry marks where the parent permits them. | Default |
| [`mediaInline`](https://developer.atlassian.com/platform/framework/adf-builder/reference/nodes/mediaInline.md) | Inline media reference with `id` and `collection`. | ADF Builder lists no Jira support. Omit from Jira comments. |

## Marks

| Element | Purpose and structure | Comment use |
| --- | --- | --- |
| [`border`](https://developer.atlassian.com/platform/framework/adf-builder/reference/marks/border.md) | Image border on supported media. Uses `size` and `color`. | Specialized. ADF Builder lists Jira support as undetermined. |
| [`code`](https://developer.atlassian.com/cloud/jira/platform/apis/document/marks/code.md) | Inline code styling on text. | Default |
| [`em`](https://developer.atlassian.com/cloud/jira/platform/apis/document/marks/em.md) | Italic text. | Default |
| [`link`](https://developer.atlassian.com/cloud/jira/platform/apis/document/marks/link.md) | Linked text with a destination in `attrs.href`. | Default |
| [`strike`](https://developer.atlassian.com/cloud/jira/platform/apis/document/marks/strike.md) | Strikethrough text. | Verify |
| [`strong`](https://developer.atlassian.com/cloud/jira/platform/apis/document/marks/strong.md) | Bold text. | Default |
| [`subsup`](https://developer.atlassian.com/cloud/jira/platform/apis/document/marks/subsup.md) | Subscript or superscript via `attrs.type`. | Verify |
| [`textColor`](https://developer.atlassian.com/cloud/jira/platform/apis/document/marks/textColor.md) | Text color via `attrs.color`. | Verify |
| [`underline`](https://developer.atlassian.com/cloud/jira/platform/apis/document/marks/underline.md) | Underlined text. | Verify |
