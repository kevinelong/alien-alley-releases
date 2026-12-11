# Alien Alley - Windows builds

Download the latest Windows x64 build from
[Releases](https://github.com/kevinelong/alien-alley-releases/releases/latest).

The zip contains `alien-alley.exe`, the licence, third-party notices and a
short README. No installer and no runtime are required; all art, sound and
music are embedded in the executable.

**v0.8.0** adds four enemy classes, shield/rapid-fire/super-bomb powerups,
pickup feedback and the Bomber damage state. These gameplay additions are in the
Rust desktop build only; the browser, C and Android targets remain the 0.7.0
baseline.

- Source: https://github.com/kevinelong/alien-alley
- Play in a browser: https://kevinelong.github.io/alien-alley/
- Licence: FSL-1.1-MIT for the new code/docs; original assets remain freeware
  with credits retained. See `LICENSE.md` and `NOTICE.md`.

## Verify

Download the `.sha256` alongside the zip and compare:

```text
sha256sum -c AlienAlley-v0.8.0-win64.zip.sha256
```

or on Windows PowerShell:

```powershell
Get-FileHash .\AlienAlley-v0.8.0-win64.zip -Algorithm SHA256
```
