# Block Rush

An ad-free block puzzle game for Android 7 and newer.

[Download the latest APK](https://github.com/ItsElectriix/block-rush/raw/main/BlockRush.apk)

The app reads `version.json` to find out whether an update is needed.

- `game`: number of the newest game file. The app fetches `game-N.html`, checks `game-N.sig` against its own signing key, and swaps it in. Scores are kept.
- `code`: version code of the newest `BlockRush.apk`. This only goes up when the app itself changes, and then the APK has to be installed over the old one.
