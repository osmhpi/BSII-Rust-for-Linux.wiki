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
    * [Build clang from source](https://clang.llvm.org/get_started.html) (apt comes with version 10, which is too old)
      

* Follow the [quickstart](../blob/rust/Documentation/rust/quick-start.rst)

* Configure the kernel
  ```bash
  make LLVM=1 menuconfig
  ```
  * `/` RUST -> ensure "Depends on:" is met

* Build the kernel
  ```bash
  make LLVM=1
  ```

# Running the VM with the new kernel

```bash
qemu-system-x86_64 -m 1024 -hda void.img -append "root=/dev/sda1" -kernel ../Rust-for-Linux/arch/x86/boot/bzImage
```