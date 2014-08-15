### Sigrok for Test Suites

This wiki explains usage of sigrok for hardware access from and feedback to robot framework. The [Sigrok and Setup][1] wiki page contains more details about sigrok.

The sigrok-cli is used as a command line interpreter to analyze signal from the supported devices. The sigrok commands can be seen by executing,

```
$ sigrok-cli --help
```
To know which devices are connected to sigrok through the USB cable, execute

```
$ sigrok-cli --scan
```
To know more information about the options to be used for the provided commands in sigrok-cli e.g. drivers, protocol decoders, input and output fileformats, execute

```
$ sigrok-cli --version
```
Other commands can be used according to the user's need by consulting the sigrok-cli reference manual provided in the [Sigrok and Setup][1] wiki page.

### Robot Framework and Sigrok Integration

Under progress ...

Testing digital output from the micro-controller through robot framework using sigrok ...



[1]: https://github.com/Ell-i/ELL-i-PyBot-Tests/wiki/Sigrok-for-Saleae-Logic-Analyzer: