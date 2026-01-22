# ClayMate Lite

Copy and paste Clay table schemas between tables.

## Installation

**1. Clone the repository:**
```bash
git clone https://github.com/gtmbase/claymate-lite.git ~/claymate-lite
```

**2. Open Chrome Extensions:**
- Go to `chrome://extensions` in your browser
- Enable **Developer mode** (toggle in top right)

**3. Load the extension:**
- Click **Load unpacked**
- Select the `~/claymate-lite` folder

**4. Done!**

The ClayMate icon will appear in the bottom-right corner on any Clay table page.

---

## Usage

1. Go to any table at [app.clay.com](https://app.clay.com)
2. Click the **ClayMate** icon (bottom right)
3. Use **Copy All** or **Export JSON** to save your table schema
4. Navigate to another table
5. Paste the JSON and click **Create Columns**

### Features

| Action | Description |
|--------|-------------|
| **Copy All** | Copy entire table schema to clipboard |
| **Copy Selected** | Copy only selected columns (select in Clay first) |
| **Export JSON** | Download schema as a .json file |
| **Import JSON** | Load schema from a .json file |
| **Create Columns** | Paste JSON and create columns in current table |

---

## Schema Format

Schemas are portable JSON that can be shared between tables:

```json
{
  "version": "1.0",
  "columnCount": 3,
  "columns": [
    { "index": 0, "name": "Domain", "type": "text", "typeSettings": {...} },
    { "index": 1, "name": "Company", "type": "formula", "typeSettings": {...} },
    { "index": 2, "name": "Enrichment", "type": "action", "typeSettings": {...} }
  ]
}
```

Column references use `{{@Column Name}}` syntax which gets resolved automatically when importing.

---

## Using with Claude

The `.claude/SKILL.md` file teaches Claude how to generate schemas compatible with ClayMate Lite.

**Example prompt:**
```
Read the .claude/SKILL.md file and create a Clay schema that:
- Takes a domain as input
- Enriches the company with Apollo
- Extracts company name, industry, and employee count
```

Claude will output a JSON schema you can paste directly into ClayMate Lite.

---

## Updating

To get the latest version:

```bash
cd ~/claymate-lite
git pull
```

Then refresh the extension in `chrome://extensions` (click the refresh icon).

---

## Troubleshooting

**Extension not appearing?**
- Make sure you're on `app.clay.com` (not the marketing site)
- Check that Developer mode is enabled in `chrome://extensions`
- Try refreshing the page

**Columns not creating?**
- Check the browser console for errors (F12 → Console)
- Ensure you're on a table page (URL contains `/tables/`)
- Verify the JSON is valid

**Need help?**
- Open an issue at [github.com/gtmbase/claymate-lite](https://github.com/gtmbase/claymate-lite/issues)

---

## What's Not Included (vs Full ClayMate)

This lite version focuses on copy/paste only. It does not include:
- Template variable resolution (`{{$accounts.*}}`, `{{$self}}`)
- Account/credential storage
- Cloud sync features

---

## License

MIT
