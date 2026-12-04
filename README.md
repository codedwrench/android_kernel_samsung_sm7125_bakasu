This is a fork of
https://github.com/LineageOS/android_kernel_samsung_sm7125/ (lineage-24.0)

The goal is to add BakaSU (latest main), SUSFS (2.4.0) and NoMount (2.3.1).
- https://bakasu.org/
- https://gitlab.com/simonpunk/susfs4ksu/
- https://github.com/maxsteeel/nomount


### Sources for SUSFS patches

- https://github.com/SlamZDank/Aigis-Kernel-A32/
  - 0002-a32-kernel-hooks.patch (more of the BakaSU Documentation used here)
  - 0003-bakasu-kernel-hooks.patch
- https://raw.githubusercontent.com/JackA1ltman/NonGKI_Kernel_Build_2nd/refs/heads/mainline/Patches/Patch/susfs_patch_to_4.14.patch
- https://raw.githubusercontent.com/JackA1ltman/NonGKI_Kernel_Build_2nd/refs/heads/mainline/Patches/Patch/susfs_patch_to_4.19.patch
- https://github.com/kazaf080726/SM-A226B-SukiSU-Ultra-Kernel
- https://gitlab.com/simonpunk/susfs4ksu/ (gki-android12-5.10)
- https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=169b480e4c8b7409119458ebfb755283a5fc9826 (fs: Convert namespace IDAs to new API)
