Welcome to the `XSN on Raspberry Pi 3 B/B+` wiki!

# How to set up Stakenet XSN wallet on Raspberry Pi 3 B/B+
Several Stakenet (XSN) users asked on Discord for a tutorial on how to set up the XSN wallet on a Raspberry Pi.

It didn't seem possible at first because the Raspberry Pi worked on 32-bit system (Raspbian OS), while the XSN wallet was 64-bit.

Then I learned that although it ran on 32-bit OS, the Raspberry Pi 3 had a 64-bit CPU: the quad-core ARM Cortex-A53 (ARMv8-A).

All we needed then was to find a 64-bit OS for our Raspberry Pi 3!

With the help of _Lee Nux_, a Stakenet team member, two Linux distributions were found:
* **[gentoo-on-rpi3-64bit](https://github.com/sakaki-/gentoo-on-rpi3-64bit)**, a bootable 64-bit Gentoo image for the Raspberry Pi 3 B/B+, from [sakaki](https://github.com/sakaki-).
* **[(unofficial) Xubuntu 18.04 64-bit](https://ubuntu-mate.community/t/aarch64-on-raspberry-pi-2-rev-1-2-3b-3b/16853)**, a Xubuntu installer for the Raspberry Pi 3 B/B+, proposed by [stillwinter](https://ubuntu-mate.community/u/stillwinter).

On the **Gentoo** distribution, we could only compile the **headless wallet** (**xsnd** and **xsn-cli** binaries), because of [Gentoo's unstable Qt packages for arm64](https://packages.gentoo.org/packages/dev-qt/qtcore).

Luckily, on the **Xubuntu** distribution, we managed to compile the **GUI wallet** (**xsn-qt** binary, in addition to **xsnd** and **xsn-cli** binaries).

## Guides
* Running XSN headless wallet on 64-bit Gentoo for Raspberry Pi 3 B/B+
* Running XSN GUI wallet on 64-bit Xubuntu for Raspberry Pi 3 B/B+
* Be your own TPoS merchant using your Raspberry Pi 3 B/B+

## Thanks
* I would like to thank **Lee Nux** (XSN team member) for finding the 64-bit Linux distributions for Raspberry Pi 3, for his help and for his advice.
* I would like to thank **sakaki** for his 64-bit Gentoo image for the Raspberry Pi 3, for his well-written guides, and for his precious help in configuring Gentoo.
* I would like to thank **stillwinter** for his 64-bit Xubuntu installer for the Raspberry Pi 3.




<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
