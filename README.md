![ReMeizu · Android local manifests](https://raw.githubusercontent.com/ReMeizu/.github/main/profile/assets/manifests.svg)

[LineageOS 20 · Android 13](https://github.com/ReMeizu/android_local_manifests_meizu/tree/lineage-20.0) &nbsp; / &nbsp; **LineageOS 22.2 · Android 15**

[meizu_a15.xml](meizu_a15.xml) checks out the
[Android 15 device tree](https://github.com/ReMeizu/android_device_meizu_a15)
at `device/meizu`. It includes local HAL sources and prebuilt Linux 6.18
images for ten experimental board profiles.

Use the [build instructions and board list](https://github.com/ReMeizu/android_device_meizu_a15#board-profiles)
to choose a target. These configurations use permissive SELinux and
development security services. Hardware validation is incomplete.

## Select a board

After syncing, run one of these commands from the Android source root.

```sh
python3 device/meizu/tools/families.py --family mt6755
python3 device/meizu/tools/families.py --family mt6735
python3 device/meizu/tools/families.py --family mt6797
```

The output lists the hardware platform, SoC, board and lunch choice.
For the [complete check](https://github.com/ReMeizu/android_device_meizu_a15#check-a-family),
omit `--family`. Keep Android 13 and Android 15 in separate checkouts.
