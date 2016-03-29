# Virtual Machine

I used a virtualbox VM for building, preloaded with Ubuntu 14.04.4 LTS desktop.

At least 50G disk space required.

# Prerequisite

In my machine, after installing Ubuntu 14.04.4 and doing an update, the kernel version is

```
$ uname -r
4.2.0-34-generic
```

The following packages are required:

```
$ sudo apt-get install build-essential kernel-package kernel-wedge libncurses5-dev dpkg-dev
```

The following packages are used in development:

```
$ sudo apt-get install git gitk vim curl tree 
```
