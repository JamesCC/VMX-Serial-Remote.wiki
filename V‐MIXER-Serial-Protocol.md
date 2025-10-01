# Introduction

The serial port interface is well described in the [M300/M400 V-Mixer RS-232C Reference](http://proav.roland.com/products/m-400/support/). If the link is stale, find a copy [here](https://github.com/JamesCC/VMXProxyPy/blob/master/docs/V-Mixer_RS-232C_v21_e01.pdf).

<img align=left height="568" alt="ProtocolOverBluetooth" src="https://github.com/user-attachments/assets/3a86198a-5148-4a75-aed9-89d64b9c1998" />

The protocol is pretty simple. The mixer acts purely as a client so that the controller will issue a command, and the mixer will give a response. 

The mixer will never send a message that is not prompted by a command from the controller. Effectively, the serial lines operate in half-duplex mode, which can lead to latency if the round-trip times are long (consider the "ping" delay experienced in online gaming). 

All commands start with <stx> (Start of TeXt, i.e. an 0x02 byte) followed by a three-character command, and then typically a colon, the input to be affected in the form of a decimal digit prefixed with I (for Input), a comma, and a number of parameters depending on the command. Lastly, the command is terminated by a semicolon; no newline is needed (but won't harm).

An example is this, a command which sets the fader of input 5 to -20db...

     remote sends: <stx>FDC:I5,-20.0;
    mixer returns: <ack>

The responses are either <ack> (an 0x06 byte) if the command was accepted and there is no information needing to be returned (as in the above case), or it will be a response string in a similar form to the command. 

For example...

     remote sends: <stx>MUQ:I5;
    mixer returns: <stx>MUS:I5,0;

This is a status command requesting the status of the mute for input 5. The response indicates it is muted (the `,0` and it would be `,1` if it were muted).

Waiting for an <stx> is a good feature. It means all sorts of junk can be sent, and the mixer will ignore them until it sees a <stx>. The Bluetooth adapter, for example, prints out messages when a connection is made or broken. Thankfully, these are dutifully ignored by the mixer.

<br clear=left>

# Summary of Commands

This is a quick reference sheet of the most useful commands that the app can utilise.  

Key... (the ranges of inputs / aux channels will vary between mixers)

    <i>     I1-I48, U1-U48,
    <I>     I1-I48, U1-U48, MAL, MAR, MAC
    <a>     AUX1-AUX16
    <m>     MTX1-MTX4
    <p>     Input Patchbay Port
    <stx>   0x02
    <ack>   0x06

## Control Commands

All commands are prefixed with <stx> (the 0x02 byte) - not shown here. These commands all end in "C" and result in a change on the mixer (responses are also shown, which are always <ack>, i.e. 0x06)...


    Phantom power...        PTC:<i>,<0..1>;  <ack>
    j (phase)...            PSC:<i>,<0..1>;  <ack>
    Preamp gain setting...  PGC:<i>,<0..1>,<-65.0..10.0>;  <ack>
    HP Filter on/off...     FLC:<i>,<0..1>;  <ack>
    Gate on/off...          GTC:<i>,<0..1>;  <ack>
    EQ on/off...            EQC:<I>,<0..1>;  <ack>
    Comp/limiter on/off...  CPC:<I>,<0..1>;  <ack>
    PAN...                  PNC:<I>,<L63..C..R63>;  <ack>
    Mute on/off...          MUC:<I>,<0..1>;  <ack>
    Fader level...          FDC:<I>,<INF..-80.0..10.0>;  <ack>
    Relative fader level... RFC:<I>,<-99.9..99.9>;  <ack>
    AUX send setting...     
      AXC:<I>,<a>,<INF..-80.0..10.0>,<L63..C..R63>;  <ack>
    MATRIX send setting...  
      MXC:<I>,<m>,<INF..-80.0-10.0>,<L63..C..R63>;  <ack>

## Request Commands

These commands all end in "Q" and are querying the status of the mixer (responses are also shown, and note that all end with "S" - think Set). All commands and responses are prefixed with <stx> (the 0x02 byte) - not shown here...

    Channel Name Request... CNQ:<I>;  CNS:<I>,"NAME..";
    Input patchbay...       PIQ:<i>;  PIS:<i>,<p>;
    Phantom power...        PTQ:<i>;  PTS:<i>,<0..1>;
    j (phase)...            PSQ:<i>;  PSS:<i>,<0..1>;
    Preamp gain setting...  PGQ:<i>;  PGS:<i>,<0..1>,<-65.0..10.0>;
    HP Filter on/off...     FLQ:<i>;  FLS:<i>,<0..1>;
    Gate on/off...          GTQ:<i>;  GTS:<i>,<0..1>;
    EQ on/off...            EQQ:<I>;  EQS:<I>,<0..1>; 
    Comp/limiter on/off...  CPQ:<I>;  CPS:<I>,<0..1>;
    PAN...                  PNQ:<I>;  PNS:<I>,<L63..C..R63>;
    Mute on/off...          MUQ:<I>;  MUS:<I>,<0..1>;
    Fader level...          FDQ:<I>;  FDS:<I>,<INF..-80.0..10.0>
    AUX request...
      AXQ:<I>,<a>;  AXS:<I>,<a>;
    MATRIX request...
      MXQ:<I>,<m>;  MXS:<I>,<a>;

## Others

Some extra commands that don't fit into the above categories...

    Version Query...        VRQ;  VRS:1.010,1.010,1.010;
    Current Scene...        SCQ;  SCS:<000..299>,"Scene_name_upto_16";
    Scene recall...         SCC:<000..299>;  <ack>
    Relative scene recall.. RSC:<-299..299>;  <ack>
    Scene store...          SSC:<000..299>,"Scene_name_upto_16";  <ack> 
    REAC connection...      RCQ:<A..B>;  RCS:<A..B>,<0..2>

This is not an exhaustive list; it is intended to give you an idea. There are others. For example, in newer firmwares, there is the ability to affect the playback and recording facilities from USB. Refer to the specifications at the top of the page for a comprehensive list.

## Errors

And when things go wrong, these error responses are given...

    ERR:0          Syntax Error
    ERR:2          Busy Error (console lock)
    ERR:5          Parameter Out of Range
    ERR:6          Other Error (scene is locked)
 
    ERS:0          Internal Fan has stopped
    ERS:1          Battery is low
    ERS:10         RS232C frame rate error
    ERS:11         RS232C parity error
    ERS:12         RS232C receive buffer full error
    ERS:99         Abnormal Stop
    EPS:<A..B>,0   REAC port - internal fan has stopped
    EPS:<A..B>,1   REAC port - abnormal interior temperature
    EPS:<A..B>,2   REAC port - transmission Error

# Communicating over a Network

## One Message at a Time

<img align=right height="569" alt="ProtocolWithIPCOM" src="https://github.com/user-attachments/assets/0e07516c-78ff-41f0-8007-d35e73751bdf" />

It is possible to relay commands over an IP network. The diagram on the right illustrates the use of a program called IPCOM, which runs on a Windows PC and can forward information sent to it over the serial port (and vice versa).

This works, but various factors get in the way, introducing latency and making responsiveness to a command sluggish.

There are several contributors to latency. For starters, the most convenient protocol for communicating over a network is TCP/IP, which requires its own acknowledgements. This is a reliable link that doesn't notify you if packets are dropped or corrupted, and they are resent automatically (all done for you without requiring your attention). There are mechanisms in place in most network devices to help reduce the latency (TCP/IP can send several packets before it needs to see an acknowledgement). However, inherently, there will still be some, especially when sending small amounts of data, and this is all very dependent on the network devices used.

The alternative to TCP is UDP, which is better suited for latency, but it is not as secure (packets can go missing undetected), and it can be more complicated to code for.

To add to the list, another problem is that often serial terminals (IPCOM in this case) like to collect together all the data they can before they send it on (particularly when coming from the serial line). This adds to the latency. The result is quite an unsatisfactory speed of communication. This is disappointing as tools like IPCOM are simple and relatively easy to install for Windows users! 

<br clear=right>

## Aggregating Messages

<img align=left height="699" alt="ProtocolWithVMXProxy" src="https://github.com/user-attachments/assets/bb8ad88f-6f1d-4e74-af97-e3ed4d2bb852" />

So a solution is to alter the protocol to allow us to send multiple V-Mixer commands over the network.  Once at the serial port, we break them up to send over the serial line and concatenate them together for sending back over the network. 

This is what VMXProxy does, as illustrated by the diagram on the left. The network traffic is reduced because we send fewer, but larger, commands, which require fewer TCP/IP acknowledgements. The network is where most of the latency is. VMXProxy is also coded to understand the VMixer protocol, allowing it to determine the end of a command or response and send it immediately.  This makes efficient use of the network.

<br clear=left>