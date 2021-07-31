Are you new? Well, no worries this guide aims to provide you with an install guide that will change you from a non-Gentoo user to one! Alright, let's start!


**DISCLAIMER: Installing Gentoo requires dedication and an openness towards learning new things. It also requires time. Please do this in the weekend. Right, let's go!**

**Another Disclaimer: If you have issues at any point in this guide. Feel free to open an issue, I'll do my best to help you.**

# Prerequisites
You'll need:
* A surface device
* 4GB USB drive or larger
* Patience
* At least some knowledge about Linux, flashing USBs, and other things as this guide will focus on installing Gentoo.
* **External Keyboards are no longer needed. (Kernel >= 5.13)**

# Creating the bootable USB
Unlike what most people think, you **can** install Gentoo from non-Gentoo live-cd. So we'll be _using a **Manjaro** live-cd for this case as it provides a GUI and an up-to-date kernel._

1. Download [Manjaro XFCE Edition](https://manjaro.org/downloads/official/xfce/) (Download any version, except Long Term Support)
2. Flash the iso into your flash drive. (I recommend [Etcher](https://www.balena.io/etcher/) as it is simple and easy to use)
3. Eureka you've got it.

# Boot into the USB (Skip this part if you already know how)

Firstly, you will need to turn off **Secure Boot**.
1. Turn off your Surface Device.
2. Press and release the power button **_WHILE_** you hold the volume up button (F6 for Surface Laptops).
3. You should see something like this.

![Surface UEFI Screen](https://support.content.office.net/th-th/media/9d35e27b-a732-ad8d-2ce9-62be7429a5ed.png)

4. In here, click on the Security tab. And you'll see the Secure Boot option. If yours is anything other than, _Secure Boot is Disabled_, then you should click "Change Configuration". And click "None".

![Surface UEFI](https://support.content.office.net/th-th/media/70924891-d2af-34de-4102-464a1776570d.png)

5. Then, go to the Boot configuration tab. You should see something like this:

![](https://support.content.office.net/th-th/media/f9b12674-e703-9571-4d7a-9da43dee9777.png)

6. Ensure that, _"Enable Boot from USB devices"_ is on. And drag the _USB Storage_ boot option, to the top.
7. After you've done that, plug the USB that you have flashed into the surface. Then, navigate to the _Exit_ tab and click **Restart now**.
8. You should see the Manjaro Screen, select _Boot with Proprietary Software_.