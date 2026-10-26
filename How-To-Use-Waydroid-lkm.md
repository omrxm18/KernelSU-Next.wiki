<a href="ar:KernelSU-Next" class="wikilink"
title="ar:KernelSU-Next">ar:KernelSU-Next</a>
<a href="zh-cn:KernelSU-Next" class="wikilink"
title="zh-cn:KernelSU-Next">zh-cn:KernelSU-Next</a>

# Setup Guide

Credit: [Maxsteel](https://github.com/maxsteeel) (KSUN legacy dev)\
reference:
[Max](https://github.com/KernelSU-Next/KernelSU-Next/issues/1447#issuecomment-5552127557)
[pershoot](https://github.com/KernelSU-Next/KernelSU-Next/issues/1447#issuecomment-5425597457)

## Example Environment

- Host: Arch Linux, x86_64.
- Host kernel: `7.2.9-arch1-1`.
- Android environment: Waydroid, Android 13.
- KernelSU-Next source: v3.4.2; module strings report version `33390`.
- Configured as a loadable module (`CONFIG_KSU=m`), debug enabled, and
  `CONFIG_KSU_X86_PATCH_SYSCALL_DISPATCHER=y`.

## Preparing The Environment

**Steps**:

- install your kernel headers

``` bash
# pick your variant from linux, linux-lts linux-zen depending on the installed kernel

Arch Linux:
    sudo pacman -S linux-headers

Debian:
    sudo apt install linux-headers-$(uname -r)

Fedora/RedHat:
    sudo dnf install kernel-devel kernel-headers
```

- download the linux tarball for your kernel

``` bash
export KVER=$(uname -r | cut -d'-' -f1) 
echo "$KVER" # should output something like 7.1.8

wget https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-$KVER.tar.xz # use v6.x instead of you're using linux-lts (as of current)
tar -xJf linux-$KVER.tar.xz
cd linux-$

# this is needed because -headers package don't include selinux headers (and these are needed by kernelsu)
# if the headers are not pre-compiled or doesn't exist yet
make security/selinux/avc.o

# copy selinux headers
sudo cp -rf security/selinux/genheaders /lib/modules/$(uname -r)/build/security/selinux/genheaders
sudo cp -rf security/selinux/include /lib/modules/$(uname -r)/build/security/selinux/include
sudo mkdir -p /lib/modules/$(uname -r)/build/security/selinux/ss
sudo cp -rf security/selinux/ss/*.h /lib/modules/$(uname -r)/build/security/selinux/ss

# generate headers
cd /lib/modules/$(uname -r)/build/security/selinux/
sudo ./genheaders flask.h av_permissions.h

# go back to the kernel
cd -
```

## Build the lkm

```
cd ~/linux-$KVER

# clone KernelSU-Next
git clone -b dev https://github.com/KernelSU-Next/KernelSU-Next --depth=1 KernelSU-Next
```

```
make -j$(nproc) -C /lib/modules/$(uname
-r)/build \
M=$HOME/linux-$KVER/KernelSU-Next/kernel \
CONFIG_KSU=m KBUILD_MODPOST_WARN=1 \
CONFIG_KSU_X86_PATCH_SYSCALL_DISPATCHER=y modules

## Userspace loading

Requirements:

- Waydroid (tested on lineage 22+)
- lkmloader
  - if you don't have one, use [Max's
    lkmloader](https://github.com/maxsteeel/lkmloader)
    - [`https://github.com/maxsteeel/lkmloader/releases/latest`](https://github.com/maxsteeel/lkmloader/releases/latest)

*use this simple wrapper to automate the work*

``` bash
#!/usr/bin/env bash

waydroid session stop
systemctl restart waydroid-container

/path/to/lkmloader /path/to/kernelsu.ko

waydroid session stop
systemctl restart waydroid-container
waydroid session start &

echo "all good, you can start waydroid now"
```

## Susfs integration

see <a href="KernelSU-Next/susfs-lkm-waydroid" class="wikilink"
title="Susfs lkm x64 on waydroid">Susfs lkm x64 on waydroid</a>
