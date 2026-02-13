# Build Pipeline

## Toolchain

```sh
./build-toolchain.sh [-h] [-d] [-c] [-V] [-P] [-K] <TARGET>
```

## SDK

```sh
./build-sdk.sh [OPTIONS] <TARGET>
```

Useful options include `-r`, `-c`, `-p`, `-V`, `-P`, `-K`.

## Project artefact

```sh
./build-project.sh [OPTIONS] <TARGET> <PROJECT_DIR>
```

## Firmware

```sh
./build-firmware.sh [OPTIONS] <TARGET> (ARTEFACT_PREFIX | ARTEFACT_PATH [--name NAME])...
```

Useful options include `-i`, `-u`, `-o`, `-S`, `-U`, `-s`, `-p`, `-n`, `-v`.
