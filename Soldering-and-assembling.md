The 5.1 preamplifier board uses both surface-mounted and through-hole type components. To minimize soldering difficulties, we recommended soldering all the SMD components at the beginning. 

The most recommended soldering order lists in below:

1. PIC16F886 MCU (_U4_)
2. TL074 and TL072 operational amplifier ICs (_U6_, _U7_, _U8_, and _U9_)
3. All SMD resistors and ceramic capacitors
4. SMD electrolytic capacitors
5. Three ground isolation jumpers (_R1_, _R2_, and _R3_)
6. All through-hole type resistors
7. SMD trimpot (_RV1_)
8. Mylar capacitors
9. JST connectors and pin headers
10. PT2258 IC or 20-pin IC socket (_U5_)
11. LM317, LM337, and uA7805 regulators with heatsink (_U1_, _U2_, and _U3_)
12. Through-hole type Electrolytic capacitors
13. Transformer cables (_J1_)
14. Audio input and output cables

## Heatsink

In our prototype, we use a custom heatsink for all the voltage regulators. The recommended heatsink (front) layout is as follows:

![Heatsink layout](images/heatsink2.jpg)

To construct this heatsink, we use a generally available 2.5mm, flat Aluminum bar.