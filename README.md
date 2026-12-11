# Alien Alley - Windows builds

Download the latest Windows x64 build from
[Releases](https://github.com/kevinelong/alien-alley-releases/releases/latest).

The zip contains `alien-alley.exe`, the licence, third-party notices and a
short README. No installer and no runtime are required; all art, sound and
music are embedded in the executable.

**v0.10.1** adds waves and combo scoring, an every-fifth-wave boss with a health
bar, F2/F11 window controls, independent smooth planets, and the four enemy
classes plus shield/rapid/super-bomb powerups. The same expanded gameplay is now
in the single-file HTML web app; the C port and current Android APK remain the
1994 baseline.

- Source: https://github.com/kevinelong/alien-alley
- Play in a browser: https://kevinelong.github.io/alien-alley/
- Licence: FSL-1.1-MIT for the new code/docs; original assets remain freeware
  with credits retained. See `LICENSE.md` and `NOTICE.md`.

## Verify

Download the `.sha256` alongside the zip and compare:

```text
sha256sum -c AlienAlley-v0.10.1-win64.zip.sha256
```

or on Windows PowerShell:

```powershell
Get-FileHash .\AlienAlley-v0.10.1-win64.zip -Algorithm SHA256
```
