### Sigrok device support

[Sigrok][1] is a portable and cross-platform signal analysis software suite that support various [device types][2]

### Sigrok build requirements

The sigrok requires following sub-projects:

* **libsigrok**
* **libsigrokdecode**
* **sigrok-cli**
* **PulseView**

Each of the above sub-projects have its own [build requirements][3]


### Building sigrok for Linux

The above sub-projects can be [build and installed on Linux][4]. The main sub-projects that are used are ***sigrok-cli*** and ***PulseView***

* **PulseView**

PulseView is a Qt based logic analyzer GUI for sigrok.

Pulse-View:
![alt text](https://www.sigrok.org/wiki/File:20121006-scroll-bars.png "Pulse View")

[1]: http://www.sigrok.org/
[2]: http://www.sigrok.org/wiki/Supported_hardware
[3]: http://www.sigrok.org/wiki/Building
[4]: http://www.sigrok.org/wiki/Linux