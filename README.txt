KNOWLEDGE QUEST V4

CHANGES
- Existing game layout and Save/Backup area are retained.
- Daily missions expand with a topic explanation, what to learn, and a completion target.
- Added PWA manifest, service worker, app icons and install prompt.
- Existing auto-save remains local to this browser/device.

INSTALL ON ANDROID
This folder is PWA-ready, but local index.html files cannot reliably be installed as an app. Upload the entire folder to an HTTPS static host (for example GitHub Pages or Netlify). Open the HTTPS site in Chrome on Android, then choose Install App inside the game or Chrome menu > Install app / Add to Home screen. After first successful load, the service worker caches the app shell for offline reopening.

SAVE
Progress is stored in browser localStorage. It does not sync between phone and laptop. Clearing browser site data can erase it. Use Save > Export Backup to download a JSON backup regularly.

DAILY TOPICS
Some topics have specific instructions and exercises; all other topics receive a chapter-aware guide and a short output/practice target. Completion is self-recorded, not an automatically graded exam.

Cybersecurity practice must stay on your own devices or authorized labs.
