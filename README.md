(This is a draft of xorgxrdp's brand-new README)

# xorgxrdp 

## Overview
**xorgxrdp** is a collection of modules to be used with the pre-existing Xorg install to make the X server act like X11rdp. Unlike X11rdp, you don't have to recompile the whole X Window System. Instead, additional drivers are installed to a location where the existing Xorg installation would pick them.

## Compiling 
### Pre-requisites

To compile from the packaged sources, you would need basic build tools - a compiler (**gcc** or **clang**) and the **make** program. Additionally, you would need **nasm** (Netwide Assembler) and the headers for X Window system (look for **xserver-xorg-dev**, **xorg-x11-server-sdk** or **xorg-x11-server-devel** in your distro).

To compile from the checked out directory, you would additionally need **autoconf**, **automake**, **libtool** and **pkgconfig**.

## Contributing

First off, thanks for taking your time for improve xorgxrdp.

If you contribute to xorgxrdp, checkout **devel** branch and make changes to the branch. Please make pull requests also versus **devel** branch.