# ClayMate Lite

Chrome extension for copying and pasting Clay table schemas.

## Schema Format

```json
{
  "version": "1.0",
  "exportedAt": "2026-01-22T12:00:00.000Z",
  "columnCount": 3,
  "columns": [
    { "index": 0, "name": "...", "type": "...", "typeSettings": {...} }
  ]
}
```

## Column Types

- `text` - Input column
- `formula` - Calculated/reference column
- `action` - Enrichment column (API calls)
- `source` - Data source (webhook, find companies, etc.)

## Reference Syntax

- `{{@Column Name}}` - Reference another column
- `{{@source:Column Name}}.property` - Extract from source
- `{{@Action Column}}.property` - Extract from enrichment result

## Key Points

- Columns must be ordered by dependency (referenced columns come first)
- Action columns require `actionKey`, `actionPackageId`, and `authAccountId`
- Users must replace `authAccountId` with their own Clay account IDs
- Formula columns use `formulaText` for the expression
