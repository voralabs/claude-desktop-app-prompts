# Prompt for Claude: build the Living Folder app

Paste everything inside the box into a new chat in Claude Desktop.

```text
Build me an artifact that I'll install as a desktop app with "Install as app" in Claude Desktop. Call it Living Folder.

WHAT IT DOES
I point it at one folder on my computer that holds a project (a renovation, a trip, a job search, a deal). It reads the documents in it and keeps a one-page brief of where things stand. When files are added or changed, it updates the brief. When a newer file disagrees with an older one and nothing in the files explains the change, it flags it and shows me both quotes side by side.

BEFORE YOU WRITE CODE
Tell me in a few lines which desktop-app abilities you'll use for: reading files in a folder I choose, showing a notification, a menu bar item, and calling Claude from inside the app. If any of these isn't available to an artifact, say so and propose the closest real alternative. Don't fake it with sample data.

HARD RULES
1. Read-only on my files. The only file it may write is _living-brief.md in the chosen folder. It never deletes, moves or renames anything.
2. Watching for changes must not use Claude. Compare file names, sizes and modified times every 60 seconds. Claude runs only when I click a button ("Read N files" the first time, "Update brief" after), never from a timer or loop, because every Claude call counts against my plan.
3. Claude reads each file once. Later updates send only new or changed files.
4. Skip hidden files, _living-brief.md and files over 2 MB. Read .md .txt .csv .json .html .eml directly. For PDF and Word files on a Mac, extract the text with built-in macOS tools if the app can run them; otherwise list the file as "not read" with the reason. Never skip a file silently.
5. Ask for permissions when I click "Choose folder", not on load. If there's no native folder picker, a simple in-app folder browser starting at my home folder is fine.
6. Don't special-case any file names, topics or values. I'll test it on a folder you haven't seen.

HOW IT THINKS (the important part)
Don't re-read the whole folder on each update. Keep a fact ledger.
- For each new file, one Claude call returns JSON: the facts the file states that matter to the project (money, dates, who pays or does what, decisions, chosen materials or options, people and roles). Each fact has a short subject ("countertop material"), a value, and the exact quote it came from. Send the current ledger (subjects and values) with the file so Claude reuses existing subjects instead of inventing near-duplicates.
- When a fact's subject is already in the ledger with a different value, Claude must say which of three cases it is:
  a) Announced change: the new file itself shows the change was agreed or explains it (a change order, "we moved the start to...", "switching to...", a signed revision, a price that adds a listed change). Update the fact, keep the old value in its history, no flag.
  b) Contradiction: the new file just states a different value with no sign that anyone agreed to change it. Keep both values with their files and quotes, and raise a flag.
  c) Not the same thing: two vendors' quotes, an estimate vs. the actual price, two different warranties. Keep both as separate facts, no flag.
- After the batch, one more Claude call writes the brief from the ledger only.

THE BRIEF
At most 400 words, plain language, with these headings: Where it stands, Money, Dates, People, Needs a look, Recently changed. Each fact cites its file name in brackets. Disputed facts appear only under Needs a look, never stated as settled. Save it to _living-brief.md and put the ledger as JSON in an HTML comment at the end of that file, so reopening the app rebuilds everything without re-reading the folder.

UI
- Header: app name, folder path, a status pill ("Up to date", "3 files changed", "Reading 2 of 5", "Writing brief"), and "Choose folder" and "Update brief" buttons.
- Main area: the brief. Side column: "Needs a look" cards. Each card shows the subject, the older value with its file name and quote, the newer value with its file name and quote, and three buttons: "Newer is right", "Older is right", "Not a conflict". My choice updates the ledger and the saved brief file without re-reading anything.
- "Ask the folder": I type a question and Claude answers from the ledger and brief only, citing files, and says "not in the folder" when it isn't there.
- "Files read": every file, plus skipped ones with the reason, and a running count of Claude requests used on this folder.
- A notification when changes are detected ("4 files changed in Kitchen Reno") and after an update that raised new flags. A menu bar item that shows the number of changed files and has an "Update brief" item.
- Remember the last folder between launches.
- If it's opened in the browser instead of as an installed app, show one line saying it has to be installed, plus an install button if the runtime offers one.
- Light and dark mode. Works in a narrow window.

WHEN YOU'RE DONE
Give me the artifact, then five short lines on how to install it, grant its permissions, and run the first read.
```
