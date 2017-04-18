In this section, 2 kinds of programming languages were used. At first, Python was used to test the built chip with Raspberry Pi and we were supposed to use Python to edit the GUI to show the output of the ADC. But it was hard for us to have it done, so we changed to C++.
1. Python 
def ReadChannel(channel):
  adc = spi.xfer2([1,(8+channel)<<4,0])
  data = ((adc[1]&3) << 8) + adc[2]
  return data
It is the function to read SPI data from MCP3008 chip.
 


# Function to convert data gained from MCP3008 to voltage
# rounded to custumized decimal places 
def ConvertVolts(data,places):
  volts = (data * 3.3) / float(1023)
  volts = round(volts,places)
  return volts
 
# Function to calculate temperature 
def ConvertTemp(data,places):
  temp = ((data * 330)/float(1023))-50
  temp = round(temp,places)
  return temp
 
# Define sensor channels
light_channel = 0
temp_channel  = 1
 
# Define delay between readings
delay = 2

# Define temprature warning limit
limit = 23

while True:
 
  # Read the light sensor
  light_level = ReadChannel(light_channel)
  light_volts = ConvertVolts(light_level,2)
 
  # Read the temperature sensor
  temp_level = ReadChannel(temp_channel)
  temp_volts = ConvertVolts(temp_level,2)
  temp       = ConvertTemp(temp_level,2)
 
  # Print results
  print "--------------------------------------------"
  print("Light: {} ({}V)".format(light_level,light_volts))
  print("Temp : {} ({}V) {} deg C".format(temp_level,temp_volts,temp))
  
  if temp>limit:  
       print("warning!")
  else:
       print("temprature is ok")
      
 
  # Wait before repeating loop
  time.sleep(delay)