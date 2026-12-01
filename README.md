<p align="center">
  <img src="docs/images/openfyde-cover.jpg" alt="openFyde" width="100%">
</p>

<br>

# openFyde Releases

**Prebuilt openFyde images for every supported board, in one place.**

[![Latest release](https://img.shields.io/github/v/release/openFyde/releases?label=latest%20release)](https://github.com/openFyde/releases/releases/latest)
[![Website](https://img.shields.io/badge/website-openfyde.io-e40046.svg)](https://openfyde.io)

openFyde is the open-source version of FydeOS, based on Chromium OS. This
repository holds no source code: it exists to publish the prebuilt system
images, so that you can try openFyde without building it yourself.

<br>

## Where to find an image

Starting with **r150**, the images for all boards are published together on
this repository's [Releases](https://github.com/openFyde/releases/releases)
page, one release per openFyde version.

| Version | Where the images are |
|---------|----------------------|
| r150 and later | [Releases](https://github.com/openFyde/releases/releases) page of this repository |
| r144 and earlier | Releases page of each board's overlay repository, linked in the table below |

Older images stay where they are. They have not been moved or copied here.

<br>

## Supported boards

Each release carries one image per board, named `<board>-<version>`, for
example `rpi5-openfyde-r150.bin.xz`. Find your device, then download the
files that start with its board name.

| Device | Board | Image type | r144 and earlier |
|--------|-------|------------|------------------|
| x86_64 PC with Intel Iris Xe graphics | `amd64-openfyde_iris` | `.bin.7z.001` + `.002` | [r114 – r144](https://github.com/openFyde/overlay-amd64-openfyde_iris/releases) |
| x86_64 PC with Intel Slim graphics | `amd64-openfyde_slim` | `.bin.7z.001` + `.002` | [r132 – r144](https://github.com/openFyde/overlay-amd64-openfyde_slim/releases) |
| x86_64 PC with AMD graphics | `amd64-openfyde_apu` | `.bin.7z.001` + `.002` | [r96 – r144](https://github.com/openFyde/overlay-amd64-openfyde_apu/releases) |
| VMware, x86_64 | `amd64-openfyde_vmware` | `.ova` | [r102 – r144](https://github.com/openFyde/overlay-amd64-openfyde_vmware/releases) |
| VMware, arm64 | `arm64-openfyde_vmware` | `.zip` | [r138 – r144](https://github.com/openFyde/overlay-arm64-openfyde_vmware/releases) |
| XpressReal T3 | `xpressreal-openfyde` | `.bin.xz` | [r132 – r144](https://github.com/openFyde/overlay-xpressreal-openfyde/releases) |
| Raspberry Pi 5 | `rpi5-openfyde` | `.bin.xz` | [r114 – r144](https://github.com/openFyde/overlay-rpi5-openfyde/releases) |
| Raspberry Pi 4B | `rpi4-openfyde` | `.bin.xz` | [r96 – r144](https://github.com/openFyde/overlay-rpi4-openfyde/releases) |
| Fydetab Duo | `fydetab_duo-openfyde` | `.img.xz` | [r102 – r144](https://github.com/openFyde/overlay-fydetab_duo-openfyde/releases) |
| Rock 5B / 5B Plus / 5T | `rock5b-openfyde` | `.run` | [r96 – r144](https://github.com/openFyde/overlay-rock5b-openfyde/releases) |
| Orange Pi 5 / 5B / 5 Plus | `orangepi5-openfyde` | `.run` | [r102 – r144](https://github.com/openFyde/overlay-orangepi5-openfyde/releases) |
| Khadas Edge2 | `edge2-openfyde` | `.bin.xz` | [r108 – r144](https://github.com/openFyde/overlay-edge2-openfyde/releases) |

These boards have older images only, in their overlay repositories:
[`amd64-openfyde`](https://github.com/openFyde/overlay-amd64-openfyde/releases) (up to r132),
[`rockpi4b-openfyde`](https://github.com/openFyde/overlay-rockpi4b-openfyde/releases) (r96),
[`rock4cp-openfyde`](https://github.com/openFyde/overlay-rock4cp-openfyde/releases) (r96),
[`firefly_rk3588spc-openfyde`](https://github.com/openFyde/overlay-firefly_rk3588spc-openfyde/releases) (up to r102) and
[`firefly_itx3588j-openfyde`](https://github.com/openFyde/overlay-firefly_itx3588j-openfyde/releases) (up to r102).

<br>

## Using an image

How you install depends on the image type. The overlay repository of each
board has the board-specific details.

- **`.bin.xz`**: decompress it, then write the `.bin` file to a USB drive or
  SD card.
- **`.bin.7z.001` + `.002`**: one image split into two parts. Download both
  into the same folder, extract the `.001` file with 7-Zip, then write the
  `.bin` file to a USB drive.
- **`.img.xz`** (Fydetab Duo): decompress it, then flash it with
  [upgrade_tool](https://github.com/openFyde/rk3588-image-maker/tree/main/Linux_Upgrade_Tool).
- **`.run`** (Rock 5B and Orange Pi 5 families): a self-extracting installer
  for Linux. Run `chmod +x <file>.run`, then `./<file>.run`, and it asks which
  board model and which storage to prepare.
- **`.ova`**: import it into VMware Workstation.
- **`.zip`** (VMware, arm64): unzip it and open the `.vmwarevm` bundle with
  VMware Fusion on a Mac with Apple Silicon.

Every release lists the SHA-256 checksum of each file. Check your download
before using it:

```sh
sha256sum rpi5-openfyde-r150.bin.xz
```

<br>

## Building it yourself

The images are built from the openFyde source. The
[getting started](https://github.com/openFyde/getting-started) guide explains
how to check out the code and build an image for any board, and each release
names the manifest branch it was built from.

<br>

## Getting help

- Report problems in [openFyde/issues](https://github.com/openFyde/issues),
  the single issue tracker for all openFyde repositories.
- See [openfyde.io](https://openfyde.io) for the list of supported hardware.
- Join the community on [Telegram](https://t.me/hi_fydeos).
