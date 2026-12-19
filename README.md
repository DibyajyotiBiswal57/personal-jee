# JEE OS — Local-first JEE Main + Advanced study companion

A lightweight, GitHub Pages-ready study companion for preparing for **JEE Main and JEE Advanced together**. It runs in the browser and keeps personal app data on the device.

## Features

- **Dashboard** with quick access to the main tools.
- **Pomodoro timer, custom countdown and stopwatch**. The timer is only a clock: it does not log sessions, calculate total focused time, or generate consistency scores.
- **Deep Focus** with its own duration setter and quick presets. It runs as one continuous countdown without automatically switching to breaks.
- **Infinite-feeling Rough Pad** with pen, eraser, text, undo/redo, pan, zoom, autosave and PNG export.
- **Scientific calculator** with DEG/RAD modes.
- **118-element periodic table** with electron configurations, orbital box diagrams, shell distribution and selected JEE-relevant properties.
- **458-formula reference bank** with Physics, Chemistry and Mathematics filters, chapter filters, search, and notes on conditions / applicability.
- **System, light and dark appearance settings**.
- **Local JSON backup and restore** for appearance and Rough Pad data.
- **PWA / offline support** through a service worker.

## Formula reference coverage

The current reference bank contains:

| Subject | Entries |
|---|---:|
| Physics | 216 |
| Chemistry | 119 |
| Mathematics | 123 |
| **Total** | **458** |

The formula bank is a high-yield reference, not a claim that every line of the official JEE Main and Advanced syllabi is covered. Formula conditions, sign conventions, approximations and syllabus changes still matter. Use it alongside your coaching notes and the latest official syllabi.

## Privacy and data

- No account or login.
- No GitHub data sync, cloud sync, token handling or external analytics.
- No study-time tracking, total-focus tally, streak or consistency score.
- Rough Pad data is stored locally in IndexedDB; appearance preference is stored in localStorage.
- Export a backup before clearing browser site data or moving to another device.

## Deploy on GitHub Pages

1. Download and extract the ZIP.
2. Open the extracted `jee-os` folder.
3. Upload the files **inside** that folder to the root of the GitHub Pages publishing folder (or preserve your repository's configured publishing path).
4. Commit the changes and wait for the Pages deployment to finish.
5. Open the published URL. The service worker uses network-first loading for HTML and an offline cache fallback.

Required files:

- `index.html`
- `manifest.webmanifest`
- `sw.js`
- `icon.svg`

## Local use

Open `index.html` in a modern browser. PWA installation and service-worker offline caching require HTTPS or localhost; GitHub Pages provides HTTPS.


## Personal JEE + Quant Roadmap

The Roadmap page includes the user's previously shared milestones (Class 10 half-yearly result, IOQM score and PW Elite JEE batch admission), a JEE Main + Advanced preparation checklist, quant-foundation topics and a longer-term quantitative developer / researcher pathway. Checkbox progress is stored in browser localStorage only; it is not synced or included in cloud services.
