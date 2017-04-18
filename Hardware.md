Hardware
We design and build the circuit for the temperature alarm test.
The hardware equipment is:
Raspberry pi;   
MCP3008 ADC;  
TMP36 Temperature Sensor;
10 k Resistor;
Light Dependent Resistor(LDR);

### ## **Raspberry pi**
The below diagram shows the pins of the raspberry pi.


![Pin](http://elinux.org/images/5/5c/Pi-GPIO-header.png)



In this circuit design. 4 GPIO pins and +3.3V and ground pins are used. 

**### MCP3008**
The MCP3008 ADC is a 10 bit with 8 channel ADC.
The Channel 0 and Channel 1 have been used. Channel 0 is connected to the LDR. Channel 1 is connected to the TMP36. These channels are used as the input data for the ADC as the analog channel.
![MCP3008](https://cdn-learn.adafruit.com/assets/assets/000/001/353/medium800/raspberry_pi_cosm-mcp-3008.gif?1447977183)
Pin 16 Vdd is connected to +3.3V. Pin 15 Vref is connected to +3.3V. Pin 14 AGND is connected to ground. Pin 13 CLK is  connected to RSP GPIO11(SCLK).
Pin 12 D_out is collected to RSP GPIO9(MISO). Pin 11 D_in is connected to RSP GPIO10(MOSI). Pin 10 CS is connected to GPIO8. Pin 9 DGND is connected to ground.



The temperature sensor is used for detecting the temperature. It has 3 Pin device 

Vin is  connected to +3.3V. Vout is collected to ADC Pin 2. Gnd is connected to ground.

![TMP](http://selfbuilt.net/images/diagrams/TMP36-pinout.svg)



**### LDR **
It is used for detecting the fault error of the ADC and the temperature sensors. If the operation of LDR and Temperature Sensor does not show the result, it indicates the error of the ADC. Otherwise, the circuit may occur the fault.

**### Layout and Connection**
The below figures shows the collection and the layout of the circuit between Raspberry and the circuit board.

This is the connection of the circuit on the breadboard
This is the total circuit connection with the breadboard and the raspberry pi

![clo](https://lh5.googleusercontent.com/gLrvMfHdDwM0ON5xfQrONPJQkG6TgHAmkj2lTPfnzS4-zaxKYfW3H2hzCb9GRdomU7iJIy_WSY9NsTg=w1920-h974-rw)

This is the total circuit connection with the breadboard and the raspberry pi
![wqe](https://lh3.googleusercontent.com/uLI6iJAo6X993vHWxd9RiwsFedTQUn06Kx7M_JGZR5SP4_1BO0gjGo4bRnBvqDKgiFUWqezn2b1m4qM=w1920-h974-rw)



