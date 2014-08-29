### Sigrok for Test Suites

This wiki explains usage of sigrok for hardware access from and feedback to robot framework. The [Sigrok for Saleae Logic Analyzer and Rigol Oscilloscope][1] wiki page contains more details about sigrok.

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
Other commands can be used according to the user's need by consulting the sigrok-cli reference manual provided in the [Sigrok for Saleae Logic Analyzer and Rigol Oscilloscope][1] wiki page.

**Saleae Logic Analyzer**

For example, calling the saleae 16-channel logic analyzer to sample the output from micro-controller connected to channel 0 using sigrok, we would execute

```
$ sudo sigrok-cli --driver saleae-logic16 --samples 1 --channels 0
```
The above command initiates sigrok session for the saleae 16-channel logic analyzer with appropriate device driver, the sigrok session samples the output (in above case only 1 sample) at channel 0.

If we would like the sigrok session to store the result in binary format to know micro-controller output, we would execute

```
$ sudo sigrok-cli --driver saleae-logic16 --samples 1 --channels 0 --output-format bits --output-file sigrok-output
```
The resultant output from the micro-controller is stored in binary format in the file named *sigrok-output*.

To know the saleae 16-channel logic analyzer configuration options, execute

```
$ sigrok-cli --driver saleae-logic16 --show
```
For example, for setting the sample rate we would execute the sigrok-cli with option *--device samplerate=1M*

**Note:**
Calling the saleae 8-channel logic analyzer to sample the output from micro-controller would require ***fx2lafw*** driver e.g.

```
sudo sigrok-cli --driver fx2lafw --samples 1 --channels 0 --output-format bits --output-file sigrok-output
```

**Rigol Oscilloscope**

To know the rigol DS1052E oscilloscope configuration options, execute

```
$ sigrok-cli --driver rigol-ds --show
```
Under progress ...

### Robot Framework and Sigrok Integration

Under progress ...

Testing digital output from the micro-controller through robot framework using sigrok ...



[1]: https://github.com/Ell-i/ELL-i-PyBot-Tests/wiki/Sigrok-for-Saleae-Logic-Analyzer-and-Rigol-Oscilloscope