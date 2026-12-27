# Block Rush

An ad-free block puzzle game for Android 7 and newer.

[Download the latest APK](https://github.com/ItsElectriix/block-rush/raw/main/BlockRush.apk)

The app reads `version.json` to find out whether an update is needed.

- `game`: number of the newest game file. The app fetches `game-N.html`, checks `game-N.sig` against its own signing key, and swaps it in. Scores are kept.
- `loud`: the last game number that gets an "Update needed" message. A higher `game` than this is a quiet fix, which downloads in the background.
- `code`: version code of the newest `BlockRush.apk`. This only goes up when the app itself changes, and then the APK has to be installed over the old one.

Changing `release.json` makes a new entry on the Releases tab. Small updates and quiet fixes leave it alone. Versions up to 1.7 Alpha were tests, and 1.0 came after them.
