### Sigrok device support

[Sigrok][1] is a portable and cross-platform signal analysis software suite that support various [device types][2]. It also supports various [Input/Output file formats][6], [Protocol Decoders][7] and various frontends such as [PulseView][8] and [Sigrok-cli][5]. The pulseview can be used as GUI and sigrok-cli can be used as an command line interpreter for more flexibility and configuration settings regarding the signal analysis from the supported devices.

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

[PulseView][8] is a Qt based logic analyzer GUI frontend for sigrok.

![alt text](http://www.sigrok.org/wimg/3/3c/20121006-scroll-bars.png "Sigrok Pulse View")
![alt text](http://www.sigrok.org/wimg/a/a1/Pulseview_rigol_2_analog_channels.png "Sigrok Analog View")

* **Sigrok-cli**

Sigrok-cli is another frontend for sigrok as [command-line interpreter][5]


### Sigrok-cli for Saleae 8-channel Logic

[Saleae 8-channel Logic][9]

### Sigrok-cli for Saleae 16-channel Logic

[Saleae 16-channel Logic][10]


[1]:  http://www.sigrok.org/
[2]:  http://www.sigrok.org/wiki/Supported_hardware
[3]:  http://www.sigrok.org/wiki/Building
[4]:  http://www.sigrok.org/wiki/Linux
[5]:  http://www.sigrok.org/wiki/Sigrok-cli
[6]:  http://www.sigrok.org/wiki/Input_output_formats
[7]:  http://www.sigrok.org/wiki/Protocol_decoders
[8]:  http://www.sigrok.org/wiki/PulseView
[9]:  http://www.sigrok.org/wiki/Saleae_Logic
[10]: http://www.sigrok.org/wiki/Saleae_Logic16