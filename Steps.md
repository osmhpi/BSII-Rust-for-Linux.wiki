# Installation of QEMU

## Ubuntu

```bash
apt install qemu
```

## Arch Linux
```
pacman -S qemu-full
```

# Setting up a virtual machine

* Create the virtual disk image
```bash
qemu-img create -f qcow2 void.img 3G
```
* Download the image from [https://voidlinux.org/download/]() (base live glibc)
* run the VM
  ```bash
  qemu-system-x86_64 -m 1024 -hda void.img -cdrom void-live-x86_64-20210930.iso -boot d
  ```
  * You depending on output, you might need to use a VNC viewer
* Default credentials are `root:voidlinux`
* Set your keyboard layout (example: German keyboard)

  ```bash
  loadkeys de-latin1
  ```
* Run the Void Linux installer
  
  ```bash
  void-installer
  ```
* Configuration
  * Partitions: gpt, 200M EFI, 1G Linux Filesystem, 1.8G Linux root
  * Filesystems: 200M: FAT32, `/boot/efi`, 1G: none, 1.8G: ext4, `/`
