This doc focuses on how to run AliOS on Intel NUC open hardware platform.

## Download code and compile

**Code branch:**

> repo init -u http://open-gerrit.yunos.com/repo/os/ali -b alios_1.0.0_r1

> repo sync

**Compiler command:**

> cd xmake && source xmake.sh && xmake

> xmake image-stripped

To compile only boot/system image, you can use the following command instead:

> xmake boot image-stripped

> xmake system image-stripped

Note: 
1. Root privileges are required to compile the boot image.
2. After the system compiles, boot.img and system.img.ext4 will be generated in the prebuild/images/aplk_nuc/ directory, they will be flashed to NUC.

## Flash AliOS images

To flash AliOS images to NUC, please follow below steps:

**Create USB boot disk**

A USB boot disk is needed if you are flashing AliOS for the first time. NUC will boot to debug OS using the disk, then you can flash Alios images in debug OS.

* Please Use USB disk to flash debug OS. Debug OS dose not support SD card boot.

* Debug OS image file: vendor/intel/aplk_nuc/build/usb-boot.img

* Insert usb disk to NUC, and umount usb disk and flash (/dev/sdb for example):

> sudo umount /dev/sdb*

> dd if=/path/to/usb-boot.img of=/dev/sdb bs=8M

**Launch debug OS**

* Insert USB boot disk to NUC, power on NUC and press F2 key to enter BIOS, select "UEFI boot" on UEFI tab, save and exit.

* Power on NUC again an press F10 to select the USB boot device.

* Save selection, NUC will enter debug OS.

**Flash Alios Images**

* Copy boot.img and system.img.ext4 from prebuild/images/aplk_nuc/ to another USB disk.

* After debug OS is launched, your can unplug the USB boot disk, and insert the other USB disk with boot.img, once boot.img was flashed to NUC, NUC can boot to debug OS without USB boot disk. A boot menu will shown when NUC launched, you can choose boot to normal AliOS or to debug OS.

* In debug OS, flash boot.img and system.img.ext4 with the following commands:
```
partition
mkdir /mnt
mount -t vfat /dev/sdb1 /mnt
dd if=/mnt/boot.img of=/dev/sda1 bs=1M
dd if=/mnt/system.img.ext4 of=/dev/sda2 bs=1M
mkfs.ext4 /dev/sda5
mkfs.ext4 /dev/sda6
reboot
```

**System partitions**

```
boot partition：    /dev/sda1
system partition：  /dev/sda2
data partition：    /dev/sda5
cache partition：   /dev/sda6
```

**Debug connection**

* Connect NUC and dev machine directly with RJ45 cable

* After Alios launched, a static IP address will be get：192.168.1.253

* Set IP address of dev machine to 192.168.1.XXX

* Connect to NUC with: ```adb connect 192.168.1.253:9555```

**Note**

If failed to ping NUC, please restart AliOS and try again.