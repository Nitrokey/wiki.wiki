This page refers to **developing** of the Nitrokey while it's **usage** is described [here](https://www.nitrokey.com/start).

The firmware is written in C, the Nitrokey App is written in C++.

The requirements for developing depend on what you want to do. If you want to work on the client-side software such as the QT-based App or GnuPG you would just need a Nitrokey and the appropriate software. 


To develop on the firmware of the Nitrokey Pro series, you would need:

* Development board such as the [Olimex STM32-H103](https://www.olimex.com/Products/ARM/ST/STM32-H103/). Alternatively, get any other development board equipped with a STM32F103TB and 128KB flash.
* JTAG Adapter: [Versaloon](http://versaloon.com/shop.html) or any of the [ST-Link V2 (clones)](http://www.ebay.com/sch/i.html?_odkw=st-link&_osacat=0&_from=R40&_trksid=p2045573.m570.l1313.TR0.TRC0.H0.Xst-link+v2&_nkw=st-link+v2&_sacat=0).
* OpenPGP Card, available from [Kernel Concepts](http://shop.kernelconcepts.de/).
* The OpenPGP Card you may either solder to the dev board directly by using some wires or you get yourself a smart card jack which you solder to the dev board instead.
* Software: [ARM's official GNU tools](https://launchpad.net/gcc-arm-embedded/). Alternatively: [Keil uVision](http://www.keil.com/uvision/) (commercial), [DevkitARM](http://devkitpro.org/wiki/Getting_Started/devkitARM)