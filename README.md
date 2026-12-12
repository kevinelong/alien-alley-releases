# Alien Alley - Windows and Android builds

Download the latest Windows x64 or Android debug build from
[Releases](https://github.com/kevinelong/alien-alley-releases/releases/latest).

## Windows

`AlienAlley-v0.11.0-win64.zip` contains `alien-alley.exe`, the licence,
third-party notices and a short README. No installer or runtime is required;
all art, sound and music are embedded.

**v0.11.0** adds VEE/PINCER/ESCORT/SWARM wave formations, a two-phase boss
(three-shot phase 1, ENRAGED five-shot spread phase 2), hit-stop, spark and
flash juice, and carries forward the enemy classes, powerups, combo and smooth
planets. The same expanded gameplay is in the single-file HTML web app and the
Android debug APK. The C port remains the 1994 baseline.

## Android

`AlienAlley-v0.11.0-android-debug.apk` is a debug-signed APK carrying the same
gameplay.

- arm64-v8a + x86_64; minSdk 26, targetSdk 33; landscape/fullscreen
- versionName 0.11.0, versionCode 1; no custom launcher icon yet
- Install with `adb install -r AlienAlley-v0.11.0-android-debug.apk`, or open
  the APK on the device and allow installation from that source.

## Verify

Download the `.sha256` alongside the artifact and compare:

```text
sha256sum -c AlienAlley-v0.11.0-win64.zip.sha256
sha256sum -c AlienAlley-v0.11.0-android-debug.apk.sha256
```

or on Windows PowerShell:

```powershell
Get-FileHash .\AlienAlley-v0.11.0-win64.zip -Algorithm SHA256
Get-FileHash .\AlienAlley-v0.11.0-android-debug.apk -Algorithm SHA256
```

- Source: https://github.com/kevinelong/alien-alley
- Play in a browser: https://kevinelong.github.io/alien-alley/
- Licence: FSL-1.1-MIT for the new code/docs; original assets remain freeware
  with credits retained. See `LICENSE.md` and `NOTICE.md`.
