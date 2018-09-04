 

There are several channels within AcqKnowledge that you can use to “listen” for TTL signals from Medialab. However, it is not entirely intuitive (and it is certainly not well documented).

What follows is a table of 5 different channels that you can use to listen for TTL signals and the corresponding Biopac AcqKnowledge channels.

Any computer with Windows 7 or 10 will likely not have a built-in parallel port. So, you will need to find the Hex code for your computers port (the IO test for MediaLab will usually show it as Port3) and then convert it. For instance, on the wireless and wired computers in the CCR labs, the port number is now 57360 (instead of the traditional 888).

| TTL Signal        | AcqKnowledge Channel           |
| ------------- |:-------------:|
| 128     |  15|
| 64      | 14      |
| 32 | 13      |
| 16 | 12 |
| 8 | 11 |


In addition, there are several of the digital channels that trigger for every pulse regardless of the TTL signal being sent. For instance, Channel 10 will trigger for every TTL pulse you send, but it is in the reverse (so it is a constant 5v and the trigger causes it to drop to 0 for the specified duration).

Here is a sample code that we have used with success to trigger Channel 15 in AcqKnowledge:

<128:57360:10>

As of mid-Fall 2018, the PCI-card Parallel Ports are being replaced by [LabJack](https://labjack.com/products/u3) connections. This document will be updated as appropriate when these replacements are complete and testing has been done.