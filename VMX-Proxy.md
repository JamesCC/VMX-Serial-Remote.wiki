The source code and releases can be found [here](https://github.com/JamesCC/VMXProxyPy).  This includes an installer for Windows.

# What is it?

<img align="right" height="400" alt="vmxproxy_connections" src="https://github.com/user-attachments/assets/f981ace0-4039-45a1-a9b8-ce0c1d6cde67" />

The Mixer talks a simple text protocol through the RS-232C interface.  Simply put, VMX Proxy acts as a network to an RS-232C bridge.

The Android App [VMX Serial Remote](https://play.google.com/store/apps/details?id=uk.me.coveycrump.android.VMXSerialRemote&pcampaignid=web_share) - can use it to gain access to the V-Mixer over a WIFI network.  It is optimised for the V-Mixer protocol to make it much faster than a normal serial port terminal server. It also allows multiple apps to connect to one mixer (potentially with different degrees of control).

It is intended to be run on a PC or Single Board Computer (like a Raspberry Pi) connected to the same WiFi network as the Android phone or table running the App.

Being Python it is very portable, so could be used on mini Linux devices, such as a [Raspberry Pi](http://www.raspberrypi.org/). This makes a nice little box, that can be tucked out of the way behind the mixer requiring no user interaction.

It comes as an simple installer for Windows (see above), and can also be installed on Linux and OSX.

# Simulating to try out the App

The mixer is an expensive bit of kit, and it is not practical to do all your testing with it. Therefore, it was clear that a simulator would be necessary. This is how VMX Proxy began its life as a V-Mixer simulator.

The simulator allows you to try out the App before setting up a V-Mixer and purchasing any other equipment.  It can be run on any PC on a home wireless network.  It is a selectable mode of VMX Proxy, and Android App knows no difference between the simulator and a real mixer.

To use the simulator, you'll need to go to the App settings page and set the IP address, the default port should be correct (10000).  Assuming an unchanged passcodes.txt file, set the pincode to `9876` for unrestricted access, or `1234` for an example of restricting to only altering AUX settings.

# Proxy Mode and Speeding up Commands

VMX Proxy was created when it was observed that serial redirector applications were too slow for passing commands.  The long round-trip delay for commands and their responses over a network makes the experience very sluggish.

VMX Proxy accelerates commands by allowing the concatenation of query commands sent over WiFi, so that multiple commands can be sent in a single TCP/IP packet. These are then broken up by VMX Proxy and sent individually to the mixer with the comparatively quick round-trip time of the serial line, before the responses are passed back en masse via another single TCP/IP packet. The key point is that delays typically occur when sending data over the network, rather than on the serial line. By doing this, the overall delay is significantly reduced, making the app more responsive.

You don't need to worry about the details of this; all this happens for you, you just see faster performance.

# The Underlying V-MIXER Protocol

For the curious, here is a diagram of what the VMX Proxy is doing:

<img width="650" alt="ProtocolWithVMXProxy" src="https://github.com/user-attachments/assets/1104d07f-8031-4a0f-94dc-19ab051e2d7f" />
<br clear="right">

The commands follow a simple text format.  Command, response.  The mixer is always a client.

The original Roland V-MIXER RS-232C Protocol PDF is now hard to find on the web, but here is a copy: [V-Mixer_RS-232C_v21_e01.pdf](https://github.com/JamesCC/VMXProxyPy/blob/master/docs/V-Mixer_RS-232C_v21_e01.pdf)

At the bottom of the App settings page there is a manual entry setting you can enable.  This allows you to type commands manually.  Note, the `stx` and `;` are added for you.