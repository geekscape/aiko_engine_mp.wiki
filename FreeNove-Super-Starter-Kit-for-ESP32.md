# Preparation list for the [Cursor Melbourne Hardware Hack: 2026-05-24](https://luma.com/qf7urg29)

6 hours will go by very fast ... following this preparation list, before Sunday, will save time !

## General notes

* [Freenove Super Starter Kit for ESP32 CAM Camera](https://store.freenove.com/products/fnk0046) ... Features, description and parts picture
* [FNK0046: Freenove Super Starter Kit for ESP32 Documents](https://docs.freenove.com/projects/fnk0046/en/latest) ... Documentation and examples for C and Python development

**Some things to consider whilst preparing for Sunday 🤔 💭**

One of the strengths of the [ESP32 micro-controller](https://en.wikipedia.org/wiki/ESP32) (in addition to the very low cost) is that it includes [Wi-Fi](https://en.wikipedia.org/wiki/Wi-Fi) and [Bluetooth](https://en.wikipedia.org/wiki/Bluetooth) for networking applications.  Also, the ESP32 development board in the hardware kit incorporates a [camera](https://randomnerdtutorials.com/esp32-cam-ov2640-camera-settings) ... and it is reasonably straight forward for the [ESP32 to act as a simple web server publishing camera images or video](https://docs.freenove.com/projects/fnk0046/en/latest/fnk0046/codes/Python/30_Camera_Web_Server.html) !

Creating applications that perceive things in the physical world (via the camera and other sensors) and then connecting them to your laptop or mobile phone (via Wi-Fi or Bluetooth) ... is a powerful combination and a lot of fun !  Beyond that, running an A.I/ML model ([YOLO](https://en.wikipedia.org/wiki/You_Only_Look_Once), [LLM](https://en.wikipedia.org/wiki/Large_language_model) or [Agent](https://en.wikipedia.org/wiki/AI_agent)) on your laptop ... processing incoming data takes things to a whole new level.

[Closing the loop](https://www.sciencedirect.com/topics/engineering/closed-loop-control) by sending control messages back to the ESP32 micro-controller, thus manipulating things in the physical world is a real game changer ... and a big first step towards [robotics](https://en.wikipedia.org/wiki/Robotics).

## Software installation

Decide whether you'd prefer to use either the Python or C programming language for coding on your ESP32 micro-controller.<br/>
If you know C, then go for it !  Otherwise the advantages of using Python are ...
* Familiarity
* Once the [microPython](https://micropython.org) firmware is installed ... updating your source code is typically faster
* The ESP32 will be running a Python [REPL](https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop), which enables faster experimentation and debugging

### microPython preparation

* Read carefully [FNK0046 Python: 0. Chapter Ready (Important)](https://docs.freenove.com/projects/fnk0046/en/latest/fnk0046/codes/Python/0_Ready_%28Important%29.html)
* Install the [Thonny IDE for Python / microPython](https://docs.freenove.com/projects/fnk0046/en/latest/fnk0046/codes/Python/0_Ready_%28Important%29.html#installing-thonny-important) for Linux, macOS and Windows
* Install the [CH340 serial drivers](https://docs.freenove.com/projects/fnk0046/en/latest/fnk0046/codes/Python/0_Ready_%28Important%29.html#installing-ch340-important) for Linux, macOS and Windows
* Review the [FNK0046: FreeNove Python tutorial and projects](https://docs.freenove.com/projects/fnk0046/en/latest/fnk0046/codes/Python.html) 👀
  * Skim the Python tutorial ["Prepare" section](https://docs.freenove.com/projects/fnk0046/en/latest/fnk0046/codes/Python/Prepare.html)
  * Consider which projects (hardware peripherals) interest you the most 🤔

### C preparation

* Read carefully [FNK0046 C: Preface](https://docs.freenove.com/projects/fnk0046/en/latest/fnk0046/codes/C/Preface.html#ch340-importance)
* Install the [Arduino IDE for C](https://docs.freenove.com/projects/fnk0046/en/latest/fnk0046/codes/C/Preface.html#programming-software) for Linux, macOS and Windows
* Install the [CH340 serial drivers](https://docs.freenove.com/projects/fnk0046/en/latest/fnk0046/codes/C/Preface.html#ch340-importance) for Linux, macOS and Windows
* Review the [FNK0046: FreeNove C tutorial and projects](https://docs.freenove.com/projects/fnk0046/en/latest/fnk0046/codes/C.html) 👀
  * Skim the C tutorial ["Prepare" section](https://docs.freenove.com/projects/fnk0046/en/latest/fnk0046/codes/C/Preface.html)
  * Consider which projects (hardware peripherals) interest you the most 🤔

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

* **Things to double-check ...**
  * Are components that have [polarity](https://en.wikipedia.org/wiki/Electrical_polarity) connected correctly (in the "right direction") ?
    * In particular, check that the breadboard red power rail is 5 Volts and the black power rail is 0 Volts
    * If using the 9 Volt battery (to power the motor) check the power connections to the L293D IC (especially pins 8 and 16)
  * Are there any [short circuits](https://en.wikipedia.org/wiki/Short_circuit) ...
    * Between power (5 Volts) and ground ?
    * Between the inputs or outputs of any components
  * Are there any loose connections ... which may lead to inconsistent or flaky operation ... or potentially cause a short circuit 😱
  * Do you have a [current limiting resistor](https://en.wikipedia.org/wiki/Current_limiting) (around 180 Ohms) connected in series for every [LED](https://en.wikipedia.org/wiki/Light-emitting_diode) ?
  * Micro-controller input / output pins can only [sink / source a limited amount of current](https://startingelectronics.org/current-sinking-current-sourcing) (ESP32: 28 to 40 milliAmps, aim for < 20 mA), which is not enough to drive a motor or relay ... or power lots of LEDs.  In those cases, [a transistor or IC driver must be used to sink / source the required current](https://predictabledesigns.com/how-to-switch-large-loads-with-a-microcontroller-using-transistors)

* **Things to watch out for ...**
  * If your laptop displays a pop-up window stating "USB accessory using too much power", "Power surge on the USB port" or "USB over-current"
  * Do you smell burning or see wisps of smoke ?
  * Do the [LEDs](https://en.wikipedia.org/wiki/Light-emitting_diode) (especially the green one) next to the ESP32 camera fail to lit up ?

**If so, immediately unplug the USB cable from your laptop ... and ask for assistance** 🏃‍♀️‍➡️🏃‍♂️‍➡️

# Melbourne based A.I / hardware communities and meet-ups

List of communities that meet regularly ... to support technologies and ecosystems that relate to hardware and software development ...

* [Communities based in Melbourne](https://docs.google.com/presentation/d/1gyxtff2m_TADoC6_KICiyB3_EQiDfnhxc3NTDCVO20E)
