The following sections detail how to setup the different components of the BEVO Beacon IAQ. Each section should be completed in the order written. 

# Raspberry Pi 3|B+
This section highlights the single board computer that runs the BEVO Beacon device. The RPi 3|B+ has built-in WiFi capabilities meaning you can immediately connect your RPi to the internet. 

<img title="rpi3b" alt="rpi3b" width=400 src="https://www.raspberrypi.org/app/uploads/2018/03/770A5842-1612x1080.jpg">

The OS can be found on Raspberry Pi's website [here](https://www.raspberrypi.org/downloads/raspbian/). There are multiple options, but Raspbian Buster Lite utilizes a no-nonsense, command line interface. 

# Sensors
The current version of the BEVO Beacon employs 5 different Indoor Air quality (IAQ) sensors, one light sensor, a real-time clock, and an OLED display. The details of each of these sensors in addition to instructions on how to connect them are given below.

## Carbon Dioxide - SCD30
The carbon dioxide (CO2) sensor that we use on the BEVO Beacon is the [Sensirion SCD30](https://www.sensirion.com/en/environmental-sensors/carbon-dioxide-sensors/carbon-dioxide-sensors-scd30/) sensor that has now been deprecated in favor of a newer model. The pinout for the sensor is shown below. We use the the first four pins (VDD, GND, SCL, SDA) and the last pin (SEL) to wire the sensor to the PCB. If connected properly, the RPI should detect I2C address **61**. 

<img title="scd30" alt="scd30" height=200 align="left" src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/scd30.jpeg">

<img title="scd30_pinout" alt="scd30_pinout" height=200 src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/scd30_pinout.png">

## Particulate Matter - SPS30 
The sensor we use to detect different sizes of Particulate Matter (PM) is the [Sensirion SPS30](https://www.sensirion.com/en/environmental-sensors/particulate-matter-sensors-pm25/). The SPS30 does not come with normal pins, but rather requires a [connection](https://www.amazon.com/dp/B0738CWZPF/?coliid=I10LYEF8REQY88&colid=35KWPX6NA5OOB&psc=0&ref_=lv_cv_lig_dp_it) where the other end is directly soldered to the PCB.

<img title="sps30" alt="sps30" height=200 align="left" src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/sps30.jpeg">

<img title="sps30_pinout" alt="sps30_pinout" height=200 src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/sps30_pinout.png">

## Total Volatile Organic Compounds - SVM30
Total Volatile Organic Compounds (TVOCs) are measured by the SGP30 sensor on the [Sensirion SVM30 module](https://www.sensirion.com/en/environmental-sensors/gas-sensors/multi-gas-humidity-temperature-module-svm30/) which includes a T/RH sensor that we do not use. Similar, to the SPS30, the SVM30 module does not come with traditional pins so we use this [connection](https://www.amazon.com/1-5MM-Female-Single-Connector-Wires/dp/B0738FL793/ref=dp_prsubs_2?pd_rd_i=B0738FL793&psc=1) with the other end directly soldered to the PCB. 

<img title="svm30" alt="svm30" height=200 align="left" src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/svm30.jpeg">

<img title="svm30_pinout" alt="svm30_pinout" height=200 src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/svm30_pinout.png">

## Nitrogen Dioxide - SPEC DGS-NO2
We use the [digital gas sensor from SPEC](https://www.spec-sensors.com/product/digital-gas-sensor-module-no2/) to measure nitrogen dioxide (NO2). The SPEC sensors require a serial connection. Rather than directly wire the sensors to the PCB, we use the USB-A connection that comes with each of the sensors and connect the sensors directly the RPi. However, the pinout is still shown below.

<img title="dgs_no2" alt="dgs_no2" height=200 align="left" src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/spec_dgs_no2.jpeg">

<img title="dgs_no2_pinout" alt="dgs_no2_pinout" height=200 src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/spec_dgs_no2_pinout.png">

## Carbon Monoxide - SPEC DGS-CO
We use the [digital gas sensor from SPEC](https://www.spec-sensors.com/product/digital-co-sensor/) to measure carbon monoxide (CO). Again, we connect the SPEC DGS-CO sensor directly to the RPi through a USB-A connection, but the pinout is provided again.

<img title="dgs_co" alt="dgs_co" height=200 align="left" src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/spec_dgs_co.jpeg">

<img title="dgs_co_pinout" alt="dgs_co_pinout" height=200 src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/spec_dgs_co_pinout.png">

## Light - TSL2591
To measure light, we use the [TSL2591](https://www.adafruit.com/product/1980) sensor created by Adafruit. The sensor and description of pins is given below. For our purposes, we simply use the GND, VDD, SCL, and SDA pins and leave the rest floating. The pins are clearly labeled on the sensor and technical readouts are not given here.  

<img title="tsl" alt="tsl" height=200 align="left" src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/tsl2591.jpeg">

<img title="tsl_pinout" alt="tsl_pinout" height=200 src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/tsl2591_pinout.png">

## Real-Time Clock - PCF8523
To ensure that exact time is kept when the device is disconnected from WiFi, we include a Real-Time Clock (RTC) developed by Adafruit - the [PCF8523](https://learn.adafruit.com/adafruit-pcf8523-real-time-clock). The sensor is shown below with clearly labeled connections. We do not use the square-wave (SQW) pin, but connect the remaining four. 

<img title="rtc" alt="rtc" height=200 src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/pcf8523.jpeg">

## OLED Display - SSD1306
The last major component is the OLED display that cycles through the different measurements made by all of the sensors - we use the SSD1306. The module with the labeled connections is shown below. From left to right (based on the image), those connections are GND, VCC, SCL, and SDA. 

<img title="OLED" alt="OLED" height=200 src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/ssd1306.jpeg">

# Printed Circuit Board
A printed circuit board (PCB), shown below, was developed for this project. The PCB design does *not* allow for any direct connections to the board via headers except for the the RTC PCF8523 - the other sensors must be connected with wires.

<img title="pub" alt="pub" width=100 align="left" src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/pcbs/bevo_iaq.png">

From left to right, the connections on the PCB are:

Ground (GND1) - Black

GND2 - Black

VDC - Red

Serial Data (SDA)- Yellow

Serial Clock (SCL) - Green

Connections for two 4.7 k-Ohm resistors are given at the top and below the RTC connection for the pull-up resistors for the SDA and SCL.