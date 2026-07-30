# app-packages

Central repository of **team-approved application installer executables**.

Only vetted, approved installers should be committed here so team members always
have a single trusted source for software.

> ⚠️ **Large files use Git LFS.** Installer binaries (`.exe`, `.msi`, `.dmg`,
> `.pkg`, `.zip`) are stored with [Git LFS](https://git-lfs.com/) because they
> exceed GitHub's 100 MB per-file limit. You **must** have Git LFS installed
> before cloning or pushing (see [Prerequisites](#prerequisites)).

## Structure

```
apps/
  <app-name>/            # kebab-case app name, e.g. adobe-acrobat-reader-dc
    <version>/           # exact version/build number
      x86/               # 32-bit installer (omit if not applicable)
      x64/               # 64-bit installer (omit if not applicable)
      README.md          # metadata: source, checksums, approval, notes
```

Notes on the layout:

- **App folder** — one per product, lowercase kebab-case.
- **Version folder** — the exact build/version string so multiple versions can
  coexist.
- **Architecture folder** — `x86` (32-bit) and/or `x64` (64-bit). If an app has
  a single universal installer, place it directly in the version folder and skip
  the arch folders.
- **README.md** — per-version metadata (vendor URL, SHA-256 checksum, approval
  date/approver, silent-install switches, etc.).

## Current packages

| App | Version | Architectures |
| --- | --- | --- |
| Adobe Acrobat Reader DC | 2600121662 | x86, x64 |

## Adding a new installer

1. Create folders: `apps/<app-name>/<version>/<arch>/`.
2. Copy the approved installer into the correct arch folder.
3. Add a `README.md` in the version folder (copy an existing one as a template).
4. Record the SHA-256 checksum:
   ```sh
   shasum -a 256 apps/<app-name>/<version>/<arch>/<installer>
   ```
5. Update the **Current packages** table above.
6. Commit and push (Git LFS handles the binary automatically).

## Prerequisites

Install and initialize Git LFS **once per machine** before working with this repo:

```sh
brew install git-lfs   # macOS (or see https://git-lfs.com for other OSes)
git lfs install
```

Cloning:

```sh
git clone https://github.com/VPPATEL-SPS/app-packages.git
# LFS binaries download automatically; to fetch on demand instead:
# GIT_LFS_SKIP_SMUDGE=1 git clone ...
```

### LFS storage note

GitHub's free tier includes limited Git LFS storage and bandwidth. Large
installers can consume this quickly — confirm your team/org has adequate LFS
quota (or a data pack) before committing many large binaries.