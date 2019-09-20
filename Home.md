***
_Welcome to the Grbl wiki! Please feel free to modify these pages to help keep Grbl up-to-date!_

![GitHub Logo](https://github.com/technosar/media/blob/master/grbl32%20logo.png)

### About Grbl
Grbl is a free, open source, high performance software for controlling the motion of machines that move, that make things, or that make things move, and will run on a straight Arduino. If the maker movement was an industry, Grbl would be the industry standard.

Most open source 3D printers have Grbl in their hearts. It has been adapted for use in hundreds of projects including laser cutters, automatic hand writers, hole drillers, graffiti painters and oddball drawing machines. Due to its performance, simplicity and frugal hardware requirements Grbl has grown into a little open source phenomenon.

In 2009, **Simen Svale Skogsrud** graced the open-source community by writing and releasing the early versions of Grbl to everyone. Since 2011, Grbl is pushing ahead as a community-driven open-source project under the pragmatic leadership of **Sungeun "Sonny" Jeon Ph.D.** (**@chamnit**).

-----

### Who should use Grbl STM32F7XX

Makers who do milling and need a nice, simple controller for their system that will run on the ubiquitous 32 bits STM32F7X controllers. People who loathe to clutter their space with legacy PC-towers just for the parallel-port. Tinkerers who need a controller written in tidy, modular C as a basis for their project.

### Differences (with arduino)
- **EEPROM** - no eeprom, data are volatile and must be sent at power up
- **OUPUTS** - no direct outputs on port, MC33879 spi support
- **USB**    - CDC USB classe is used for the communication, up to 12 Mb/s

### Nice features

Grbl is great for light duty production. We use it for all our milling, running it from our laptops or Raspberry Pis  or IMX6/8 using superb GUIs written for Grbl to stream G-code jobs. Grbl is written in highly optimized C utilizing all the clever features of the STM32FX chips to achieve precise timing and asynchronous operation. It is able to maintain more than **100kHz** step rate and delivers a clean, jitter free stream of control pulses.

Grbl is for three axis machines. No rotation axes (yet) – just X, Y, and Z.

The G-code interpreter implements a subset of the LinuxCNC standard and is supported by most CAM-tools with no issues. For descriptions of these G-codes, see LinuxCNC's superb documentation for their G-code descriptions, [(G-code Quick Reference)](http://linuxcnc.org/docs/html/gcode.html), and the [Shapeoko wiki](http://www.shapeoko.com/wiki/index.php/G-Code) which attempts to list all codes supported by Grbl with appropriate commentary. Note that there are only a handful of deviations from the written G-code standard listed below. If you notice any other discrepancies, please let use know!
- Multiple full circle arcs with G2 and G3 arcs with a P word is not supported.
- Grbl-specific parking motion override control with an M56 command, where `M56 P0` temporarily disables parking motions and `M56`/`M56 Px` with `x` greater than zero re-enables them.

Supported G-Codes in **v1.1**
 * **G0, G1:** _Linear Motions_
 * **G2, G3:** _Arc and Helical Motions_ 
 * **G4:** _Dwell_ 
 * **G10 L2, G10 L20:** _Set Work Coordinate Offsets_
 * **G17, G18, G19:** _Plane Selection_ 
 * **G20, G21:** _Units_ 
 * **G28, G30:** _Go to Pre-Defined Position_ 
 * **G28.1, G30.1:** _Set Pre-Defined Position_
 * **G38.2:** _Probing_ 
 * **G38.3, G38.4, G38.5:** _Probing_ 
 * **G40:** _Cutter Radius Compensation Modes OFF (Only)_
 * **G43.1, G49:** _Dynamic Tool Length Offsets_
 * **G53:** _Move in Absolute Coordinates_
 * **G54, G55, G56, G57, G58, G59:** _Work Coordinate Systems_
 * **G61:** _Path Control Modes_
 * **G80:** _Motion Mode Cancel_ 
 * **G90, G91:** _Distance Modes_ 
 * **G91.1:** _Arc IJK Distance Modes_
 * **G92:** _Coordinate Offset_ 
 * **G92.1:** _Clear Coordinate System Offsets_ 
 * **G93, G94:** _Feedrate Modes_ 
 * **M0, M2, M30:** _Program Pause and End_ 
 * **M3, M4, M5:** _Spindle Control_ 
 * **M7*** **, M8, M9:** _Coolant Control_ 
 * **M56*** **:** _Parking Motion Override Control_

(*) denotes commands not enabled in config.h by default.

### Acceleration management

In the early days, Arduino-based CNC controllers did not have acceleration planning and couldn't run at full speed without some kind of easing. Grbl’s constant acceleration-management with look ahead planner solved this issue and has been replicated everywhere in the micro controller CNC world, from Marlin to TinyG. Grbl for STM32F7XX intentionally uses a simpler constant acceleration model, which is more than adequate for home CNC use. Because of this, we were able to invest our time optimizing our planning algorithms and making sure motions are solid and reliable. When the installation of all the feature sets we think are critical are complete and no longer requires us to modify our planner to accommodate them, we intend to research and implement more-advanced motion control algorithms, which are usually reserved for machines only with very high feed rates (i.e. pick-and-place) or in production environments. Lastly, here's a [link](http://onehossshay.wordpress.com/2011/09/24/improving_grbl_cornering_algorithm/) describing the basis of our high speed cornering algorithm so motions ease into the fastest feed rates and brake before sharp corners for fast, yet jerk free operation. 

### Limitations by design

We have limited G-code-support by design. This keeps the Grbl source code simple, lightweight, and flexible, as we continue to develop, improve, and maintain stability with each new feature. Grbl supports all the common operations encountered in output from CAM-tools, but leave some human G-coders frustrated. No variables, no tool databases, no functions, no canned cycles, no arithmetic and no control structures. Just the basic machine operations and capabilities. Anything more complex, we think interfaces can handle those quite easily and translate them for Grbl.

-----

### Compilation
- GCC C/C++ compiler : SW4STM32 [link](https://www.openstm32.org/HomePage)
- IDE : ECLIPSE [link](https://www.eclipse.org/downloads/)
- STM32 configuration : STM32CubeMX [link](https://www.st.com/en/development-tools/stm32cubemx.html#get-software)