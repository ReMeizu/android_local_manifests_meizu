![ReMeizu · Android local manifests](https://raw.githubusercontent.com/ReMeizu/.github/main/profile/assets/manifests.svg)

**LineageOS 20 · Android 13** &nbsp; / &nbsp; [LineageOS 22.2 · Android 15](https://github.com/ReMeizu/android_local_manifests_meizu/tree/lineage-22.2)

Choose **one manifest per checkout**. The three targets share a project
path for common code and select different board inputs.

| Device | Product | Manifest |
| --- | --- | --- |
| [M5c](https://github.com/ReMeizu/android_device_meizu_m5c) | `m5c` | [meizu_m5c.xml](meizu_m5c.xml) |
| [MX6](https://github.com/ReMeizu/android_device_meizu_m95) | `m95` | [meizu_m95.xml](meizu_m95.xml) |
| [M3 Note](https://github.com/ReMeizu/android_device_meizu_m3note) | `m3note` | [meizu_m3note.xml](meizu_m3note.xml) |

> **M3 Note** · The boot image contains the M681 device tree. The OTA accepts M681 only.

## Build

Start in an empty source directory with Git LFS and the Android `repo`
tool installed. Set `device` to the product name from the table.

```sh
device=m5c
repo init -u https://github.com/LineageOS/android.git -b lineage-20.0 --git-lfs
mkdir -p .repo/local_manifests
curl -fsSL "https://raw.githubusercontent.com/ReMeizu/android_local_manifests_meizu/lineage-20.0/meizu_$device.xml" \
  -o ".repo/local_manifests/meizu_$device.xml"
repo sync -c
source build/envsetup.sh
breakfast "$device"
brunch "$device"
```

## Dependencies

M5c uses Linux 4.9 and a Marshmallow vendor stack. MX6 uses Linux 3.18
with the [legacy radio interface](https://github.com/ReMeizu/android_hardware_ril/tree/lineage-20.0).

- The [common device tree](https://github.com/ReMeizu/android_device_meizu_common)
  applies platform patches during environment setup. Check its output
  for patch conflicts before building.
- M5c and MX6 use [MtkImsService](https://github.com/ReMeizu/android_device_meizu_common/tree/lineage-20.0/ims)
  from the common tree. Vendor libraries and modem firmware remain separate
  dependencies with their original licensing terms.
- Google Camera on MX6 is optional. See the [MX6 build notes](https://github.com/ReMeizu/android_device_meizu_m95#building).
- A resolved manifest confirms source availability only. Check the device
  README for missing inputs and known hardware limitations.

For Android 15, see the [LineageOS 22.2 manifest](https://github.com/ReMeizu/android_local_manifests_meizu/tree/lineage-22.2).
