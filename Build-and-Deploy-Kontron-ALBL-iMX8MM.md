# Build and Deploy Kontron AL/BL iMX8M Mini

This page covers the standard workflow for `kontron-albl-imx8mm`.

## 1. Build toolchain

```sh
./build-toolchain.sh kontron-albl-imx8mm
```

Clean rebuild:

```sh
./build-toolchain.sh -c kontron-albl-imx8mm
```

## 2. Build SDK

```sh
./build-sdk.sh kontron-albl-imx8mm
```

Clean rebuild:

```sh
./build-sdk.sh -c kontron-albl-imx8mm
```

Rebuild with selective package cleanup:

```sh
./build-sdk.sh -r -p linux -p uboot kontron-albl-imx8mm
```

## 3. Build project artefact

```sh
./build-project.sh kontron-albl-imx8mm samples/hello_grisp
```

## 4. Build firmware

```sh
./build-firmware.sh kontron-albl-imx8mm hello_grisp
```

Generate a raw disk image (`.img`) too:

```sh
./build-firmware.sh -i kontron-albl-imx8mm hello_grisp
```

Generate software update package too:

```sh
./build-firmware.sh -u kontron-albl-imx8mm hello_grisp
```

## 5. Burn firmware

```sh
fwup -a -d <DEVICE> -i artefacts/<firmware>.fw -t complete
```

## 6. A/B upgrade from device shell

Apply upgrade:

```sh
fwup -a -d /dev/mmcblk0 -i /data/<firmware>.fw -t upgrade
```

Validate after successful boot:

```sh
fwup -a -d /dev/mmcblk0 -i /data/<firmware>.fw -t validate
```

Inspect status:

```sh
fwup -a -d /dev/mmcblk0 -i /data/<firmware>.fw -t status
```

## 7. Follow-up docs

- [[Kontron-Operations-and-Updates]]
- [[Troubleshooting]]
- [Kontron system README in repo](https://github.com/grisp/grisp_alloy/blob/main/system_kontron-albl-imx8mm/README.md)
