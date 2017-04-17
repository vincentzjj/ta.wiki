Hardware
We design and build the circuit for the temperature alarm test.
The hardware equipment is:
Raspberry pi;   
MCP3008 ADC;  
TMP36 Temperature Sensor;
10 k Resistor;
Light Dependent Resistor(LDR);

The MCP3008 ADC is a 10 bit with 8 channel ADC.
![MCP3008 ADC Pin](https://www.google.co.uk/search?espv=2&biw=1920&bih=925&tbm=isch&sa=1&q=mcp3008+pin+diagram&oq=mcp3008&gs_l=img.1.1.0i19k1l10.542404.544180.0.546455.7.6.0.1.1.0.84.393.6.6.0....0...1c.1.64.img..0.7.396...0.XjbIwcqrZw4#imgrc=0fB7HEwp2E0_iM:)
The Channel 0 and Channel 1 have been used. Channel 0 is connected to the LDR. Channel 1 is connected to the TMP36. These channels are used as the input data for the ADC as the analog channel.
Pin 16 Vdd is collected to +3.3V. Pin 15 Vref is collected to +3.3V. Pin 14 AGND is collected to ground. Pin 13 CLK is collected to RSP GPIO11(SCLK).
Pin 12 D_out is collected to RSP GPIO9(MISO). Pin 11 D_in is collected to RSP GPIO10(MOSI). Pin 10 CS is collected to GPIO8. Pin 9 DGND is collected to ground.

 
The temperature sensor is used for detecting the temperature. It has 3 Pin device 
![temperature sensor](https://www.google.co.uk/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=0ahUKEwib8-OwqavTAhVM1xoKHbr8DeYQjRwIBw&url=http%3A%2F%2Fselfbuilt.net%2Fshop%2FAnalog-Devices-TMP36-temperature-sensor&psig=AFQjCNHtERA19EOJaex704wmGpTLuKQ8_g&ust=1492512053017900)
Vin is collected to +3.3V. Vout is collected to ADC Pin 2. Gnd is collected to ground.

LDR 
It is used for detecting the fault error of the ADC and the temperature sensors. If the operation of LDR and Temperature Sensor does not show the result, it indicates the error of the ADC. Otherwise, the circuit may occur the fault.






