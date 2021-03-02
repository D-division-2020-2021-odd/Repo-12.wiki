# Pertinent information gathering document 
### INTRODUCTION
As the name suggests, color sorting is simply to sort the things according to their color. It can be easily done by seeing it but when there are too many things to be sorted and it is a repetitive task then automatic color sorting machines are very useful.  These machines have color sensor to sense the color of any objects and after detecting the color servo motor grab the thing and put it into respective box. They can be used in different application areas where color identification, color distinction and color sorting is important. Some of the application areas include Agriculture Industry (Grain Sorting on the basis of color), Food Industry, Diamond and Mining Industry, Recycling etc. The applications are not limited to this and can be further applied to different industries.

![](https://github.com/D-division-2020-2021-odd/Repo-12/blob/main/color%20sorter.jpg?raw=true)

Most popular sensor for detecting the colors is TCS3200 color sensor. We previously used TCS3200 sensor with Arduino to get the RGB component (Red, Green, Blue) of any color and also interfaced it with Raspberry Pi for detecting the color of any object.
Here in this tutorial we will make a color sorting machine using a color sensor TCS3200, some servo motors and Arduino board. This tutorial will include the sorting of colored balls and keeping them in the relevant color box. The box will be in the fixed position and the servo motor will be used to move the sorter hand to keep the ball in the relevant box.

Components Required
1. Arduino UNO
1. TCS3200 Color Sensor
1. Servo Motors
1. Jumpers
1. Breadboard
### ARDUINO UNO
The Arduino Uno is a microcontroller board based on the ATmega328 (datasheet). It has 14 digital
input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a 16 MHz crystal oscillator, a
USB connection, a power jack, an ICSP header, and a reset button. It contains everything needed to support
the microcontroller; simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or
battery to get started.
The Uno differs from all preceding boards in that it does not use the FTDI USB-to-serial driver chip. Instead,
it features the Atmega8U2 programmed as a USB-to-serial converter.
"Uno" means "One" in Italian and is named to mark the upcoming release of Arduino 1.0. The Uno and
version 1.0 will be the reference versions of Arduino, moving forward. The Uno is the latest in a series of
USB Arduino boards, and the reference model for the Arduino platform; for a comparison with previous
versions, see the index of Arduino boards.
Techinal Specifications
Microcontroller ATmega328
Operating Voltage 5V
Supply Voltage (recommended) 7-12V
Maximum supply voltage (not recommended) 20V
Digital I/O Pins 14 (of which 6 provide PWM output)
Analog Input Pins 6
DC Current per I/O Pin 40 mA
DC Current for 3.3V Pin 50 mA
Flash Memory 32 KB (ATmega328) of which 0.5 KB used by bootloader
SRAM 2 KB (ATmega328)
EEPROM 1 KB (ATmega328)
Clock Speed 16 MHz
Tcs3200
![](https://github.com/D-division-2020-2021-odd/Repo-12/blob/main/Arduino%20Uno.jpg?raw=true)
### TCS3200
This Arduino compatible TCS3200 color sensor module consist of a TAOS TCS3200 RGB sensor chip and 4 white LEDs. The main part of the module is the TCS3200 chip which is a Color Light-to-Frequency Converter. The white LEDs are used for providing proper lighting for the sensor to detect the object colour correctly. This chip can sense a wide variety of colours and it gives the output in the form of corresponding frequency. This module can be used for making colour sorting robots, test strip reading, colour matching tests etc.


The TCS3200 chip consist of an 8 x 8 array of photodiodes. Each photodiode have either a red, green, or blue filter, or no filter. The filters of each color are distributed evenly throughout the array to eliminate location bias among the colors. Internal circuits includes an oscillator which produces a square-wave output whose frequency is proportional to the intensity of the chosen color.

![](https://github.com/D-division-2020-2021-odd/Repo-12/blob/main/tcs3200.jpg?raw=true)
### SERVO MOTORS
Servo implies an error sensing feedback control which is utilized to correct the performance of a system. It also requires a generally sophisticated controller, often a dedicated module designed particularly for use with servomotors. Servo motors are DC motors that allow for precise control of the angular position. They are DC motors whose speed is slowly lowered by the gears. The servo motors usually have a revolution cut off from 90° to 180°. A few servo motors also have a revolution cutoff of 360° or more. But servo motors do not rotate constantly. Their rotation is limited between the fixed angles.

The servo motor is an assembly of four things: a normal DC motor, a gear reduction unit, a position-sensing device, and a control circuit. The DC motor is connected with a gear mechanism that provides feedback to a position sensor which is mostly a potentiometer. From the gearbox, the output of the motor is delivered via servo spline to the servo arm. For standard servo motors, the gear is normally made up of plastic whereas, for high power servos, the gear is made up of metal.
![](https://github.com/D-division-2020-2021-odd/Repo-12/blob/main/servo%20motor.jpg?raw=true)
### JUMPER WIRES
Jump wire (also known as jumper, jumper wire, jumper cable, DuPont wire or cable) is an electrical wire, or group of them in a cable, with a connector or pin at each end (or sometimes without them – simply "tinned"), which is normally used to interconnect the components of a breadboard or other prototype or test circuit, internally or with other equipment or components, without soldering. Individual jump wires are fitted by inserting their "end connectors" into the slots provided in a breadboard, the header connector of a circuit board, or a piece of test equipment

![](https://github.com/D-division-2020-2021-odd/Repo-12/blob/main/jumper%20wires.jpg?raw=true)



### BREADBOARD
Breadboard is a solderless device for temporary prototype with electronics and test circuit designs. Most electronic components in electronic circuits can be interconnected by inserting their leads or terminals into the holes and then making connections through wires where appropriate. The breadboard has strips of metal underneath the board and connect the holes on the top of the board. The metal strips are laid out as shown below. Note that the top and bottom rows of holes are connected horizontally and split in the middle while the remaining holes are connected vertically.
![](https://github.com/D-division-2020-2021-odd/Repo-12/blob/main/breadboard.jpg?raw=true)





## Information sources 
1.  Youtube
1. DIY projects 
1. Journals
1. Online sites
### What are the existing solutions to the problem?


|Sl.No|Electronics components|Mechanical components|Mechanism/Working principle involved|Links|
|-----|----------------------|---------------------------------------|--|---|
|1.|Servo motor|
|2.|Jumper wires|
|3.|TCS3200 Colour sensor|
|4.|Arduino UNO R3|
|5.|Single short beep|
|6.|LED|