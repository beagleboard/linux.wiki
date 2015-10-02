This is the home of the official BeagleBoard and BeagleBone kernels. Priority is given to getting things in the Linux kernel mainline, but we ship with these kernels with additional features and testing. The goal is to minimize the deltas over time.

## To Build for Beaglebone Black

Check out the branch or tag you want to build:

	$ git checkout 4.1.4-ti-r9

Then issue the following two commands:

	$ make ARCH=arm bb.org_defconfig

	$ make ARCH=arm CROSS_COMPILE="bin/arm-" KBUILD_DEBARCH=armhf KDEB_SOURCENAME=linux-upstream KDEB_CHANGELOG_DIST=unstable LOCALVERSION=-cross KDEB_PKGVERSION=1cross deb-pkg
