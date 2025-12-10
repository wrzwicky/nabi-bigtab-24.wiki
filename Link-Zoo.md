# Link Zoo

### nVidia Tegra Info

* nVidia dev pages  
  * [Resources for NVidia Tegra 2](https://www.cnx-software.com/2010/12/20/resources-for-nvidia-tegra-2/)  
  * [This site](https://nv-tegra.nvidia.com/r/admin/repos/q/filter:android) kinda looks like pieces to go in repo manifest  
* Tegra 4 SOC  
  * About [Tegra 4](https://en.wikipedia.org/wiki/Tegra#Tegra_4) \= T114 “wayne” 2013, 5x 1.6gz [ARM Cortex-A15](https://en.wikipedia.org/wiki/ARM_Cortex-A15) (ARMv7-A 32b), possibly Tegra 4i T148 low-power variant  
  * [https://github.com/NVIDIA/tegrarcm](https://github.com/NVIDIA/tegrarcm) \- boot flash helper  
  * [https://github.com/NVIDIA/cbootimage](https://github.com/NVIDIA/cbootimage) \- boot BCT tool  
  * [https://github.com/NVIDIA/tegra-uboot-flasher-scripts](https://github.com/NVIDIA/tegra-uboot-flasher-scripts) \- wrapper for tegracrm  
  * Nvidia [flashing tools](https://http.download.nvidia.com/tegra-public-appnotes/flashing-tools.html)  
  * Primitive [tegrarcm](https://http.download.nvidia.com/tegra-public-appnotes/flashing-tools.html)

### Other Tegra-Based Devices

* NVIDIA Shield Portable “roth” \- [LineageOS](https://wiki.lineageos.org/devices/roth/) \- [docs](https://wiki.lineageos.org/devices/porg_tab/build/variant2/)  
  * [CM 12,13,14 kernel](https://github.com/CyanogenMod/android_kernel_nvidia_roth/tree/cm-12.1) (cm12.1 \= A5.1)  
  * [“StarKissed” custom kernel](https://xdaforums.com/t/kernel-shield-portable-kernel-development-incl-guide.2920725/)  
  * [Linux on Shield](https://github.com/linux-shield) \- [discussion](https://forums.evga.com/Guide-RootingUnlockingCustom-Recovery-Tegra-Note-7-on-43-m2078313.aspx)  
  * downloads at nvidia, [filtered](https://developer.nvidia.com/tools-downloads#?search=shield%20portable). “update 101” is 4.4; 103 is first 5.1  
* nVidia Tegra Note 7
  * A [TN7 link zoo](https://xdaforums.com/t/tegra-note-discoveries.2570807/) by [e8hffff](https://xdaforums.com/m/e8hffff.3399030/#recent-content)
  * nVidia says “We post TegraNote code on [http://nv-tegra.nvidia.com/](http://nv-tegra.nvidia.com/)”  
  * \[vid\] [Rooting Tegra Note 7](https://www.youtube.com/watch?v=kzB8Z6En4jU)  
    * [His homepage](https://rootjunky.com/)  
    * [His downloads](https://rootjunkysdl.com/)  
  * A dev tree for Android 5: [skoar](https://github.com/skoar/android_device_nvidia_tegratab)  
  * Custom kernel Shaky156-V1.1 [source](https://github.com/Cybernetworksec/Tegra-Note-7) [forum](https://xdaforums.com/t/kernel-08-03-2016-kk-ll-shaky156-v1-1-oc-uv-gpuoc-4k-hdmi-fiops-xz.2813892/)  
  * [RootJunkysDL](https://rootjunkysdl.com/?dir=Tegra%20Note%207%20P1640) roms, kernels, more  
  * Notes on nvflash, plus some blob files at [xdaforums](https://xdaforums.com/t/tegra-note-discoveries.2570807/)  
* Asus Transformer Pad TF701T  
  * [CM 11-12 firmware](https://droidbasement.com/db-blog/category/android/)  
  * [Archive of roms](https://droidbasement.com/db-blog/category/android/)  
* [HP Slate 21](https://en.wikipedia.org/wiki/HP_Slate_21)

### Root/Recovery/Firmware

* Root with KingoRoot  
* Google Android  
  * [This](http://events17.linuxfoundation.org/sites/events/files/slides/ELC%202014%20-%20ROM%20Cooking%20101%20-%20Build%20System%20-%20KitKat.pdf) presentation on the build system  
* [BeagleBone project](https://github.com/csimmonds/android4beagle) looks better organized than most  
* [Breakfast-Brunch-Lunch](https://www.trcompu.com/MySmartPhone/AndroidKitchen/Breakfast-Brunch-Lunch.html)  
* XDA discussions  
  * Tags: [bigtab nabi](https://xdaforums.com/tags/bigtab-nabi/) | [nabi-dreamtab-hd8](https://xdaforums.com/tags/nabi-dreamtab-hd8/) | [nabi](https://xdaforums.com/tags/nabi-3/) | [nabi 2](https://xdaforums.com/tags/nabi-2/) | [nabi-2](https://xdaforums.com/tags/nabi-2-2/) | [nabi2](https://xdaforums.com/tags/nabi2/) | [nabi se](https://xdaforums.com/tags/nabi-se/)  
  * Fora: [Nabi 2 @ XDA](https://xdaforums.com/f/fuhu-nabi-2.4752/)  
  * 2012 [Guides](https://xdaforums.com/t/android-guides-one-stop-shop.2073370/)  
  * [\[RECOVERY\]\[DREAMTAB\] TWRP 3.0.0.0 for Nabi Dreamtab HD8](https://xdaforums.com/t/recovery-dreamtab-twrp-3-0-0-0-for-nabi-dreamtab-hd8.2813917/)  
  * [\[RECOVERY\] Nabi bigtab hd 20"](https://xdaforums.com/t/recovery-nabi-bigtab-hd-20.3035372/) \= TWRP by Lmortal  
  * [\[Q\] 24" BIG TAB HD powered by NABI rooting?](https://xdaforums.com/t/q-24-big-tab-hd-powered-by-nabi-rooting.2932197/)  
  * Nabi2 [Adb-fastboot-twrp](https://xdaforums.com/t/nabi-2-keyboard-problem.2072515/page-2#post-51037177)  
  * [20" rooting notes](https://xdaforums.com/t/nabi-big-tab-hd-20-inch.3324086/)  
  * [Nabi 2 stripped and original roms](https://xdaforums.com/t/nabi-2-stripped-stock-rom.2050365/)  
  * [Lots of hacks for Nabi SE](https://xdaforums.com/t/nabi-mtk-root-magisk-recovery-nabi-se-discussion-thread.3770816/post-76083285) (mediatek)  
    * [TWRP for Nabi SE](https://github.com/huckleberrypie/device_Mattel_NabiSE)  
  * [\[GUIDE\] \[TOOL\] Dump full ROM to PC via adb](https://xdaforums.com/t/guide-tool-dump-full-rom-to-pc-via-adb.3531866/)  
* [Tweakdroid](https://tweakdroid.com/twrp/nabi-big-tab-hd-20-dmtab-nv20a/) has some good info for 20”  
  * [Magisk](https://tweakdroid.com/magisk/nabi-big-tab-hd-20-dmtab-nv20a/)  
  * [Lineage OS 17.1](https://tweakdroid.com/lineage/nabi-big-tab-hd-20-dmtab-nv20a/)  
* [Kernel tree for NVIDIA Tegra family SOICs on Android](https://android.googlesource.com/kernel/tegra/)  
* \[vid\] [24" rooting guide](https://www.youtube.com/watch?v=ax_x8pTVMYw)  
  * kingoroot app  
  * download titanium backup and delete apps as shown  
  * install SquareHome Launcher  
* Tools  
  * [unpackbootimg & mkbootimg for AOSP](https://github.com/anestisb/android-unpackbootimg)  
  * un/repack kernel/recovery:  
    * [Carliv\_image\_kitchen](https://github.com/LowTension/carliv_image_kitchen)  
    * [Osm0sis kitchen](https://xdaforums.com/t/tool-android-image-kitchen-unpack-repack-kernel-ramdisk-win-android-linux-mac.2073775/)/[update](https://xdaforums.com/t/tool-android-image-kitchen-unpack-repack-kernel-ramdisk-win-android-linux-mac.2073775/post-89460729) and [github](https://github.com/SebaUbuntu/AIK-Linux-mirror)  
  * Build on github: [normal](https://github.com/Area69Lab/Recovery-builder) or [prebuilt kernel](https://github.com/Area69Lab/Recovery-Builder-NoKernel)  
  * Rev-eng vendor dir: [anestisb](https://github.com/anestisb/android-prepare-vendor) and [pdsouza](https://github.com/pdsouza/android-generate-vendor)  
  * Analyze partitions: [Adebar](https://codeberg.org/izzy/Adebar)  
  * [Vmlinux-to-elf](https://github.com/marin-m/vmlinux-to-elf) for analyzing zImage compressed kernels  
* [AlaskaLinuxUser videos](https://www.youtube.com/@AlaskaLinuxUserAKLU/playlists)

### Misc Links

* Nabi 2 (might have newer apps)  
  * [Nabi 2 kernel source?](https://github.com/sharpe351/FUHU_INC_nabi2_xd-kernel)  
  * [G-apps](https://xdaforums.com/t/nabi-2-root-and-gapps-install.1905674/)  
* TWRP Link Zoo  
  * [TRWP source code](https://github.com/omnirom/android_bootable_recovery)  
  * [official guide](https://xdaforums.com/t/dev-how-to-compile-twrp-touch-recovery.1943625/)?  
  * [Sample dev tree](https://github.com/TeamWin/android_device_emulator_twrp)  
  * [Make A TWRP Device Tree](https://gist.github.com/lopestom/a5e6b690028cedd47d7e648a1035b358)  
  * [Guide to TWRP building for a12s](https://xdaforums.com/t/guide-to-twrp-building.4515895/) \- with automated device tree from twrpdtgen  
  * [\[GUIDE\]\[NOOB FRIENDLY\]How to compile TWRP from source step by step](https://xdaforums.com/t/guide-noob-friendly-how-to-compile-twrp-from-source-step-by-step.3404024/)  
  * [even more brief guide](https://dumps.tadiphone.dev/dumps/generalmobile/etab5/-/tree/etab5-eng-4.4.2-KOT49H-ETAB5-01.03.06-release-keys/twrp-device-tree), but only for 5.1-9.0, though I see “4.4-deprecated”  
  * [another guide](https://xdaforums.com/t/how-to-building-twrp-from-source-with-goodies.4029449/#google_vignette) with a way to wrangle repo manifests  
* Cyanogen archives  
  * Archive.org has live copy of [CM’s download pages](https://web.archive.org/web/20161224230221/https://download.cyanogenmod.org/?device=shieldtablet) and [CM wiki](https://web.archive.org/web/20161224192620/https://wiki.cyanogenmod.org/w/Main_Page)  
  * [web grab 2016](https://archive.org/details/CyanogenWeb24121601)  
  * [rom archive](https://archive.org/details/cyanogenmod-archive) from 7 to 14  
  * [snapshot archive](https://archive.org/details/cmarchive_snapshots) from 7 to 13  
  * [nightlies archive](https://archive.org/details/cmarchive_nighlies) from 7 to 14  
  * Skadoosh highly compressed sources ([discussion](https://xdaforums.com/t/sources-devxchange-android-sources-highly-compressed-developer-exchange.3231109/#post-63435189))([zips on AFH](https://androidfilehost.com/?w=files&flid=87182))  
* More Sources and Bins  
  * [HL2-Portal for Tegra](https://archive.org/download/NV-HL2-P1-Tegra-ports-archives)  
  * [microG](https://microg.org/) \- G-free replacement for Google apps and api  
  * [Organic Maps](https://organicmaps.app/) \- G-free maps using OSM  
* Alternative OS (that are still relatively active)  
  * [Lineage OS](https://lineageos.org/)  
  * [GrapheneOS](https://grapheneos.org/)  
  * [CalyxOS](https://calyxos.org/)  
  * [Linux For Tegra R17](https://developer.nvidia.com/linux-tegra-rel-17) (only)
