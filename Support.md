Click for the [FAQ / How To...](#how-do-i) or follow the user guide below.

# User Guide

<img align="left" height="240" alt="Screenshot" src="https://github.com/user-attachments/assets/5956aa9f-83be-4083-b75e-f03d5bf2eb4f"/> Use the triple vertical dots to access the menu.

In settings, you can configure your connection whether you are using Bluetooth or VMX Proxy (WiFi).

If you have chosen auto-connect in the settings, it will connect automatically.  Otherwise, select Connect to start the connection.
Once a successful connection is made, the Input list will populate.
<br clear="left"/><hr>

<img align="left" height="240" alt="Screenshot" src="https://github.com/user-attachments/assets/bf27be65-211d-414a-ace5-27bdc98ea68e" />
Use the Refresh Icon to update all the inputs to show the current state of the Mixer.
The Settings Menu has an auto-update option to refresh every 30 seconds automatically.
<br clear="left"/><hr>

<img align="left" height="240" alt="Screenshot" src="https://github.com/user-attachments/assets/5d2663a6-24b2-4061-8931-5d33ec631811" />
The pull-down menu at the top left lets you choose the output of the displayed mix of inputs.

MAIN is the master output feed to the "house" speakers, but you can also select AUX feeds, typically used for Foldback speakers on stage.
<br clear="left"/><hr>

<img align="left" height="240" alt="Screenshot" src="https://github.com/user-attachments/assets/df9d0581-28f7-4e05-83c3-5cacf0c035f6" />
MUTE will turn off a channel, preventing it going to any output.

LIVE means the channel is able to be output depending on the fader level.
<br clear="left"/><hr>

<img align="left" height="240" alt="Screenshot" src="https://github.com/user-attachments/assets/51a14aa6-dec6-4684-b794-fe74cdb0d484" />
If the text is grey and the LIVE faders are white, then the faders are locked.

The MUTE buttons are still available.

If you press and hold the middle of the screen when the faders are locked, you can unlock them. The text then turns bright white, and the LIVE faders turn blue.  It is possible to disable this feature for certain users when using VMX Proxy.
<br clear="left"/><hr>

<img align="left" height="240" alt="Screenshot" src="https://github.com/user-attachments/assets/65a50f1d-312a-43a3-9549-3848e7c009f0" />
Press the left side of the Fader to reduce its volume.
<br clear="left"/><hr>

<img align="left" height="240" alt="Screenshot" src="https://github.com/user-attachments/assets/86751b74-50ab-465a-bb4e-bf74746290d5" />
Press the right of the Fader to increase its volume.  

Press and hold the middle of the screen to lock the faders again.
<br clear="left"/><hr>

<img align="left" height="240" alt="Screenshot" src="https://github.com/user-attachments/assets/781792fa-893a-402a-ba36-3930ef9d87c4" />
To access the detailed "Input Adjustment" page, press the dB figure.  

It is possible to disable this feature for certain users when using VMX Proxy.
<br clear="left"/><hr>

<img align="left" height="240" alt="Screenshot" src="https://github.com/user-attachments/assets/f47a5026-2eeb-49da-b8cf-6f7fffcbbe76" />
The "Input Adjustment Page" allows you to quickly set the master fader level by offering four buttons: OFF, background volume (-20dB), normal volume (0dB), and maximum (+10dB). 

Alternatively, you can just press and slide your finger to the correct level.  The volume will adjust when you release your finger from the screen. 

You can also control the inputs fader for a given AUX output.  You choose which AUX output you affect by clicking the number at the right.
<br clear="left"/><hr>

<img align="left" height="240" alt="Screenshot" src="https://github.com/user-attachments/assets/b6ab0cb1-6ac8-4929-af96-b73ddb805295" />
Click the "Lock" toggle button to enable the bottom panel.  

These are guarded to prevent them being accidentally adjusted.  When the lock is off, the panel will be enabled for adjustment.
<br clear="left"/><hr>

<img align="left" height="240" alt="Screenshot" src="https://github.com/user-attachments/assets/e85aaae1-fbc0-4afe-ae57-fc596a8914c6" />
The bottom panel, lets you adjust the gain, Pad, Phase, EQ and Phantom Power.

Adjusting Phantom Power will cause loud Pops - so use the MUTE/LIVE button at the top right disable the input before you adjust this.
<br clear="left"/><hr>


# Settings and Preferences

<img align="left" height="640" alt="Screenshot_20251001-114249" src="https://github.com/user-attachments/assets/f8174467-b7a9-45e6-91e8-4de9bfbb2a31" />

## General Settings

**VMixer Model** - choose which Roland V-Mixer model you have M200i, M300, M380, M400, M480.  This sets the number of channels.

**Connection Mode** - Bluetooth, WiFi to Networked Serial Server (not recommended), WiFi to VMX Proxy (recommended).

**Automatically Connect** - connect at startup.

**Auto Channel Update** - every 30 seconds, refresh the channel settings in case adjustments are made directly on the mixer.

**Default to Main Output** - startup with the output channel adjustments affecting the MAIN (house) channel, rather than AUX channels.

**Fader Lock** - lock the faders at startup, unlock by pressing and holding in the center of the screen.

<br clear="left"/><hr>

<img align="left" height="640" alt="Screenshot_20251001-114259" src="https://github.com/user-attachments/assets/f9193475-f1d0-43e3-ae1a-aacc5365f6bc" />

## Network Settings

**Search for Server** - tick to use Bonjour/nDNS to search for servers on the network (avoids entering a fixed IP).  Note, this can be blocked by firewalls and requires setting up on the device hosting the server.

**Server IP Address** - provide a fixed IP for the VMX Proxy if not searching for a server (or Networked Serial Server).

**Server IP Port** - typically 10000.  Must match the VMX Proxy server (or Network Serial Server).

**Server Passcode Enabled** - enable passcode code access to the VMX Proxy server (see `passwords.txt` to configure).  The server can support multiple passcodes to distinguish users.

**Server Passcode** - passcode to use.

## Debug / Advanced Features

**Prevent access to Input Setting** - restrict app to only the channel overview screen.  This simplifies the interface, perhaps for a musician's control of their own mix.

**Manual Command Entry** - enable text box entry of VMX Serial Protocol commands (note leading `<stx>`, and trailing `;` are added)

<br clear="left"/><hr>


# How do I...

## How do I try the app out without a Mixer?
You can set up a simulation to try the App out which can be run on a laptop or PC and pretends to be a Mixer.  You should be able to use all the features of the application.

## How do I refresh the screen with the current mixer settings?
At the top right of the Main Screen, there is a circular arrow icon with a dot in it. Clicking this will refresh the screen with the current mixer settings. Note there is a control in the settings menu to allow automatic refresh of the app every 30 seconds.

## How do I select Monitor Outputs?
At the top left of the Main Screen, there is a pull-down menu where you will be able to select the relevant AUX output.

## How do I change the Fader settings on the Main Screen?
By default, the faders are locked to prevent accidental adjustments.  Press and hold the area of the screen where the fader levels are shown, the text will turn brighter and the fader levels blue (from grey).  Adjust the levels downward by tapping at the left end of the fader level indicator, and adjust upward by tapping at the right of the fader level indicator.  This assumes that VMX Proxy has not been configured to deny you access (see below).

## How do I access Phantom Power settings, Gain, Padding, etc?
Press the number (decibel) to the right of the screen for the corresponding input.  This will take you to the Input Adjustment Screen.  This assumes that VMXProxy has not been configured to deny you access (see below).

## How do I mute just one output?
Unfortunately, you cannot do this on the App.  For future revisions, we may consider offering master output level control (MAIN, AUX1, AUX2, etc.). However, in general, this is not a high-priority task, as it is done infrequently.

## How do I adjust Filtering / Graphic Equaliser?
Sadly, you can't.  The mixer does not provide access to the filtering controls.  I really wanted this feature.

## How do I adjust MTX output levels?
This is not provided by the App.  MTX configuration is complicated and would reduce the simplicity of the GUI.

# Connection Issues
## "Search for Server" option.
This uses Network Discovery Protocols, which are sometimes blocked by routers.  Connecting by specifying an IP address is likely to be more dependable.  DHCP is usually okay, as most modern routers assign an IP addresses derived from the source MAC address, so the IP address doesn't change even when restarting the router.

## Dropped connections.
If the App does not get a response after 2 attempts of issuing a command - it will drop the connection.  If you are likely to walk out of range, turn off the "Automatic Update" option in the settings, and then communication should only occur in response to a button press.

## Putting the App in the background.
The application will remain connected when the device's screen is off, or if you start another app.  It will automatically reconnect should the Android Operating System decide to sleep the application.
 
## Closing the App.
The application will close the connection when the back button is pressed from the Main Screen (or the user chooses Disconnect from the menu).  The settings menu offers a feature to automatically connect upon starting the application.

# VMX Proxy - Access Control

## Do I need a passcode? (PIN)
VMX Proxy without a passcode list does not restrict user access at all.  You are solely reliant on the Wi-Fi access security.

## "ERR:6 - Unknown Error (Passcode incorrect?)" Message.
If you are connecting to VMX Proxy then this is because the application's passcode does not match its list of accepted passcodes.  This is set up in the Settings menu and in VMX Proxy's passcode list file.

## Passcodes.
From version 1.6 of the App - you must use a passcode (a series of numbers), letters & punctuation are no longer allowed.

## Setting Access Restrictions
Access Restrictions are set by the passcode list supplied to VMX Proxy (see passcodes.txt file in the VMX Proxy installation directory for more information).  

You can limit access by:
1. Stopping users from getting into the Input Adjustment Screen (this is global - regardless of output setting)
2. Disabling fader change on a specified AUX output from the Main Screen.  Note that the user can still access the Input Adjustment screen if this has not been disabled (option 1).
3. Disabling fader change on the MAIN output from the Main Screen.  Note that the user can still access the Input Adjustment screen if this has not been disabled (option 1).
4. Disabling the MUTE button on the Main Screen (visible on all outputs) - the button is only available if the user is allowed to change faders for the MAIN output on the Main Screen (option 3)

Please note - Passcodes are sent in the clear over the network.  Their primary purpose is to identify groups of users and provide rudimentary protection against accidental connections.  I strongly advise limiting access to your Wi-Fi network to users you can trust.