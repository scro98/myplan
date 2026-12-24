# My Plan (web app) - free hosting and install

## Host it free (GitHub Pages)
1. Make a free account at github.com, click New repository, name it `myplan`, set it to Public, create it.
2. Click "uploading an existing file", drag in ALL files from this folder (index.html, sw.js,
   manifest.webmanifest, the three icon-*.png), then Commit.
3. Repo > Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
4. After ~1 minute your app is at https://YOUR-USERNAME.github.io/myplan/

(Alternative: drag this folder onto app.netlify.com/drop for an instant free link.)

## Install on iPhone
1. Open the link in **Safari** (not Chrome).
2. Share button > Add to Home Screen > Add. Open it from the new icon.

## Evening reminder (free, native)
Shortcuts app > Automation > New > Time of Day (21:00, daily) > Open URL:
https://YOUR-USERNAME.github.io/myplan/#today
(Turn off "Ask before running".)

## Calendar
Week tab > "Add this week to Calendar" > in the share sheet pick Calendar > Add All.
Each task becomes an event with an alert. Exporting the same week again updates the events.

## Data
Stored on your phone only. Plan tab > Export all my data to back up (do it monthly).
