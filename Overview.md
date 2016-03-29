# Virtual Machine

I used a virtualbox VM, preloaded with Ubuntu 14.04.4 LTS desktop, for building Ubuntu kernel for barcelona.

At least 50G disk space required.

# Prerequisite

In my machine, after installing Ubuntu 14.04.4 and doing an update, the kernel version is

```
$ uname -r
4.2.0-34-generic
```

The following packages are required:

```
$ sudo apt-get install build-essential kernel-package kernel-wedge libncurses5-dev dpkg-dev gawk
```

The following packages are used in development:
```
$ sudo apt-get install git gitk vim curl tree kdiff3
```

# Source Folder and Build Folder

The Ubuntu kernel build system is relatively fragile. `make mrproper` is frequently required to clean the source. Surprisingly, this command will remove `debian` folder, which is absolutely necessary for the build system.

So it is recommended to preserve a copy of original source package, in case things get messy.

```
<project root>
  source
  build
```

Download kernel source package into `source` folder:
```
source $ apt-get source linux-image-4.2.0-34-generic
$ ls -sail
total 137504
413760      4 drwxrwxr-x  3 ma ma      4096  3月 29 13:35 .
413740      4 drwxrwxr-x  3 ma ma      4096  3月 29 13:21 ..
415054      4 drwxrwxr-x 27 ma ma      4096  3月 29 13:35 linux-lts-wily-4.2.0
413765  10424 -rw-rw-r--  1 ma ma  10671472  3月 13 00:28 linux-lts-wily_4.2.0-34.39~14.04.1.diff.gz
415047      8 -rw-rw-r--  1 ma ma      7271  3月 13 00:28 linux-lts-wily_4.2.0-34.39~14.04.1.dsc
415048 127060 -rw-rw-r--  1 ma ma 130104114 11月  7 05:19 linux-lts-wily_4.2.0.orig.tar.gz
```

Copy source tree to build folder:
```
$ cd build
$ cp -r ../source/linux-lts-wily-4.2.0 .
```



The official Ubuntu Guide:

https://wiki.ubuntu.com/Kernel/BuildYourOwnKernel

Change scripting file permissions, otherwise several file cannot be executed.

```
$ chmod a+x debian/scripts/* debian/scripts/misc/*
```

The official guide trigger `menuconfig` via `debian/rules editconfigs`, however, in my case, this will trigger a lot of `check-config` error on archs/platforms other than amd64. I did not dig the problem. A quick work-around can be found in:

http://superuser.com/questions/546945/how-to-combine-ubuntu-debian-kernel-config-into-single-config

Instead of `editconfigs`, we use `debian/control, genconfigs and updateconfigs` collaboratively to modify kernel config.

**WARNING** If you copy a kernel config to .config, the build system will propose `make mrproper` to clean the kernel. DON'T DO IT! Otherwise the debian folder will be removed! Instead, remove the .config file will suppress the complaints.

```
$ debian/rules debian/control
$ debian/rules genconfigs
```

These two commands will generate all merged kernel config in `CONFIGS` subfolder. You can edit the corresponding config file. After it is tested and ready to release, do

```
$ debian/rules updateconfigs
```
