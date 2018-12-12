Welcome to the hikey960-aosp-optee wiki!

[1. Create build environment](https://github.com/bsupiot/hikey960-aosp-optee/wiki#create-build-environment)  
[2. Build ARM-Trusted-Firmware](https://github.com/bsupiot/hikey960-aosp-optee/wiki#build-arm-trusted-firmware)  
[3. Build Hikey960 AOSP kernel](https://github.com/bsupiot/hikey960-aosp-optee/wiki#build-hikey960-aosp-kernel)  
[4. Build AOSP + OP-TEE](https://github.com/bsupiot/hikey960-aosp-optee/wiki#build-aosp--op-tee)  
[5. Flash images](https://github.com/bsupiot/hikey960-aosp-optee/wiki#flash-images)  
[6. Known issues](https://github.com/bsupiot/hikey960-aosp-optee/wiki#known-issues)  

# Create build environment

`$ repo init -u https://android.googlesource.com/platform/manifest -b master`  

Copy the default.xml of this repository in _".repo/manifests/"_  

`$ cp default.xml .repo/manifests/default.xml`  
`$ repo sync -j24`

Apply all patches:  

* _"optee_os_patch.diff"_    in  _"optee/optee_os/core/arch/arm/plat-hikey"_  
* _"aosp_optee_patch.diff"_  in  _"device/linaro/hikey"_  
* _"atf_script_patch.diff"_  in  _"optee/ATF/tools-images-hikey960"_  

Go to the root of your environment

Set environment variables : `$ source build/envsetup.sh`  
Choose the target : `$ lunch hikey960-userdebug`

**Note** : If your board has 3GB RAM change `CFG_DRAM_SIZE_GB=4` in _"plat-hikey/conf.mk"_ to `CFG_DRAM_SIZE_GB=3`  

In _"optee/ATF/tools-images-hikey960"_ create a directory named _"toolchains"_  

Download and decompress the following toolchains in the previous directory : 
- [aarch64-linux-gnu](https://releases.linaro.org/components/toolchain/binaries/6.4-2017.08/aarch64-linux-gnu/gcc-linaro-6.4.1-2017.08-x86_64_aarch64-linux-gnu.tar.xz)
- [arm-linux-gnueabihf](https://releases.linaro.org/components/toolchain/binaries/6.4-2017.08/arm-linux-gnueabihf/gcc-linaro-6.4.1-2017.08-x86_64_arm-linux-gnueabihf.tar.xz)
# Build ARM-Trusted-Firmware

Go to the directory _"optee/ATF/tools-images-hikey960"_

For the first build use :

`$ source build_atf.sh` or `$ . build_atf.sh`

Next build can be started with `$ ./build_atf.sh`

# Build Hikey960 AOSP kernel

Go to the directory _"kernel/hikey-linaro"_

`$ make ARCH=arm64 hikey960_defconfig`  
`$ make ARCH=arm64 CROSS_COMPILE=aarch64-linux-android- -j24`

Then copy _"arch/arm64/boot/Image.gz-dtb"_ in _"device/linaro/hikey-kernel"_ with the name _"Image.gz-dtb-hikey960-4.9"_

# Build AOSP + OP-TEE

Go to the root of your environment  

For the first build comment the following line in _"device/linaro/hikey/device-common.mk"_:
>    $(call inherit-product-if-exists, device/linaro/hikey/optee-packages.mk)

`$ make -j32`  

At the end of the build, uncomment the previous line.  

`$ make -j32 CFG_SECTORS_TA_MGMT_PTA=y CFG_SECURE_DATA_PATH=y`  

Known build error :  
* `undefined symbol: install_ta_runner_cmd_parser`
 solving it by changing -j32 to -j1.

# Flash images

Get all the following files and move them in the same directory.

Directory _"ATF/l-loader"_:
- l-loader.bin
- fip.bin
- ptable-aosp-32g.img
- recovery.bin

Directory _"ATF/tools-images-hikey960"_:
- hisi-sec_xloader.img
- hisi-sec_usb_xloader.img
- hisi-sec_uce_boot.img
- hikey_idt

Directory _"out/target/product/hikey960"_:
- boot.img
- dt.img
- cache.img
- userdata.img
- vendor.img
- system.img 

Now create a file named _"config"_ with the following content:

>./hisi-sec_usb_xloader.img 0x00020000  
./hisi-sec_uce_boot.img 0x6A908000  
./recovery.bin 0x1AC00000

Boot the hikey960 in recovery mode (ON - ON - OFF)  
`$ sudo hikey_idt -c config -p /dev/ttyUSB1`

The board is now in fastboot mode (test with `$ fastboot devices`).  

Flash UEFI + ATF :  

`$ fastboot flash ptable ptable-aosp-32g.img`  
`$ fastboot flash xloader hisi-sec_xloader.img`  
`$ fastboot flash fastboot l-loader.bin`  
`$ fastboot flash fip fip.bin`  

Flash AOSP + OPTEE :  

`$ fastboot flash boot boot.img`  
`$ fastboot flash cache cache.img`  
`$ fastboot flash dts dt.img`  
`$ fastboot flash userdata userdata.img`  
`$ fastboot flash vendor vendor.img`  
`$ fastboot flash system system.img`  

Boot the hikey960 in normal mode (ON - OFF - OFF)

# Known issues
- File init.hikey960.rc isn't executed, so tee-supplicant isn't started when the hikey960 boot and directories for xtest aren't created.

Solution:  

Start tee-supplicant manually

Create /data/tee with rights 0777, shell, shell  
Create /data/tee/optee_armtz with rights 0777, shell, shell  

- USB3.0 doesn't work

Solution:

The USB-A cannot operate when the USB-C is connected. So disconnect him !

- SEPolicy doesn't apply