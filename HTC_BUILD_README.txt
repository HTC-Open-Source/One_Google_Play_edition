defconfig file: m7_defconfig  (arm-eabi-4.6)

Download:
=========
If you are not already using an AOSP toolchain (included in an AOSP build tree), download the corresponding official android toolchain for the arm-eabi specified above for this device:
        
git clone https://android.googlesource.com/platform/prebuilt  for 4.4.3
git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/arm/arm-eabi-4.6  for 4.6 
(use darwin-x86 in place of linux-x86 for mac)

Build the kernel:
=================
set the following environment variables:

export TOP= [where you installed the toolchain or top of android AOSP code base]
export PATH=$TOP/prebuilts/gcc/linux-x86/arm/arm-eabi-4.6/bin:$PATH (use corresponding arm-eabi bin path)
export ARCH=arm
export SUBARCH=arm
export CROSS_COMPILE=arm-eabi-

make [the defconfig file for this device above]
make clean  (for subsequent builds)
make -j4    (in this example 4 is the number of processors of your build machine)

Output Binary Files:
====================
After the build process is finished, there should be a file named "zImage" found in arch/arm/boot/
If you are building a rom with this kernel ZImage, copy it into your build's output folder and rename it to "kernel".

You will also need the following kernel modules. These will eventually be installed into /system/lib/modules on the device.

kernel modules:
./driver/*.ko

If you have already built and installed a boot.img with root access you can also install the modules directly into the device using "adb remount" and "apb push [file] system/lib/modules/" for each file listed above. After installing files set permissions with "adb shell chmod 0644 system/lib/modules/*" and "adb reboot"

For additional information:
=========================== 
-------------------------------------------------------------

Here is the latest version based on the feedback:

 

1)Why are drivers for exFAT ((Extended File Allocation Table)) missing from kernel source code?

The drivers are subject to non-GPL third party licensing terms and therefore are not included in the kernel

 

2)Why doesn¡¦t the exFAT SD card work after loading modules built from this kernel source code onto my device?

exFAT driver code is not included in the kernel, 

the version numbers and singed signature of the exFAT module on the device and the modules built from the kernel do not match. 

exFAT module will also not work if developers modify any of the kernel data structures, types or functions that exFAT module uses. 

 

3)What is CONFIG_MODVERSIONS, and what does it mean?

CONFIG_MODVERSIONS is a notion thought up to make people's lives easier. In essence, what it is meant to achieve is that if you have a module, 

you can attempt to load that module into any kernel and be safe in the knowledge that it will fail to load 

if any of the kernel  data structures, types or functions that the module uses have changed. 

If your kernel is not compiled with CONFIG_MODVERSIONS enabled, 

you will only be able to load modules that were compiled specifically for that kernel version 

and that were also compiled without MODVERSIONS enabled.


http://htcdev.com
