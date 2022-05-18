# Installation of QEMU

## Ubuntu

```bash
apt install qemu qemu-system
```

## Arch Linux
```bash
pacman -S qemu-full
```

# Setting up a virtual machine

* Create the virtual disk image
  ```bash
  qemu-img create -f qcow2 void.img 10G
  ```

* Download the image from [https://voidlinux.org/download/]() (base live glibc)

* Run the VM
  ```bash
  qemu-system-x86_64 -m 1024 -hda void.img -cdrom void-live-x86_64-20210930.iso -boot d
  ```
  * Depending on output, you might need to use a VNC viewer

* Default credentials are username: `root`, password: `voidlinux`

* Run the Void Linux installer (on the default US keymap, the `-` is the key to the right of the `0`)
  ```bash
  void-installer
  ```

* Configuration
  * Keyboard: `de-latin1`
  * RootPassword: `root`
  * Partition (using `cfdisk`): `dos` (MBR), 7.5G primary Linux, 2.5G Free space
  * BootLoader: /dev/sda
  * Filesystems: 7.5G ext4, `/`

* Install (ignore `sed` error)

* Reboot

* Pick "Boot first HD found by BIOS"

# Booting without live ISO

* You can shutdown using
  ```bash
  poweroff
  ```

* Run the VM without the live ISO
  ```bash
  qemu-system-x86_64 -m 1024 -hda void.img
  ```

# Installing necessary components

* Update the system
  ```bash
  xbps-install -Su
  ```

* Install git
  ```bash
  xbps-install -S git
  ```

## Compiling the kernel

* Install the necessary dependencies
  * Arch Linux
    ```bash
    pacman -S lld
    ```
  * Ubuntu
    ```bash
    apt install flex bison lld
    ```
    * Download [clang](https://github.com/llvm/llvm-project/releases/download/llvmorg-13.0.1/clang+llvm-13.0.1-x86_64-linux-gnu-ubuntu-18.04.tar.xz)
    * Extract & switch to archive
```bash
tar -xf clang+llvm-13.0.1-x86_64-linux-gnu-ubuntu-18.04.tar.xz && cd clang+llvm-13.0.1-x86_64-linux-gnu-ubuntu-18.04
```
    * Copy files
```bash
sudo cp -r bin/* /usr/bin/
sudo cp -r include/* /usr/include/
sudo cp -r share/* /usr/bin/share/
sudo apt install libncurses5
```


* Follow the [quickstart](../blob/rust/Documentation/rust/quick-start.rst)

* Configure the kernel
  ```bash
  make LLVM=1 menuconfig
  ```
  * `/` RUST -> ensure "Depends on:" is met
    * Disable `Enable loadable module support -> Module versioning support`
    * Disable `Kernel hacking -> Compile-time checks and compiler options -> Generate BTF typeinfo`

* Build the kernel
  ```bash
  make LLVM=1
  ```

# Running the VM with the new kernel

```bash
qemu-system-x86_64 -m 1024 -hda void.img -append "root=/dev/sda1" -kernel ../Rust-for-Linux/arch/x86/boot/bzImage
```