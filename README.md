# content.json Title Extractor

A lightweight single-page tool that reads a OneTake `content.json` file and extracts all **title elements** — showing only their `content`, `layout`, and `isDeleted` properties — in copyable groups.

## Live tool

[https://productonetake.github.io/content.json-title-extractor/](https://productonetake.github.io/content.json-title-extractor/)

## How to use

### 1. Open the tool

Visit the live URL above, or open `index.html` directly in any browser — no install or build step needed.

### 2. Load a content.json

You have two options:

**Option A — URL**
Paste the URL of a `content.json` file into the URL field and click **Fetch** (or press Enter).
Example: `https://watch.onetake.ai/<account>/<video>/content.json`

**Option B — File upload**
Click **Choose a .json file** and select a `content.json` from your computer.

### 3. Read the output

The tool filters every element where `"type": "title"` and displays:

| Field | Description |
|---|---|
| `content` | The title text |
| `layout` | The layout style (e.g. `presenter_title`) |
| `isDeleted` | Whether the title has been deleted (`active` / `deleted` badge) |

### 4. Copy the results

Each title entry is shown in a plain-text block in this format:

```
<content> | layout: <layout> | isDeleted: <true|false>
```

- **10 titles or fewer** → one block with a single **Copy** button.
- **More than 10 titles** → the list is split into groups of 10 (e.g. "Titles 1–10", "Titles 11–20"), each with its own **Copy** button.

## Expected JSON format

The tool expects a JSON file with a top-level `content` array, where title elements look like this:

```json
{
  "content": [
    {
      "id": 1,
      "type": "title",
      "content": "My Title Text",
      "layout": "presenter_title",
      "isDeleted": false
    }
  ]
}
```

Only elements with `"type": "title"` are extracted. All other element types are ignored.
