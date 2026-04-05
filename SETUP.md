# My Health Journal — Setup Guide

You have 3 files. Here's how to get everything running in about 15 minutes.

---

## File Overview

| File | What it is |
|---|---|
| `index.html` | Your complete journal app |
| `apps-script.gs` | Paste into Google Apps Script |
| `SETUP.md` | This guide |

---

## Step 1 — Set Up Google Apps Script (5 min)

This creates the endpoint that receives your journal data and writes it to a Google Sheet.

1. Go to **[script.google.com](https://script.google.com)**
2. Click **New Project**
3. Delete all the default code in the editor
4. Open `apps-script.gs` from this folder, copy everything, paste it in
5. Click the **floppy disk icon** (Save) — name it "Health Journal Script"
6. Click **Deploy → New Deployment**
7. Click the gear icon next to "Type" → select **Web App**
8. Fill in:
   - Description: `Health Journal`
   - Execute as: **Me**
   - Who has access: **Anyone**
9. Click **Deploy**
10. Click **Authorize access** → choose your Google account → click Allow
11. Copy the **Web App URL** — it looks like:
    `https://script.google.com/macros/s/AKfycb.../exec`

**Keep this URL — you'll need it in Step 3.**

> A Google Sheet called "Journal Entries" will be created automatically in your Google Drive the first time you sync. Every column is already labelled.

---

## Step 2 — Publish to GitHub Pages (8 min)

This gives your journal a permanent URL you can open from your phone.

1. Go to **[github.com](https://github.com)** and create a free account if you don't have one
2. Click **+** (top right) → **New repository**
3. Name it: `health-journal`
4. Set to **Public**
5. Click **Create repository**
6. Click **Add file → Upload files**
7. Drag `index.html` into the upload area
8. Click **Commit changes**
9. Go to **Settings** (in your repo) → scroll to **Pages** in the left sidebar
10. Under "Branch" select **main** → click **Save**
11. Wait ~60 seconds, refresh — your URL will appear:
    `https://YOUR-USERNAME.github.io/health-journal`

**This is your journal URL. Bookmark it.**

---

## Step 3 — Connect Your Journal to Google Sheets (1 min)

1. Open your journal at your GitHub Pages URL
2. Click the **☁ Sync** button in the top right
3. Paste your Apps Script URL from Step 1 when prompted
4. The URL is saved — you only need to do this once

From now on, every time you tap **☁ Sync**, today's entry is written to your Google Sheet.

---

## Step 4 — Set Up Your Phone Reminder

1. Open your phone's **Clock** or **Reminders** app
2. Create a daily alarm at your preferred time
3. In the alarm label/notes, add your GitHub Pages URL:
   `https://YOUR-USERNAME.github.io/health-journal`
4. On iPhone: you can create a Safari bookmark on your home screen for one-tap access
5. On Android: open the URL in Chrome → Menu → "Add to Home Screen"

---

## How Your Data Flows

```
You fill in the journal
       ↓
Tap "Save" → saves to your browser (localStorage)
       ↓
Tap "☁ Sync" → sends to Google Apps Script
       ↓
Google Sheet updated (one row per day)
       ↓
Open your Sheet anytime to review, filter, or share
```

---

## Accessing Your Data for Insights & Doctor Visits

### Your Google Sheet
- Open **Google Drive** → find "Journal Entries" spreadsheet
- Each row = one day. Each column = one health factor
- Use **Freeze row 1** + **Filters** to sort by date, pain level, etc.

### For doctor visits
**Option A — Share the Sheet directly**
- Click **Share** → enter your doctor's email → Viewer access

**Option B — Export a date range**
- In the Sheet: File → Download → Excel or PDF
- Filter to the past 30/60/90 days before exporting

**Option C — CSV from the journal**
- Click **↓ CSV** in the journal header
- Opens in Excel or Numbers for custom charts

### Useful Sheet formulas to add
```
=AVERAGE(B2:B100)          → average pain level
=COUNTIF(B2:B100,">7")    → days with high pain
=CORREL(B2:B100,O2:O100)  → pain vs water correlation
```

---

## Troubleshooting

**Sync button shows error**
- Check your Apps Script URL is correct (Settings → paste URL again)
- Make sure the script is deployed as "Anyone" can access

**Journal doesn't save between sessions**
- Make sure you're opening the same GitHub Pages URL each time
- Don't use Incognito mode (localStorage is cleared when you close)

**GitHub Pages URL not working**
- Wait 2–3 minutes after enabling Pages for the first time
- Make sure the file is named exactly `index.html`

---

## Privacy Note

- All journal data stays in **your browser** until you hit Sync
- Synced data goes to **your personal Google Sheet** — no third parties
- Your Apps Script URL is private — don't share it publicly
