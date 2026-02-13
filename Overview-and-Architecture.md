# Overview and Architecture

`grisp_alloy` is a Linux firmware build system for GRiSP targets.

The pipeline is:

1. Toolchain build
2. SDK build (Buildroot)
3. Project artefact packaging
4. Firmware packaging and optional update/image generation

Build scripts:

- `build-toolchain.sh`
- `build-sdk.sh`
- `build-project.sh`
- `build-firmware.sh`

Primary artefacts under `artefacts/`:

- toolchain archive
- SDK archive
- project package (`.tgz`)
- firmware (`.fw`)
- optional images (`.img`)
- optional update package (`.tar`)
