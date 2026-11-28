# Compliance Tracker

**Track. Prioritize. Comply.**

A single-page web app that helps you stay on top of compliance requirements and their deadlines. It shows what needs attention right now, so nothing slips past its target date.

**Live app:** https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/

> Replace the link above with your own GitHub Pages address after you publish.

## Features

- **Compliance records** with reference no., title, direction (Incoming or Outgoing), counterparty, category (Routine, Priority, Rush), dates, status and resolution notes.
- **Automatic deadline states** based on today's date: Overdue, Due today, Due in 1–5 days, On track and Completed. Completed items never raise alerts.
- **Urgency-sorted list** with a detail panel. Overdue first, then due today, due soon and on track. Within a group, Rush comes before Priority, then Routine, then the earliest date.
- **Dashboard** with a status headline, a segmented urgency bar, and clickable summary rows.
- **Calendar view** showing each compliance on its target date.
- **Filters and search** by direction, deadline state, category, status and keyword.
- **Resolution notes** that are required when marking a compliance complete.
- **Repeating compliances** (monthly, quarterly, annual). Completing one creates the next automatically.
- **Backup and export:** JSON export and import, and CSV export for spreadsheets.
- **Optional browser notifications** when the page opens.
- **Responsive design** for desktop and mobile, with light and dark mode and a collapsible sidebar.

## Getting started

No installation, build step or server is needed.

- **Use online:** open the live link above.
- **Use locally:** download `index.html` and open it in a browser (Chrome, Edge, Firefox or Safari).

On first use the app loads seven sample records so you can see every deadline state. To remove them, delete them one by one, or save a text file containing only `[]` and use **Import JSON** with it.

## Where your data is stored

All data is stored **in your own browser** (local storage, key `compliance-tracker-v1`). Nothing is sent to a server and there is no login.

- Data is private to one browser on one device. Another browser or device has its own separate copy.
- Data is tied to the address you opened. The live link and a local copy of the file keep separate data.
- Clearing browsing or site data, or using a private window, removes it.
- Data is not encrypted and not backed up automatically.

**Back up regularly** with **Export JSON**, and keep the file somewhere safe. Use **Import JSON** to restore it or move to another device.

## Precautions

- Do not store passwords, access keys or confidential personal data in titles or notes.
- Deadlines are calculated from your device's date and time zone. Check that they are correct.
- Browser notifications only appear when the page is opened. The app cannot send reminders while it is closed.
- **Import JSON** replaces all current records, and **Delete** cannot be undone.

## Publish with GitHub Pages

1. Put the app file in the repository as `index.html`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
4. After a minute or two, your site is available at `https://<username>.github.io/<repository>/`.

Free GitHub accounts publish Pages from public repositories only, so do not include confidential content.

## Repository contents

| File | Purpose |
|---|---|
| `index.html` | The complete application (HTML, CSS and JavaScript in one file) |
| `README.md` | This file |
| `docs/` | Optional: user manual and specifications |

## Technical notes

- Plain HTML, CSS and JavaScript. No frameworks, no external libraries, no network requests.
- Works offline once the page is loaded.
- All displayed text is HTML-escaped.

## Not included

Server-side email or SMS reminders, calendar (.ics) export, file attachments, change history, and syncing between users or devices.

## Copyright

© 2026 CES. All rights reserved. Developed for CES.
