(This is a draft of xorgxrdp's bran-new README)

# xorgxrdp 

## Overview
**xorgxrdp** is a collection of modules to be used with the pre-existing Xorg install to make the X server act like X11rdp. Unlike X11rdp, you don't have to recompile the whole X Window System. Instead, additional drivers are installed to a location where the existing Xorg installation would pick them.

## Compiling 
### Pre-requisites

Make sure basic build tools like
 * autoconf
 * automake
 * gcc
 * libtool
 * make
 * pkgconfig

are installed. In addition to these build tools, 

 * xserver-xorg-dev
 * nasm

## Contributing

First off, thanks for taking your time for improve xorgxrdp.

If you contribute to xorgxrdp, checkout **devel** branch and make changes to the branch. Please make pull requests also versus **devel** branch.