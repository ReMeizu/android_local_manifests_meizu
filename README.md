# Local manifests for Meizu devices

[repo](https://gerrit.googlesource.com/git-repo) local manifests for LineageOS 20.0.

| File | Device |
| --- | --- |
| `meizu_m5c.xml` | Meizu M5c (m5c, MT6737M) |
| `meizu_m95.xml` | Meizu MX6 (m95, MT6797) |
| `meizu_m3note.xml` | Meizu M3 Note (M681 / L681, MT6755) |

## Building (Meizu M5c)

```sh
repo init -u https://github.com/LineageOS/android.git -b lineage-20.0 --git-lfs
mkdir -p .repo/local_manifests
curl -L -o .repo/local_manifests/meizu_m5c.xml \
  https://raw.githubusercontent.com/ReMeizu/android_local_manifests_meizu/lineage-20.0/meizu_m5c.xml
repo sync -c
source build/envsetup.sh
breakfast m5c
brunch m5c
```

## Notes

- `meizu_m5c.xml` pulls all M5c trees (`device/meizu/common`, `device/meizu/m5c`,
  `kernel/meizu/m5c`, `vendor/meizu/m5c`) from `https://github.com/ReMeizu`.
- The LineageOS platform patches these devices need are applied automatically by
  `device/meizu/common/vendorsetup.sh` when `build/envsetup.sh` is sourced (see
  [android_device_meizu_common](https://github.com/ReMeizu/android_device_meizu_common)).
- On the M5c, `MtkImsService` is included from `device/meizu/common/ims`.
- The M5c and MX6 kernels are built from source and have been tested on the
  phones; on the M3 Note the configuration and device tree match the kernel
  running on the phone, but a source-built boot image has not been tested yet.
- Google Camera on the MX6 is optional: run `device/meizu/m95/gcam/fetch-gcam.sh`
  and build with `M95_WITH_GCAM=true`.
