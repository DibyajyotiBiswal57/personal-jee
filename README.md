# JEE OS — Minimal Study Companion

A static, offline-friendly JEE study companion designed for iPad, laptop and mobile. Hosted with GitHub Pages.

## Files
- `index.html` — complete app
- `manifest.webmanifest` — installable PWA metadata
- `sw.js` — offline app-shell cache
- `icon.svg` — app icon

## Deploy to GitHub Pages
1. Create a GitHub repository (the website repository can be public).
2. Upload all four files to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then save.
6. Open the published Pages URL over HTTPS.
7. On iPad, use Safari → Share → Add to Home Screen.

## Automatic GitHub data sync
The app itself can sync supported data to a separate **private** repository:
1. Create a private repository for your app data.
2. Create a fine-grained personal access token limited to that repository, with **Contents: Read and write** permission.
3. In JEE OS → Settings, enter owner, repository, branch, data path and token.
4. Select **Connect & enable auto-sync**.

The token is held in JavaScript memory only and is not saved in localStorage. It must be entered again after a page reload. Automatic sync works while the app is open and the authenticated session is active. Focus sessions are merged across devices; the Rough Pad uses last-writer-wins, so avoid simultaneous edits on multiple devices. GitHub API sync requires internet access. Do not use a public repository for private study data.

## Storage and privacy
- Rough Pad, preferences and focus statistics are stored locally in the browser.
- Use **Export backup** regularly to create a portable JSON backup.
- Import a backup from Settings.
- GitHub sync sends supported data to the repository you configure.
- No analytics or third-party account service is included.

## Notes
- The periodic table includes all 118 elements. Atomic masses are approximate reference values; isotope-specific values can vary. Shell distributions are simplified shell counts.
- Formula Reference is a starter collection, not a replacement for coaching notes or the official syllabus.
- Offline app-shell caching requires the site to be served over HTTPS or localhost. GitHub Pages provides HTTPS.
- Browser storage may be cleared by the user or operating system; export backups periodically.


## Expanded JEE reference tools

The Formula Reference now includes a larger searchable collection spanning Physics, Physical Chemistry, and Mathematics. The Periodic Table includes electron configurations, valence-shell details, orbital box diagrams, period/group/block, common oxidation states, and selected Pauling electronegativity values. For several heavy synthetic elements, configurations and properties are theoretical or approximate; an em dash means a value is not included in this compact reference. Verify numerical constants and syllabus coverage against your current coaching material/official JEE syllabus.


## Expanded JEE reference library
- 253 searchable Physics, Chemistry and Mathematics formula/relation entries.
- Subject and chapter filters; each entry includes a usage condition or sign/convention note where applicable.
- Periodic table includes electron configurations, shell distributions, valence configurations, orbital-box diagrams and last-listed-subshell quantum-number information.
- Selected elements also show curated atomic-radius, first-ionization-enthalpy, electron-gain-enthalpy and Pauling-electronegativity values, plus common oxidation states.

### Reference-data limitations
This is a compact revision aid, not a complete periodic-data database or an official syllabus checklist. Periodic-property values are supplied only for selected elements; atomic-radius definitions vary, and the electron-gain-enthalpy sign convention should be checked against the source used in class. Some oxidation-state entries are limited. Electron configurations for very heavy synthetic elements are predicted/approximate, and valence-electron counting for transition/f-block elements depends on context. Chapter labels are heuristic navigation labels, not official NTA unit mapping. Always verify syllabus coverage and numerical values against the latest official NTA/JEE Advanced syllabus, NCERT and your coaching material.

Official syllabus starting points:
- NTA JEE Main portal: https://jeemain.nta.nic.in/
- NTA JEE examinations page: https://www.nta.gov.in/exams/jee/


### Timer and Deep Focus
- Pomodoro timer includes quick duration presets and a custom hours/minutes/seconds setter.
- Pomodoro focus, short-break, and long-break durations remain independently configurable.
- Deep Focus has its own independent duration setter and presets; it runs as a single countdown without automatically switching into a break.
- Stopwatch remains available as a separate timer mode.
