# ClayMate Lite - Schema Reference

This document describes the JSON schema format used by ClayMate Lite for copying and pasting Clay table structures.

## Overview

ClayMate Lite exports Clay tables as portable JSON schemas. Column references use names instead of IDs, so schemas can be imported into any table.

---

## Schema Structure

```json
{
  "version": "1.0",
  "exportedAt": "2026-01-22T12:00:00.000Z",
  "columnCount": 3,
  "columns": [
    { "index": 0, "name": "Column Name", "type": "text", "typeSettings": {...} },
    { "index": 1, "name": "Another Column", "type": "formula", "typeSettings": {...} }
  ]
}
```

| Field | Description |
|-------|-------------|
| `version` | Schema version, always `"1.0"` |
| `exportedAt` | ISO timestamp of export |
| `columnCount` | Number of columns |
| `columns` | Array of column definitions |

---

## Column Types

### Text (Input)

Basic input column for manual data entry or imports.

```json
{
  "index": 0,
  "name": "Website",
  "type": "text",
  "typeSettings": {
    "dataTypeSettings": { "type": "text" }
  }
}
```

### Formula

Calculated column that references other columns or transforms data.

```json
{
  "index": 1,
  "name": "Domain",
  "type": "formula",
  "typeSettings": {
    "formulaText": "DOMAIN({{@Website}})",
    "formulaType": "text",
    "dataTypeSettings": { "type": "text" }
  }
}
```

### Action (Enrichment)

Calls an external API or Clay integration.

```json
{
  "index": 2,
  "name": "Company Data",
  "type": "action",
  "typeSettings": {
    "dataTypeSettings": { "type": "json" },
    "actionKey": "provider-action-name",
    "actionVersion": 1,
    "actionPackageId": "uuid-of-package",
    "inputsBinding": [
      { "name": "domain", "formulaText": "{{@Domain}}" }
    ],
    "authAccountId": "aa_your_account_id"
  }
}
```

**Note:** `authAccountId` must be replaced with your own connected account ID from Clay.

### Source

Data source like webhooks or find companies/people actions.

```json
{
  "index": 0,
  "name": "Webhook",
  "type": "source",
  "typeSettings": {
    "sourceIds": ["s_placeholder"],
    "canCreateRecords": true
  },
  "sourceDetails": [
    {
      "name": "Webhook",
      "type": "webhook",
      "typeSettings": {
        "hasAuth": false,
        "iconType": "Webhook"
      }
    }
  ]
}
```

---

## Reference Syntax

| Pattern | Description | Example |
|---------|-------------|---------|
| `{{@Column Name}}` | Reference another column | `{{@Domain}}` |
| `{{@Column}}?.property` | Extract from JSON result | `{{@Enrichment}}?.name` |
| `{{@source:Name}}.prop` | Extract from source data | `{{@source:Webhook}}.email` |

**Important:** Column names are case-sensitive and must match exactly.

---

## Common Formula Functions

| Function | Example |
|----------|---------|
| `DOMAIN(url)` | `DOMAIN({{@Website}})` |
| `UPPER(text)` | `UPPER({{@Name}})` |
| `LOWER(text)` | `LOWER({{@Email}})` |
| `CONCATENATE(a, b)` | `CONCATENATE({{@First}}, " ", {{@Last}})` |
| `IF(cond, then, else)` | `IF({{@Score}} > 50, "Good", "Low")` |
| `COALESCE(a, b)` | `COALESCE({{@Email1}}, {{@Email2}})` |
| `CONTAINS(text, search)` | `CONTAINS({{@Title}}, "CEO")` |
| `LEN(text)` | `LEN({{@Description}})` |

---

## Column Ordering

**Columns must be ordered by dependency.** A column can only reference columns that come before it.

```
✅ Correct order:
0. Website (input)
1. Domain (formula using Website)
2. Enrichment (action using Domain)
3. Company Name (formula using Enrichment)

❌ Wrong order:
0. Company Name (references Enrichment - doesn't exist yet!)
1. Enrichment
```

---

## Tips for Generating Schemas

1. **Start with inputs** - Text columns that receive data
2. **Add transformations** - Formulas that clean or extract data
3. **Then enrichments** - Action columns that call APIs
4. **Finally extractions** - Formulas that pull fields from enrichment results

When generating action columns, use placeholder values for `actionKey`, `actionPackageId`, and `authAccountId`. Users will need to:
- Export an existing table with that integration to get the correct IDs
- Or manually configure the action in Clay after import

---

## Conditional Execution

Action columns can include conditions for when to run:

```json
{
  "typeSettings": {
    "actionKey": "...",
    "conditionalRunFormulaText": "{{@Score}} > 50 && !!{{@Email}}"
  }
}
```

---

## Data Types

The `dataTypeSettings.type` field controls how Clay displays the data:

- `text` - Plain text
- `url` - Clickable link
- `email` - Email format
- `number` - Numeric
- `boolean` - Checkbox
- `json` - JSON object (for enrichment results)
- `select` - Dropdown options

---

## Example: Simple Enrichment Flow

```json
{
  "version": "1.0",
  "columnCount": 4,
  "columns": [
    {
      "index": 0,
      "name": "Website",
      "type": "text",
      "typeSettings": { "dataTypeSettings": { "type": "url" } }
    },
    {
      "index": 1,
      "name": "Domain",
      "type": "formula",
      "typeSettings": {
        "formulaText": "DOMAIN({{@Website}})",
        "formulaType": "text",
        "dataTypeSettings": { "type": "text" }
      }
    },
    {
      "index": 2,
      "name": "Company Enrichment",
      "type": "action",
      "typeSettings": {
        "dataTypeSettings": { "type": "json" },
        "actionKey": "your-enrichment-action",
        "actionVersion": 1,
        "actionPackageId": "your-package-id",
        "inputsBinding": [
          { "name": "domain", "formulaText": "{{@Domain}}" }
        ],
        "authAccountId": "aa_replace_with_yours"
      }
    },
    {
      "index": 3,
      "name": "Company Name",
      "type": "formula",
      "typeSettings": {
        "formulaText": "{{@Company Enrichment}}?.name",
        "formulaType": "text",
        "dataTypeSettings": { "type": "text" }
      }
    }
  ]
}
```
