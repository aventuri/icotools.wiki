This repo is forked mainly for supporting icoboard on Allwinner Sunxi mainline chips.

The **icoprog** has been modded with support for Allwinner A10/A20 GPIOs in the memory mapped way.

Actually the binary has been tested on a Cubieboard running a buildroot environment: http://buildroot.org/

That's why in the Makefile you'll find the entries for the cross compiler on a directory that's personal to my buildroot setup.

Moreover the cabling is not that easy as the cubieboard has no "raspberry PI" compatible GPIO rail so i had to wirecable the main pins (for ICE programming), so the 8bit bidirectional bus is not actually tested.

[connection between cubieboard and icoboard](https://aventuri.github.io/img/cubieIcoboardCabling.jpg)

[video cubieboard and icoboard](https://aventuri.github.io/img/cubieIcoboardBlink.mp4)
