### Sigrok Device Support

[Sigrok][1] is a portable and cross-platform signal analysis software suite that support various [Device Types][2]. It also supports various [Input/Output file formats][6], [Protocol Decoders][7] and various frontends such as [PulseView][8] and [Sigrok-cli][5]. The pulseview can be used as GUI and sigrok-cli can be used as an command line interpreter for more flexibility and configuration settings regarding the signal analysis from the supported devices.

### Sigrok Build Requirements

The sigrok requires following sub-projects:

* **libsigrok**
* **libsigrokdecode**
* **sigrok-cli**
* **PulseView**

Each of the above sub-projects have its own [Build Requirements][3]


### Building Sigrok for Linux

The above sub-projects can be [Build and Installed on Linux][4]. 

**Install the udev rules file**

These steps prevent the need to run libsigrok frontends as superuser. Copy the udev rules file from libsigrok/contrib/z60_libsigrok.rules to /etc/udev/rules.d/ (or where-ever your distribution stores udev rules files). Restart udev: 

```
$ sudo /etc/init.d/udev restart
```
The main frontends that are used are ***sigrok-cli*** and ***PulseView***

* **PulseView**

[PulseView][8] is a Qt based logic analyzer GUI frontend for sigrok.

![alt text](http://www.sigrok.org/wimg/3/3c/20121006-scroll-bars.png "Sigrok Pulse View")
![alt text](http://www.sigrok.org/wimg/a/a1/Pulseview_rigol_2_analog_channels.png "Sigrok Analog View")

* **Sigrok-cli**

Sigrok-cli is another frontend for sigrok as [Command-line Interpreter][5].

### Sigrok for Saleae 8-channel Logic

[Saleae 8-channel Logic][9]

Sigrok support for saleae 8-channel logic analyzer requires open-source [fx2lafw][14] firmware. It can be downloaded, built and installed or sigrok may use pre-built firmware files that can be used without having to build them from source. Just download the pre-built files and copy the files with ***.fw*** extension to /usr/local/share/sigrok-firmware/. They will be found and used automatically by the libsigrok ***fx2lafw*** driver.

![alt text](http://www.sigrok.org/wimg/3/3f/Saleae_Logic.png "Saleae Logic8")

### Sigrok for Saleae 16-channel Logic

[Saleae 16-channel Logic][10]

![alt text](http://www.sigrok.org/wimg/a/aa/Saleae_Logic16_bottom.png "Saleae Logic16")

Please note that sigrok support for saleae 16-channel logic analyzer requires following extra step along with building the sigrok sub-projects mentioned above:

**Firmware and FPGA bitstream usage**

You can use the [sigrok-fwextract-saleae-logic16][11] tool to extract the FX2 firmware and the FPGA bitstreams required for using the Saleae Logic16. Download the [Vendor Specific Software Suite][12] for saleae 16-channel logic analyzer and extract it. Copy the executable named ***Logic*** to the folder where you copied the above mentioned tool files. Then execute,

```
$ sigrok-fwextract-saleae-logic16 Logic
```
Copy the following files to where your libsigrok installation expects them (usually ***/usr/local/share/sigrok-firmware***) and they will be found and used automatically by the libsigrok saleae-logic16 driver.

* saleae-logic16-fx2.fw
* saleae-logic16-fpga-18.bitstream
* saleae-logic16-fpga-33.bitstream

### Sigrok for Rigol DS1052E Oscilloscope

[Rigol DS1052E Oscilloscope][13]

![alt text](http://www.sigrok.org/wimg/c/cf/Rigol_DS1052E.png "Rigol DS1052E")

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
[11]: http://sigrok.org/gitweb/?p=sigrok-util.git;a=tree;f=firmware/saleae-logic16
[12]: https://www.saleae.com/downloads
[13]: http://www.sigrok.org/wiki/Rigol_DS1052E
[14]: http://sigrok.org/wiki/Fx2lafw#Build_fx2lafw