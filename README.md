# App Versions

A small public file that the desktop programs of John Winsome Munar read
to check for a newer version.

By John Winsome Munar, Master Mariner. [captainmunar.com](https://captainmunar.com) · [GitHub](https://github.com/Trozovka)

Carmen PDF, Carmen Resizer and Carmen Sticky Notes read `versions.json`
from this repository when they check for updates. The file is public, so
a program reads it without signing in. No program carries a GitHub token.

Keywords: update check, version file, versions.json, desktop program
update, Carmen PDF, Carmen Resizer, Carmen Sticky Notes, Windows, Linux.

## Updating a version

When a new version of a program is released:

1. Raise `APP_VERSION` in that program's `app/version.py`.
2. Change the matching entry in `versions.json` (`version` and, if it
   changed, `url`).
3. Commit and push both.

This is done by hand with each release. Nothing does it automatically.

## Format

```json
{
  "<key>": {
    "version": "<X.Y.Z>",
    "url": "<the page where a user downloads the new version>"
  }
}
```

Each program has its own key. The keys ending in `-linux` are for the
Linux builds. Some keys are from earlier versions of the programs.
Installed copies of those versions still read them, so they stay in the
file and get the same version number as the new key.

The file holds a version number and a public download link for each
program. There is no source code here and no secret.
