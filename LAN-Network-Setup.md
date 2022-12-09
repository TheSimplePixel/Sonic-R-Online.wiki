The main thing many of you came here for is the multiplayer! So let's set that up.

## Set up network with ZeroTier
Using ZeroTier we can emulate a LAN network to play with friends.

Install ZeroTier [here](https://www.zerotier.com/download/)

Create a network by logging in [here](https://my.zerotier.com/)

**When Creating a network set IPv4 Auto-Assign to 192.168.192.***

![image](https://user-images.githubusercontent.com/42420434/206628020-c9a82c50-b2a3-4fe5-a4a8-bee858a3a40e.png)

Have you and your friends join that network in ZeroTier by accessing it from the Tray.

![image](https://user-images.githubusercontent.com/42420434/206618013-dd6656df-acdb-4de5-ab77-c8f9918d0adf.png)

Enter your 16 digit network code and have your friends do the same.

![image](https://user-images.githubusercontent.com/42420434/206618247-59b70ae3-85b5-410b-9427-e56c98bba43a.png)

You need to allow each user to actually join for their IP to be generated, check the checkmark when their client connects and make sure to give them a nickname to know who is who!

![image](https://user-images.githubusercontent.com/42420434/206630691-19bdc3b0-b690-4dfb-ab67-225066911f0f.png)

#  **Important: We need to allow ZeroTier through the windows firewall**

A problem with ZeroTier that many have is that _it simply doesn't work after a correct install._

To fix this you can do two options manual or automatic.

## Automatic ZeroTier Firewall
Simply launch ZeroTierPatch.bat and **run as administrator**

![image](https://user-images.githubusercontent.com/42420434/206628456-96224697-888a-4d55-9d60-4faa3776d15a.png)

![image](https://user-images.githubusercontent.com/42420434/206628379-3360f635-db0a-4ede-b41d-3a0e4f755354.png)

## Manual ZeroTier Firewall
Search '_Firewall_' and click on Windows Defender Firewall.

![image](https://user-images.githubusercontent.com/42420434/206618847-b06f9116-066e-4ddf-90fb-a8258464be6f.png)

Open Advanced Settings.

![image](https://user-images.githubusercontent.com/42420434/206618900-9f521bf7-c514-4185-a5b3-cd05164f4c17.png)

Navigate to Inbound Rules and Create a new rule.
Select Custom.

![image](https://user-images.githubusercontent.com/42420434/206628587-d7e47b8c-1a26-4652-8460-2f0d873cf48a.png)

All programs.

![image](https://user-images.githubusercontent.com/42420434/206628667-76389635-3065-4a54-8c23-ec9ed91d29ec.png)

Skip and continue.

![image](https://user-images.githubusercontent.com/42420434/206628691-fdf87f41-7964-40ff-8632-44cdc625b944.png)

Enable Remote Addresses.

![image](https://user-images.githubusercontent.com/42420434/206628630-26d59bbb-dbe9-401b-946b-ee31d19b67fe.png)

Select the range 
From: 192.168.192.1
To: 192.168.192.254

![image](https://user-images.githubusercontent.com/42420434/206628737-99b6b8dd-0b34-45d7-b38c-396b3525c90d.png)

Continue and name your firewall rule anything (example: ZeroTier)