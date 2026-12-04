# Daily log

A one-page daily check-in: feelings (wheel picker), what you did outside work, and planned habits, plus a review view with streaks and "with vs without" comparisons.

The page is static (GitHub Pages). Entries live in a **separate private repo** as JSON, written through the GitHub API with a fine-grained token you paste on each device. This repo holds no personal data.

## Setup

### 1. Publish the page

```sh
cd daily-log            # folder with index.html and this README
git init -b main
git add . && git commit -m "Daily log"
gh repo create daily-log --public --source=. --push
gh api -X POST repos/{owner}/daily-log/pages -f "source[branch]=main" -f "source[path]=/"
```

The site appears at `https://<username>.github.io/daily-log/` after a minute or so.
(Without `gh`: create the repo on github.com, push, then Settings → Pages → Deploy from branch → `main` / root.)

### 2. Create the private data repo

```sh
gh repo create daily-log-data --private --add-readme
```

### 3. Create a fine-grained token

github.com → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token:

- Repository access: **Only select repositories** → `daily-log-data`
- Permissions → Repository permissions → **Contents: Read and write** (Metadata: Read-only is added automatically)
- Expiration: your call. When it expires, make a new one and paste it in Settings on the page.

### 4. Connect

Open the site, fill in your username, `daily-log-data`, and the token, then tap **Connect**. Do this once per device. On first connect the page writes a starter `config.json` (placeholder habits and activities, editable in the page).

## Data layout (in `daily-log-data`)

```
config.json          { "habits": [{ "id", "name" }], "activities": [ ... ] }
log/2026-12.json     { "2026-12-04": { feelings, intensity, activities, habits, why, note, updatedAt }, ... }
```

One file per month, so a year is 12 files. Each save is a commit (after 10 s without changes, or when you leave the page), so you also get full history for free.

## Notes

- The token is kept in the browser's localStorage on that device. It can only touch `daily-log-data`. "Forget token on this device" in Settings removes it.
- If two devices save the same month at once, the page re-reads the file, keeps your current day's entry, and retries.
- The feelings wheel is a 7-core, three-level wheel in the style of the widely shared Willcox / Roberts wheels; edit the `W` object in index.html to change words.
