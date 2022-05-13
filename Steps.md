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
