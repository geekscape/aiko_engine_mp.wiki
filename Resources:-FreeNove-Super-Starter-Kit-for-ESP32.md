# Preparation list for the [Cursor Melbourne Hardware Hack: 2026-05-24](https://luma.com/qf7urg29)

6 hours will go by very fast ... following this preparation list, before Sunday, will save time !

## General notes

* [Freenove Super Starter Kit for ESP32 CAM Camera](https://store.freenove.com/products/fnk0046) ... Features, description and parts picture
* [FNK0046: Freenove Super Starter Kit for ESP32 Documents](https://docs.freenove.com/projects/fnk0046/en/latest) ... Documentation for C and Python development

## Software installation

Decide whether you'd prefer to use either the Python or C programming language for coding on your ESP32 micro-controller.<br/>
If you know C, then go for it !  Otherwise the advantages of using Python are ...
* Familiarity
* Once the [microPython](https://micropython.org) firmware is installed ... updating your source code is typically faster
* The ESP32 will be running a Python [REPL](https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop), which enables faster experimentation and debugging

### microPython preparation

TO BE COMPLETED

### C preparation

TO BE COMPLETED

## Optional useful things to bring

* [Multimeter](https://en.wikipedia.org/wiki/Multimeter) for checking voltage, current, resistance or continuity
* Imagination !

### Laptop owners with USB-C ports only, e.g Apple MacBook

* [USB-C (host) to USB-A (host) adaptor](https://core-electronics.com.au/usb-a-socket-to-usb-type-c-plug-adapter.html)

## How to avoid damaging expensive hardware ... 💻 🔥 😱

_Move fast and don't break things ([don't let the magic smoke out](https://en.wikipedia.org/wiki/Magic_smoke))_

Fortunately, the FreeNove ESP32 hardware kit provides a convenient [PCB](https://en.wikipedia.org/wiki/Printed_circuit_board) that ensures that the power connections to the ESP32 and the [breadboard](https://en.wikipedia.org/wiki/Breadboard) power rails are correct

* **To afford damaging any hardware, especially your laptop ...**
  * **Always power off (unplug from USB cable) your ESP32 / breadboard before changing the hardware and wiring**
  * **Always double-check your hardware and wiring before powering on (plugging in the USB cable) to your ESP32 / breadboard**

* **Things to check ...**
  * Are components that have [polarity](https://en.wikipedia.org/wiki/Electrical_polarity) connected correctly (in the "right direction") ?
    * In particular, check that the breadboard red power rail is 5 Volts and the black power rail is 0 Volts
    * If using the 9 Volt battery (to power the motor) check the power connections to the L293D IC (especially pins 8 and 16)
  * Are there any [short circuits](https://en.wikipedia.org/wiki/Short_circuit) ...
    * Between power (5 Volts) and ground ?
    * Between the inputs or outputs of any components
  * Are there any loose connections ... which may lead to inconsistent or flaky operation ... or potentially cause a short circuit 😱
  * Do you have a [current limiting resistor](https://en.wikipedia.org/wiki/Current_limiting) (around 180 Ohms) connected in series for every [LED](https://en.wikipedia.org/wiki/Light-emitting_diode) ?

* **Things to watch out for ...**
  * If your laptop displays a pop-up window stating "USB accessory using too much power", "Power surge on the USB port" or "USB over-current"
  * Do you smell burning or see wisps of smoke ?
  * Do the [LEDs](https://en.wikipedia.org/wiki/Light-emitting_diode) (especially the green one) next to the ESP32 camera fail to lit up ?

**If so, immediately unplug the USB cable from the ESP32 ... and ask for assistance**
