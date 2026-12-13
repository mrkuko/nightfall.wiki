# Installing and running

## Downloads

Everything is on the [releases page](https://github.com/mrkuko/nightfall/releases) and installs offline. The Linux
builds are static, so they need nothing else on the system.

| System | File | Install |
|---|---|---|
| Debian, Ubuntu | `nightfall_*_amd64.deb` / `arm64.deb` | `sudo apt install ./nightfall_*.deb` |
| Fedora | `nightfall-*.x86_64.rpm` / `aarch64.rpm` | `sudo dnf install ./nightfall-*.rpm` |
| Arch Linux | `nightfall-*.pkg.tar.zst` | `sudo pacman -U nightfall-*.pkg.tar.zst` |
| any Linux | `nightfall-*-linux-*.tar.gz` | unpack and run `nightfall` |
| macOS | `nightfall-*-macos-universal.tar.gz` | unpack and run `nightfall` |
| Windows | `nightfall-*-windows-x86_64.zip` | unpack; run `nightfall.exe` in Windows Terminal, or install `nightfall.scr` as a [screensaver](#windows-screensaver) |

The packages also install the man page (`man nightfall`).

**Versions.** A tag `vX.Y.0` is a full release. `vX.Y.Z` with `Z` above 0 is a nightly build, marked as a
pre-release on the releases page. Nightlies come out more often and carry the newest animals and fixes.

## Building from source

You need a C99 compiler and `make`, nothing else.

```sh
git clone https://github.com/mrkuko/nightfall
cd nightfall
make
./nightfall
sudo make install          # optional: /usr/local/bin and the man page
```

`make install` honours `PREFIX` (default `/usr/local`) and `DESTDIR` (for packaging). `make uninstall` removes
it again. Any C99 compiler works: `make CC=clang`.

### Windows

Build with [MSYS2](https://www.msys2.org/) (MinGW-w64):

```sh
pacman -S make mingw-w64-x86_64-gcc
make
```

This builds `nightfall.exe` and the screensaver `nightfall.scr`. Run the exe in **Windows Terminal**; the classic
console host needs Windows 10 1809 or newer.

## Terminal requirements

- **True colour (24-bit) and Unicode.** kitty, Alacritty, WezTerm, foot, Ghostty, GNOME Terminal, Konsole, iTerm2,
  Windows Terminal and most other current terminals have both.
- **A font with the `▀` glyph** (upper half block). Practically every monospace font has it.
- **Size.** A bigger window means a bigger forest: one terminal column is one pixel wide, one row is two pixels
  tall. The scene adapts to the size and to resizing. In a very tall window (a 4K monitor with small text) the
  trees, the canopy and the moonbeams grow taller to reach past the top edge, and trunks get more branches.

## Running it

```sh
nightfall                  # the screensaver: just watch; any key quits
nightfall --play           # the playground: a HUD, spawn keys, events on keys, the debug view
nightfall --gallery        # every shape and animation in the library
```

The screensaver and the playground show the same living scene; the playground adds a HUD with every creature's
current intent and lets you interfere. A new scene is composed every 10 minutes (`--scene-time`). See
[Options and keys](Options-and-keys) for everything you can change.

## Using it as a screensaver

### tmux

```sh
# start the forest after 5 idle minutes
set -g lock-after-time 300
set -g lock-command "nightfall"
```

Any key brings you back. You can also bind it to an alias, to a `swayidle` / `xautolock` hook that opens a
fullscreen terminal, or just leave it running on a second monitor.

### Windows screensaver

`nightfall.scr` is a native Windows screensaver. It needs no terminal, no `nightfall.exe` and no runtime. The forest
is drawn fullscreen on **every monitor** as one wide scene: animals walk from screen to screen, and each monitor is
anchored at the bottom of the scene, so the ground is always at the bottom. Any key, mouse click or mouse movement
quits.

**Install.** Right-click `nightfall.scr` in Explorer and choose **Install**. It asks for admin rights, copies the file
to `System32` and opens the screensaver dialog. **Test** runs it once without installing.

**Choose it.**

1. Open *Screen Saver Settings*: **Install** opens it for you; later you find it under *Settings → Personalization →
   Lock screen → Screen saver*, or by typing "screen saver" into the Start menu.
2. Pick **nightfall** in the drop-down.
3. Set **Wait** to the idle minutes after which it starts.
4. Optional: **Preview** shows it fullscreen, **Settings…** opens the NIGHTFALL options.
5. Click **OK**.

To switch it off choose *(None)*. To remove it, delete `nightfall.scr` from `C:\Windows\System32`. A screensaver
only starts when the PC is idle, so it does not run during a video or a presentation.

**Settings** (*Settings…* in the dialog, or `nightfall.scr /c`): the pixel size (automatic, or the number of art
pixels in the main monitor's height, default 300), the foreground plants (density, spread, depth), the biome, the
spawn rates, how often a new scene is composed (minutes, default 10, `0` = never) and about how long one weather
lasts (minutes, default 6, `0` = no weather). They are stored in `HKCU\Software\Nightfall`.

**Trying options.** Windows starts a `.scr` through the shell, which drops command-line arguments. `make` therefore
also leaves `build\nightfall-saver.exe`, the same program as an exe:

```bat
build\nightfall-saver.exe /s --height 400 --grass-density 2 --spawn-rate rabbit=0
build\nightfall-saver.exe --info          :: shows the monitors and the scene size
```

Options given this way override the saved settings for that run and are not saved.

## Troubleshooting

| Problem | Fix |
|---|---|
| Wrong, washed-out or banded colours | The terminal does not do true colour. Use one of the terminals above; in tmux add `set -ga terminal-overrides ",*:Tc"`. |
| Question marks or boxes instead of pixels | The font has no `▀` glyph. Switch to a common monospace font. |
| Everything is tiny or huge | The forest is as big as the window in columns and rows. Change the font size or the window size. |
| Windows: *Windows protected your PC* | The files are not code-signed. Click **More info → Run anyway**, or right-click the downloaded ZIP → **Properties** → tick **Unblock** before unpacking. |
| Windows: odd characters in the old console | Use Windows Terminal, or Windows 10 1809 or newer. |
| It uses too much CPU | It should not: a frame takes well under a millisecond and only changed cells are written. Report it with your terminal and window size. |
