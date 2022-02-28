The current version of the BEVO Beacon employs 5 different Indoor Air quality (IAQ) sensors, one light sensor, a real-time clock, and an OLED display. The details of each of these sensors in addition to instructions on how to connect them are given below.

![open_beacon](https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/images/bevo_open_connections.png)

## Carbon Dioxide - SCD30
The carbon dioxide (CO2) sensor that we use on the BEVO Beacon is the [Sensirion SCD30](https://www.sensirion.com/en/environmental-sensors/carbon-dioxide-sensors/carbon-dioxide-sensors-scd30/) sensor that has now been deprecated in favor of a newer model. The pinout for the sensor is shown below. We use the the first four pins (VDD, GND, SCL, SDA) and the last pin (SEL) to wire the sensor to the PCB. If connected properly, the RPI should detect I2C address **61**. 

<img title="scd30" alt="scd30" height=200 align="left" src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/scd30.jpeg">

<img title="scd30_pinout" alt="scd30_pinout" height=200 src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/scd30_pinout.png">

## Particulate Matter - SPS30 
The sensor we use to detect different sizes of Particulate Matter (PM) is the [Sensirion SPS30](https://www.sensirion.com/en/environmental-sensors/particulate-matter-sensors-pm25/). The SPS30 sensor module does include pins or locations for pins like the CO@ sensor, but rather requires a [connection](https://www.amazon.com/dp/B0738CWZPF/?coliid=I10LYEF8REQY88&colid=35KWPX6NA5OOB&psc=0&ref_=lv_cv_lig_dp_it) where the other end can either be directly soldered to the PCB or male/female headers can be attached which then plug into the PCB (the latter is what is done on later versions of the BEVO Beacon).

<img title="sps30" alt="sps30" height=200 align="left" src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/sps30.jpeg">

<img title="sps30_pinout" alt="sps30_pinout" height=200 src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/sps30_pinout.png">

## Total Volatile Organic Compounds - SVM30
Total Volatile Organic Compounds (TVOCs) are measured by the SGP30 sensor on the [Sensirion SVM30 module](https://www.sensirion.com/en/environmental-sensors/gas-sensors/multi-gas-humidity-temperature-module-svm30/) which includes a T/RH sensor that we do not use. Similar, to the SPS30, the SVM30 module does not come with traditional pins so we use this [connection](https://www.amazon.com/1-5MM-Female-Single-Connector-Wires/dp/B0738FL793/ref=dp_prsubs_2?pd_rd_i=B0738FL793&psc=1) with headers attached to the other end which plug into slots on the PCB.

<img title="svm30" alt="svm30" height=200 align="left" src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/svm30.jpeg">

<img title="svm30_pinout" alt="svm30_pinout" height=200 src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/svm30_pinout.png">

## Nitrogen Dioxide - SPEC DGS-NO2

We use the [digital gas sensor from SPEC](https://www.spec-sensors.com/product/digital-gas-sensor-module-no2/) to measure nitrogen dioxide (NO2). The SPEC sensors require a serial connection. Rather than directly wire the sensors to the PCB, we use the USB-A connection that comes with each of the sensors and connect the sensors directly the RPi. However, the pinout is still shown below.

<img title="dgs_no2" alt="dgs_no2" height=200 align="left" src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/spec_dgs_no2.jpeg">

<img title="dgs_no2_pinout" alt="dgs_no2_pinout" height=200 src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/spec_dgs_no2_pinout.png">

> We no longer use the NO2 module on the latest version of the BEVO Beacon for two reasons: (1) the resolution on the sensor is 20 ppb which is too low for indoor conditions and (2) we swapped the Raspberry Pi 3B+ for a Raspberry Pi Zero which only includes one USB port which we use for the carbon monoxide sensor.

## Carbon Monoxide - SPEC DGS-CO
We use the [digital gas sensor from SPEC](https://www.spec-sensors.com/product/digital-co-sensor/) to measure carbon monoxide (CO). Again, we connect the SPEC DGS-CO sensor directly to the RPi through a USB-A connection, but the pinout is provided again.

<img title="dgs_co" alt="dgs_co" height=200 align="left" src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/spec_dgs_co.jpeg">

<img title="dgs_co_pinout" alt="dgs_co_pinout" height=200 src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/spec_dgs_co_pinout.png">

## Light - TSL2591
To measure light, we use the [TSL2591](https://www.adafruit.com/product/1980) sensor created by Adafruit. The sensor and description of pins is given below. For our purposes, we simply use the GND, VDD, SCL, and SDA pins and leave the rest floating. The pins are clearly labeled on the sensor and technical readouts are not given here.  

<img title="tsl" alt="tsl" height=200 align="left" src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/tsl2591.jpeg">

<img title="tsl_pinout" alt="tsl_pinout" height=200 src="https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/hardware/sensors/images/tsl2591_pinout.png">