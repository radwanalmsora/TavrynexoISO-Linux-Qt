# Tavrynexo ISO for Linux

A native Linux (Qt 6 / C++20) tool to create, edit and extract ISO images, with BIOS + UEFI bootable image support.
Interface languages: English, العربية (right-to-left), Français, Español, 简体中文.

## Features
- Create, open, edit and save **ISO 9660 + Joliet** images (long Unicode names, files > 4 GB)
- Folder tree + file list, drag & drop, add files/folders, rename, delete, new folder
- Extract selected items or the whole image (progress + cancel)
- **El Torito** boot images (BIOS and UEFI) with boot-info-table patching (isolinux / GRUB)
- Capacity bar for CD / DVD / DVD-DL / Blu-ray / Blu-ray-DL, MD5 / SHA-1 / SHA-256 checksums
- Reads Rock Ridge names; saves safely through a temporary file

Mounting and burning are Windows-only features and are not part of the Linux/Flatpak version.

## Build with GitHub Actions
Push this repository to GitHub. The workflow `Build Tavrynexo ISO (Linux)` runs two jobs:
1. **native** - builds with Qt 6, runs the engine round-trip tests, starts the app headless, validates the `.desktop` and AppStream files
2. **flatpak** - builds the Flatpak (KDE runtime 6.11) and uploads **TavrynexoISO-flatpak** -> `TavrynexoISO.flatpak`

Install the bundle for testing:
```
flatpak install --user TavrynexoISO.flatpak
flatpak run io.github.radwanalmsora.TavrynexoISO
```

## Build locally
```
sudo apt install cmake ninja-build g++ qt6-base-dev
cmake -S . -B build -G Ninja && cmake --build build
ctest --test-dir build
./build/tavrynexo-iso
```

## Submitting to Flathub (checklist)
1. Create the public repository `radwanalmsora/tavrynexo-iso-linux` (or change the URLs in `data/*.metainfo.xml` and the manifests) and tag a release, e.g. `v1.0.0`.
2. Run the app on a real Linux machine (Flatpak build), test every feature, and take real screenshots. Commit them under `screenshots/`
   and uncomment the `<screenshots>` block in `data/io.github.radwanalmsora.TavrynexoISO.metainfo.xml` (Flathub requires at least one).
3. Copy `packaging/flatpak/flathub-manifest.example.yml` to `io.github.radwanalmsora.TavrynexoISO.yml`, set the tag + full commit hash.
4. Build locally exactly like the Flathub docs (`flatpak run --command=flathub-build org.flatpak.Builder --install <manifest>`), then run the linter:
   `flatpak run --command=flatpak-builder-lint org.flatpak.Builder manifest <manifest>` and `... repo repo`.
5. Read the Flathub submission guide and its **generative-AI policy** before opening the pull request, and be ready to maintain the code and answer reviewers.
   Open the PR against `flathub/flathub` (branch `new-pr`) with the title `Add io.github.radwanalmsora.TavrynexoISO`.

## Layout
```
src/iso_core.*     portable ISO engine (no Qt)
src/mainwindow.*   Qt user interface
src/strings.inc    UI texts (5 languages)
data/              .desktop, AppStream metainfo, icons
packaging/flatpak/ dev manifest (used by CI) + Flathub template
tests/             engine tests
tools/             icon generators (Pillow)
```

License: MIT (see `LICENSE`).
