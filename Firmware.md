The firmware of the _PIC16F886_ has been developed using Microchip's [_MPLAB XC8_](https://www.microchip.com/en-us/development-tools-tools-and-software/mplab-xc-compilers) toolchain and [_MPLAB X IDE_](https://www.microchip.com/en-us/development-tools-tools-and-software/mplab-x-ide). 

The most recommended method to compile the firmware is through the _MPLAB X IDE_. All the _MPLAB X_ project files are provided with the [source code](https://github.com/dilshan/6ch-af-preamplifier/tree/main/firmware/6ch-preamplifier.X). 

To flash compiled firmware, use _MPLAB IPE_ application with [_PICKit3_](https://microchipdeveloper.com/pickit3:start) (or newer) version of the programmer. 

![ICSP terminal](images/6ch-preamp-icsp.png)

The _ICSP_ terminal locates on the PCB, and it is tested successfully with the _PICKit3_ programmer. 

![ICSP pinouts](images/ICSP-pinout.jpg)

To flash the microcontroller, follow the steps given below:

1. Connect the _PICKit3_ programmer to the _ICSP_ terminal located on the PCB.
2. Power on the preamplifier circuit.
3. Connect  _PICKit3_ programmer to the PC and transfer the compiled firmware using _MPLAB IPE_ application.
4. After firmware update, disconnect the _PICKit3_ programmer from the _ICSP_ terminal.
5. To start the new firmware, turn off the preamplifier circuit, and turn it back on after 30 or 45 seconds.