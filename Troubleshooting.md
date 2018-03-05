**Connection Issues**
* Check your pipe address in the code, both the transmitter and receiver must be using the same address
* Make sure you shield the NRF modules exposing only the antenna
* Separation is crucial when placing the receiver, have it as far as possible from main power lines and the ESC to motor wires.
* I've had issues with the receiver requiring a hard reset in order for it to connect, it seems like it's related to dirty power from the VESC (usb power works fine). As such I recommend adding an LC filter to clean the power from the VESC.

![](https://github.com/ModMiniMan/nRF24-Esk8-Remote/blob/master/images/LC_Filter.jpg)
