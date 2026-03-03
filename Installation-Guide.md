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


<img width="640" alt="a88887c7-e227-4654-b67f-1d6761c6d9f3" src="https://github.com/user-attachments/assets/fbe5e3ab-9843-416c-a15f-780f96780517" />

* Write down your root SSH password.  If it is difficult to distinguish between "1"s, "I"s, "l"s, "O"s, and "0"s, consider resetting the password until you get one that is easier to read!  The root SSH password screen should look as shown below.

<img width="438" alt="8e4467fa-50a0-4823-9400-9557f97e648d" src="https://github.com/user-attachments/assets/8a7af01c-1109-4f66-9b98-035518a049c8" />

You can now proceed to starting the X1Plus installation process.

## Start the X1Plus Installer on your computer

<img align="right" img width="546" alt="6812eef8-8fab-4156-92ee-ba573438230a" src="https://github.com/user-attachments/assets/06a9bd48-f660-4620-bf93-c0ea90bb852d" />

* Before you start the installer, **make sure that you have closed all slicer software, including Bambu Studio and Orca Slicer**.  If you do not, the installer may fail to start, or may fail to detect your printer. 
* Unpack the installer bundle as appropriate for your computer, and launch the installer binary.  (On macOS, the installer has a code signature, and should launch without trouble.  On Windows, it does not, and you may need to override your system's security settings.)
* Select your printer, enter the LAN Access Code that you wrote down from above, and then enter the root password that you wrote down from above.  If everything is OK, there will be no red text.
* If you understand the risks of installing X1Plus, check the "I know installing custom firmware is risky" checkbox.  The screen should look as shown on the right.
* Click the "Install X1Plus" button.  The firmware installation process will begin; it will take a few minutes to copy files to your printer, so be patient.
* When the installer has copied files to your printer, it will instruct you to continue the process from your printer's touchscreen.

## Run the on-printer installer

* The X1Plus installation software should start on your printer, and the following screen should display, with information about the version of X1Plus firmware that is being installed.  Make sure that it displays the same version here as the one you downloaded, and then press the green install button at the bottom.

<p align="center"><img width="640" alt="image" src="https://github.com/user-attachments/assets/17da6390-8c1f-4d2e-8cef-47b3633bf941" /></p>

* A confirmation screen will appear.  Read it carefully.  If you choose "Yes!  Install X1Plus!", the installation onto your printer and SD card will begin.

<p align="center"><img width="640" alt="image" src="https://github.com/user-attachments/assets/ffaad70f-0f9b-4c7a-8bb7-be56b48d4a64" /></p>

* A prompt will appear to download the base firmware from Bambu Lab servers.  (Although installing X1Plus offline after rooting your printer is technically possible, it is not an officially supported flow right now.)  Tap "yes" to begin the download.

<p align="center"><img width="640" alt="image" src="https://github.com/user-attachments/assets/3f323b5d-cdbf-4941-b022-411926799bfc" /></p>

* The firmware will download, and then the rest of the installation process will continue.  The following steps take quite a few minutes, so don't worry -- just be patient! 🙂 You can also monitor the installation progress from the computer-based installer.

<p align="center"><img width="640" alt="image" src="https://github.com/user-attachments/assets/76cbdce8-cb67-4e87-97fa-f44f0a6cd419" /></p>

* Installation should complete!  Tap on the "Reboot" button or power cycle your printer to boot into the X1Plus firmware.

<p align="center"><img width="640" alt="image" src="https://github.com/user-attachments/assets/b618b99b-cd8b-40c0-bee3-d41ab5a51349" /></p>

## Booting into X1Plus for the first time

After your printer reboots, you should see the following boot screen.  At this point you can boot the X1Plus firmware from the SD card (or wait for the timer to count down).  This screen also provides access to the [advanced boot menu](User-Manual#bootloader-menu) if you need it in the future.

<p align="center"><img width="640" alt="image" src="https://github.com/user-attachments/assets/33594809-af08-41a8-b8d6-6f8c2595ed04" /></p>

If your installation is successful, the printer should load X1Plus.  (It may take a minute or two to start up.) Enjoy your enhanced printer firmware!

<p align="center"><img width="640" alt="image" src="https://github.com/user-attachments/assets/24c55ee7-8759-46cb-8fda-57a45c1876bb" /></p>

# Troubleshooting

* **Slicer or Bambu Handy app interfering.** If you launch the installer with a slicer running, you will get an error (usually `EADDRINUSE`), and the installer may not be able to detect your printer.  Close the installer, close any slicers that you have running, and then restart the installer.

* **Windows Firewall (or other firewall software).** If the installer is not able to discover your device, and you've closed all slicer software, try temporarily disabling any firewall settings on you computer and reopen the installer. Several users running Windows firewall were unable to select their device's IP in the X1Plus installer until they disabled Windows firewall.

* **Incorrect firmware version.** The X1Plus installer only supports installation on Official Rootable Firmware. [Please enroll your printer and install a compatible firmware version](#unlock-your-printer-and-get-your-access-codes).

<p align="center"><img width="60%" alt="image" src="https://github.com/user-attachments/assets/3b570fb8-0801-4724-aa0a-f6e61f16fe49" /></p>

* **Issues with discovery or LAN code denied.** If you cannot proceed in the installer after entering your LAN code, and you have already closed any slicers that are open, log out of your Bambu account on the touchscreen, log back in, and reboot the printer. Additionally, The installer uses MQTT to initiate certain steps of X1Plus' installation, so please also ensure that any applications you use that send MQTT commands to the device are disabled during installation.

* **X1Plus is already installed.** If you are looking to update X1Plus, please follow [the upgrade guide in the X1Plus User Manual](User-Manual#upgrading-x1plus).

<p align="center"><img width="60%" alt="image" src="https://github.com/user-attachments/assets/4d3e38fb-95e7-4454-8206-e36401206c85" /></p>

* **ECONNRESET.** This is typically caused by a noisy/unreliable WiFi environment. If you can, try moving your printer closer to your router/AP (but not closer than 1m).<br />
You can also try and use "WiFi compatibility mode" by clicking the *Install* button on the installer 10 times.

<p align="center"><img src="https://github.com/X1Plus/X1Plus/assets/63362209/ee8f4784-e4c8-494f-8577-ee2493414543" width=45%></p>