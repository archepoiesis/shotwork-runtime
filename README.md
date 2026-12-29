# Shotwork runtime components

This repository exists for one reason: **to make the source code of the
LGPL components that Shotwork distributes available to the people who
receive them.**

Shotwork itself is a separate, closed-source application. Nothing in
this repository is part of Shotwork's own source. What is here is
third-party software that Shotwork ships or fetches, together with the
source code and build scripts those components were built from.

## Why this exists

Shotwork's installer includes `libmpv-2.dll`, the video playback
library. It is the LGPL build of mpv, and it has an LGPLv3 copy of
FFmpeg linked statically inside it.

Because that FFmpeg is linked statically rather than shipped as its own
replaceable file, anyone who distributes the resulting DLL has to make
it possible to rebuild that DLL from source. Publishing the exact source
and the exact build scripts here is how Shotwork does that.

A second, practical reason: the upstream build service keeps only its
most recent releases, about five weeks' worth. Pinning a version there
is not enough, because the file stops existing. Keeping our own copy
means a Shotwork installer can always be rebuilt from the same inputs.

## What is in the libmpv release

A release is named for the libmpv build it pins, and holds:

| File | What it is |
|---|---|
| `mpv-dev-lgpl-x86_64-<date>-git-<mpv>.7z` | The binary Shotwork ships, exactly as built upstream |
| `mpv-source-<mpv>.tar.gz` | mpv source at the commit that binary was built from |
| `ffmpeg-source-<ffmpeg>.tar.gz` | FFmpeg source at the commit linked into it |
| `mpv-winbuild-scripts-<sha>.tar.gz` | The build scripts and patches used |
| `sha256.txt` | Checksums for everything above |

Every one of those is unmodified. Shotwork patches none of them.

## Licenses

- **mpv**, as built here, is under the GNU Lesser General Public License
  version 2.1 or later. It is the `--enable-lgpl` build, which leaves
  out the parts of mpv that are not LGPL-compatible.
- **FFmpeg**, as linked into it, is under the GNU Lesser General Public
  License version 3.
- Copyright remains with the mpv and FFmpeg authors. Shotwork claims no
  ownership of either.

Full license text ships inside Shotwork, under Help > About > Licenses,
and is in the source archives above.

## Rebuilding the library

The build scripts archive is the upstream build in full. Its own README
describes the process. In outline: it fetches the pinned mpv and FFmpeg
sources, applies the patches in the archive, and builds with clang for
the target architecture. The GitHub Actions run that produced each
binary is linked from the upstream release notes, and its log records
every version used.

If you want to run Shotwork against a libmpv you built yourself, you do
not need to rebuild anything: Shotwork loads `libmpv-2.dll` dynamically
and will use one you supply. Settings > Components > libmpv > Use a File
I Already Have points it at your own copy.

## Getting the source another way

If you would rather not use GitHub, write to the address on the
Shotwork website and ask for the corresponding source of any component
listed here. We will send it.

## Separate FFmpeg release

The FFmpeg release contains the win64-lgpl binary fetched by Shotwork, the corresponding FFmpeg source, BtbN/FFmpeg-Builds scripts, and SHA-256 checksums. The release notes identify the exact versions and upstream build.

This FFmpeg build is under the GNU Lesser General Public License version 2.1 or later. Copyright remains with its authors.
