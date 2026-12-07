# walpp

**Generate a color scheme from your wallpaper and apply it across your desktop, as a single native executable.**

`walpp` is a C++20 / Qt 6 port of most of [pywal](https://github.com/dylanaraps/pywal). Point it at an image and it extracts a 16-color palette, recolors your open terminals, exports the palette to config files for your other tools, and sets the wallpaper.

> **Status:** early (`v0.1.0`), developed and tested on Linux only. See [Current limitations](#current-limitations).

## Why walpp?

pywal is a Python package. On a rolling-release distro such as Arch, every major Python upgrade means reinstalling it and rebuilding virtual environments. `walpp` removes that chore: build it once and you have one binary with no Python runtime and no `venv`.

The trade-off is that every pywal backend has to be reimplemented from scratch, so `walpp` supports fewer backends than pywal (see [Backends](#backends)).

## What it does

Given an image (or a directory of images), `walpp`:

1. **Extracts a palette** using the selected [backend](#backends).
2. **Sets the wallpaper** with whichever setter fits your desktop or window manager (skip with `-n`).
3. **Recolors open terminals** by writing escape sequences to every open pseudo-terminal (skip with `-s`).
4. **Exports the palette** by rendering [templates](#templates) into files for other tools (Xresources, kitty, Konsole, rofi, waybar, sway, Vim, CSS/SCSS, JSON, and more).
5. **Reloads running programs** such as xrdb, i3, bspwm, kitty, polybar, sway and GTK (skip with `-e`).

## Backends

| Backend    | How it works                                                                             |
|------------|------------------------------------------------------------------------------------------|
| `wal`      | Quantizes the image with ImageMagick (`Magick++`) and adjusts the result, as pywal's `wal` backend does. Default. |
| `haishoku` | A C++ port of the [haishoku](https://github.com/LanceGin/haishoku) dominant-color algorithm. |

List them with `walpp --backend`. Other pywal backends (`colorthief`, `colorz`, `schemer2`, ...) are not implemented yet.

## Building

### Requirements

| Dependency   | Version  | Notes                                           |
|--------------|----------|-------------------------------------------------|
| C++ compiler | C++20    | GCC or Clang                                    |
| CMake        | ≥ 3.19   |                                                 |
| Qt           | ≥ 6.5    | `Core` and `Gui` modules                        |
| ImageMagick  | 7.x      | Needs the `Magick++` development files and `pkg-config` |
| Ninja        | any      | Optional; the commands below use it             |

On Arch Linux: `sudo pacman -S cmake ninja qt6-base imagemagick`.

### Compile

```bash
git clone https://github.com/japodhidev/walpp.git
cd walpp

cmake -DCMAKE_BUILD_TYPE=Release -G Ninja -S . -B ./build
cmake --build ./build --target walpp
```

Add `-j <cores>` to the build command to parallelize it. If Ninja is not on your `PATH`, pass `-DCMAKE_MAKE_PROGRAM=/path/to/ninja`.

### Install (optional)

```bash
sudo cmake --install ./build
```

## Usage

```bash
# Generate a scheme from one image and apply it
walpp -i ~/Pictures/wallpaper.jpg

# Pick from a directory (shuffled by default); walk it in order or recurse into subfolders
walpp -i ~/Pictures/wallpapers --iterative --recursive

# Light scheme, haishoku backend
walpp -i ~/Pictures/wallpaper.jpg -l --backend haishoku

# Generate colors only; don't touch the wallpaper or open terminals
walpp -i ~/Pictures/wallpaper.jpg -n -s

# Re-use the last wallpaper, or print the current palette
walpp -w
walpp --preview
```

Running `walpp` with no arguments prints the help text. At least one of `-i`, `-w`, `--backend` or `--theme` is required, otherwise it exits with an error.

### Options

The flags mirror pywal's.

| Option | Description |
|--------|-------------|
| `-i, --directory <path>` | Image or directory of images to use. |
| `--backend <name>` | Color backend. Run `walpp --backend` to list them. |
| `--theme` | List built-in and user themes. |
| `-l` | Generate a light color scheme. |
| `--saturate <value>` | Set color saturation. |
| `-b, --background <color>` | Custom background color. |
| `-a, --alpha <value>` | Terminal background transparency (URxvt only). |
| `--iterative` | With a directory input, go through images in order instead of shuffling. |
| `--recursive` | With a directory input, search subdirectories too. |
| `-w` | Re-use the last wallpaper for color generation. |
| `-n` | Skip setting the wallpaper. |
| `-s` | Skip recoloring open terminals. |
| `-t` | Skip changing colors in the tty. |
| `-e` | Skip reloading gtk/xrdb/i3/sway/polybar. |
| `--vte` | Fix text artifacts in VTE terminals. |
| `-o, --externalScript <cmd>` | Run an external command after generation. |
| `-p, --saveTheme <name>` | Save the generated scheme to `$XDG_CONFIG_HOME/walpp/colorschemes`. |
| `--preview` | Print the current palette. |
| `-c` | Delete all cached color schemes. |
| `--ct <dir>` | Copy export templates from `<dir>` into the user template directory. |
| `--cs <dir>` | Copy color schemes from `<dir>` into the user config directory. |
| `-q` | Quiet mode. |
| `-v` | Print the walpp version. |
| `-h, --help` | Show help. |

## Templates

Each file in [`templates/`](templates) is a template that is filled in with the generated palette and written to the cache directory. The bundled set covers:

- **Terminals:** Xresources, kitty, Konsole, PuTTY, tty
- **Launchers and bars:** rofi (dark and light), waybar, wal-dmenu, wal-dwm, wal-st, wal-tabbed
- **Window managers and editors:** sway, Vim
- **Data and web formats:** JSON, YAML, CSS, SCSS, shell, Haskell, SpeedCrunch, oomox

Put your own templates in `$XDG_CONFIG_HOME/walpp/templates` and they are rendered alongside the bundled ones.

The repo also ships pywal's collection of ready-made color schemes in [`colorschemes/`](colorschemes) (218 dark, 38 light).

## Files and directories

| Path | Purpose |
|------|---------|
| `$XDG_CACHE_HOME/walpp` (default `~/.cache/walpp`) | Generated palettes, exported files and the last-used wallpaper. Override with `WALPP_CACHE_DIR`. |
| `$XDG_CONFIG_HOME/walpp` (default `~/.config/walpp`) | User templates and saved color schemes. |

## Wallpaper and reload support

| Area | Supported |
|------|-----------|
| Desktop environments | GNOME, Cinnamon, MATE, KDE Plasma |
| Window managers | sway, awesome |
| Generic X11 setters | `feh`, `xwallpaper`, `hsetroot`, `nitrogen`, `bgs`, `habak`, ImageMagick `display` (first one found is used) |
| Live reload | xrdb, i3, bspwm, kitty, polybar, sway, GTK |

## Current limitations

- **Linux only.** Windows and macOS builds are on the roadmap but untested. The macOS wallpaper setter is a stub, and the Xfce one is not implemented yet.
- **Two backends** (`wal`, `haishoku`) versus pywal's larger set.
- **`--theme <name>`** currently lists available themes. Applying a named theme is not wired up yet.
- **`-q`** (quiet mode) is not fully implemented yet.
- **Colors are not identical to pywal's.** The `wal` backend is a close but imperfect match, with a measured color delta of about 3.5 in earlier testing.

## Roadmap

- [ ] Port more of pywal's backends
- [ ] Apply named themes via `--theme`
- [ ] Wallpaper setters for Xfce and macOS
- [ ] Narrow the color gap with pywal's `wal` backend
- [ ] Test on Windows and macOS, and publish prebuilt executables

## Acknowledgements

`walpp` is a port of [pywal](https://github.com/dylanaraps/pywal) by Dylan Araps, and its `haishoku` backend follows [haishoku](https://github.com/LanceGin/haishoku) by LanceGin. The bundled color schemes and templates originate from pywal.

## License

Released under the [MIT License](LICENSE.md).