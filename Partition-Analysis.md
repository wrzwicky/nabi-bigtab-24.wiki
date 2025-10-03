# Partition Analysis

nVidia docs report that flash is basically one big block that can be divided at whim. nV has their own partition table format stored at the beginning, and an optional GPT table at the end of flash. They also mention 2 special reserved blocks that can be used as boot blocks, though it may be possible to just roll those into the main big block.

### \# cat /proc/partitions

| major | minor | \#blocks | name |
| ----- | ----- | ----- | ----- |
| 179 | 0 | 15388672 | mmcblk0 |
| 179 | 1 | 16384 | mmcblk0p1 |
| 179 | 2 | 4096 | mmcblk0p2 |
| 179 | 3 | 4096 | mmcblk0p3 |
| 179 | 4 | 4096 | mmcblk0p4 |
| 179 | 5 | 8192 | mmcblk0p5 |
| 179 | 6 | 2097152 | mmcblk0p6 |
| 179 | 7 | 2097152 | mmcblk0p7 |
| 179 | 8 | 2048 | mmcblk0p8 |
| 179 | 9 | 32768 | mmcblk0p9 |
| 179 | 10 | 1572864 | mmcblk0p10 |
| 179 | 11 | 2048 | mmcblk0p11 |
| 179 | 12 | 32768 | mmcblk0p12 |
| 179 | 13 | 4096 | mmcblk0p13 |
| 179 | 14 | 4096 | mmcblk0p14 |
| 179 | 15 | 4096 | mmcblk0p15 |
| 259 | 0 | 4096 | mmcblk0p16 |
| 259 | 1 | 9474048 | mmcblk0p17 |
| 179 | 32 | 4096 | mmcblk0boot1 |
| 179 | 16 | 4096 | mmcblk0boot0 |

### Name/What/Where

| Name | dev | \#blocks | mount | what |
| ----- | ----- | ----- | ----- | ----- |
| (total) | mmcblk0 | 15388672 |  | Whole drive |
| SOS | /dev/block/mmcblk0p1 | 16384 |  | Recovery |
| ASD | /dev/block/mmcblk0p2 | 4096 |  | ? |
| WOD | /dev/block/mmcblk0p3 | 4096 |  | ? |
| DTB | /dev/block/mmcblk0p4 | 4096 |  | Device Tree Blob? |
| LNX | /dev/block/mmcblk0p5 | 8192 |  | Boot and root |
| APP | /dev/block/mmcblk0p6 | 2097152 | /system | Android system |
| CAC | /dev/block/mmcblk0p7 | 2097152 | /cache | Android cache |
| MSC | /dev/block/mmcblk0p8 | 2048 |  | (zero) |
| USP | /dev/block/mmcblk0p9 | 32768 |  | (zero) |
| TRD | /dev/block/mmcblk0p10 | 1572864 | /addon | Extra Nabi apps |
| MDA | /dev/block/mmcblk0p11 | 2048 |  | (zero) |
| BMP | /dev/block/mmcblk0p12 | 32768 |  | BMP, kernel boot |
| LBP | /dev/block/mmcblk0p13 | 4096 |  | BMP, charging |
| CHG | /dev/block/mmcblk0p14 | 4096 |  | BMP, charging |
| FBP | /dev/block/mmcblk0p15 | 4096 |  | BMP, charging |
| FCG | /dev/block/mmcblk0p16 | 4096 |  | BMP, charging |
| UDA | /dev/block/mmcblk0p17 | 9474048 | /data | User apps and data |
| \- | mmcblk0boot1 | 4096 |  | Looks like partition table, repeated many times |
| \- | mmcblk0boot0 | 4096 |  | ? |

### /dev Analysis

root@DMTAB-NV24A:/dev/block/platform/sdhci-tegra.3/by-name \# blkid  
/dev/block/mmcblk0p6: UUID="57f8f4bc-abf4-655f-bf67-946fc0f9f25b" TYPE="ext4"  
/dev/block/mmcblk0p7: UUID="57f8f4bc-abf4-655f-bf67-946fc0f9f25b" TYPE="ext4"  
/dev/block/mmcblk0p10: UUID="57f8f4bc-abf4-655f-bf67-946fc0f9f25b" TYPE="ext4"  
/dev/block/mmcblk0p17: UUID="57f8f4bc-abf4-655f-bf67-946fc0f9f25b" TYPE="ext4"

p6  \= APP 2g  
p7  \= CAC 2g  
p10 \= TRD 1.5g  
p17 \= UDA 9.5g

### \# mount

.. others ..  
/dev/block/platform/sdhci-tegra.3/by-name/APP /system ext4 rw,seclabel,relatime,data=ordered 0 0  
/dev/block/platform/sdhci-tegra.3/by-name/CAC /cache ext4 rw,seclabel,nosuid,nodev,noatime,nodelalloc,errors=panic,data=writeback 0 0  
/dev/block/platform/sdhci-tegra.3/by-name/UDA /data ext4 rw,seclabel,nosuid,nodev,noatime,noauto\_da\_alloc,errors=panic,data=ordered 0 0  
/dev/block/platform/sdhci-tegra.3/by-name/TRD /addon ext4 rw,seclabel,nosuid,nodev,noatime,noauto\_da\_alloc,errors=panic,data=ordered 0 0
