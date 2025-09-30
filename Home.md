<a href="https://play.google.com/store/apps/details?id=uk.me.coveycrump.android.VMXSerialRemote&pcampaignid=web_share">
 <img height="50" alt="image" src="https://github.com/user-attachments/assets/4e668682-74b4-4e99-bfc0-c693ba49e169" />
</a>

You can find the application on [Google Play](https://play.google.com/store/apps/details?id=uk.me.coveycrump.android.VMXSerialRemote&pcampaignid=web_share) or you can directly [download the APKs](https://github.com/JamesCC/VMX-Serial-Remote/releases).

The _VMX Serial Remote_ Android App is not endorsed by Roland, and is not an official Roland product. It was written by a Sound Technician looking to solve a simple problem, and is provided free of charge.

---

# V-Mixer Controller for Android

<img align="right" height="300" alt="system_m300_baspm5_main_gal" src="https://github.com/user-attachments/assets/fe4d86f1-d725-4fe1-97d7-bac5cd5c0798" />

Roland's [V-Mixer desks](https://proav.roland.com/global/solutions/v-mixing_system/consoles/) are professional grade sound mixing equipment used for live performances, providing a control surface on the mixing desk itself but being digital, also has facilities for being controlled remotely.

These are widely used in Places of Worship and small theatres.  They are starting to become a little dated, but they are well-respected and very reliable.
<br clear="right" />

<img align="left" width="234" height="176" alt="roland-m300_rear serialport" src="https://github.com/user-attachments/assets/acecc617-4cc6-460c-a859-411b63aed364" />

_VMX Serial Remote_ is an Android App that connects indirectly to the RS-232C serial port, on the back of the Mixer, via either Wifi or Bluetooth. 

The Mixers do not have support for Wifi or Bluetooth in-built so you will need some (inexpensive) equipment.  Full details on how to achieve this is below.
<br clear="left" />

## The Android Application features
- A Simple User Interface - designed for small screens for Phones or Tablets
- See at a glance fader levels, and quickly Mute/Unmute channels
- Alter individual channel settings (fader level, gain, phantom power, filtering...)
- Alter monitor mixes - several users can connect to one mixer to alter their own feeds
- Access control - let musicians alter their own monitors, but not the main mix

<p align="center">
  <img height="480" alt="4inchMainDual" src="https://github.com/user-attachments/assets/d0f2aab0-2f77-4793-af70-893e8e5aeaa4" />
  &nbsp;&nbsp;&nbsp;
  <img height="480" alt="10inchMain" src="https://github.com/user-attachments/assets/ad5967ca-cffc-420e-b3a7-328eb86ce718" />
</p>

# Connect via WiFi - VMX Proxy (recommended)

**Mixer Serial Port connected to a PC or Device running a Python script.  App connects over WiFi.  Multi User.**

Requirements:
- _VMX Serial Remote_ - Android App running on an Android phone or tablet
- a [Raspberry Pi](http://www.raspberrypi.org/) or Laptop / PC on a WiFi Network
- a [USB serial port adapter](https://www.google.com/search?q=rs232+to+usb)
- The Python [VMX Proxy Script](https://github.com/JamesCC/VMXProxyPy) (free - open source)
- [9pin Null Modem Lead](https://en.wikipedia.org/wiki/Null_modem)

A simple install that involves a few stages.  Once set up, it is very easy to add new phones or tablets, and has a good range.  It can be configured as a service that is automatically started when the PC or Raspberry PI is turned on.

Multiple devices running the app can control the mixer (e.g. Musicians). Communication speed is FAST (due to accelerations done in the script).

<p align="center">
  <img height="480" alt="VMX Proxy Connections" src="https://github.com/user-attachments/assets/dde97da7-d105-4b42-88fb-e97eb7563567" />
</p>

# Connect via Bluetooth

**Mixer serial port connected to a Bluetooth adapter.  The App will connect using Bluetooth.  Single User Only.**

Requirements:
- _VMX Serial Remote_ Android App running on an Android phone or tablet
- [Bluetooth RS232 Adapter](https://www.amazon.co.uk/DSD-TECH-SH-B23A-Bluetooth-Converter/dp/B07FP6NZB7) supporting Bluetooth 2.0 SPP.  If your soldering skills are up to it, you can also build one using [HC-06 Bluetooth Module](https://www.google.com/search?q=bluetooth+HC-06) with a [TTL to RS232 convertor](https://www.google.com/search?q=ttl+to+rs232) and a 5v USB supply.
- [9pin Null Modem Lead](http://www.amazon.co.uk/s/?url=search-alias%3Daps&field-keywords=DB9+null+modem+cable&Go=Go)

No infrastructure required, but has a limited range (often 100m quoted range is more like 15m).  It has the disadvantage of being 1:1, meaning only one device can control the mixer.  The communication speed is medium.

<p align="center">
  <img height="200" alt="BT-232B-E" src="https://github.com/user-attachments/assets/c4f5545a-52df-46bc-88a3-ad697aec4b58" />
  &nbsp;&nbsp;&nbsp;
  <img height="200" alt="HC-06" src="https://github.com/user-attachments/assets/0f296215-b57e-4ede-ae63-8f13b690eac3" />
</p>

