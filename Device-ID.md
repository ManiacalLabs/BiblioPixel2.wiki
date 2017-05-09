USB Serial devices like the [AllPixel](http://maniacallabs.com/AllPixel/) (which uses the ATMega32u4) don't typically have unique serial numbers programmed into the device. Because of this, there is no guarantee what COM port name the device will be assigned when using multiple devices. Even if the devices are left plugged in, a system reboot can completely re-assign the port names, depending on the order in which the devices were enumerated.

This was problematic when using multiple devices like the [AllPixel](http://maniacallabs.com/AllPixel/) with BiblioPixel's [[Multiple Driver Support]]. Each serial device connects to a specific region of a display so BiblioPixel, therefore, must know which port name corresponds to which device without having to reconfigure the drivers after each system boot. This is where device IDs come in.

[[DriverSerial]] now includes an optional parameter that allows specifying a unique 8-bit device ID, making it possible to differentiate between 256 different devices. But first, the IDs must be set. To do so, use the included [DeviceIDManager.py](https://github.com/ManiacalLabs/BiblioPixel/blob/master/DeviceIDManager.py) script which will both display the current device ID and allow it to be changed:

```
> python DeviceIDManager.py
Press Ctrl+C any time to exit.

Connect just one Serial device (AllPixel) and press enter...
Device ID of COM5: 1
Input new ID (enter to skip): 16
Device ID set to: 16

Connect just one Serial device (AllPixel) and press enter...
Device ID of COM7: 0
Input new ID (enter to skip): 32
Device ID set to: 32
```


Once you have set the device IDs, simply provide it to [[DriverSerial]] in the init parameters:

```python
driver0 = DriverSerial(LEDTYPE.NEOPIXEL, 100, deviceID = 0)
driver1 = DriverSerial(LEDTYPE.NEOPIXEL, 100, deviceID = 1)
driver2 = DriverSerial(LEDTYPE.NEOPIXEL, 100, deviceID = 2)
```
