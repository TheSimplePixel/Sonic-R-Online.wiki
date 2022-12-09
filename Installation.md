## Install Game Files
1. Once you get your hands on an ISO or CD, file mount the disk and extract all files onto any part onto any disk you own that's not the CD-DISK. (Example: C:)
2. Click Properties on SETUP.EXE and go to Properties and select compatibility mode for Windows 98.
![image](https://user-images.githubusercontent.com/42420434/206615632-c40a4180-7ce2-439d-b5e0-c885e926f3a8.png)
3. Run Setup.exe and type in where you want to install your game manually (copy and paste doesn't work)

## Install the Patch
You can either use the zip file or MSI installer to install the patch to the same folder you installed the original game content.
You can find them in the releases tab.

## Install Inmm (Handles audio)
1. Install Inmm [here](https://cryo.jp/_inmm/) and click on the latest version to install.

![image](https://user-images.githubusercontent.com/42420434/206616141-eef31c66-cea7-40a3-a43a-f5108d2fa750.png)

2. Run the installer (you can uncheck shortcuts as you will not need to directly run this application)

## Configure dgVoodo (Handles graphics)
1. Run DgVodooCpl.exe (In the game directory you chose and extracted the patch to) 
2. Select Full Screen and set the scaling mode to Stretched 4:3 aspect ratio.

![image](https://user-images.githubusercontent.com/42420434/206616415-4950ac1a-3493-444e-8279-8c9fcd6ec4fe.png)

3. Click the DirectX tab and uncheck dgVoodoo Watermark.

![image](https://user-images.githubusercontent.com/42420434/206616347-1d79a5d9-6028-4c9c-b9ad-80d8a26aeef2.png)

## ISO
You require an ISO file to play the game due to verification and installation. [You can turn a CD-ROM or Disk of Sonic R into an iso](https://wincdemu.sysprogs.org/tutorials/create/).
Once you have your ISO of the 1998 copy, place the iso into the folder named "iso" in your game directory and name it "sonicr.iso"

## You're all set to play!
Make sure to use launch.bat to launch the game and you're good!
If you have problems with input or you cannot hit your up arrow, delete dinput.dll and spam click your desktop as the game launches this allows the game to register your game input. (dinput usually fixes this).

(If this doesn't work for you, you can use something like dxwnd to hook the input but that's up to you)
