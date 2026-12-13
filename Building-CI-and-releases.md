# Building, CI and releases

## Make

```sh
make                        # ./nightfall (and on Windows nightfall.exe + nightfall.scr)
make CC=clang               # any C99 compiler
make VERSION=1.2.0          # the version shown by --version (CI takes it from the tag)
make install                # PREFIX=/usr/local, DESTDIR for packaging: the binary, the man page, README, LICENSE, FORMAT.md
make uninstall
make clean
```

The build is three steps: `tools/embed.c` is compiled and packs every `assets/**/*.spr` into
`build/assets_embed.c`; the engine in `src/` is compiled; everything is linked with libm. There is no configure
step and no dependency to install.

### Windows

With [MSYS2](https://www.msys2.org/) MinGW-w64 (`pacman -S make mingw-w64-x86_64-gcc`), `make` builds:

| File | |
|---|---|
| `nightfall.exe` | the terminal program (`src/term_win.c` is the console layer) |
| `build/nightfall-saver.exe` | the native screensaver: `win/scr.c` `#include`s `src/gallery.c` and links every other object, draws with GDI, one window per monitor |
| `nightfall.scr` | a copy of it with the `.scr` extension Windows expects |
| `build/scr_res.o` | the icon and the version information from `win/scr.rc` (via `windres`) |

The screensaver reads its settings from `HKCU\Software\Nightfall` and accepts the main scene options on its command
line (see [Installing and running](Installing-and-running#windows-screensaver)). Options that matter for the
screensaver have to be added in `win/scr.c` too.

## Continuous integration

`.github/workflows/ci.yml` runs on every push to `main` and on pull requests:

| Job | Does |
|---|---|
| `unix` | builds with `-std=c99 -Wall -Wextra -pedantic -Werror` with gcc and clang on Ubuntu and clang on macOS, then a smoke test: `--version`, `--biome list`, a 20 s `--snap` with a dhole and a squirrel, a `--sheet` of all creatures |
| `windows` | the same strict build with MSYS2 MinGW-w64, a smoke test of `nightfall.exe`, checks that `nightfall.scr` was built and that the archive layout works |
| `packages` | builds the `.deb`, `.rpm` and Arch packages, so a broken package definition shows up before a release |

## Releases

A release is made by pushing a tag:

```sh
git tag v1.2.0 && git push origin v1.2.0
```

`.github/workflows/release.yml` then builds:

- static Linux binaries for x86_64 and aarch64 (`.tar.gz`),
- `.deb`, `.rpm` and Arch packages from them with [nfpm](https://nfpm.goreleaser.com) (`packaging/`),
- a universal macOS binary (arm64 + x86_64),
- the Windows ZIP with `nightfall.exe` and `nightfall.scr`,
- `SHA256SUMS`,

and creates the GitHub release with notes. The archives are laid out by `packaging/stage-archive.sh`: the binary,
the README with its images in `Images/` (links rewritten), the license, `FORMAT.md` and the man page.

### Versions

| Tag | Kind | On the releases page |
|---|---|---|
| `vX.Y.0` | a full release | created as a **draft** with the notes, to review and publish by hand |
| `vX.Y.Z`, `Z` > 0 | a nightly build | published at once as a **pre-release** |

### Release notes

`.github/scripts/release-notes.sh TAG` writes the notes from the commit subjects since the previous tag (for a full
release: since the previous full release, so the nightlies in between are included). Commits are grouped by their
conventional-commit type (`feat`, `fix`, `docs`, `perf`, `refactor`, `build`, `ci` …) and, within a type, by their
scope. That is why commit subjects are one line with a type and a consistent scope:

```text
feat(roe): a painted roe deer herd that walks by far back …
fix(fox): one dark eye looking forward instead of the glowing two-pixel one, a black nose
```

## Branch sync

`.github/workflows/sync-branches.yml` merges `main` into every other branch that is behind it whenever `main`
changes. A branch that would conflict is left alone and the run fails, so you get a notification. The optional
`SYNC_TOKEN` secret (a personal access token with `contents` and `workflows` write access) is needed when `main`
changed files in `.github/workflows`, and it makes CI run on the merge commits.

## The man page

`docs/nightfall.6` is installed by `make install` and by the packages (`man nightfall`). Keep its option list in step
with `nightfall --help` and the README.
