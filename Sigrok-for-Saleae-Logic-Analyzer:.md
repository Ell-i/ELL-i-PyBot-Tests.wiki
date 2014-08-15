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

PulseView is a Qt based logic analyzer GUI frontend for sigrok.

![alt text](http://www.sigrok.org/wimg/3/3c/20121006-scroll-bars.png "Sigrok Pulse View")
![alt text](http://www.sigrok.org/wimg/a/a1/Pulseview_rigol_2_analog_channels.png "Sigrok Analog View")

* **Sigrok-cli**

Sigrok-cli is another frontend for sigrok as [command-line interpreter][5]


### Sigrok-cli for Saleae Logic8 and Saleae Logic16


[1]: http://www.sigrok.org/
[2]: http://www.sigrok.org/wiki/Supported_hardware
[3]: http://www.sigrok.org/wiki/Building
[4]: http://www.sigrok.org/wiki/Linux
[5]: http://www.sigrok.org/wiki/Sigrok-cli