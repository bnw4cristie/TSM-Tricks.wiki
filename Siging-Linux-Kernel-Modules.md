Using the [IBM Tape Driver](https://www.ibm.com/docs/en/storage-protect/8.1.20?topic=driver-tape-device-drivers) you need to build your own kernel modules. Using these via `modprobe` may fail if you have *secure boot* enabled as then kernel modules need to be signed.

Signing such modules is quite easy and well described in the [Debian Secure Boot Wiki](https://wiki.debian.org/SecureBoot).

The following steps you have to do

1. Verify `secure boot` ***is*** enabled:
   ```
   $ sudo mokutil --sb-state
   SecureBoot enabled
   ``` 
2. Verify or install the needed packages:
    - openssl
    - kernel headers (already needed to build the kernel module)
    - ??

3. Create and import and enable a *Machine Owner Key (MOK)*
   ```
   # openssl req -new -x509 -newkey rsa:2048 -keyout /root/MOK.priv -outform DER -out /root/MOK.der -days 36500 -subj "/CN=My Name/" -nodes
   
   # mokutil --import /root/MOK.der // prompts for one-time password, needed on reboot
 
   # mokutil --list-new // recheck your key will be prompted on next boot
   ```
4. rebooting machine then enters MOK manager EFI utility: 
   - `<enroll MOK>` 
   - `<continue>`
   - `<confirm>`
   - `<enter password>`
   - `<reboot>`
5. verify your key is loaded, look for the CN you named
   ```
   # dmesg | grep cert 
   ```
6. sign the kernel modules
   using `$(uname -r)` to get the versiond of the actual running kernel

   ```
   # /usr/src/linux-headers-$(uname -r)/scripts/sign-file sha256 /root/MOK.priv /root/MOK.der /lib/modules/$(uname -r)/kernel/drivers/scsi/lin_tape.ko
   ```

**IMPORTANT**
Whenever you update your Kernel, you have to rebuild the kernel modules and sign them again!