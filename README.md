# Meizu local manifest for LineageOS 22.2

[meizu_a15.xml](meizu_a15.xml) checks out the
[Android 15 device tree](https://github.com/ReMeizu/android_device_meizu_a15)
at `device/meizu`. It includes local HAL sources and prebuilt Linux 6.18
images for ten experimental board profiles.

Use the [build instructions and board list](https://github.com/ReMeizu/android_device_meizu_a15#board-profiles)
to choose a target. These configurations use permissive SELinux and
development security services. Hardware validation is incomplete.

For Android 13, use the [LineageOS 20 manifests](https://github.com/ReMeizu/android_local_manifests_meizu/tree/lineage-20.0)
in a separate checkout.
