# Local manifests for LineageOS 18.1 (Android 11)

Older branch. For current work see [LineageOS 20](https://github.com/ReMeizu/android_local_manifests_meizu/tree/lineage-20.0).

Choose one manifest per checkout. All of them use private ReMeizu repositories,
so `repo sync` works only for project members.

| Device | Product | Manifest | Notes |
| --- | --- | --- | --- |
| M5c | `m5c` | [meizu_m5c.xml](meizu_m5c.xml) | |
| M5s | `m5s` | [meizu_m5s.xml](meizu_m5s.xml) | Not ready |
| M2 Note | `m2note` | [meizu_m2note.xml](meizu_m2note.xml) | Read the kernel warning |
| M6 | `meizu_m6` | [meizu_m6.xml](meizu_m6.xml) | Read the kernel warning |
| M6T | `M6T` | [meizu_m6t.xml](meizu_m6t.xml) | Read the kernel warning |
| M3 Note M681 | `m681` | [meizu_m681.xml](meizu_m681.xml) | Not ready |
| M3 Note L681 | `l681` | [meizu_l681.xml](meizu_l681.xml) | Not ready |
| MX6 | `m95` | [meizu_m95.xml](meizu_m95.xml) | |
| All of the above | | [meizu_a11.xml](meizu_a11.xml) | |

Board notes and kernel warnings are at the top of each file.

> Some old prebuilt kernels have the wrong charger driver or a charging bug.
> Read the notes for your board before flashing.
