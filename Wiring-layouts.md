This page describes all the wiring layouts of the 5.1 preamplifier board. The diagram below shows all the areas connected via wires.

![Wiring positions](images/wiring-terminals.jpg)

## AC input terminal

For this preamplifier, use a 230V to 2x6V (1A) step-down transformer.

![PSU terminal](images/psu-terminal.jpg)

## Audio input/output terminals

For all audio inputs and outputs, use a twin-core, audio-grade, screened PVC cable.

### Audio input terminals

- FRONT L/R
  - _J6_ - Front Left input
  - _J7_ - Front Right input
- REAR L/R
  - _J8_ - Rear Left input
  - _J9_ - Rear Right input
- CENTER/SUB
  - _J10_ - Center input
  - _J11_ - Subwoofer input

![Audio input connections](images/audio-in.jpg)

### Audio output terminals

- _J12_ (RL) - Rear Right output
- _J13_ (RR) - Rear Left output
- _J14_ (FR) - Front Right output
- _J15_ (FL) - Front Left output
- _J16_ (SB) - Subwoofer output
- _J17_ (CE) - Center output

![Audio output connections](images/audio-out.jpg)

## HD44780 LCD terminal

The HD44780 based 2x16 character, blue/white LCD is the most suitable LCD for this preamplifier. The contrast of the LCD display can adjust using _RV1_ (50K) trimpot. 

![HD44780 LCD terminal connections](images/lcd-1602.jpg)

## EC11 rotary encoder terminal

![EC11 rotary encoder terminal connections](images/ec11.jpg)

## Mute button terminal

![Mute button terminal connections](images/mute-sw.jpg)

## ICSP terminal

ICSP terminal is useful to upload firmware to the PIC16F886 microcontroller. This port and firmware upload process is described in the [Firmware](Firmware) section of this documentation.