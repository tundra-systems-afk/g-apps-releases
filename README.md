# g-apps-releases

Release downloads and the update list for a few personal Android apps (G's Wire Live, G's Range, G's Jeep and G's Control Deck).

- `manifest.json` is the update list each app reads. It holds the newest version number, download address and SHA-256 for each app.
- The APK files are attached to the Releases on this repo, one release per app version.

There is no source code here. Each app checks this list when it opens (at most every 8 hours), and only installs a download that is signed with the same key as the app already on the phone.
