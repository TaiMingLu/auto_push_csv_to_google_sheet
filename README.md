# 1) One-time setup

1. Create a Google Cloud project → enable **Google Sheets API** and **Google Drive API**.
2. Create a **Service Account** and download its JSON key.
3. Share your target Google Sheet with the service account’s email (e.g. `my-sa@project.iam.gserviceaccount.com`) with **Editor** access.
4. Export your key path:

```bash
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/your/service_account.json"
```

Install dependencies:

```bash
pip install gspread gspread-dataframe pandas google-auth
```

---

# 2) Script (replace or create tab)

Save as `push_csv_to_gsheet.py`:

```python
import os
import sys
import pandas as pd
import gspread
from google.oauth2.service_account import Credentials
from gspread_dataframe import set_with_dataframe

SCOPES = [
    "https://www.googleapis.com/auth/spreadsheets",
    "https://www.googleapis.com/auth/drive"
]

def get_client():
    cred_path = os.environ.get("GOOGLE_APPLICATION_CREDENTIALS")
    if not cred_path or not os.path.exists(cred_path):
        raise RuntimeError("Set GOOGLE_APPLICATION_CREDENTIALS to your service account JSON path.")
    creds = Credentials.from_service_account_file(cred_path, scopes=SCOPES)
    return gspread.authorize(creds)

def open_or_create_worksheet(sh, title, rows=1000, cols=26):
    try:
        return sh.worksheet(title)
    except gspread.WorksheetNotFound:
        return sh.add_worksheet(title=title, rows=rows, cols=cols)

def clear_worksheet(ws):
    # Clear all cells including formatting
    ws.clear()

def auto_resize_columns(sh, ws):
    # Best-effort: use batch_update to auto-resize to data width
    sheet_id = None
    for s in sh.fetch_sheet_metadata()["sheets"]:
        if s["properties"]["title"] == ws.title:
            sheet_id = s["properties"]["sheetId"]
            break
    if sheet_id is None:
        return
    sh.batch_update({
        "requests": [
            {
                "autoResizeDimensions": {
                    "dimensions": {
                        "sheetId": sheet_id,
                        "dimension": "COLUMNS",
                        "startIndex": 0
                    }
                }
            }
        ]
    })

def push_csv_to_sheet(csv_path, spreadsheet_id, worksheet_title, replace=True, detect_dtypes=True):
    """
    csv_path: local path to CSV
    spreadsheet_id: the Google Sheet ID (the long ID in the URL)
    worksheet_title: tab name to write into
    replace: if True, clears/replaces contents; else appends below existing data
    detect_dtypes: if True, lets pandas infer types (dates, ints); False keeps all as strings
    """
    client = get_client()
    sh = client.open_by_key(spreadsheet_id)
    ws = open_or_create_worksheet(sh, worksheet_title)

    # Load CSV
    if detect_dtypes:
        df = pd.read_csv(csv_path)
    else:
        df = pd.read_csv(csv_path, dtype=str, keep_default_na=False)

    if replace:
        clear_worksheet(ws)

    # Optional: ensure worksheet is big enough
    # (gspread grows automatically when writing, but this keeps it smooth for large frames)
    current_rows, current_cols = ws.row_count, ws.col_count
    needed_rows = max(len(df) + 1, current_rows)  # +1 for header
    needed_cols = max(len(df.columns), current_cols)
    if needed_rows > current_rows or needed_cols > current_cols:
        ws.resize(rows=needed_rows, cols=needed_cols)

    # Write header + data in one shot
    set_with_dataframe(ws, df, include_index=False, include_column_header=True, resize=False)

    auto_resize_columns(sh, ws)

    print(f"✅ Pushed {len(df)} rows × {len(df.columns)} cols to '{worksheet_title}' in sheet {spreadsheet_id}.")

if __name__ == "__main__":
    # Usage:
    # python push_csv_to_gsheet.py /path/to/file.csv <SPREADSHEET_ID> "My Tab" [replace]
    if len(sys.argv) < 4:
        print("Usage: python push_csv_to_gsheet.py <csv_path> <spreadsheet_id> <worksheet_title> [replace:true|false]")
        sys.exit(1)

    csv_path = sys.argv[1]
    spreadsheet_id = sys.argv[2]
    worksheet_title = sys.argv[3]
    replace = True
    if len(sys.argv) >= 5:
        replace = sys.argv[4].lower() in ("1", "true", "yes", "y")

    push_csv_to_sheet(csv_path, spreadsheet_id, worksheet_title, replace=replace)
```

Run it:

```bash
python push_csv_to_gsheet.py ./data/myfile.csv 1AbCDeFgHiJKlmNoPqRsTuVwXyZ1234567890 "Daily Dump" true
```

1. `1AbCDeFgHiJKlmNoPqRsTuVwXyZ1234567890`

* This is the **Spreadsheet ID** of your Google Sheet.
* You can find it in the Sheet’s URL:
  `https://docs.google.com/spreadsheets/d/<SPREADSHEET_ID>/edit#gid=0`
  The long string between `/d/` and `/edit` is what you pass here.

2. `"Daily Dump"`

* This is the **worksheet (tab) name** inside that spreadsheet — the label you see on the tab at the bottom (e.g., “Daily Dump”, “Summary”, “Raw Data”).
* If a tab with that exact name doesn’t exist, the script will **create it**.
* Quotes are only needed if the tab name has spaces.

3. `true`

* This is the **replace flag**.
* `true` → **replace**: the script **clears** the tab first, then writes the CSV (overwrites old content).
* `false` → **append**: the script writes **below** any existing data.

Examples:

* Replace contents:
  `python push_csv_to_gsheet.py ./data/myfile.csv <SPREADSHEET_ID> "Daily Dump" true`
* Append to existing rows:
  `python push_csv_to_gsheet.py ./data/myfile.csv <SPREADSHEET_ID> "Daily Dump" false`

Tip: Make sure you’ve shared the Google Sheet with your **service account email** (Editor access), or the script won’t be able to write.


---

## Notes & tweaks

* **Create tab if missing**: handled automatically by `open_or_create_worksheet`.
* **Replace vs append**: set the last CLI arg to `true` to replace (clear first) or `false` to append.
* **Header row**: kept from the CSV (first row becomes the Sheet header).
* **Large CSVs**: `gspread` handles tens of thousands of cells fine; extremely large sheets (millions) will hit Sheets limits (\~10M cells per spreadsheet). For very big data, consider sharding across tabs.
* **Date/number formatting**: Google Sheets may auto-format cells. If you need strict string writing (e.g., keep leading zeros), call with `detect_dtypes=False`.

If you want an OAuth (user-consent) flow instead of a service account, I can drop in that variant too.
