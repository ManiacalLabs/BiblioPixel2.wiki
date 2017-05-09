# class _bibliopixel.drivers.dummy_driver.DriverDummy_

DriverDummy is provided mainly for testing. It allows the rest of the library and animations to run without actually having to connect a display. There is, however, no visual feedback. If testing without physical hardware is needed, try [[DriverVisualizer]].

#### \_\_init\_\_
(num, delay = 0)

- **num** - Number of pixels to be controlled.
- **delay** - Artificial delay in milliseconds to simulate time to push pixel data to the display.
