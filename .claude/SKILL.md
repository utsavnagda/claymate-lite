# ClayMate Lite - Schema Generator

Generate Clay table schemas in the ClayMate portable JSON format.

---

## When to Use

- User wants to create a new Clay table structure
- User describes columns/enrichments they need
- User wants to build an enrichment flow
- User asks to "create a Clay schema" or "build a table for X"

---

## Schema Format

```json
{
  "version": "1.0",
  "exportedAt": "2026-01-20T12:00:00.000Z",
  "columnCount": 3,
  "columns": [
    { "index": 0, "name": "...", "type": "...", "typeSettings": {...} },
    { "index": 1, "name": "...", "type": "...", "typeSettings": {...} },
    { "index": 2, "name": "...", "type": "...", "typeSettings": {...} }
  ]
}
```

---

## Column Types

### Text (Input Column)

```json
{
  "index": 0,
  "name": "Company Website",
  "type": "text",
  "typeSettings": {
    "dataTypeSettings": { "type": "text" }
  }
}
```

### Formula (Reference Column)

```json
{
  "index": 1,
  "name": "Domain",
  "type": "formula",
  "typeSettings": {
    "formulaText": "DOMAIN({{@Company Website}})",
    "formulaType": "text",
    "dataTypeSettings": { "type": "text" }
  }
}
```

### Formula (Extract from Enrichment)

```json
{
  "index": 3,
  "name": "Company Name",
  "type": "formula",
  "typeSettings": {
    "formulaText": "{{@Clearbit Enrichment}}.name",
    "formulaType": "text",
    "dataTypeSettings": { "type": "text" }
  }
}
```

### Formula (Extract from Source)

```json
{
  "index": 2,
  "name": "Company Name",
  "type": "formula",
  "typeSettings": {
    "formulaText": "{{@source:Find Companies}}.name",
    "formulaType": "text",
    "dataTypeSettings": { "type": "text" }
  }
}
```

### Action (Enrichment)

```json
{
  "index": 2,
  "name": "Apollo Company",
  "type": "action",
  "typeSettings": {
    "dataTypeSettings": { "type": "json" },
    "actionKey": "apollo-oauth-enrich-company",
    "actionVersion": 1,
    "actionPackageId": "778df10d-f68b-461a-8eb7-56047737f5eb",
    "inputsBinding": [
      { "name": "domain", "formulaText": "{{@Domain}}" }
    ],
    "authAccountId": "REPLACE_WITH_YOUR_AUTH_ID"
  }
}
```

**Note:** Users must replace `authAccountId` values with their own connected account IDs from Clay.

### Source (Webhook)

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
      "name": "Pull in data from a Webhook",
      "type": "webhook",
      "typeSettings": {
        "hasAuth": false,
        "name": "Webhook",
        "iconType": "Webhook",
        "description": "Receives data from external source"
      }
    }
  ]
}
```

### Source (Find Companies/People)

```json
{
  "index": 0,
  "name": "Find Companies",
  "type": "source",
  "typeSettings": {
    "canCreateRecords": true
  },
  "sourceDetails": [
    {
      "name": "LinkedIn Company Search",
      "type": "v3-action",
      "typeSettings": {
        "actionKey": "linkedin_company_search",
        "inputsBinding": {
          "linkedin_url": "{{@LinkedIn URL}}"
        }
      }
    }
  ]
}
```

---

## Reference Syntax

| Pattern | Meaning | Example |
|---------|---------|---------|
| `{{@Column Name}}` | Reference another column | `{{@Domain}}` |
| `{{@source:Name}}.prop` | Extract from source column | `{{@source:Find Companies}}.name` |
| `{{@Action Column}}.prop` | Extract from action result | `{{@Clearbit}}.metrics.employees` |

**Column names are case-sensitive and must match exactly.**

---

## Formula Functions

| Function | Description | Example |
|----------|-------------|---------|
| `DOMAIN(url)` | Extract domain from URL | `DOMAIN({{@Website}})` |
| `UPPER(text)` | Uppercase | `UPPER({{@Name}})` |
| `LOWER(text)` | Lowercase | `LOWER({{@Email}})` |
| `CONCATENATE(a,b,...)` | Join strings | `CONCATENATE({{@First}}, " ", {{@Last}})` |
| `IF(cond, then, else)` | Conditional | `IF({{@Count}} > 100, "Large", "Small")` |
| `COALESCE(a,b,...)` | First non-empty | `COALESCE({{@Email1}}, {{@Email2}})` |
| `LEN(text)` | String length | `LEN({{@Description}})` |
| `LEFT(text, n)` | First n chars | `LEFT({{@Name}}, 10)` |
| `RIGHT(text, n)` | Last n chars | `RIGHT({{@Phone}}, 4)` |
| `CONTAINS(text, search)` | Check if contains | `CONTAINS({{@Title}}, "RevOps")` |
| `OR(a, b, ...)` | Logical OR | `OR({{@A}}, {{@B}})` |
| `AND(a, b, ...)` | Logical AND | `AND({{@A}}, {{@B}})` |
| `NOT(a)` | Logical NOT | `NOT({{@Disqualified}})` |

---

## Common Action Keys

| Action Key | Package ID | Description |
|------------|------------|-------------|
| `apollo-oauth-enrich-company` | `778df10d-f68b-461a-8eb7-56047737f5eb` | Apollo company enrichment |
| `apollo-oauth-enrich-person` | `778df10d-f68b-461a-8eb7-56047737f5eb` | Apollo person enrichment |
| `apollo-oauth-find-people` | `778df10d-f68b-461a-8eb7-56047737f5eb` | Find people at company |
| `enrich-person-with-mixrank-v2` | `e251a70e-46d7-4f3a-b3ef-a211ad3d8bd2` | MixRank person enrichment |
| `use-ai` | `67ba01e9-1898-4e7d-afe7-7ebe24819a57` | Claygent / AI actions |
| `http-api-v2` | `4299091f-3cd3-4d68-b198-0143575f471d` | HTTP API requests |
| `route-row` | `b1ab3d5d-b0db-4b30-9251-3f32d8b103c1` | Route row to another table |

---

## Dependency Rules

**CRITICAL**: Columns must be ordered so dependencies come before dependents.

```
✅ Correct:
0. LinkedIn URL (input)
1. Find Companies (source - uses LinkedIn URL)
2. Company Name (formula - uses source)

❌ Wrong:
0. Company Name (formula - source doesn't exist!)
1. Find Companies (source)
2. LinkedIn URL (input)
```

**Build order:**
1. Input columns (text) - no dependencies
2. Source columns - may depend on inputs
3. Action columns - may depend on inputs or sources
4. Formula columns - may depend on anything above

---

## Validation Checklist

Before outputting a schema:

- [ ] `version` is `"1.0"`
- [ ] `columnCount` equals `columns.length`
- [ ] Each column has unique `name`
- [ ] Each column has sequential `index` (0, 1, 2...)
- [ ] All `{{@Name}}` references exist as earlier columns
- [ ] All `{{@source:Name}}` references exist as source columns
- [ ] Action columns have: `actionKey`, `actionVersion`, `actionPackageId`, `inputsBinding`
- [ ] Formula columns have `formulaText`, `formulaType`, and `dataTypeSettings`
- [ ] All `formulaType` values are `"text"` (Clay handles conversion)

---

## Webhook Reference Syntax

**CORRECT**: Reference webhook fields with `{{@ColumnName}}.field`
```json
"formulaText": "{{@Webhook}}.email"
"formulaText": "{{@Webhook}}.linkedin_url"
```

**WRONG**: Do NOT use `{{@source:Webhook}}.field`
```json
// ❌ WRONG - shows as "Deleted" in Clay
"formulaText": "{{@source:Webhook}}.email"
```

---

## Complete Example

**User request**: "Create a schema for enriching companies from domains"

```json
{
  "version": "1.0",
  "exportedAt": "2026-01-22T12:00:00.000Z",
  "columnCount": 5,
  "columns": [
    {
      "index": 0,
      "name": "Domain",
      "type": "text",
      "typeSettings": {
        "dataTypeSettings": { "type": "text" }
      }
    },
    {
      "index": 1,
      "name": "Apollo Enrichment",
      "type": "action",
      "typeSettings": {
        "dataTypeSettings": { "type": "json" },
        "actionKey": "apollo-oauth-enrich-company",
        "actionVersion": 1,
        "actionPackageId": "778df10d-f68b-461a-8eb7-56047737f5eb",
        "inputsBinding": [
          { "name": "domain", "formulaText": "{{@Domain}}" }
        ],
        "authAccountId": "REPLACE_WITH_YOUR_AUTH_ID"
      }
    },
    {
      "index": 2,
      "name": "Company Name",
      "type": "formula",
      "typeSettings": {
        "formulaText": "{{@Apollo Enrichment}}?.name",
        "formulaType": "text",
        "dataTypeSettings": { "type": "text" }
      }
    },
    {
      "index": 3,
      "name": "Industry",
      "type": "formula",
      "typeSettings": {
        "formulaText": "{{@Apollo Enrichment}}?.industry",
        "formulaType": "text",
        "dataTypeSettings": { "type": "text" }
      }
    },
    {
      "index": 4,
      "name": "Employee Count",
      "type": "formula",
      "typeSettings": {
        "formulaText": "{{@Apollo Enrichment}}?.estimated_num_employees",
        "formulaType": "text",
        "dataTypeSettings": { "type": "number" }
      }
    }
  ]
}
```

---

## Tips

1. **Start simple** - Input columns first, then build up
2. **Name clearly** - Column names become references
3. **Check dependencies** - If column A uses column B, B must come first
4. **Replace auth IDs** - Users must add their own `authAccountId` values
5. **Use optional chaining** - `{{@Column}}?.property` prevents errors on empty values
6. **Webhook fields** - Use `{{@Webhook}}.field_name` not `{{@source:Webhook}}.field_name`
