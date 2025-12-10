# Development Diary

### 2024-09-xx first attempt

* Install Android Studio and tools on little Lenovo  
* 1\. Just run twrp without flashing  
  * Got twrp from Lmortal  
  * “Fastboot devices” shows nothing, need drivers  
    * \-\> install Google USB drivers. (install from SDK manager, add Tegra USB codes, install from Device Manager). [Short version](https://xdaforums.com/t/guide-enable-adb-usb-drivers-and-fastboot-for-tegra-devices-windows-linux-and-mac.1119507/), [detailed version](https://stackoverflow.com/questions/9709263/google-android-usb-driver-and-adb)  
  * \`fastboot boot recovery.img\` \-\> “no link”  
  * Reboot tablet, try again \-\> “bootloader is locked”  
  * \`fastboot fetch\` no good docs; \`fastboot fetch vendor\_boot x\` says “Device does not support fetch command.”  
  * \-\> \`fastboot oem unlock\` \-\> erased user data, rebooted to bootloader  
  * \`fastboot boot recovery.img\` \-\> OKAY  
    * \-\> booted, rebooted, back to Nabi desktop. I guess recovery crashed.  
* 2\. Flash recovery  
  * Yolo: \`fastboot flash recovery recovery.img\` (twrp image from above)  
    * \-\> ok but bad: resolution is wrong, touchscreen not aligned with buttons  
  * Yolo: “FW update” file from [this post](https://xdaforums.com/t/recovery-nabi-bigtab-hd-20.3035372/post-86493201) contains a recovery.img. Flashed that, and it seems back to normal.  
    * I think this was recovery.img from an Infocus rom.  
    * Top of screen says this, dunno if same as before:  
      **Android system recovery \<3e\>**  
      **Dreamtab-eng 4.4.2 KOT48H DIAG.25.20150617-001-24 test-keys**  
* 3\. Root  
  * \`adb install KingoRoot.apk\` \- stalls for a couple minutes, but ran  
  * \`adb shell\` then \`su\`  
* 4\. Backup rom  
  * Try1: Used a script found online, basically dd \> file across the adb link  
    * \-\> seems ok, but hangs around 2GB  
    * \-\> got most of the partitions that are \<2GB; quit when Windows updated and rebooted  
  * Try2: needs root. \`cd /mnt/sdcard/Download\` then \`dd if=/dev/block/mmcblk0p5 | gzip \> LNX=p5.img.gz\` then \`adb pull\`  
    * \-\> works well, gunzip \-t says files ok, md5sum says files different from above  
    * \-\> \`diff\` says tgz and contents of img are same for APP and TRD  
    * Skipped /cache, but got /data cuz there are apps in there. But if factory reset wipes /data, where’d apps come from?  
    * \-\> e2fsck likes APP, TRD  
  * \-\> Keeping Try2. The methods generated files of differing length and md5sum. I’m inclined to trust dd over cat.  
* \*. Misc partition info  
  * APP,TRD \= ext4  
  * BMP \= Windows bitmap, displayed while booting  
  * CHG,FBP,FCG,LBP \= Windows bitmap, displayed while charging  
  * DTB? \`file\` says ‘device tree blob’  
  * LNX \= Android bootimg  
  * MDA,MSC,USP \= all zero  
  * SOS \= Android bootimg  
  * WOD \= unknown  
* 5\. Titanium Backup  
  * Download from ApkPure  
  * Deleted  
    * \- nabi apps that are useless  
    * Add Apps  
    * App Zone  
    * Chore List  
    * Maxthon  
    * Nabi Calender  
    * Nabi Cloud  
    * Nabi Clock (2 of them)  
    * Nabi Konnect  
    * Nabi Mode  
    * Nabi Play  
    * Nabi Sync  
    * Nabi web  
    * NSA (disappeared)  
    * Time Controls  
    * \- apps that need to be online  
    * Cookie Jar  
    * \- google apps that are useless  
    * Google News & Weather  
    * YouTube  
  * Kept, working  
    * Air Hockey  
    * Animal Park Tycoon 1.3.0  
    * Bag It  
    * Checkers  
    * Chess  
    * Differences  
    * Dinosaurs  
    * Don’t Fall in the Hole 2.1  
    * Dots and Lines  
    * Dream Pro Animator/Editor  
    * Fruit Ninja HD  
    * Great White Bite  
    * Hangman  
    * Hidden Letters  
    * Hidden Numbers  
    * Ladders  
    * Memory  
    * MonkeyBoxing  
    * Nabi Stopwatch  
    * Nabi Timer  
    * Nabi Weather  
    * Nabi MD  
    * Puzzles  
    * Rec Message  
    * Slingshot Racing  
    * Speakaboos  
    * Sprinkle Islands  
    * (Draw a) Stickman (EPIC 1.4.2)  
    * SweetLand  
    * Tangrams  
    * TicTacToe  
    * War  
  * ***\-\> after reboot, Launcher is gone, screen is black, ADB shows no devices***. Settings comes up but doesn’t work.  
  * \-\> Derp – was doing adb from WSL, which doesn’t work. But still tablet was messed up, so wiped from recovery, and it’s back to normal.  
* 6\. Try compiling TWRP  
  * Openjdk-6 is very dead, installed openjdk-8-jdk  
  * Apt install repo  
  * repo init \-u git://github.com/lj50036/platform\_manifest\_twrp\_omni.git \-b twrp-4.4  
  * \-\> failed, platform\_manifest\_twrp\_omni is gone  
  * **Aborting**  
* 7\. Compare img, tgz, and InFocus files  
  * Addon.img vs. addon.tgz?  Identical  
  * System.img vs system.tgz? **tgz has extra files**  
  * Addon vs InFocus? InFocus has empty addon  
  * System vs InFocus?  
    * Odex,nabi,fuhu missing from InFocus  
    * Lots of file differences, lots of sames  
* 8\. Analyze recovery.img  
  * [CMD tool to unpack img](https://xdaforums.com/t/guide-unpack-repack-boot-recovery-img-without-kitchen.2839670/)  
  * Also maybe Carliv tool?  
  * [scripts to unpack img,ramdisk](https://xdaforums.com/t/tool-boot-img-tools-unpack-repack-ramdisk.2319018/)  
  * [unpack ramdisk](https://linuxconfig.org/how-to-extract-and-repackage-initial-ram-disk-initrd)  
  * Naw, just compile [mkbootimg](https://github.com/osm0sis/mkbootimg) and run it. Splits out the zimage kernel and initramfs.  
    * `unpackbootimg -i SOS\=p1.img > SOS\=p1.log`  
    * `zcat ../SOS=p1.img-ramdisk | cpio -idmv`  
  * Uh yeah, that’s it. init.rc sets up the ramdisk root, then runs /sbin/recovery.  
* 9\. Re-attempt TWRP  
  * Using Ubuntu 22 in WSL on Antec-Ryzen; OpenJDK 1.8.0 and Python 2 and 3 installed  
  * Following [brief guide](https://dumps.tadiphone.dev/dumps/generalmobile/etab5/-/tree/etab5-eng-4.4.2-KOT49H-ETAB5-01.03.06-release-keys/twrp-device-tree) which links to [minimal-manifest](https://github.com/minimal-manifest-twrp/platform_manifest_twrp_omni)  
  * `repo init --depth=1 -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_omni.git -b twrp-4.4-deprecated`  
  * `repo sync` \- about 4 mins  
  * Just type \`lunch\` to see options  
    * May not be complete, [docs](https://source.android.com/docs/setup/build/building#choose-a-target) unclear  
    * Pick any file from build/target/product? Some say “could not find your device folder location”. Mk inherits from product, then board, then defines PRODUCT vars  
    *   
  * \`mka \` failed:  
    * \`vi build/core/main.mk\` to disable checks for Java version  
    * TW\_THEME is undefined .. device/generic/goldfish is incomplete, online points to BoardConfig.mk which is missing  
  * Need device tree  
    * Trying [automated method](https://xdaforums.com/t/guide-to-twrp-building.4515895/)  
      * Error while “cloning AIK”, crash when can’t find property  ro.system.product.cpu.abilist (Nabi uses .abi and .abi2 instead)  
      * Tried hacking the source code, still fails.  
    * Trying manual method  
      * Copy info from Lmortal’s TWRP  
      * “Do you have the right repo manifest?” Probably not, need new manifest for TWRP+tegra4+my dev tree  
    * Found hints about needing device/x/y/vendorsetup.sh containing ‘add\_lunch\_combo’ \-\> works after envsetup  
    * “an architecture can have more than one board and each board can have more than one product” [ref](https://source.android.com/docs/setup/create/new-device#build-layers)  
      * arch=arm; board=DMTAB-NV24A; product=tegra4/wayne  
    * \`breakfast\` command does the same thing  
  * `mka recoveryimage` is mandatory; ‘mka’ tries to build Android, and we’re missing that  
    * \-\> success\! Had to fiddle with vars and vals in omni\_dreamtab.mk  
    * PRODUCT\_NAME MUST be omni\_(something); omnirom build system strips off omni\_ prefix to get device name (even though it’s right there in PRODUCT\_DEVICE)  
    * Folder structure does not need to be omni/dreamtab; device/nabi/dreamtab works fine.  
  * **PROBLEM**: killed `cp` command as it tried copying my whole WSL system into recovery.  
    * `cp -fr bootable/recovery/gui/theme/landscape_hdpi /Docker /bin /boot /dev /etc /home /init /lib /lib32 /lib64 /libx32 /lost+found /media /mnt /opt /proc /root /run /sbin /snap /srv /sys`  
  * “No private recovery resources for TARGET\_DEVICE dreamtab”  
    * \-\> [need recovery/res folder in board folder](https://community.nxp.com/t5/i-MX-Processors/No-private-recovery-resources-for-TARGET-DEVICE-sabreauto-6q/m-p/457682/highlight/true#M71585)  
      mkdir \-p device/nabi/dreamtab/recovery/res  
  * Reinstated some lines in omni\_dreamtab.mk  
    * `. build/envsetup.sh`  
    * `lunch omni_dreamtab-eng`  
    * `mka recoveryimage`  
    * \-\> cp \-fr bug again  
    * `mka showcommands recoveryimage`  
    * \-\> again, plus scary “cp: cannot copy a directory, '/home', into itself, '/home/bill/projects/android-min-sources/out/target/product/dreamtab/recovery/root/twres/home' “

* ### 2024-09-04 analyze nvidia tegra note rom

  * System.img: Android sparse image  
    * simg2img system.img system.raw  \# 733M \-\> 768M  
    * sudo mount \-o ro,noload system.raw system  \# \-\> 718M  
    * \-\> System, nvidia apps, pittpatt recognition, user guide  
  * Userdata.img: Android sparse image  \# 278M \-\> 13G \-\> 144M  
    * \-\> EdenToGreen game and intro movie  
      * com.zynga.inis.edentogreen v1.2.1

* ### 2024-09-07 poke around

  * My tab recovery partition ‘SOS’ includes kernel:  
    * Linux version 3.4.66 (android@Servre02) (gcc version 4.6.x-google 20120106 (prerelease) (GCC) ) \#1 SMP PREEMPT Wed Jun 3 16:09:14 CST 2015  
    * Rm 15072731 bytes, md5=c1e913bd679e39e4c0226de8a85b63af  
  * My tab kernel partition ‘LNX’ version:  
    * Exact same  
    * 15072731 bytes, md5=c1e913bd679e39e4c0226de8a85b63af  
  * Lmortal’s twrp kernel:  
    * Linux version 3.4.66 (android@Servre02) (gcc version 4.6.x-google 20120106 (prerelease) (GCC) ) \#1 SMP PREEMPT Tue Oct 7 11:17:11 CST 2014  
    * 15072527 bytes, md5=faa66a66a44c1719e53be46c7b992411  
  * Build Refresher  
    * `. build/envsetup.sh` **and then** `lunch`. Lunch is part of setting up env; always do it after envsetup.  
    * Don’t use breakfast/brunch; they do other things we don’t want.  
    * Build system is still trying to copy my system root into out.  
    * But sometimes I get “ASTWriter.cpp:1387:28: error: no matching function for call to ‘llvm::BitstreamWriter::EmitRecordWithBlob”  
    * `make recoveryimage` building different from `mka recoveryimage`  
  * Try osm0sis kit on Lmortal’s twrp  
    * `fastboot flash recovery lmortal-recovery.img`  
      * FAILED (Write to device failed (no link))  
      * \-\> Rebooted, tried again, worked fine.  
      * Actually usable; touch is offset but correct scale  
    * Unpackimage lmortal-recovery, edit res/ui.xml to 1920x1080, repackimage  
    * Fastboot flash image-new.img  
      * No probs  
      * \-\> still bad video mode, hangs, doesn’t start twrp  
      * \-\> can’t boot to bootloader with volume- key  
      * \-\> but adb reboot bootloader ok  
    * Replaced kernel from mybackup, repack, flash  
      * \-\> good video mode and logo, but hangs and doesn’t start twrp  
      * \-\> no fastboot, no adb

* #### 2024-09-10

  * Backed up mmcblk0boot0 and \-1  
  * Flashed infocus24 recovery  
    * \-\> looks same as Nabi, reboot with vol- not working, normal reboot ok  
    * Restore nabi recovery \-\> ok; ~~reboot with vol- failed; power with vol- failed~~; power normal ok; power with real vol- ok  
    * \*\* TURNS OUT I’ve been pressing vol+ past few days  
    * \-\> **vol- boots fine; vol+ just black screen**  
  * Try repacking Nabi recovery  
    * Osm0sis unpack and `repack –original` works fine  
    * Repack without –original wont boot recovery  
      * **Note** I got a warning cuz I have the wrong version of cpio  
      * **Also** power with the correct vol- button starts fastboot fine  
    * Found the requested cpio 2.12 on Ubuntu site. put exe in bin/linux/x86, patched repack.sh to use it. Ran repack without –original:  
      * \-\> still fails  
  * Unpacked ramdisk-new and ramdisk-origin \-\> files are identical  
  * `./repackimg.sh --origsize` → nope  
  * Go into split-img, gunzip ramdisk, gzip ramdisk, repack –original → works\!  
  * Use Windows version: unpack, repack NOT –original → works\!  
    * Uses cpio 2.11  
  * Replaced linux cpio with 2.11, repack → nope  
  * Using Windows AIK:  
    * unpack lmortal, add resolution patch in res/ui.xml, repack → runs but resolution unaffected  
    * Copy kernel from original into mortal → works\! ui small but renders correctly and touch is aligned. Brightness setting works

* #### 2024-09-14

  * Try Lineage for Shield “roth” on Ubuntu 22  
    * [Instructions](https://wiki.lineageos.org/devices/roth/build/) went well, but build stopped with “make failed to build some targets” and no explanation  
  * Setup older Ubuntu 20  
    * Install it from MS store, then just cmd “ubuntu2004” to install  
    * [Install OpenJDK 7](https://askubuntu.com/questions/761127/how-do-i-install-openjdk-7-on-ubuntu-16-04-or-higher)  
      * I did [MDMower’s ‘auto’ method](https://askubuntu.com/a/803616) even though it says it doesn't work, and it didn’t work.  
      * Manual method: get from old-versions:  
        * [openjdk-7](https://old-releases.ubuntu.com/ubuntu/pool/main/o/openjdk-7/) [multiarch-support](https://old-releases.ubuntu.com/ubuntu/pool/main/g/glibc/) [libxt](https://old-releases.ubuntu.com/ubuntu/pool/main/libx/libxt/) [tzdata](https://old-releases.ubuntu.com/ubuntu/pool/main/t/tzdata/)  
      * Or archive:  
        * [openjdk-7](http://archive.ubuntu.com/ubuntu/pool/main/o/openjdk-7/) [tzdata](http://archive.ubuntu.com/ubuntu/pool/main/t/tzdata/tzdata-java_2019a-0ubuntu0.14.04_all.deb)  
      * STOPPED: tzdata-java must match tzdata, but no match available  
    * Install openjdk-8  
      * `sudo update-java-alternatives -s java-1.8.0-openjdk-amd64`  
  * Uh, at some point it worked: I got img and zip files in `out/target/product/roth/`

* ### 2024-10 [Lineage-roth](https://wiki.lineageos.org/devices/roth/build/) attempt

  * repo sync  
  * source build/envsetup.sh  
  * breakfast roth  
  * ./extract-files.sh ← get the files\!  
  * croot  
  * brunch roth  
  * → “\#\#\#\# make failed to build some targets (01:13 (mm:ss)) \#\#\#\#”  
    Edit prebuilts/sdk/tools/jack, remove the –no-proxy  
  * brunch roth  
  * → \#\#\#\# make completed successfully (08:34 (mm:ss)) \#\#\#\#  
  * `281224266 Oct 18 15:34 lineage_roth-ota-2bc39f42f6.zip`

* ### 2024-11-22 pull blobs from official Shield update

  * Refresher:  
    * `Vendor` is for required libs/subsystems from other vendors  
    * `Device` is for the one target device we’re building for  
      * We’re in `device/nvidia/roth`  
    * `Out` is build results  
      * We’re in `out/target/product/roth/`  
    * `Repo` is Google’s wrapper for Git  
    * My Ubuntu22 has first attempts in \~/projects  
      * Openjdk 1.8.0 is active  
      * Android-min-sources has small Android from manifest I found online. Experiments in device/nabi and device/nvidia.  
        * Android-4.4.4 \+ omnirom \+ TeamWin  
      * ~~Lineage-roth~~ was here but wouldn’t build. Deleted.  
      * Mkbootimg is scripts to unpack/repack update zips  
      * nabi-recovery/from-adb is from file backup through adb  
      * nabi-recovery/from-twrp20 is from partition images made by TWRP  
      * nabi-rom/twrpdtgen is script I found to convert backup to control files for `device` folder  
      * Osmosis38-recovery is Android Image Kitchen ([xda](https://xdaforums.com/t/tool-android-image-kitchen-unpack-repack-kernel-ramdisk-win-android-linux-mac.2073775/))([github](https://github.com/osm0sis/Android-Image-Kitchen)) used to analyze ‘lmortal’s recovery partition for Nabi  
    * My Ubuntu20 has  
      * lineage-roth for nvidia shield  
      * Jdk 7 in Downloads, but jdk 8 is active. Dunno what’s up, I think 8 works.  
    * I got downloads hiding on Nasa lappy in:  
      * D:\\Downloads\\Nabi Big Tab  
        * 4.4.2-ota2.5 Nvidia Branded.zip \== Shield Android 4.4.2  
        * Nabi Lab \== ?  
        * Nabi SE \== newer 7” tabs  
        * Infocus \== updates for their version of Nabi 20 & 24  
      * Also copied to Antec-Ryzen::D:\\Projects\\NabiBigTab24  
  * In out..roth, we need to run extract-files.sh get get blobs  
    * It reads list from proprietary-files.txt  
    * And puts them in /vendor/nvidia/roth/proprietary  
  * Plan  
    * Unzip update  
    * Cd device..roth  
    * ./extract-files.sh path/to/unzip  
  * Do  
    * See 2024-09-04 for the last time I did this  
    * Tools in `/out/host/linux-x86/bin`  
    * cd device/nvidia/roth/  
    * ./extract-files.sh \~/projects/nvidia-shield-442/files/  
      * Missing everything from bin, etc, lib  
      * Delete vendor prefix for those files except:  
        * vendor/lib/drm/libdrmwvmplugin.so  
        * vendor/lib/libbt-vendor.so  
        * vendor/lib/libwvdrm\_L1.so  
        * Change firmware to etc/firmware  
        * vendor/lib/libwvm.so  
        * vendor/lib/libWVStreamControlAPI\_L1.so  
        * vendor/lib/mediadrm/libwvdrmengine.so  
      * Still missing  
        * Glgps, js\_, wifi\_, wlbw, bcm43241, btmac, pbc, libnvgr.so  
        * Sensors.roth missing, but sensors.tegratab present. Maybe I have wrong rom?  
  * **PROBLEM**: `vendor/nvidia/roth/roth-vendor-blobs` has refs to missing files and wrong paths  
  * Try rebuild  
    * `. build/envsetup.sh`  
    * `brunch roth`  
    * \-\> make failed to build some targets  
    * `Mka`  
    * \-\> same

* ### 2025-03-29 try again \= projects/android-442-2025

  * Copied everything from NASA lappy to Antec-Ryzen **D:\\Projects\\NabiBigTab24**  
  * Finding some more links I didn’t see last time  
    * 3rd party CM web site has at least docs for [CM 13 for roth](https://cyanogenmodroms.com/roth/); refers to [manifests on github](https://github.com/CyanogenMod/android) and sources in the other repos there.  
    * Shield became Shield Portable. Final rom was 5.1 Lollipop.  
    * [Tegra Note 7](https://en.wikipedia.org/wiki/Tegra_Note_7) was sold by EVGA, Advent, others  
    * [Note 7 at XDA](https://xdaforums.com/f/nvidia-tegra-note-7.2744/)  
    * [RootJunkysDL for Note 7](https://rootjunkysdl.com/?dir=Tegra%20Note%207%20P1640) as super tool, roms, kernals  
    * [Tutorial](https://blog.udinic.com/2014/05/24/aosp-part-1-get-the-code-using-the-manifest-and-repo/) on building AOSP  
    * [Tutorial](https://xdaforums.com/t/tutorial-create-your-own-update-zip.1610121/) on making update.zip for a mod  
    * [Tutorial](https://xdaforums.com/t/guide-how-to-create-recovery-flashable-zips-update-zips.2290009/) on recovery zip  
  * **Plans**  
    * Maybe switch to Tegra Note / shieldtablet? Closer to Big Tab.  
    * Hack an update zip for Big Tab first. I don’t think I have one, maybe take apart Note or Shield updates, replace everything with files from my backup, rebuild.  
    * Only then start building sources. Again, start from CM 11 or Lineage for Note.  
  * 1\. Got fresh 4.4.2\_r2 from [Google’s docs](https://source.android.com/docs/setup/download), they go back to 1.6. In **Ubu22** as **android-442-2025**  
    * Fyi: CyanogenMod 11 is Android 4.4.x KitKat; 12 is 5 Lollipop, 13 is 6 Marshmallow  
  * 2\. “Download proprietary binaries”  
    * There’s a script to pull bins from Nvidia Shield Portable, try that? Get bins from shield rom?  
      * Is that device/nvidia/roth/extract-files.sh ?  
      * \-\> Yes\! I did that above, had lotsa problems.

* ### 2025-03-31 examine NVflash-Infocus\_DIAG.25.20150617-001-24.zip

  * In Ubuntu-22.04 projects/infocus-24-analysis  
  * Makes more sense as starting point for Nabi update zip  
  * **Includes nvflash binaries\!** Also tegra114-macallan.dtb (device table) and \*.bct (nvidia RAM config)  
  * Contains just boot-recovery-system-addon, while my Nabi backup adds large /data \= UDA-p17  
  * Docs (the “SOP” file) say just install usb driver for tab, run nvflash-update-signed  
  * Android dev code provides device tree compiler, also Vendor Test Suite which validates target dev from a PC.  
  * **DTB Analysis**  
    * DTB decompiler is part of compiler, see [here](https://siliconbladeconsultants.com/2022/05/26/decompiling-the-linux-device-tree-dtb/)  
    * `sudo apt-get install device-tree-compiler`  
    * `dtc -I dtb -O dts tegra114-macallan.dtb -o tegra114-macallan.dts`  
    * `dtc tegra114-macallan.dts -o neu.dtb`  
    * Or more formally: dtc \-I dts \-O dtb tmp.dts \-o tmp.dtbo  
    * [DTB Spec](https://devicetree-specification.readthedocs.io/en/stable/devicetree-basics.html)  
    * Dtc worked on InFocus and my DTB partition backup\!  
      * → **InFocus and my file are identical\!**  
      * DTB partition contains 14924 bytes of data; the rest is zero  
      *   
  * **New Plan\!**  
    * Start from InFocus zip, flash that to tab. If works, replace partitions with backups. If works, edit partitions to remove bad Nabi files, update whatever else. Maybe try editing flash.cfg to adjust partition sizes.  
    * Then maybe start pulling bits from CM tegratab and roth builds.

* ### 2025-04-17 Resume building android-442-2025 cuz why not

  * `source build/envsetup.sh`  
  * `lunch aosp_arm-eng`  
    * Defined in main build/[envsetup.sh](http://envsetup.sh), not in device/\*\* tree  
  * Can only build with make 3.81 or 3.82  
    * Got source from [gnu](https://ftp.gnu.org/gnu/make/)  
    * Configure, ./build.sh  
      * Fix 1: [this](https://stackoverflow.com/a/53064461) glob/glob.c change line to \# if \_GNU\_GLOB\_INTERFACE\_VERSION **\>**\= GLOB\_INTERFACE\_VERSION  
      * Fix 2: [this](https://github.com/msys2/MSYS2-packages/issues/2227) add \-fcommon to CFLAGS in build.sh  
      * Maybe [this](https://askubuntu.com/a/1425954), it didn’t help, but clean and recompile worked.  
  * `make382` as the `m` commands call wrong make  
  * Wants Oracle Java SE 1.6, ~~I hacked build/core/main.mk to skip those checks.~~  
    * “javac: target release 1.5 conflicts with default source release 1.8”  
      * build/core/combo/javac.mk: add \-source 1.5  
    * “external/guava/guava/src/com/google/common/base/Splitter.java:375: error: method spliterator in interface Iterable\<T\> cannot be applied to given types”  
      * Java 8 Iterable adds spliterator() so this fails  
    * → FAILED  
  * Install Java 6  
    * Get from [Oracle](https://www.oracle.com/java/technologies/downloads/archive/), run bin, mv to /usr/lib/jvm, run install-java-alternates I found on Reddit, then use sudo update-alternatives to switch  
    * Reverted tests in main.mk as they work now.  
  * `make382`  
    * Ran couple hours  
    * /home/bill/projects/android-442-2025/out/target/product/generic/obj/GYP/shared\_intermediates/blink/CSSGrammar.cpp:159:26: fatal error: *CSSGrammar.hpp: No such file or directory*  
      * Bison generates one of .h or .hpp (don’t remember), CSSGrammar needs one, XPathGrammar needs the other.  
        * Proper version of bison in `prebuilts`  
      * Changed rule\_bison.py, add modern –defines from [here](https://github.com/qtwebkit/qtwebkit/commit/d92b11fea65364fefa700249bd3340e0cd4c5b31)  
        * In external/chromium\_org/third\_party/WebKit/Source/core/scripts  
        * Compiled quick, same error.  
        * Rm CSSGrammar.h and cpp? no, failed quick  
        * It’s bison 2.7, change to –defines? YES\!  
      * Got ‘XPathGrammar no such file’  
        * Removed –defines, modified rule\_bison to generate both .h and .happ  
        * **Note** rule\_bison doesn’t run when cpp still exists.  
        * → works\!  
    * DONE\! “Install system fs image: out/target/product/generic/system.img”  
  * Examine results \- spot checks look good  
    * CMP \= out/target/product/generic/system/app  
    * BAK \= Projects/NabiBigTab24/extracted/mybackup/system-from-img/app  
    * CMP \= 71m, 82 files  
    * BAK \= 256M, 92 files

* ### 2025-04-20 hack rom updater

  * Power+VolUp puts in APX mode, but windows needs usb driver  
    * Tegra Note 7 P1640 Files\\Nvidia Tegra Note 7 Super Tool 3.0.zip, ..Drivers → FAIL, not signed  
    * Zadig libusbk → FAIL, device not found.  
    * [Resources for NVidia Tegra 2](https://www.cnx-software.com/2010/12/20/resources-for-nvidia-tegra-2/) (Find Froyo link, download, install, open dir, find ‘usbpcdriver’, update Windows’ APX driver with that) → FAIL, it’s too old\! Doesn’t recognize Tegra 4\.  
    * Zadig WinUsb → FAIL, device not found.  
    * Zadig libusb-win32 → FAIL, device not found.  
    * [wsl/usb passthrough](https://learn.microsoft.com/en-us/windows/wsl/connect-usb)  
      * `winget install usbipd`  
      * `usbipd attach --wsl -i 0955:7535`  
      * → WORKS but nvflash just hangs  
    * Installed Tegra Note 7 driver in unsigned mode → WORKS but nvflash hangs the same  
    * Trying [Tegra Android Development Pack](https://developer.nvidia.com/tools-downloads#?search=Tegra%20Android%20Development%20Pack) 4.0  
  * Nvflash  
    * [some commands](https://xdaforums.com/t/nvflash-a-very-powerfull-tool.1745450/)  
    * bin/nvflash \--bl bootloader\_signed.bin \--go  
      * Nvflash 3.10.1700 started  
      * chip uid from BR is: 0x600000015c3e10420400000001f98300  
      * → hangs  
    * Sudo etc.  
      * → Still hangs  
  * Finding refs to “Secure Boot Key (SBK)” which may be blocking improperly signed binaries. Also found some sample command lines that need the rest of the stuff that’s in the infocus flash.bat files. Will try attacking SBK first.  
    * Lots of work done by androidroot.mobi, but site is gone.  
      * [Tools are on github](https://github.com/orgs/AndroidRoot/repositories)  
      * Vendor\_proprietary projects for Asus  
    * [Fusee-tools](https://gitlab.com/grate-driver/fusee-tools) \- cracks SBK and BCT file  
      * Secure Boot Key and [Boot Configuration Table](https://http.download.nvidia.com/tegra-public-appnotes/bct-overview.html)  
      * Tried in WSL → “This device needs to be on a supported backend. Usually that means plugged into a blue/USB 3.0 port\!”  
      * Tried in VMWare → worked\!  
        * Old Ubuntu 20 I still had set up.  
        * Before starting VM, do Config, USB, show all devices. When plug in tablet, VMWARE will ask to connect it to VM.  
        * Just follow instructions for fusee-tools. My results are under ‘Attachments’ plus the file ‘current.bct’  
        * OdmData       \= 0x8009c000;  
      * Quick md5sum shows current.bct is different from infocus bct files, in fact all bct files I have differ. But bct\_dump suggests they may be very similar.  
    * BCT tools are in Ubuntu: package cbootimage; tools cbootimage, bct\_dump. [Better docs.](https://openrt.gitbook.io/open-surfacert/surface-rt/firmware/bct) [nVidia sample for dalmore](https://github.com/NVIDIA/cbootimage-configs/blob/master/tegra114/nvidia/dalmore/dalmore-t40x-1866.img.cfg) (t4 dev kit). Folder `projects/bct-experiments`  
      * `bct_dump as-read.bct >as-read.dump`  
      * `cbootimage -gbct -t 114 as-read.dump recomp.bct`  
      * `cbootimage -s tegra114 -t 114 recomp.config recomp.output`  
      * → works, but I don’t know what I did 🤷 But results look good, it just needs bootloader data added. Cbootimage was sposta do that, but didn’t.  
    * RCM tools in Ubuntu: package tegrarcm, tool tegrarcm

* ### 2025-04-23 continue hacking the flash 

  * **The story so far:** I originally intended to use `fastboot flash` to push updates to the tablet. That worked for TWRP, but I seem to recall having some problems that made me uncertain this would work. I certainly failed to find documents or scripts on how to do this.  
    * While researching, I bumped into `nvflash`, an nVidia made tool for exactly that. In particular, the Infocus updater for their version of this tablet used it to install their firmware from a PC. But this also gave me problems, ending with nvflash just hanging with no response. I didn’t want to give more of the parameters from the infocus scripts in case it flashed bad data to the tablet, plus the hanging made me think something was stil wrong.  
    * While researching nvflash problems, I bumped into SBK, nVidia’s ‘secure boot key’ plus suggestions that nvflash might need some keys to work.  
    * And research into SBK led me to fusee-tools project on gitlab that cracked nVidia’s RCM mode and gave me an SBK plus a BCT. Unknown whether they’re correct, but the tool seemed to work.  
    * **Next steps:**  
      * Test SBK as much as possible.  
      * Compare BCT to the other BCTs (infocus plus a bunch in fusee-tools.)  
      * Finish full-cycling the BCT. Try to build exactly my tablet’s bct.  
      * Hopefully eventually, run infocus updater to try out their rom, and be able to get back to Nabi rom. Maybe convert infocus updater to Nabi installer first, then only try Infocus once working.  
      * Maybe try fastboot-flash addon.img to see if it’s even possible.  
      * Also look at `4.4.2-ota2.5 Nvidia Branded` as it has these files plus more tools.  
  * [nVidia flash docs](https://http.download.nvidia.com/tegra-public-appnotes/flashing-tools.html) I’m starting to understand. Summary:  
    * **nVidia RCM** is a minimal internal dev ROM that can run at powerup. On the Nabi, hold Vol+ while turning on. RCM lets you push and run apps to IRAM (SOC internal memory)  
    * [**Tegrarcm**](https://github.com/NVIDIA/tegrarcm) tool pushes ‘miniloader’ to IRAM, which uses a bct to configure external SDRAM, then lets you push and run apps there.  
    * **Nvflash** uses above to let you manage flash memory; app is called `fastboot`. Unknown relation to Google’s fastboot.  
    * [Tegra-uboot-flasher](https://github.com/NVIDIA/tegra-uboot-flasher-scripts/blob/master/README-developer.txt) rolls up tegrarcm, cbootimage, and u-boot. I don’t know value of this, Nabi doesn’t seem to use u-boot.  
    * So: nvflash needs  
      * –bct to configure SDRAM  
      * Miniloader  
      * –bl bootloader  \= app pushed to SDRAM  
      * **Or** \-r ‘resume’ skips miniloader and bootloader.  
      * Partition table if flashing from scratch.  
    * BCT is updated with bootloader info tegra-side, so “cbootimage is not needed when using nvflash”.  
    * mmcblk0boot0/1 are explained in that doc.  
    * nVidia custom boot process ignores mmcblk0boot0/1, uses their special partition table format.  
      * [Re-crypt project](https://github.com/clamor-s/re-crypt) to replace nVidia custom junk with standard partition table and U-Boot (tegra 2 and 3 only)  
      * Newer version at [gitlab](https://gitlab.com/grate-driver/re-crypt)  
    * Can alternatively use mmcblk0boot0/1 with U-Boot and standard Linux kernel. Uses standard partition table.  
  * \#1 can use SBK?  
    * Need blob.bin? What is it?  
    * [Use nvflash to backup device](https://xdaforums.com/t/dev-nvflash-full-backup-restore-your-transformer.1129308/) \- for Transformer, but uses codes that I now have.  
      * They note that partition BCT and EBT are encrypted. I don’t see EBT in my list, ~~may just be a Transformer thing.~~ It’s the nVidia bootloader.  
  * \#2 BCTs  
    * From infocus: flash.bct / flash\_signed.bct  
      * → identical, except \_signed has bootloader info  
    * My as-read vs flash\_signed:  
      * OdmData differ, bootloader len and hash differ.  
    * My as-read vs fusee-tools/bct  
      * Mine has 4 SDRAM sections, zero flash sections, reasonable header and bootloader sections.  
    * **Next:** Read bootloader(s) from Nabi?  
* 2025-04-24 new tegra-hacking root folder, \#1 cont’d  
  * bct-experiments \= my BCT plus work on it  
  * nvflash-access \= try to assemble the files that will allow nvflash to work  
  * → fail? Purpose of the old `wheelie` program was to get into nvflash mode without keys or bootloaders, but it needs ‘blob.bin’.  
  * → Gonna hafta bail on this, can’t get nvflash to work, research into blob.bin leads nowhere. Can use [this backup script](https://xdaforums.com/t/dev-nvflash-full-backup-restore-your-transformer.1129308/) to test if gets solved.  
  * **Next:** Try out \- `4.4.2-ota2.5 Nvidia Branded` \-   
  * **Next:** Rebuild addon.img, verify can add and remove apps.

* ### 2025-04-29 try to flash modified TRD=addon.img

  * **Summary:**  
    * fastboot flash hangs on true Linux laptop  
    * Internal flash\_image works  
    * /addon is mounted rw, can just cp and rm  
  * Got out old Dell M60 lappy, found a ppd with adb and fastboot  
    * `fastboot getvar all` hangs, as above  
    * Adb not tested  
  * Back on wsl: adb push addon.img worked, but slow (\~3.7 MB/s)  
    * Adb shell, flash\_image TRD addon.img  
      * → failed with error: \-1  
    * flash\_image mmcblk0p10 addon.img  
      * → failed with error: \-1  
    * flash\_image /dev/block/mmcblk0p10 addon.img  
      * → long delay, no error, so .. ?  
      * → **worked\! still running old versions, new apps not visible**  
    * From adb shell, reinstall app to activate new version:  
      * su  
      * pm install \-r /addon/apk/\<file\>  
    * **Needed?** /addon is mounted rw\!  
      * **NOPE\!** Just adb shell, su, and go nuts\!  
  * Tested some updates:  
    * Mostly worked, online stuff failed. Some rendering bugs.  
    * \-\> **NO VALUE TO THIS**, no updates for Nabi apps, updates for games add little.  
  * Check on apps:  
    * `adb shell pm list packages|sort`  
    * `adb shell pm path com.nvidia.TegraDraw`  
    * → looks like ‘pm install’ from /addon still copies apk to /data/app, on same partition as /sdcard  
  * [Update cacerts](https://briankhuu.com/blog/2024/04/01/updating-root-ca-certificates-on-citaq-h10-android-device/)  
    * wget \-O android-ca.tar.gz https://android.googlesource.com/platform/system/ca-certificates/+archive/refs/heads/main/files.tar.gz  
    * adb shell mount \-o rw,remount,rw /system  
    * Extract, push, copy into /system/etc/security/  
    * Watch those permission bits\!  
    * Reboot  
    * → **FAIL** dir looks updated, apps still dont work  
  * **Next:** diff built Android and Big Tab system, try to build exact copy

### 2025-05-24 Compare built system vs backup

* Built system in `android-442-2025/out/target/product/generic/system`  
* Backup in `~/d/d-nabi/extracted/mybackup/kernel/ramdisk/`  
* Use WinMerge → lots diffs: extra files, missing files, changed files.  
  * Backup contains ‘vendor/pittpatt’ .. who dat??  
* `projects/nabi-recovery/twrpdtgen`  
  * `python3 -m twrpdtgen recovery.img`  
  * Generated `output/fuhu/DMTAB-NV24A` with \*.mk, extract-files (but not proprietary-files), more  
* Make [new vendor dir](https://gist.github.com/lopestom/a5e6b690028cedd47d7e648a1035b358) with help from [google's doc](https://source.android.com/docs/setup/create/new-device) and [tf701t source](https://github.com/pershoot/android_device_asus_tf701t)  
  * Codename macallan or dreamtab?  
    * ?/macallan \= Asus Transformer Pad TF701T, files generated in twrpdtgen/../recovery/root  
    * nvidia/roth \= Shield Tablet \[[docs](https://wiki.lineageos.org/devices/roth/build/)\] \[[manifest](https://wiki.lineageos.org/devices/roth/build/)\] ; Use `breakfast` command to get \[[device/nvidia/roth](https://github.com/LineageOS/android_device_nvidia_roth/tree/cm-13.0)\] \[[kernel/nvidia/roth](https://github.com/LineageOS/android_kernel_nvidia_roth)\]  
    * fuhu/DMTAB-NV24A \= output from twrpdtgen \- DOESN’T WORK \- hyphen causes problems  
  * Backup’s recovery root is in `mybackup/SOS=p1=recovery/ramdisk`  
    * build.prop  
  * `Osmosis38-workdir` now just a place for running the tool. Outputs should be copied elsewhere.  
  * Mkdir device/fuhu/DMTAB-NV24A  
    * Skip \#5, I’m not making recovery right now  
    * \#6–7: copy from twrepdtgen, modify to match samsung/manta  
    * \#8: swipe from [roth](https://github.com/LineageOS/android_device_nvidia_roth/blob/cm-13.0/BoardConfig.mk)  
  * → Bailing for now, too many pages but none are complete.  
  * **Next:** Maybe next try, start from repo, remove junk, add dmtab, try to get ‘lunch to work’  
  * **Next:** Try lineage 11 \= 4.4 with Asus macallan.  
* 442 docs seem to missing  
  * lunch sdk-eng  
  * make offline-sdk-docs  
  * Docs droiddoc: out/target/common/docs/offline-sdk  
    * → No how-to-create docs  
* Try [Google instructions](https://source.android.com/docs/setup/create/new-device#build-a-product) again  
  * Took hints from [tf701t](https://github.com/pershoot/android_device_asus_tf701t) and unrelated [Dreamtab](https://github.com/aicjofs/android_device_fuhu_t8400n)  
  * → **Worked\!** I now have root and system, but no img files.  
    * Lots of files missing, probably need to enable things.  
    * Also FAILED, lots of things were not built with \-j8, but appeared with j1.  
* Working through my diff and proprietary-files  
  * File and notes in `android-442-2025/device/fuhu/proprietary-files`  
  * OpenGApps if necessary [howto](https://www.linkedin.com/pulse/aosp-including-google-aplication-services-gapps-boudour-ayari/) [home](https://github.com/opengapps/opengapps) [alt](https://github.com/opengapps/aosp_build)  
  * “recovery-from-boot.p is … replacing any recovery currently installed on the phone with the default one on every boot.” [here](https://xdaforums.com/t/q-recovery-img-and-recovery-from-boot-p.1201918/post-21279704)  
  * **NOTE\!** MyBackup seems to have slightly newer apps than 4.4.2\! Though Nabi is definitely 4.4.2.  
  * \-\> **Done**, see that .txt. Sifted through system/app, just copied everything else.  
* Maybe flash the basic img?  
  * `make otatools` to get the required mkyaffs2image  
  * `make snod` to get system.img  
* Attempt flashing  
  * [Refresher](https://http.download.nvidia.com/tegra-public-appnotes/flashing-tools.html): nvflash writes BCT \= boot\_config\_table, partition\_table, EBT \= bootloader, data, general data partition, GPT \= GUID partition table.  
  * Mmc (but not sd) have own boot sectors plus data area; **nvflash** treats whole thing as one region.  
  * **tegrarcm** can boot custom miniloader  
  * Vol\< \+ Power for bootloader (APX recovery is Vol\> \+ Power)  
  * In Cmd:  
    * `usbipd list`  
      * 1-3    0955:7000  Fastboot  Shared  
    * `usbipd attach --wsl -i 0955:7000`  
      * Do the ‘bind’ command if instructed.  
  * In WSL:  
    * `fastboot devices`  
      * BT24A00003382141120     fastboot  
      * All other fastboot commands hang  
  * Can’t find flash\_image any more, don’t know what I used on 2025-04-29. But it’s part of new rom system/bin.  
* ~~YOLO\!~~  
  * Adb push flash\_image to /sdcard/Download, copy to /addon to execute  
  * Simg2img system.img system.raw  
  * Adb push system.raw to /sdcard/Download  
  * No yolo\! If fails, I can’t recover. Nvflash and fastboot don’t work\!  
* **Next:** Find other boot blocks, compare to Nabi.

### 2025-08-10 what’s up with nVidia APX mode?

* resuming `tegra-hacking/nvflash-access`  
  * need flash.cfg with all the \[partition\] sections  
* APX: USB\\VID\_0955\&PID\_7535\\5&29b76bf0&0&4  
  * Appears in Dev Mgr as Other Devices/APX  
  * Appears in USBDeview with Name=port, Description=APX  
* [xdaforums](https://xdaforums.com/t/q-shield-tablet-stuck-in-apx-mode-black-screen-no-bootloader.3074446/post-73740735) says “.. Nvidia APX now expects use of the ODM key for anything. Nvidia stopped using SBK ..” and “ODM Key .. like a Master Key to which only Nvidia has access” (don’t know what this means, or if related to “odmdata”)  
* Many version of nvflash in WSL `tegra-hacking/fusee-tools/utils`  
  * nvflash\_t20  
  * nvflash\_v1.13.87205  
  * nvflash\_v1.13.87205\_miniloader\_patched  
  * nvflash\_v3.08.1700  
  * nvflash\_v3.08.1700\_miniloader\_patched  
  * nvflash\_v4.13.0000  
  * nvflash\_v4.13.0000\_miniloader\_patched  
  * nvflash\_v4.13.0000\_mocha  
  * tegra-hacking/nvflash-access/nvflash \= 3.10.1700  
  * NVflash-Infocus\_DIAG.25.20150617-001-24/bin/nvflash \= 3.10.1700  
* Running 32-bit nvflash on 64-bit Ubuntu 20 (i.e. in my VMWare) requires:  
  * `apt install libc6-i386 lib32stdc++6`  
* spying on usb traffic  
  * modprobe usbmon  
  * tcpdump \-i usbmon0 \-XX  
  * nvflash \-r → BULK SUBMIT then hangs  
  * nvflash \-bct \-bl \-odmdata → multiple BULK SUBMIT/COMPLETE pairs, then SUBMIT and hang; COMPLETE on ^C  
  * repeat → SUBMIT and hang; COMPLETE on ^C  
* **Giving up,** nvflash doesn’t give good enough feedback. Plus I can flash partitions from fastboot. If further research desired, fusee-tools uses nvflash for some of its hacking, so see what commands they’re issuing.

### 2025-10-3 practice building Android

* build generic  
  * `source build/envsetup.sh`  
  * `lunch aosp_arm-eng`  
  * `make clean`  
  * my ‘make-loud’ script  
    * `make -j7 showcommands > aosp-build-stdout 2> aosp-build-stderr`  
    * make 3.82 is in home/bin so ‘make’ and ‘m’ commands work  
    * DONE\! Patches from 4-17 still work.  
    * Less than 50 mins with \-j7  
* start new shell, try my custom fuhu/bigtab  
  * source build/envsetup.sh  
  * lunch aosp\_bigtab-eng  
  * **no** clean  
  * make-loud  
    * failed, no rule to make ‘kernel’  
    * ?  
  * make-loud  
* make new minimal dev tree  
  * see [elinux](https://elinux.org/Android_Device), [stackoverflow](https://stackoverflow.com/a/11353248/1868224)  
  *   
  * building into device/fuhu/bigtab  
  * build/envsetup.sh  
    * runs vendorsetup.sh  
  * lunch \<codename\>-eng (i.e. aosp\_bigtab)  
    * loads [AndroidProducts.mk](http://AndroidProducts.mk)  
      * looks in $PRODUCT\_MAKEFILES for file named \<codename\>.mk \-OR- an entry like \<codename\>:\<file\>  
    * loads the matching file  
      * checks for PRODUCT\_BRAND, PRODUCT\_NAME to be defined, and PRODUCT\_NAME matches \<codename\>  
      * also needs PRODUCT\_DEVICE  
    * defines TARGET\_PRODUCT \= \<codename\>  
    * defines TARGET\_DEVICE \= PRODUCT\_DEVICE from your product makefile  
    * looks for `BoardConfig.mk` in `board/$(TARGET_DEVICE)/` then `device/*/$(TARGET_DEVICE)/` then `vendor/*/$(TARGET_DEVICE)/`  –  
      * loads it  
      * checks for TARGET\_ARCH, TARGET\_CPU\_ABI to be defined  
* next step:  
  * add nv ‘roth’ to 442, compile that  
    * I can only find cm-12.0, which is Android 5.0. Gonna try it. Using the one from github/TeamWin  
    * “Can not locate config makefile”  
      * add AndroidProducts, add full\_roth-eng to vendorsetup  
    * failed, missing btmacwriter prebuild, need ‘proprietary-files’ from existing rom  
      * nv-recovery-image-shield-update101 has most files, missing:  
        * system/lib/libEGL\_tegra\_impl.so  
        * system/lib/libGLESv1\_CM\_tegra\_impl.so  
        * system/lib/libGLESv2\_tegra\_impl.so  
        * system/lib/libnvtnr.so  
        * system/vendor/firmware/bcm43241/fw\_bcmdhd\_apsta.bin  
      * some are in update110  
    * FINISHED, built more than my bigtab device, but very incomplete.  
  * make new bigtab, inherit roth?

### 2025-12-2 ask ChatGPT about APX

* (nvflash hangs)  
  * Nabi devices (including BigTab, DreamTab, and Jr.) use **Secure Boot**, meaning:  
    * The boot ROM accepts only **signed bootloaders**  
    * NVFlash/tegraflash requires the **SBK/PKC keys** to authenticate  
    * Without these keys, the device enters APX, but any command **silently fails or hangs**  
  * This is identical to early Tegra-secure Android tablets (Xoom, TF tablet family, some Surface models).  
  * you cannot:  
    * Reflash a new bootloader  
    * Restore eMMC partitions below the fastboot layer  
    * Use APX/NVFlash to rewrite early-boot components  
* It also said **BCT is signed so cannot be replaced.**  
* “No — the SBK you got from Fusee Gelee is not a valid SBK for a Tegra 4 (T114).”  
  * ➡️ Fusee Gelee does NOT work on Tegra 4, and  
  * ➡️ It cannot extract the Secure Boot Key from any Tegra chip, even on Tegra X1 where the exploit does work.  
* (fastboot getvar hangs)  
  * Some devices respond only to vendor OEM commands:  
    * fastboot oem device-info  
    * fastboot oem unlock  
    * fastboot oem unlock-go  
* (can identify partitions?)
  * WOD \= “Write-Once / OEM Data” (SKU / region / factory flags)  
  * WOD \= static SKU/region info, almost all zeroes.  
  * ASD \= dynamic/factory identifiers, unique per device, small but critical.  
  * it thinks the nv signed bootloader is in mmcblk0boot\*  
  * mmcblk0boot0 — You said no legible strings, 4 MB raw but compresses to \~10 KB. Interpretation:  
    * This is almost certainly the encrypted / signed low-level bootloader stage (MB1 / SBL / LK).  
    * The high compression indicates mostly zeros or random-looking data → typical of a signed binary.  
    * This matches what we know: Tegra 4 boot0 is SBK-protected; you cannot read meaningful strings, verify contents, or modify it without the secret key.  
    * ✅ Conclusion: Boot0 contains the immutable, signed, encrypted early bootloader, which is normal.  
  * mmcblk0boot1 — contains partition names and debug strings. Interpretation: Boot1 contains:  
    * The BCT (Boot Configuration Table) — mapping physical NAND/eMMC partitions to logical names.  
    * Some initial partition data / small partition table descriptors.  
    * Possibly early firmware code / checks (the debug strings suggest error messages in NAND I/O routines).  
    * Metadata used by nvboot / early kernel / bootloader to enumerate partitions.  
* test SBK using nvflash?  
  * I tried what it said, plus variants, plus different version of nvflash. It says ‘started’, pauses, then returns with no message. Sending the command repeatedly yields the exact same behavior every time.  
* [discussion](https://forums.developer.nvidia.com/t/further-documentation-about-secure-boot/248310/3) suggests PKC is for signing, SBK is for encrypting, KEK encrypts other keys.  
  * [video](https://www.brainshark.com/1/player/nvidia?dm=5&pause=1&nrs=1&r3f1=CBF18FDCD0DD8597C79CF689DDCDDD91DC8D8CFC97C7D0CBCD96868CF09FC1C180DCD785D5&custom=jetson_security_secureboot) supports this: PKC=public key cryptography, SBK=secure boot key.

### 2025-12-9 see if Google Antigravity (AI dev app) can make new device

* Review:  
  * device/fuhu/bigtab  \== current attempt  
  * device/fuhu/DMTAB-NV24A  \== from SebaUbuntu's TWRP device tree generator  
  * device/fuhu/proprietary files  \== prebuild libs and kernel  
  * cd android-443  
  * . build/envsetup.sh  
  * lunch aosp\_bigtab24-eng  
  * make \-j6  
* partial builds? maybe:  
  * “open your Android.mk or Android.bp of the module you want to build, and look for variable MODULE\_NAME. Then from the root of the project, ‘mm $MODULE\_NAME’ “  
  * make "module name" \-j8  
* python probs  
  * installed pyenv, ‘pyenv install 2’ (had to install build-time packages too)  
  * pyenv local 2  
  * pip install virtualenv  
  * virtualenv .venv  
* while GA was thinking, I found bad PARTITION\_SIZE numbers  
  * fixed, did make  
  * worked, though some files went to out..bigtab and some into out..generic  
  * 577m system, 210m userdata, 96m cache  
* went round and round with the AI, nothing really worked but it led me to check a bunch of things. In the end, I undid them, then ‘make clobber’ as suggested by the AI, then ‘make \-j6’ and wait.  
  * → uh, it actually worked. I finally have a custom system.img.  
  * 275M system.img and no others  
  *   
  * lots of apps missing  
  * extras and missings in /bin  
  * lots missing from /etc  
  * **lots of changes in cacerts** \- can update to something modern?  
  * missing stuff in /framework  
  * extra libs in /lib include EGL  
  * missing /lib/modules  
  * missing Fuhu and Google from /priv-app  
  * added whole /tts dir  
  * missing /vendor  
  * added lots in /xbin  
  *   
  * camera stuff missing  
  * nvidia and tegra stuff is missing  
  * Python 2.6 missing  
  * sound stuff missing   
  * wifi stuff missing  
  * 
  * → looks reasonable, might be able to run this as-is  
* **next:** any optional AOSP modules to add? and add nvidia, wifi, sound.  
  * eventually, clean up manifest
