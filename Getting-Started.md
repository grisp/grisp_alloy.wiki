# Getting Started

## Prerequisites

- `git lfs`
- `git-crypt`
- Linux build dependencies (or Vagrant on macOS)

If encrypted material is used:

```sh
git-crypt unlock .pki-key
```

## First build

```sh
./build-toolchain.sh <TARGET>
./build-sdk.sh <TARGET>
./build-project.sh <TARGET> <PROJECT_DIR>
./build-firmware.sh <TARGET> <ARTEFACT_PREFIX_OR_PATH>
```

Choose your target guide:

- [[Build-and-Deploy-GRiSP2]]
- [[Build-and-Deploy-Kontron-ALBL-iMX8MM]]
