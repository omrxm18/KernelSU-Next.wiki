<a href="ar:KernelSU-Next" class="wikilink"
title="ar:KernelSU-Next">ar:KernelSU-Next</a>
<a href="zh-cn:KernelSU-Next" class="wikilink"
title="zh-cn:KernelSU-Next">zh-cn:KernelSU-Next</a> **Susfs LKM is now
possible on waydroid!**

Credit:

- [susfs-lkm original
  project](https://github.com/inforcqb/susfs4ksu-lkm)
- [susfs-lkm for x64](https://github.com/ymuuuu/susfs4ksu-lkm-x64)

Git Repository: <https://git.x01.dpdns.org/susfs4ksu-lkm-x64.git>

if you encounter any issues submit it on: [Issue
Tracker](https://issues.x01.dpdns.org/projects/susfs4ksu-lkm-x64-waydroid)

## Environment Setup

if you haven't already set up waydroid see
<a href="KernelSU-Next/How-To-Use-Waydroid-lkm" class="wikilink"
title=" Waydroid LKM Guide"> Waydroid LKM Guide</a>

Requirements:

- GCC: preferably version 13+
- full kernel source (see below)

**Kernel source tarball** If you came from the waydroid setup page then
you probably have the source, if not:

``` bash
export KVER=$(uname -r | cut -d'-' -f1)

echo "$KVER" # should output something like 7.1.8

wget https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-$KVER.tar.xz
tar -xJf linux-$KVER.tar.xz
```

### prepare susfs4ksu-lkm

- Clone the source

``` bash
git clone https://git.x01.dpdns.org/susfs4ksu-lkm-x64.git --depth=1

# or grab a tarball
wget https://git.x01.dpdns.org/susfs4ksu-lkm-x64.git/snapshot/susfs4ksu-lkm-x64-main.tar.xz # latest
mkdir susfs4ksu-lkm && tar -xJf susfs4ksu-lkm-x64-main.tar.xz -C susfs4ksu-lkm
```

### prepare kdir

``` bash
# move into appropriate location
cp -rf "linux-$KVER" susfs4ksu-lkm/kdir
cd susfs4ksu-lkm/

# export kdir path
export KDIR="$PWD/kdir"

# push the kdir
pushd "$KDIR"

# changes needed symbols in modpost.c
MODPOST=scripts/mod/modpost.c
sed -i -E 's/^([[:space:]]*)check_exports\(mod\);/\1\/\/ check_exports(mod);/' "$MODPOST"
sed -i -E 's/^([[:space:]]*)s->module = exp->module;/\1\/\/ s->module = exp->module;/' "$MODPOST"
sed -i 's/^static void check_exports(/static void __attribute__((unused)) check_exports(/' "$MODPOST"
sed -i 's/__version_ext_names\\") =\\n/__version_ext_names\\") = \\"\\"\\n/' "$MODPOST"

# dump your exact defconfig from disk
cat /proc/config.gz > .config

# prepare the source for module compilation
make olddefconfig
scripts/config --file .config -d LTO_CLANG -e LTO_NONE -d LTO_CLANG_THIN -d LTO_CLANG_FULL -d THINLTO
make modules_prepare
make security/selinux/built-in.a

# go back
popd
```

## build the lkm

``` bash
make -C $KDIR M="$PWD/kernel" ARCH=x86_64 modules -j$(nproc)

# verify the lkm exists after compilation
ls -la kernel/susfs_guard_lkm.ko
```

## load it

``` bash
lkmloader kernel/susfs_guard_lkm.ko
```

*if you don't have lkmloader download it:*
[lkmloader](https://github.com/maxsteeel/lkmloader/releases/tag/v1.0.0)

### the ksu module

**either use upstream's x64 module or package the contents in module-x64
(contents not the outer folder) in a zip and flash it in KSU/N
(whichever is supporting this)**
