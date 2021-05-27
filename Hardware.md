The following sections detail how to setup the different components of the BEVO Beacon IAQ. Each section should be completed in the order written. 

# Raspberry Pi 3|B+
This section highlights the single board computer that runs the BEVO Beacon device. The RPi 3|B+ has built-in WiFi capabilities meaning you can immediately connect your RPi to the internet. 

<img title="rpi3b" alt="rpi3b" width=400 src="https://www.raspberrypi.org/app/uploads/2018/03/770A5842-1612x1080.jpg">

The OS can be found on Raspberry Pi's website [here](https://www.raspberrypi.org/downloads/raspbian/). There are multiple options, but Raspbian Buster Lite utilizes a no-nonsense, command line interface. 

# Sensors
The current version of the BEVO Beacon employs 5 different Indoor Air quality (IAQ) sensors, one light sensor, a real-time clock, and an OLED display. The details of each of these sensors in addition to instructions on how to connect them are given below.

## Carbon Dioxide
The carbon dioxide (CO2) sensor that we use on the BEVO Beacon is the [Sensirion SCD30]() sensor that has now been deprecated in favor of a newer model. 



## Sensor Hardware Connection
The next few sections outlines the sensors and how to connect the sensors to the RPi. 

### Prototyping
The schematic below shows one possible way to connect the sensors to the RPi via breadboard. From left to right in the schematic, the sensors represented are: SCD30, SVM30, SPS30, TSL2591, and RTC PCF8523. *Note: The sensors used in the schematic are NOT exact replicas.*

![bevo_iaq_bb](https://github.com/intelligent-environments-lab/bevo_iaq/blob/master/Setup/Layouts/BEVO_IAQ_bb.png)

### Printed Circuit Board
A printed circuit board (PCB), shown below, was developed for this project. The PCB design does *not* allow for any direct connections to the board via headers except for the the RTC PCF8523 - the other sensors must be connected with wires.

![bevo_iaq_pcb](https://github.com/intelligent-environments-lab/bevo_iaq/blob/master/Setup/Layouts/BEVO_IAQ_New_pcb.png)

The sensors in the schematic above are labeled, and from top to bottom are:
1. SCD30 - Carbon Dioxide, Temperature, and Relative Humidity
2. SVM30 - Total Volatile Organic Compounds
3. SPS30 - Particulate Matter
4. TSL2591 - Light
5. PCF8523/DS1307 - Real-Time Clock
6. SSD1306 - OLED Screen

The remaining sensors are be connected with female-to-female wires after soldering male-to-male header pins to both the PCB and each individual sensor. The PCB in the schematic shows the top view where the connections are routed on the bottom of the board. There are five columns of connections on the PCB. From left to right, these columns represent specific pin connections:
1. Extra GND connection - needed for SCD30 and SPS30 SEL pins
2. GND connection
3. Vin connection
4. Serial Data (SDA) connection
5. Serial Clock (SCL) connection

Two 4.7 k-Ohm resistors are connected at the top and bottom as pull-up resistors. 

The SVM30 and SPS30 are connected through the use of [5-pin female single connectors](https://images-na.ssl-images-amazon.com/images/I/41WAqkLeBJL._SL500_AC_SS350_.jpg) and [4-pin female single connectors](https://images-na.ssl-images-amazon.com/images/I/411g-Ag85ML._SL500_AC_SS350_.jpg), respectively.

For the remaining sensors, wires are cut, crimped, and plugged in with the following specifications:
1. **SCD30**
 - Wires: blue, black, red, yellow, and green wires each cut to a length of 3 inches
 - Female to Female connections:
  - PCB Connection: 5x1 blue, black, red, yellow, green
  - Sensor Connection: 4x1 red, black, green, yellow; 1x1 blue
 - i2c Address: 61
 - Layout:
 
 ![pcb-scd30](https://github.com/intelligent-environments-lab/bevo_iaq/blob/master/Setup/Images/PCB%20-%20SCD30.png)
 
 2. **SVM30**
 *Note: Connectors are provided - wires do not need to be crimped*
 - Wires: red, white, yellow, black
 - Wire to connector
 - i2c Address(es): 58 and 70
 - Layout: 
 
 ![pcb-svm30](https://github.com/intelligent-environments-lab/bevo_iaq/blob/master/Setup/Images/PCB%20-%20SVM30.png)
 
 3. **SPS30**
 *Note: Connectors are provided - wires do not need to be crimped*
 - Wires: red, black, navy, green, yellow
 - Wire to connector
 - i2c Address(es): 69
 - Layout: 
 
 ![pcb-sps30](https://github.com/intelligent-environments-lab/bevo_iaq/blob/master/Setup/Images/PCB%20-%20SPS30.png)
 
 4. **TSL**
 - Wires: black, red, yellow, green
 - Female to Female connections
  - PCB Connection: 4x1 black, red, yellow, green
  - Sensor Connection: 2x1 red, black; 2x1 yellow, green 
 - i2c Address: 29
 - Layout: 
 
 ![pcb-tsl](https://github.com/intelligent-environments-lab/bevo_iaq/blob/master/Setup/Images/PCB%20-%20TSL.png)
 
 5. **RTC**
 - Wires: black, red, yellow, green
 - Female to Female connections
  - PCB Connection: 4x1 black, red, yellow, green
  - Sensor Connection: 4x1 red, black, yellow, green
 - i2c Address: 68 (changes to UU once connected)
 - Layout:
 
 
 
 6. **OLED**
 - Wired: black, red, yellow, green
 - Female to Female connections
  - PCB Connection: 4x1 black, red, yellow, green
  - Sensor Connection: 4x1 red, black, yellow, green
 - i2c Address: 3c
 - Layout:
 
 
 
 6. **RPi**
 - Wires: black, red, yellow, green
 - Female to Female connections
  - PCB Connection: 4x1 red, black, yellow, green
  - RPi Connection: 5x2 (top row) red, red (fan), black, space, space (bottom row) space, yellow, green, space, black
 - Layout:
 
 ![rpi-pcb](https://github.com/intelligent-environments-lab/bevo_iaq/blob/master/Setup/Images/RPi%20-%20PCB%20and%20Fan.png)

### Real-Time Clock Setup
The link to setup three different real-time clocks is found [here](https://learn.adafruit.com/adding-a-real-time-clock-to-raspberry-pi/set-rtc-time). 

## Code Development
(Under Construction)

### Running Code on Startup
With the code ready to run, we can enable it to run on boot of the RPi. To do so we can create service files that are run during the normal power-on process. 
1. Create the .service files (there are three such files in located [here](https://github.com/intelligent-environments-lab/bevo_iaq/tree/master/Setup/Code)
2. Place the .service files in the ```/etc/systemd/system/``` directory
3. You can test your service files before enabling them by typing ```$ sudo systemctl start your_service.service``` and then you can stop the test by typing ```$ sudo systemctl stop your_service.service```
4. Once you are ready, enable the service by typing ```$ sudo systemctl enable your_service.service```
5. Reboot your RPi and the service should run on boot in the background. 

See [here](https://www.raspberrypi.org/documentation/linux/usage/systemd.md) for ruther reading.

## Calibration
(Under Construction)
Due to the nature of low-cost sensors, calibration needs to occur in order to improve their accuracy. 

### SPEC Sensor Initial Calibration
The SPEC sensors need an initial calibration to identify the sensitivity factor. Since the SPEC sensors are the only sensors using serial communication, we have to use a program like [picocom](https://linux.die.net/man/8/picocom) to communicate with them. The following steps allow you to view the output of the SPEC sensors:
1. The SPEC sensors are connected via USB so check to see if they are any USB devices by typing either ```$ lsusb``` or changing into the ```/dev/``` directory and listing all directories/files. In the first case, you should see two devices that start with the name "Cyngal Integrated Products". In the latter, look for "ttyUSB0" and "ttyUSB1" in the ```/dev/``` directory.
2. Use picocom to connect to one of the USB devices (0 or 1) with:
```$ sudo picocom /dev/ttyUSB0```
3. You can check which sensor you are communicating with by typing "e"
4. These sensors need a continuous source of power to function most effectively. When you initially connect them, you should let them run for at least an hour or until the concentration has settled out. To see the measurement values, you have two options:
 1. Pressing enter will return one measurement
 2. Typing "c" will start the continuous measurement, and values will be reported every second.
5. The output is the following: serial number, concentration (ppb), temperature (C), relative humidity, raw value 1, raw value 2, raw value 3, number of days, then hours, then minutes, then seconds that the sensor has been on. 
6. Type "c" and check to see that the concentrations are in relative agreement. If this is the case, you can type "r" to get out of continuous measurement. 
7. If the concentration is stable, you have two options: zero the sensor or specify the concentration in the room:
 1. If the concentration of the pollutant is zero, type "Z" to zero the sensor.
 2. if the concentration of hte pollutant is known, type "S XXX" with the known concentration in ppm.
