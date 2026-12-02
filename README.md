# Roots & Branches v1.0 — Family Interview

## Deploy free (proposed GitHub Pages workflow)
1. Extract this ZIP on your computer. Create a GitHub account if needed.
2. Create a public repository named roots-and-branches. Upload the contents of this folder to its root (index.html must be at the root). Never upload family exports, photos, or recordings.
3. In repository Settings > Pages, select Deploy from a branch, main, / (root), then Save. Wait for the published HTTPS URL. Free plan availability and UI may change.
4. Open the published URL on your own phone first. In Safari use Share > Add to Home Screen before entering answers. Test in that same installed app thereafter.
5. Send the URL to your parents only after the acceptance checks below. No account needed for interview participants. The public website contains generic questions only.

## Local preview
From this directory run `python -m http.server 8765` and open http://localhost:8765 on your computer. Direct file opening is not supported for full PWA features. Microphone and service worker require HTTPS or localhost.

## Parents' workflow
Choose Mom, Dad or Together; use core or all questions. Type or use the iPhone keyboard microphone. Attach photos/audio or record voice. Review & Send prepares a downloadable JSON file with embedded media, a data-only JSON, or a readable text transcript. Tap the generated share button or download to Files and share manually. Save private backups regularly. Each device has separate storage; choose one device for the joint interview. Private backups are not encrypted. Do not use a shared device for confidential entries. Obtain permission before AI processing. Administrator-only material must not be published to the family.

## Maintenance
questions.js contains the 25 chapters and 180 unique questions; keep IDs stable. Add chapters/questions there, preserving type, ID, core, hint and sensitive fields. Update the cache version in sw.js when deploying changes. app.js handles interface, IndexedDB, media and export. Keep the same HTTPS origin to retain local data. Export before updating. Import skips existing IDs; it is not a synchronization or conflict-resolution tool. To restore into a fresh browser, import a private backup. Phase 2 must use authenticated storage, preserve contributor and visibility fields, and retain original source exports separately. Do not put family data in a public repository.

## Acceptance checklist (physical iPhone required)
- Open in Safari and install before entering answers; verify storage after closing and reopening.
- Test Mom, Dad, Together, skip, resume, edit, chapter navigation, all text sizes and themes.
- Test keyboard dictation, microphone permission, recording, playback, Voice Memos fallback and photo attachments (including HEIC).
- Export a private and shareable test entry with private media; inspect exported JSON to verify exclusions.
- Restore backup in a fresh browser; verify text and media. Test invalid and duplicate imports.
- Test share menu, download fallback, large media, offline after initial online load, and updates without data loss.
- Do not send to parents until these checks pass.

## Known limitations
This is a first implementation, not a production-certified archive. JSON with embedded media replaces ZIP/HTML exports; files limited to 25 MB each, total browser quota varies. No cross-device sync, encrypted storage, complete revision history, automated AI follow-ups, conditional specialist packs, custom-question editor, ambient sound, or historical research yet. Optional chapters and core/all filtering are implemented. Original text snapshot is best effort and private backups retain it; preserve received exports as immutable sources. Media metadata uses captions and answer-level dates/people/places. Privacy is export filtering, not authentication. Browser storage can be evicted. No actual iPhone or hosted deployment tested. Automated browser execution was blocked by the environment; test.py is provided for local execution with Python Playwright and Chromium (adjust executable path for your machine). JavaScript syntax and question counts were checked.

## v1.1 update / migration
Keep your original v1.0 ZIP and export a PRIVATE JSON backup before upgrading. Stop the Python server, extract v1.1 separately, then run `py -m http.server 8765` in the new roots-and-branches directory. Use the same browser profile and exact URL (http://localhost:8765) to retain the existing IndexedDB database. Do not clear website data. Close all old app tabs and reopen; the service worker may require another reload. Verify answers and media before deleting anything. If using a different origin, import the JSON backup; existing IDs are skipped. The schema remains version 1, with additive revision fields. Old revisions cannot be reconstructed. ZIP is for sharing, not direct restoration; JSON remains the backup format. Demo mode uses a separate records database, but settings and resume pointers are shared. Profile photos and question packs are local settings, not included in interview backups. Keep the question pack source files separately. Question packs use {"chapters":[{"type":"individual","title":"New chapter","questions":[{"id":"NEW-001","text":"Your question?","core":false,"hint":"Optional prompt"}]}]}. IDs must be unique. Tailored mode includes core plus selected chapters. Ambient sound is a quiet synthesized chord, opt-in per session. Revision snapshots can increase storage usage, particularly with media; export regularly. Deleted entire entries are not recoverable except from earlier backups. Storage estimate is manual and approximate. Private backups are not encrypted. Hosting instructions above remain applicable; upload heritage.js and emblem.svg too. Never upload interview data. Physical iPhone tests and desktop regression are required before release to parents.

## v1.2 update and deployment
1. In v1.1 prepare a PRIVATE JSON backup and save it outside the application folder. Keep both older ZIPs.
2. Stop the server (Ctrl+C), extract v1.2 separately, open CMD in the inner folder and run `python -m http.server 8765`. Use the same browser/profile and http://localhost:8765. Never clear site data. If an update notice appears, back up before applying it.
3. Verify existing records, media and settings. Restore into a fresh browser profile if needed; imports skip existing active IDs. Private backups restore settings, packs and resume pointers; old backups cannot restore fields they never contained. Legacy demo settings may already contain shared values from v1.1.
4. GitHub Pages: create a public repository, upload only application files (never backups), Settings > Pages > Deploy from a branch > main / root. Open the HTTPS link. Hosting terms may change.
5. On iPhone open in Safari, Share > Add to Home Screen, then use that icon consistently. Install before entering answers. Test both phones with fictional data.

### Physical acceptance checklist
- Repeat all 35 v1.0 and 34 v1.1 checks; verify guide links, welcome reopen, demo settings isolation, backup JSON and ZIP round trips, bin restore and deletion, private export filtering, update notification, storage estimate, dictation, microphone, photo picker, Voice Memos fallback, sharing and offline reopening.
- Verify data after closing and restarting the phone. Export backups to Files and copy elsewhere. Do not assume iOS retains local data indefinitely.
- ZIP import supports the uncompressed ZIP format produced by this app, not arbitrary compressed ZIP archives. Private ZIP embeds media in backup.json. Shared ZIP uses separate media files. Private backups are not encrypted. Deleted media may remain in revisions or older backups. Settings restoration is not atomic with IndexedDB writes. Backup reminders cannot verify that a downloaded file was actually saved.
