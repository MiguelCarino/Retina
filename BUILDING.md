# Building Carino Retina

A release is the desktop app (`desktop/`, Electron 31 around this repository's `index.html`) as installers for
Linux, macOS and Windows. `.forgejo/workflows/release.yml` builds the Linux files on the Beelink and the macOS
files on the Mac when a `v*` tag is pushed to Forgejo, and attaches them to the tag's Forgejo release. The
Windows installer is still built on GitHub (`.github/workflows/desktop-build.yml`) once the tag is published
there. The website itself has no build step.

## Release files

| Platform | Architecture | Files | Built on | Job |
|---|---|---|---|---|
| Linux | x86-64 | `Carino-Retina-<v>-x86_64.AppImage`, `Carino-Retina-<v>-x86_64.rpm`, `Carino-Retina-<v>-amd64.deb` | Beelink (`docker`, node:22-bookworm) | `linux` |
| Linux | Arm64 | `Carino-Retina-<v>-arm64.AppImage`, `Carino-Retina-<v>-aarch64.rpm`, `Carino-Retina-<v>-arm64.deb` | Beelink (`docker`, node:22-bookworm, cross-built by electron-builder) | `linux` |
| macOS | x86-64 | `Carino-Retina-<v>-x64.dmg`, `Carino-Retina-<v>-x64.zip` | Mac (`macos`, Homebrew's node, cross-built on Apple silicon) | `macos` |
| macOS | Arm64 | `Carino-Retina-<v>-arm64.dmg`, `Carino-Retina-<v>-arm64.zip` | Mac (`macos`, Homebrew's node) | `macos` |
| Windows | x86-64 | `Carino-Retina-Setup-<v>.exe` | GitHub (published release, `windows-2025`, Node 22) | `desktop-build.yml` on GitHub |
| Windows | Arm64 | `Carino-Retina-Setup-<v>.exe` | GitHub (published release, `windows-2025`, Node 22) | `desktop-build.yml` on GitHub |

`<v>` is the `version` in `desktop/package.json` (now 1.0.0); release.yml checks the tag is the same. The Windows
installer is one file for both architectures (NSIS given `--x64 --arm64`). Each Forgejo job attaches
`SHA256SUMS-<job>.sig`: its files' hashes with the version and channel, signed with Carino's build key.

Testing builds: release.yml also builds `main` every night (09:00 UTC) when it has commits since the last
one, and whenever it's started without a tag (`git/ci run Retina release.yml`). Each is the Forgejo
pre-release `testing-<YYYYMMDD>.<run>`, `<v>` = the newest tag, then `+testing.<YYYYMMDD>.<run>`
(`1.0.0+testing.20261127.12`), given to electron-builder on its command line, never committed. The newest
five are kept. They have the Linux and macOS files only: no Windows installer, since they never go to GitHub.

## Release a version

1. Set `version` in `desktop/package.json`, and the same version in desktop-build.yml's `expect` (it spells
   out `1.0.0`). release.yml's "Verify" steps take it from the tag.
2. `git tag vX.Y.Z && git push origin vX.Y.Z` on Forgejo starts the release builds. A hyphen
   (`vX.Y.Z-rc1`) makes a pre-release. `git/ci runs Retina` shows the runs (git/ci is in carino/beelink). The
   `macos` job waits while the Mac's runner is offline; the Linux files are attached already.
3. Check the Forgejo release, then publish it: Forgejo -> Actions -> **publish** -> Run workflow (branch: main),
   release `vX.Y.Z`. GitHub gets the tag and a release with every Forgejo file. That tag push on GitHub starts
   `desktop-build.yml`, which builds the Windows installer and adds it to the same GitHub release.

Rebuilding a tag's files: `git/ci run Retina release.yml tag=vX.Y.Z`, or re-run the tag's run from its page
in Forgejo. On GitHub, desktop-build.yml can be run by hand (Run workflow): from a
`v*` tag it attaches the installer to that release, from a branch it only keeps it as a run artifact.

## Build by hand

Builds for others come from Forgejo's runners (and GitHub, for Windows) only. These commands are for testing on
your own computer. Nothing is compiled: `npm ci` downloads Electron 31.7.7 and electron-builder 24.13.3 (pinned
in `desktop/package-lock.json`). Output lands in `desktop/dist/`.

### Linux (x86-64)

Node 22 and npm (the Beelink job image is `node:22-bookworm`), and `rpmbuild` for the `.rpm`
(electron-builder brings fpm and appimagetool):

```bash
# Fedora (on an Atomic desktop, inside a toolbox)
sudo dnf install nodejs nodejs-npm rpm-build dpkg fakeroot fuse-libs librsvg2-tools
# Debian / Ubuntu (Node 22 from nodejs.org if the distribution's is older)
sudo apt install nodejs npm rpm fakeroot libfuse2 librsvg2-bin
```

```bash
cd desktop
npm ci
npx --no-install electron-builder --linux --publish never --x64 --arm64
```

Without `rpmbuild` the `.rpm` target fails while the AppImage and `.deb` still build.

### Linux (Arm64)

Built by the same command on an x86-64 machine: `--arm64` cross-builds the arm64 AppImage, `.rpm` and `.deb`.

### Windows

Built natively (not cross-built), as on GitHub's `windows-2025` runner, with Node 22:

```powershell
winget install --id OpenJS.NodeJS.22 -e
```

```bash
cd desktop
npm ci
npx --no-install electron-builder --publish never --x64 --arm64
```

With no platform flag electron-builder builds for the current one: `desktop/dist/Carino-Retina-Setup-<v>.exe`.

### macOS

Apple's command line tools and Node, with Homebrew:

```bash
xcode-select --install
brew install node
```

```bash
cd desktop
npm ci
npx --no-install electron-builder --mac --publish never --x64 --arm64
```

One Apple silicon Mac builds both the arm64 and the Intel `.dmg` and `.zip`. Without `--x64 --arm64` only the
machine's own architecture is built.

## Notes

- Signing: unsigned unless secrets are set. Forgejo (carino org): `CSC_LINK`, `CSC_KEY_PASSWORD`, `APPLE_ID`,
  `APPLE_APP_SPECIFIC_PASSWORD`, `APPLE_TEAM_ID`; GitHub: `CSC_LINK`, `CSC_KEY_PASSWORD` for Windows. Only
  non-empty values are passed on: an empty `CSC_LINK` makes electron-builder fail instead of building unsigned.
- macOS: with no signing identity, `desktop/build/adhoc-sign.js` (afterPack) signs the app ad hoc so it runs on
  Apple silicon; `desktop/build/notarize.js` (afterSign) notarizes only when the three Apple secrets are set. The
  `macos` job checks each app with `codesign --verify` and starts it for 20 s before attaching.
- The `.rpm` and `.deb` architecture names differ from the AppImage's (`x86_64`/`amd64`, `aarch64`/`arm64`):
  electron-builder's per-format spelling.
- The Mac's runner uses Homebrew's node, which release.yml does not pin; the Beelink and GitHub use Node 22.
- Only on GitHub: the Windows build and its signing secrets.
