# X1Plus Install Guide

Welcome to X1Plus!  We're glad to have you aboard.  This document will guide you through installing X1Plus custom firmware on your Bambu Lab X1 Carbon printer.  This guide describes how to install X1Plus for the first time; to upgrade an existing X1Plus installation, follow the steps in the [X1Plus User Manual](User-Manual).

## Step by step guide video

[Michael Laws @ Teaching Tech](https://www.youtube.com/@TeachingTech) has generously provided a step by step guide video you can use along with this documentation to install X1Plus on your printer. You can watch it here: https://www.youtube.com/watch?v=39UJQnr2Iko

## Getting started

To start, **make sure you have read and understand the [risks associated with installing X1Plus](/X1Plus/X1Plus/wiki#risks)**.<br />
You should make sure you understand that **X1Plus comes with NO WARRANTY, EXPRESS OR IMPLIED, and is provided entirely as is, with any and all faults**. You are entirely responsible for determening whether its installation and use is right for you.<br />

### Requirements:

* A Bambu Lab X1 Carbon printer connected to the Internet.  Bambu Lab X1E is not currently supported by X1Plus.
* A MicroSD card, 16GB or larger, FAT32 formatted.  High Endurance or Industrial cards are recommended.
  * Do note that many operating systems cannot format cards larger than 32GB as FAT32 with their default formatting tools. You can also format your SD card by booting OEM firmware instead of X1Plus and using the format option in the General tab.
* The latest [X1Plus Installer software](../releases) for your computer (Windows, Mac, and Linux are supported).

## Unlock your printer and get your access codes

Make sure that your printer has the latest version of Bambu Lab's Official Rootable Firmware.  To install it:

* Go to the [Third Party Firmware Plan page on the Bambu Lab web site](https://bambulab.com/third-party-firmware/plan).  Log in, accept the terms, and attach your printer to the Third Party Firmware Plan.
* Open the Bambu Handy app on your phone, and choose "downgrade".  Select the latest Official Rootable Firmware to be installed on your printer (it will have a version number between `01.06.06.55` and `01.06.99.99`).  Wait for it to install on your printer.  (If the Official Rootable Firmware does not appear in the downgrade list, you may first have to downgrade to version `01.07.04.00` before it appears.)
* On your printer, enable root SSH access.  Go to ![image](https://github.com/X1Plus/X1Plus/assets/43738861/0c8d277a-b749-44c3-b256-f8e3f46ba3ad) -> **General**, and write down the **Access Code**; this is your LAN access code.  Then, tap on **Third Party Firmware Plan**, and follow the directions to unlock your printer's firmware.  The **General** tab should look as shown below.


<img width="640"alt="a88887c7-e227-4654-b67f-1d6761c6d9f3" src="https://github.com/user-attachments/assets/fbe5e3ab-9843-416c-a15f-780f96780517" />
* Write down your root SSH password.  If it is difficult to distinguish between "1"s, "I"s, "l"s, "O"s, and "0"s, consider resetting the password until you get one that is easier to read!  The root SSH password screen should look as shown below.

<p align="center"><img src="images/8e4467fa-50a0-4823-9400-9557f97e648d.png" width=438 /></p>

You can now proceed to starting the X1Plus installation process.

## Start the X1Plus Installer on your computer

<img align="right" src="images/6812eef8-8fab-4156-92ee-ba573438230a.png" width=546>

* Before you start the installer, **make sure that you have closed all slicer software, including Bambu Studio and Orca Slicer**.  If you do not, the installer may fail to start, or may fail to detect your printer. 
* Unpack the installer bundle as appropriate for your computer, and launch the installer binary.  (On macOS, the installer has a code signature, and should launch without trouble.  On Windows, it does not, and you may need to override your system's security settings.)
* Select your printer, enter the LAN Access Code that you wrote down from above, and then enter the root password that you wrote down from above.  If everything is OK, there will be no red text.
* If you understand the risks of installing X1Plus, check the "I know installing custom firmware is risky" checkbox.  The screen should look as shown on the right.
* Click the "Install X1Plus" button.  The firmware installation process will begin; it will take a few minutes to copy files to your printer, so be patient.
* When the installer has copied files to your printer, it will instruct you to continue the process from your printer's touchscreen.

## Run the on-printer installer

* The X1Plus installation software should start on your printer, and the following screen should display, with information about the version of X1Plus firmware that is being installed.  Make sure that it displays the same version here as the one you downloaded, and then press the green install button at the bottom.

<p align="center"><img src="images/037c7ee5-cab9-4e37-842e-e21788762c81.png" width=640></p>

* A confirmation screen will appear.  Read it carefully.  If you choose "Yes!  Install X1Plus!", the installation onto your printer and SD card will begin.

<p align="center"><img src="images/c573451a-6bb9-4421-83d0-29250b367478.png" width=640></p>

* A prompt will appear to download the base firmware from Bambu Lab servers.  (Although installing X1Plus offline after rooting your printer is technically possible, it is not an officially supported flow right now.)  Tap "yes" to begin the download.

<p align="center"><img src="images/465034bc-6e37-4bfd-b3fd-6938b5ea5753.png" width=640></p>

* The firmware will download, and then the rest of the installation process will continue.  The following steps take quite a few minutes, so don't worry -- just be patient! 🙂 You can also monitor the installation progress from the computer-based installer.

<p align="center"><img src="images/9b228b9b-d5a4-4d3a-8a90-4e3cafa0387a.png" width=640></p>

* Installation should complete!  Tap on the "Reboot" button or power cycle your printer to boot into the X1Plus firmware.

<p align="center"><img src="images/078644dd-2917-4733-9dc8-7e3db9955118.png" width=640></p>

## Booting into X1Plus for the first time

After your printer reboots, you should see the following boot screen.  At this point you can boot the X1Plus firmware from the SD card (or wait for the timer to count down).  This screen also provides access to the [advanced boot menu](User-Manual#bootloader-menu) if you need it in the future.

<p align="center"><img src="images/58ee8825-be10-4d89-ae4e-d16539552b85.png" width=640></p>

If your installation is successful, the printer should load X1Plus.  (It may take a minute or two to start up.) Enjoy your enhanced printer firmware!

<p align="center"><img src="images/a9165ae5-4e8b-4ee2-8bcc-b02ee74d3ed9.png" width=640></p>

# Troubleshooting

* **Slicer or Bambu Handy app interfering.** If you launch the installer with a slicer running, you will get an error (usually `EADDRINUSE`), and the installer may not be able to detect your printer.  Close the installer, close any slicers that you have running, and then restart the installer.

* **Windows Firewall (or other firewall software).** If the installer is not able to discover your device, and you've closed all slicer software, try temporarily disabling any firewall settings on you computer and reopen the installer. Several users running Windows firewall were unable to select their device's IP in the X1Plus installer until they disabled Windows firewall.

* **Incorrect firmware version.** The X1Plus installer only supports installation on Official Rootable Firmware. [Please enroll your printer and install a compatible firmware version](#unlock-your-printer-and-get-your-access-codes).

<p align="center"><img src="images/0b2d20ca-2bb3-4774-9060-03b0efc2f7ee.png" width=60%></p>

* **Issues with discovery or LAN code denied.** If you cannot proceed in the installer after entering your LAN code, and you have already closed any slicers that are open, log out of your Bambu account on the touchscreen, log back in, and reboot the printer. Additionally, The installer uses MQTT to initiate certain steps of X1Plus' installation, so please also ensure that any applications you use that send MQTT commands to the device are disabled during installation.

* **X1Plus is already installed.** If you are looking to update X1Plus, please follow [the upgrade guide in the X1Plus User Manual](User-Manual#upgrading-x1plus).

<p align="center"><img src="images/e6d6984d-7b21-42fe-a8fe-12269d003fa0.png" width=60%></p>

* **ECONNRESET.** This is typically caused by a noisy/unreliable WiFi environment. If you can, try moving your printer closer to your router/AP (but not closer than 1m).<br />
You can also try and use "WiFi compatibility mode" by clicking the *Install* button on the installer 10 times.

<p align="center"><img src="https://github.com/X1Plus/X1Plus/assets/63362209/ee8f4784-e4c8-494f-8577-ee2493414543" width=45%></p>