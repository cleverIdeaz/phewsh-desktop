# Phewsh Ion — Desktop

This repository is the **download home** for the Phewsh Ion desktop app. It holds
release artifacts and the auto-update manifest (`latest.json`). The application
source lives in the Phewsh monorepo and is not mirrored here.

**Get the app: [phewsh.com/desktop](https://phewsh.com/desktop)**
· Or grab a build directly from [Releases](https://github.com/cleverIdeaz/phewsh-desktop/releases/latest).

---

## What Ion Desktop is

Phewsh is a continuity layer for AI-assisted work — it keeps a project's intent,
current work, and record coherent as you move between Claude Code, Codex, Cursor,
and whatever you pick next. One question drives it:

> **Will the next AI know what the last one learned?**

Ion Desktop is the same Ion workspace you can use in a browser, bundled in a
native host that can do the two things a web page cannot: start and stop the
local `phewsh serve` worker, and reach your machine's own agents.

## Alpha status — read this before installing

This is an early alpha, and the builds here are **not signed or notarized by
Apple, and not signed on Windows.** Your OS will warn you, and it is right to:
the warning means "the vendor has not paid to have this verified," not "this is
safe." Install it only if you're comfortable with that trade-off. The
[install page](https://phewsh.com/desktop) has per-platform instructions.

Updates are a different matter. Once installed, the app checks for updates on
launch and **verifies every update against a minisign public key baked into the
app** before installing it. An update that isn't signed by the Phewsh release key
is rejected.

## Platforms

| Platform | Artifact |
|---|---|
| macOS (Apple Silicon + Intel) | `.dmg` (universal) |
| Windows x64 | `.exe` installer |
| Linux x64 | `.AppImage`, `.deb` |

## Reporting problems

Open an [issue](https://github.com/cleverIdeaz/phewsh-desktop/issues). Include
your OS and version, the app version, and what you expected to happen.

## License

The desktop app is distributed as a binary under the terms described at
[phewsh.com/terms](https://phewsh.com/terms). The open-source Phewsh CLI is MIT
licensed at [cleverIdeaz/phewsh-cli](https://github.com/cleverIdeaz/phewsh-cli).
