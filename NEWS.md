# Release notes for xorgxrdp v0.x.y (2022/??/??)

## General announcements
This software release is intended for use with xrdp vx.y.z

Source releases of this software will also work with versions of xrdp v0.9.x >= v0.9.17, but will need to be specifically compiled against these releases.


## New features
- Intel hardware is supported for VDPAU (#215 #216 #218) - thanks to @akarl10
- Use damage to track any lost screen changes (#186)
- Touchpad inertial scrolling is now supported (#234)

## Bug fixes

## Internal changes
- A fix was made to the GitHub CI workflow to update the package cache (#213)
- A fix was made to better support xrdp PR #1895 (#212)
- The CI build now checks Glamor compilation works (#219)

## Changes for packagers or developers

## Known issues

-----------------------