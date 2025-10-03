# Tegra4 Boot Process

1. Small internal Boot Processor boots from internal ROM and RAM.
2. BP locates main flash storage.
3. BP locates and reads [BCT (Boot Configuration Table)](https://http.download.nvidia.com/tegra-public-appnotes/bct-overview.html) from flash.
    * BCT is used to configure external RAM and next boot stage.
4. BP reads configured bootloader from flash, and directly runs it. This may be in internal or external RAM.
5. Vendor-specific bootloader spins up the rest of the chip and runs the rest of bootup.

See [Tegra Boot Flow](https://http.download.nvidia.com/tegra-public-appnotes/tegra-boot-flow.html) for more.

# APX Mode

As I understand it, the boot processor can be halted at step 1, then fed a BCT and some code via USB. Main flash can also be programmed from this mode. Apparently all this requires the SBK. But I have been unable to get APX to work on my tablet.

# SBK (Secure Boot Key)

Secret key to optionally lock down chip. Can be extracted with [Fusee Tools](https://gitlab.com/grate-driver/fusee-tools). Tool does not work under Microsoft WSL, but worked in Linux inside VMWare under Microsoft Windows.

# BCT (Boot Configuration Table)

BCT lives in a partition in the main external flash storage. See [BCT Overview](https://http.download.nvidia.com/tegra-public-appnotes/bct-overview.html) for what goes in it. There are tools that can decompile and recompile this. Probably only needed when programming a blank flash chip, as the Android updater doesn't touch these low-level partitions.

# Bootloader

MMC officially sets aside two blocks (named `mmcblk0boot0` and `mmcblk0boot1` in Linux) for bootloaders. MMC also lets you ignore those and use the whole flash for regular partitions. So I'm not sure what this means or how you'd configure things one way or the other.
