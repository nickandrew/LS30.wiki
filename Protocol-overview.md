# LS-30 Protocol overview

The LS-30 uses a serial port to communicate with external devices. The serial port appears to run at 9600 BPS.

The Ethernet Adaptor uses the venerable(?) BF-450 from http://www.chiyu-t.com.tw/ which is an "RS232/RS485/RS422 to TCP/IP Converter Module". The BF-450 is a quite capable device supporting both TCP and UDP, DHCP, PPPoE, DDNS and more. Configuration is via an onboard webserver.

The Ethernet Adaptor listens by default to port 1681 and supports 2 concurrent client connections. Data is apparently shunted to/from the serial port verbatim.

The data is plain ASCII, with lines terminated by CR, LF or CRLF. I should point out that the LS-30 can interrupt its own messages and so lines received over TCP can be truncated or combined in random ways. It's important to check for valid data before trying to process one of these corrupted lines.

Most lines are terminated with CRLF. However some lines begin with LF. In general it is necessary to accept any kind of line termination (and in the proxy daemon, always send CRLF).

## Message types

There are 3 main message types sent by the LS-30:

1. ContactID lines look like this:

```
(1688181602005009)\r\n
```

2. MINPIC and XINPIC (device messages) look like this:

```
\nMINPIC=0a585012345600105b6673\r\n
```

3. Responses to commands look like this:

```
\n!h183502&\r
```

## Commands and Responses

Commands and responses always begin with '!' and end with '&'.

The general format of commands is:

```
    '!'
    1-or-2-character command key
    optional operation code '?' or 's' or 'k'
    optional arguments
    optional password
    '&'
```

The list of commands can be seen in `lib/LS30Command.pm`

Meaning of operation codes: '?' means query a setting, 's' means change a setting, 'k' means erase (klear) a setting. A small number of commands imply query or set, and so do not use the operation code, e.g. 'ev' which reads the Event Log. 'hq' queries the Operation Schedule, while 'hr' sets it, so neither uses '?' or 's'. The 'k' is used only rarely.

Optional arguments are usually fixed-width hexadecimal strings - but with a twist. For some unknown reason, the characters 'a'-'f' are not used; instead these symbols are used: ':', ';', '<', '=', '>', '?'. I call it wonkyhex encoding.

An optional password can be 1-8 characters long. The LS-30 default configuration is to not require a password for many operations. If a password is given, it must be padded to 8 characters with '?', e.g. '1234????'.

Most query commands do not take optional arguments. Exceptions are 'Partial Arm' (n8) which takes a 2-character group number in the range 91-99.

Responses are very similar to commands. Often a response will use the same 1-2 character key. Responses omit the '?' and 's' operation codes but often contain the same arguments as the command. Sometimes responses contain fewer arguments, e.g. Device Count (b3) has 1 query argument which is the type of device being queried, but the response contains only the count of devices and not the device type. Also response arguments which are hexadecimal usually use regular encoding, i.e. [0-9a-f].

## Tracking LS-30 state

A passive monitoring daemon can learn quite a lot about LS-30 configuration changes by merely interpreting the responses it sends (duplicated via the proxy daemon), but full information always requires actively querying the device.
