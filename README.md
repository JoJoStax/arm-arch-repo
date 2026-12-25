# `arm-arch-repo`

Prebuilt **`aarch64`** pacman repository (`[arm-arch]`) for [ARM-Arch](https://github.com/JoJoStax/ARM-Arch).

## Usage

Add this to `/etc/pacman.conf`:

```ini
[arm-arch]
SigLevel = Optional TrustAll
Server = https://jojostax.github.io/arm-arch-repo/$arch
```

Then sync:

```bash
sudo pacman -Sy
```

> Packages are built using [`ARM-Arch/pkgbuilds/build-repo.sh`](https://github.com/JoJoStax/ARM-Arch/tree/main/pkgbuilds). Symlinks (`arm-arch.db`, `arm-arch.files`) are materialized as regular files for GitHub Pages compatibility.
