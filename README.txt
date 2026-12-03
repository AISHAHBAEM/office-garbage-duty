OFFICE GARBAGE DUTY SCHEDULE - INSTALL GUIDE (Windows + Google Chrome)
=====================================================================

WHY "INSTALL APP" WAS MISSING
Chrome only offers "Install" on a secure address: https:// or http://localhost.
A file:// page (opened from Downloads) can never be installed. So the app must
be opened through localhost, using the small server included in this folder.
No internet, public hosting or domain is needed.

FILES IN THIS FOLDER
  index.html          the application
  manifest.json       app name, icons, standalone mode
  service-worker.js   makes it work offline
  icons\              192x192, 512x512 and maskable icons
  start.bat           double-click to start the local server
  start-server.ps1    fallback server used if Python is not installed

STEP 1 - START THE APP ON LOCALHOST
1. Unzip the folder somewhere permanent (e.g. C:\GarbageDuty). Do not run it from inside the zip.
2. Double-click  start.bat.
   - A black window opens and Chrome/your browser opens http://localhost:8080
   - Keep the black window open while installing.
   - Windows may ask about firewall access: you can click Cancel; localhost does not need it.
3. If your default browser is not Chrome, open Chrome and type:  http://localhost:8080

STEP 2 - INSTALL IN GOOGLE CHROME
1. Open http://localhost:8080 in Chrome and wait a few seconds.
2. Click the Install icon at the right end of the address bar (a small screen with a
   down arrow).   OR   click the three-dot menu > "Cast, save and share" >
   "Install page as app..."  (older Chrome: "Install Office Garbage Duty Schedule").
3. Click Install. The app opens in its own window with the bin icon.
4. Optional: tick "Pin to taskbar" / "Create desktop shortcut".

STEP 3 - OFFLINE USE
After the first load the app files are saved by Chrome. You can then open the
installed app any time WITHOUT start.bat and without internet.
(start.bat is only needed for the very first install, or to re-install.)

YOUR DATA  (IMPORTANT)
Data is saved in Chrome's IndexedDB and belongs to ONE web address.
  - http://localhost:8080  and  file:///C:/Users/.../Downloads/...html  are DIFFERENT
    addresses, so the old file:// copy's staff/schedules are not visible here automatically.
  - Always use exactly  http://localhost:8080  (same port 8080) so your data stays.
  - The installed app and the Chrome tab at localhost:8080 share the same data.
  - Do not clear "Cookies and other site data" for localhost in Chrome, or data is deleted.

MOVING YOUR EXISTING DATA FROM THE file:// VERSION (nothing is deleted)
1. Open your OLD file:// copy in Chrome > Settings > "Export backup".
   Save the .json file (or copy the text from the box).
2. Open the new app at http://localhost:8080 > Settings > paste or choose the file >
   "Check backup" > "Replace data with this backup".
   (A safety snapshot of the current data is taken automatically first.)
3. Keep making backups regularly (Settings > Export backup).

UPDATING THE APP LATER
Replace index.html and service-worker.js (the cache name inside is now garbage-duty-schedule-v4;
raise the number again whenever you change app files) so Chrome refreshes its saved copy.
Data is not affected.

CHANGING THE ICON
Replace the PNG files in the icons folder (same names and sizes), bump the
version in service-worker.js, then uninstall and reinstall the app.

TROUBLESHOOTING
- "Install" still missing: make sure the address starts with http://localhost:8080
  (not file://, not 127.0.0.1:other), reload with Ctrl+Shift+R, wait 5 seconds.
  If the app is already installed, Chrome shows "Open in app" instead of Install.
- "Port 8080 busy": close other copies of the black window, then run start.bat again.

PERMANENT WEEKLY OFF (added in this version)
- Staff Management > Edit: choose Monday-Sunday or "No Fixed Weekly Off" for each person.
  The weekly off repeats every week of every month from the "Effective from" date
  (default: today). Earlier dates keep the schedule they were made with.
- Offday & Holidays still holds ONE-TIME "additional offdays" for specific dates.
- A duty that falls on someone's weekly off or additional offday is marked OFF.
  The original assignment is kept; nothing is replaced until you approve the
  suggested replacement (next eligible person in rotation) on the date's dialog.
  Swaps are recorded in Swap History and can be undone.
- Changing a weekly off shows a warning if existing duties are affected; it never
  edits existing assignments or swaps.
- Data: stored as extra fields on each staff record (weeklyOff, weeklyOffLog).
  No database version change, no reset; included in backups. Older records and
  backups without these fields simply mean "no fixed weekly off".
- Settings > Run tests includes the new weekly-off tests (scratch database only).



VERSION 3 - AUTOMATIC WEEKLY-OFF QUEUE + NEW PDF (what changed)
- Rotation now uses an "un-served turn queue". If someone's turn falls on their permanent
  weekly off (or they are inactive), the next eligible person takes that day and the skipped
  person keeps their place at the FRONT of the queue and takes the next eligible duty day.
  Works for every staff member; consecutive unavailable staff are handled in order;
  nobody eligible = red "Unassigned" warning and no turn is used.
- Sundays, Public Holidays, Office Closed days and Special Working Days never use a turn.
  The queue continues across months (it is saved on every assignment).
- Each assignment records the original turn, the person who actually took it, and
  whether it was an automatic weekly-off adjustment (shown as the ⇄ mark), separately from
  manual swaps (↔).
- One-time "additional offdays" are still NEVER auto-replaced: you get the OFF warning and a
  suggested replacement, and you approve it yourself.
- Monthly Roster > "Re-flow future rotation": after changing a weekly off, staff or a date,
  preview how remaining unswapped duties would change, then confirm. Manual swaps are kept.
- Print / Export PDF: JADUAL BUANG SAMPAH HARIAN, two consecutive months on one A4 portrait
  page, vertical DATE | DAY | NAME tables, Sunday = CLEANER (grey rows), holiday names, footer.
- DATA: no database version change and no records are removed. New optional fields are added
  to new assignments only. On first start after upgrading, a safety snapshot is saved and you
  are offered a backup download. Older schedules keep working (they simply have no queue data).

VERSION 4 (small update)
- Monthly Roster: "Clear <month> schedule" and "Reset all schedules" buttons (appear once a month is
  generated). Staff, weekly offs, holidays, offdays and settings are kept; a snapshot is saved first
  and can be restored from Settings > Automatic snapshots.
- The service worker now loads the NEWEST files first when online (so updates show immediately) and
  only uses its saved copy when offline. Settings shows "App version: 4" so you can confirm which
  version is running.
