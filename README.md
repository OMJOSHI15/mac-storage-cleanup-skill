# mac-storage-cleanup

A Claude skill that diagnoses a full Mac (or a failed app/macOS install) and frees space safely, using computer use.

## What it does
- Reads System Settings > Storage and drills into Applications, Documents and Downloads.
- Explains what is in System Data (Docker, local AI models, caches).
- Recommends cleanup in order of gain, and only then an external SSD.
- Deletes reversibly (Bin only) and never empties the Bin for you.
- Covers moving Ollama models to an external drive, and App Store / update problems.

## Safety rules it enforces
- Never remove an app as a "duplicate" without confirming a second copy in /Applications.
- Never click a cleaner's "Uninstall" for apps you still use.
- Ask before touching documents, projects or anything unfamiliar.
- No passwords or sign-ins entered on your behalf.

## Install
Copy `skills/mac-storage-cleanup/` into your Claude skills folder, or upload `skills/mac-storage-cleanup/SKILL.md` as a skill where your Claude app allows it.

## Use
Ask Claude, with computer use turned on: "My Mac is almost full, find out why and clean it up" or "App Store installs fail, check my Mac".

## Requirements
- A Mac, and Claude with computer use enabled in the Claude desktop app.

## License
MIT, see [LICENSE](LICENSE).
