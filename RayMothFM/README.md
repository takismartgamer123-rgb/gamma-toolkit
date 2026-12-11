# RayMothFM

RayMothFM is a fast Linux file manager built with C++20 and Raylib.

This directory contains the source imported from the Gamma Linux maintainer fork:
- Fork: https://github.com/takismartgamer123-rgb/RaymothFM
- Upstream: https://github.com/HalanoSiblee/RaymothFM
- Upstream license: MIT (see [LICENSE](LICENSE))

## Build dependencies

- C++20 compiler and GNU Make
- Raylib
- Libarchive
- Libmagic
- Libvips
- OpenSSL
- zlib
- X11 development libraries
- Optional command-line helpers: 7z, zstd, xz

## Build

From this directory:

```sh
make -C code -j"$(nproc)"
```

Run:

```sh
./code/raymothfm --help
./code/raymothfm
```

## Debian packaging

Debian packaging metadata is maintained in [debian/](debian/). The intended initial targets are Debian 12 Bookworm on i386 and amd64. Raylib must be supplied by the build environment; Bookworm package availability is not assumed.

## Integration policy

- Keep upstream MIT copyright and license notices intact.
- Keep Gamma-specific packaging separate from upstream application source.
- Do not patch application behavior without documenting the patch and retaining attribution.
- Build and runtime compatibility must be tested on both i386 and amd64 before publishing packages.
