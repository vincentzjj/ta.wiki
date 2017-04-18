In this section, 2 kinds of programming languages were used. At first, Python was used to test the built chip with Raspberry Pi and we were supposed to use Python to edit the GUI to show the output of the ADC. But it was hard for us to have it done, so we changed to C++.
# 1. Python 
1. def ReadChannel(channel):
  adc = spi.xfer2([1,(8+channel)<<4,0])
  data = ((adc[1]&3) << 8) + adc[2]
  return data
  It is the function to read SPI data from MCP3008 chip. Data read was ranged from 0 to 1023.
 
2.def ConvertTemp(data,places):
  temp = ((data * 330)/float(1023))-50
  temp = round(temp,places)
  return temp 
  It is the function to calculate temperature according to the data list of MCP3008.
 
3. Print results
  print "--------------------------------------------"
  print("Light: {} ({}V)".format(light_level,light_volts))
  print("Temp : {} ({}V) {} deg C".format(temp_level,temp_volts,temp))
  if temp>limit:  
       print("warning!")
  else:
       print("temprature is ok")
  It is used to show the temperature on the screen. In this program, the temperature limit was set 23 degree. When the temperature detected is over 23 degree, warning will be set.

![Screen](https://lh5.googleusercontent.com/019JvP2Qo1gFb_HpCJuAO-jHcEleqQu9joj6OZ92MtfNpVhJVZlAC0p3J-f42HOrTTHdVkc5E1HQgO8=w1920-h974-rw)

As we can see in the picture, when the temperature is lower than 23, it shows ''temperature is OK'', and when higher than 23, it shows''warning!''.
The youtube link is https://www.youtube.com/watch?v=RW4Ff7xnhxM


# 2. C++
In this program, the functions were divided into 3 parts:'MCP3008','adcreader' and 'window'. 'MCP3008' is used to define the pins and the function of MCP3008 chip. 'adcreader' is used to read data from MCP3008 and translate integer values into temperature values in degree Celsius. 'window' is used to build the GUI interface to show temperature onto the screen. All these 3 parts contains both source file and head file.  

![result](https://lh5.googleusercontent.com/CSd0g-VqexWeAxYm8j3EifCOsR-8gTnu0hxDjQMtX8MyB4nOkTIaBQvZ--dmUF5TpeVgb3peowrE2JI=w1920-h974-rw)
As we can see in the picture, the temperature runs in a line chart showing real-time changes.
  The youtube link is https://www.youtube.com/watch?v=T5zhtI7FKzE    
 