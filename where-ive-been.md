# Prompt for Claude: build the Where I've Been app

Paste everything inside the box into a new chat in Claude Desktop. Mac-first; the folder route also works on Windows.

```text
Build me an artifact that I'll install as a desktop app with "Install as app" in Claude Desktop. Call it Where I've Been.

WHAT IT DOES
It reads the location and date of every photo and video I've taken, works out where I was on each day, and shows my life as a timeline of places: every city and country with my first and last visit, days spent in each place per year, my trips ranked by length, where "home" was in each period, and the stretches with no photos. Everything is computed on my computer. No photo, coordinate or place name leaves it unless I click the one "Ask" button described below.

The point is what a map can't show. Apple Photos and Google Photos give me pins on a map. I want the dated list, the counts and the year-by-year picture.

BEFORE YOU WRITE CODE
Tell me in a few lines which desktop-app abilities you'll use for: running local programs (sqlite3, mdfind, mdls, curl, unzip), reading and writing files, and calling Claude from inside the app. If any isn't available to an artifact, say so and propose the closest real alternative. Don't fake anything with sample data.

HARD RULES
1. Read-only on my photos and my Photos library. Never write inside them, never move or delete anything. The app writes only to its own folder, ~/.where-ive-been/ (its cache, settings, the place-name data) and, when I ask, a PNG to my Desktop.
2. No Claude calls except the "Ask" button, which runs only when I click it. No Claude call on load, on a timer or in a loop.
3. No online map tiles and no geocoding web service. Place names come from a file stored on my computer (see PLACE NAMES).
4. Ask for permissions when I click a button, not on load.
5. Never skip silently. Count and show photos with no location, photos with an unreadable date, files it couldn't read, and why.
6. Don't special-case any place, country or date. Test nothing on made-up data and ship no sample data.

READING MY PHOTOS (two routes, the first one is the default)
Route A, "Read my Apple Photos library" (Mac):
- The database is ~/Pictures/Photos Library.photoslibrary/database/Photos.sqlite. It is usually locked, so first copy Photos.sqlite plus its -wal and -shm files (if present) into ~/.where-ive-been/tmp/ with cp, then query the copy with the built-in /usr/bin/sqlite3 and delete the copy afterwards.
- Don't guess column names. Run PRAGMA table_info on the asset table first (ZASSET on recent macOS; ZGENERICASSET on older libraries) and adapt. Expected: ZUUID, ZDATECREATED (seconds since 2001-01-01 UTC), ZLATITUDE, ZLONGITUDE, ZTRASHEDSTATE, ZKIND. A latitude or longitude of -180 means no location. Skip trashed items and 0,0.
- If a time-zone offset column exists for assets (for example in ZADDITIONALASSETATTRIBUTES, joined on ZASSET.ZADDITIONALATTRIBUTES), use it to get the local date. Otherwise shift UTC by round(longitude / 15) hours and say in the app that dates near midnight may be off by one.
- If the schema shows which items come from a shared album or someone else's shared library, exclude them and say how many. If it doesn't, list that as a known limit.
- Write the query output to a CSV file in ~/.where-ive-been/tmp/ and read that file, rather than reading a huge stdout.
- This route works even when originals live only in iCloud, because the database has every photo's location.
- If cp fails with "Operation not permitted", show one plain message: macOS is blocking access to the Photos library; either give Claude Full Disk Access in System Settings > Privacy & Security > Full Disk Access and reopen the app, or use Route B. Don't try any other way around the block.

Route B, "Choose a folder" (exported photos, any camera, Mac or Windows):
- I pick a folder (if there's no native picker, an in-app folder browser starting at my home folder). Walk it recursively, skipping hidden files.
- On a Mac, first ask Spotlight: mdfind -onlyin <folder> "kMDItemLatitude == *", then mdls -raw for kMDItemLatitude, kMDItemLongitude and kMDItemContentCreationDate in batches of 200 files.
- For files Spotlight didn't return, and on Windows, parse EXIF in the page with exifr (load exifr@7.1.3 from cdn.jsdelivr.net, the full build so HEIC works). Use DateTimeOriginal as the local date. Skip videos and files over 50 MB in this path and count them.
- Google Takeout: if a photo has a matching .json sidecar, read photoTakenTime.timestamp and geoData.latitude / geoData.longitude from it (geoDataExif if geoData is 0,0).
- Cache results by path + size + modified time so a rescan only reads new files.

PLACE NAMES (offline)
- On first run, after I click "Download place names (about 10 MB, once)", fetch these with curl into ~/.where-ive-been/geonames/ and unzip: https://download.geonames.org/export/dump/cities1000.zip, countryInfo.txt and admin1CodesASCII.txt from the same folder. Show the GeoNames CC BY 4.0 credit in the app's footer. If the download fails, say so and stop; don't use an online geocoder instead.
- Ignore feature codes PPLX, PPLH, PPLQ and PPLW. Build a 1-degree grid index in memory and assign each photo to the nearest place within 25 km; beyond that, label it "near <nearest town>, <region>". Country is the nearest place's country.
- Let me merge places ("Brooklyn" into "New York") and rename them. Save my merges in ~/.where-ive-been/settings.json and apply them everywhere.

HOW IT COUNTS (put these definitions in a "How this is counted" note in the app)
- A photo-day = a local date with at least one photo. A place gets a day if I took a photo there that day. A day with photos in two places counts for both.
- Home for each year = the place with the most photo-days that year. Show "Homes" as periods: "2012 to 2016 Boston, 2016 to now New York". Let me override home for any year.
- A trip = consecutive photo-days away from that year's home. Allow up to 3 days with no photos inside a trip when the days on both sides are away. A trip ends at the next home photo. Trip length = last away day minus first away day plus 1. Show both photo-days and estimated days.
- Gaps = stretches of 30+ days with no photos at all. Show them; never guess where I was.
- Photos are not proof of where I slept. Say that once, in the counting note.

WHAT IT SHOWS
1. Headline: countries, cities, days away from home (all time and this year), longest trip, and the date range covered.
2. Life strip (the main visual): one row per year, one small cell per day, colored by country, home in neutral gray, no-photo days blank. Hover a cell for the date and place. Legend for the top 8 countries, the rest grouped.
3. Places table: place, region, country, first visit, last visit, photo-days, trips, photos. Sortable and searchable. Default sort: first visit, newest first.
4. Trips: longest first, with dates, places in order and days.
5. Countries by year: a table of days per country per year.
6. Dot map: an SVG world outline with no tiles, one dot per place sized by photo-days. If drawing a coastline needs data, use a small Natural Earth 110m file from a CDN, or skip the outline and draw only the dots on a plain equirectangular grid.
7. "Ask about my places": a text box. On click, send Claude only the aggregated places table, trips and homes (never coordinates or photos), and answer from that only, saying "not in your photos" when it isn't there. Show above the box exactly what will be sent.
8. "Save share card": a 1200 x 675 PNG with the headline numbers and the life strip, no exact addresses, saved to my Desktop.

UI
- Header: app name, the source (Photos library or folder path), the date of the last scan, a status pill ("Reading 12,400 of 31,000", "Naming places", "Up to date"), and buttons: Read my Apple Photos library, Choose a folder, Rescan.
- A "Coverage" line: N photos read, N with location (X%), N skipped and why.
- Remember the source and results between launches; reopening shows the last result instantly from the cache.
- Must handle 50,000 photos without freezing: process in chunks and update the progress pill.
- If it's opened in the browser instead of as an installed app, show one line saying it has to be installed, plus an install button if the runtime offers one.
- Draw an app icon. Light and dark mode. Works in a narrow window.

WHEN YOU'RE DONE
Give me the artifact, then five short lines on how to install it, grant full access, and run the first read with Route A.
```
