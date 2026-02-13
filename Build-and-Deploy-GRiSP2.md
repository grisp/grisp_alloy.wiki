# Build and Deploy GRiSP2

This page is the fastest end-to-end path to build and deploy a GRiSP2 firmware.

## 1. Build toolchain

```sh
./build-toolchain.sh grisp2
```

For clean rebuild:

```sh
./build-toolchain.sh -c grisp2
```

## 2. Build SDK

```sh
./build-sdk.sh grisp2
```

For clean rebuild:

```sh
./build-sdk.sh -c grisp2
```

## 3. Build project artefact

Use one of the sample projects, or your own release project:

```sh
./build-project.sh grisp2 samples/hello_grisp
```

This creates a `*.tgz` artefact in `artefacts/`.

## 4. Build firmware

Using artefact prefix:

```sh
./build-firmware.sh grisp2 hello_grisp
```

Using explicit artefact file:

```sh
./build-firmware.sh grisp2 artefacts/hello_grisp-0.1.0-grisp2.tgz
```

Optional outputs:

```sh
./build-firmware.sh -i grisp2 hello_grisp   # also generate .img
./build-firmware.sh -u grisp2 hello_grisp   # also generate update package
```

## 5. Burn firmware to SD card

Unmount the SD card first:

```sh
diskutil unmountDisk /dev/rdiskX   # macOS
umount /dev/sdX                    # Linux
```

Program firmware:

```sh
fwup -a -d /dev/rdiskX -i artefacts/<firmware>.fw -t complete
```

On Linux, use `/dev/sdX` as device.

## 6. Follow-up docs

- [[GRiSP2-Debugging]]
- [[Troubleshooting]]
- [GRiSP2 system notes in repo](https://github.com/grisp/grisp_alloy/blob/main/system_grisp2/README.md)
