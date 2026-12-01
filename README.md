<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/zark-logo-dark-bg.svg">
    <img src="assets/zark-logo-light-bg.svg" alt="Zark" width="240">
  </picture>
</p>

# Zark samples

Small real programs written in [Zark](https://github.com/zark-lang/zark) against common C and C++ libraries. Each folder is a project with its own `zark.toml`: `cd` into it and run `zark run` or `zark build`.

| Sample | Library | What it does |
|---|---|---|
| [notes](notes) | SQLite | command-line notes: `notes add buy milk`, `notes list`, `notes done 1` |
| [gz](gz) | zlib | compresses and expands files in the gzip format, like `gzip` |
| [ghstat](ghstat) | libcurl, `std/json` | stars, forks and the latest release of GitHub repositories |
| [lantern](lantern) | raylib (fetched and built from source) | a small game: keep the lantern lit and dodge the comets |
| [procview](procview) | Dear ImGui (fetched), SDL2, OpenGL | a process and CPU monitor reading `/proc` |

The samples need Zark 0.6.0-pre.3 or newer ([releases](https://github.com/zark-lang/zark/releases)), clang, and the development packages of the libraries. lantern and procview fetch raylib and Dear ImGui themselves at the commits in their `zark.lock`, so the first build takes a little longer.

Debian and Ubuntu:

```sh
sudo apt install clang libsqlite3-dev zlib1g-dev libcurl4-openssl-dev libsdl2-dev libgl-dev \
    libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev
```

Fedora:

```sh
sudo dnf install clang sqlite-devel zlib-ng-compat-devel libcurl-devel SDL2-devel mesa-libGL-devel \
    libX11-devel libXrandr-devel libXinerama-devel libXcursor-devel libXi-devel
```

Arch:

```sh
sudo pacman -S clang sqlite zlib curl sdl2 mesa libx11 libxrandr libxinerama libxcursor libxi
```

The samples are tested on Linux x86-64. procview reads `/proc`, so it is Linux only.

The samples are under the [MIT license](LICENSE).
