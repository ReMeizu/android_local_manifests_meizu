![ReMeizu · Android local manifests](https://raw.githubusercontent.com/ReMeizu/.github/main/profile/assets/manifests.svg)

**LineageOS 20 · Android 13** &nbsp; / &nbsp; [LineageOS 22.2 · Android 15](https://github.com/ReMeizu/android_local_manifests_meizu/tree/lineage-22.2)

Choose **one manifest per checkout**.

These three phones build from public repositories:

| Device | Product | Manifest |
| --- | --- | --- |
| [M5c](https://github.com/ReMeizu/android_device_meizu_m5c) | `m5c` | [meizu_m5c.xml](meizu_m5c.xml) |
| [MX6](https://github.com/ReMeizu/android_device_meizu_m95) | `m95` | [meizu_m95.xml](meizu_m95.xml) |
| [M3 Note](https://github.com/ReMeizu/android_device_meizu_m3note) | `m3note` | [meizu_m3note.xml](meizu_m3note.xml) |

The other manifests use at least one private ReMeizu repository, so `repo sync`
works only for project members:

| Device | Product | Manifest |
| --- | --- | --- |
| PRO 7 Standard | `pro7s` | [meizu_pro7s.xml](meizu_pro7s.xml) |
| [M6](https://github.com/ReMeizu/android_device_meizu_m6) | `meizu_m6` | [meizu_m6.xml](meizu_m6.xml) |
| [M6T](https://github.com/ReMeizu/android_device_meizu_m6t) | `M6T` | [meizu_m6t.xml](meizu_m6t.xml) |
| [M2 Note](https://github.com/ReMeizu/android_device_meizu_m2note) | `m2note` | [meizu_m2note.xml](meizu_m2note.xml) |
| [M3 Note L681](https://github.com/ReMeizu/android_device_meizu_l681) | `l681` | [meizu_l681.xml](meizu_l681.xml) |
| [M3 Note M681](https://github.com/ReMeizu/android_device_meizu_m681) | `m681` | [meizu_m681.xml](meizu_m681.xml) |
| [M5s](https://github.com/ReMeizu/android_device_meizu_m5s) | `m5s` | [meizu_m5s.xml](meizu_m5s.xml) |
| All of the above | | [meizu_a13.xml](meizu_a13.xml) |

> **Do not flash `m681` and `m5s` builds yet.** The `m681` kernel image has no
> charger driver, and the `m5s` kernel has the charger driver of the M5c.

> **M3 Note** · The `m3note` boot image contains the M681 device tree. The OTA accepts M681 only.

## Build

Start in an empty source directory with Git LFS and the Android `repo`
tool installed. Set `device` to a product name from the first table.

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
