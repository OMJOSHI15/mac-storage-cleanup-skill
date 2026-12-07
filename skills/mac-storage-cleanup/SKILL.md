---
name: mac-storage-cleanup
description: Diagnose low disk space or failed installs/updates on any Mac using computer use: measure Storage, find the biggest items, clean safely, and offer external-drive options.
---

# Mac storage cleanup

Use when a person says their Mac is full, an app or macOS update will not install, or they ask for a cleanup. Works for any Mac and any user through computer use (System Settings, Finder). Menu names differ slightly between macOS versions: go by what is on screen.

## Principles
- Measure first, then report, then delete. Never delete before the person has seen what and why.
- Everything the person did not name, and every document, project or photo, is theirs: ask before touching it.
- Prefer reversible actions (move to the Bin). Never empty the Bin for the person.
- Do not enter passwords, sign in to accounts, or approve system prompts for them.
- Say what you did not verify.

## 1. Get access
- Request access to System Settings and Finder (the access flow in the computer-use skill).
- Background tools may be unable to click rows in System Settings. If a tool says so, request full-screen control, and release it when done.

## 2. Measure
- System Settings > General > Storage. Scroll to the top for used and total space. Note free space.
- Open the (i) next to big categories (Applications, Documents, Developer). Documents has Large Files, Downloads and File Browser views.
- Note System Data. It cannot be browsed there. Typical contents: developer tool data (Docker images, local AI models), caches, old backups and snapshots, mail and message data.
- Check General > Software Update. A macOS update needs roughly 15-25 GB free. Running an early or old point release can also cause odd failures, for example an App Store purchase prompt that shows the app and account but no password box and no install button. Updating is the first fix to suggest, but it needs the person's go-ahead.
- Also glance at: Date & Time (set automatically), Wi-Fi, and whether the App Store is signed in. Do not sign in for them.

## 3. Report
Give a short table: category, size, what it holds, what is safe to remove. Then recommend actions in order of gain:
1. System Data and developer data: container images (Docker Desktop > Troubleshoot > Clean / Purge data, or `docker system prune -a`), unused local AI models (for Ollama: `ollama list`, then `ollama rm <model>`), `~/Library/Caches`, `node_modules` and build folders of old projects, old Xcode data.
2. Downloads: installers (.dmg, .pkg, .zip), old exports, duplicate files.
3. Large Files list and the File Browser for oversized folders.
4. Settings: turn on Empty Bin automatically; optimise storage / store in iCloud only if the person wants it.
5. Only then an external drive. Internal storage on current Macs is soldered and cannot be upgraded, so the choices are cleanup, an external SSD (USB-C, 10 Gbps; not a spinning disk for active work), or iCloud, not a new Mac for storage alone.

## 4. Delete safely (hard rules)
- Do not remove an .app as a duplicate unless you have opened the Applications folder in Finder and seen a separate copy there. The Storage app list also counts apps stored outside /Applications, so it does not prove a second copy exists.
- Move items to the Bin with cmd+Backspace in Finder. Tell the person space returns only when they empty the Bin.
- If a third-party cleaner (CleanMyMac or similar) pops up an offer to uninstall trashed apps with their leftovers, tell the person to click Ignore. It can delete settings, licences and data shared with an app that is still installed. A cleaner pop-up in front also blocks computer-use clicks until it is dismissed.
- For large removals (a container runtime, model folders, project folders): list them with sizes and get a yes for each.

## 5. Moving local AI models (Ollama) to an external drive
- Use an APFS (or exFAT) SSD.
- Quit Ollama, then: `mv ~/.ollama/models /Volumes/<Drive>/ollama-models`
- Ollama app: `launchctl setenv OLLAMA_MODELS /Volumes/<Drive>/ollama-models`, then restart the app. Terminal use: `export OLLAMA_MODELS=...` before `ollama serve`. launchctl settings are lost at reboot unless persisted.
- Check with `ollama list`. The drive must be connected or the models are not found.
- The same idea (relocate the data folder, point the tool at it) works for other tools.

## 6. Reinstalling or installing an app when a download is needed
- A built-in or sandboxed browser may not be able to save files to the Mac, and a browser extension may not be connected. If the file will not land in Downloads, ask the person to click the download in their own browser, then install from Downloads: open the .dmg and drag the app into Applications.
- Only use the vendor's official site. Tell the person the file name, source and size before downloading.

## 7. Finish
- Release full-screen control.
- Summarise in a few lines: space found, what was moved to the Bin, what the person still has to do (empty the Bin, update, reinstall), and anything unverified.

## Other systems
The same flow applies elsewhere: measure by category, report, delete reversibly, then suggest external storage. Windows: Settings > System > Storage and Storage Sense. Linux: `du -h --max-depth=1` and the package cache. Use the platform's own recycle bin and the same safety rules.
