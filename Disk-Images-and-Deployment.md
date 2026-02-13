# Disk Images and Deployment

## Generate firmware and images

```sh
./build-firmware.sh -i <TARGET> <ARTEFACT>
```

## Program device with firmware

```sh
fwup -a -d <DEVICE> -i artefacts/<FIRMWARE>.fw -t complete
```

## Convert firmware to image file

```sh
rm -f out.img
touch out.img
fwup -a -d out.img -t complete -i artefacts/<FIRMWARE>.fw
```

## Inspect image partitions

```sh
fdisk -l artefacts/<IMAGE>.img
```
