The BEVO Beacon boasts the capability of using 6 commercially available sensors to gather 24 variables regarding indoor air quality (IAQ) alongside other measures such as light. This page highlights the software that was developed by three researchers in the IELab: Kingsley Nweye, Hagen Fritz, Tung To, and Calvin Lin. 

The basic outline is given below which summarizes the [`main`](https://github.com/intelligent-environments-lab/bevo_iaq/blob/master/bevobeacon-iaq/main.py) script:

![software_process](https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/images/software_process_wide.png)

To save on power, we enable (and then later disable) certain sensors at each measurement iteration. Then, five measurements from each sensor are taken _asynchronously_ using Python's [`asyncio`](https://realpython.com/async-io-python/). Ideally, a sensor would take five measurements, but for various reasons, might only return a few numeric results. Regardless of the number of measurements taken, we average the numbers returned from each sensor and then report these values. We then calculate the time needed to sleep before the next minute and pause the code's execution. 

The `main` script imports code from a few other classes which we have either written ourselves or adapted from open-source software:
* [`adafruit`](https://github.com/intelligent-environments-lab/bevo_iaq/blob/master/bevobeacon-iaq/adafruit.py): contains classes to read from the light and TVOC sensors
* [`sensirion`](https://github.com/intelligent-environments-lab/bevo_iaq/blob/master/bevobeacon-iaq/sensirion.py): contains classes to read from the CO2 and PM sensors
* [`spec_dgs`](https://github.com/intelligent-environments-lab/bevo_iaq/blob/master/bevobeacon-iaq/spec_dgs.py): contains classes to read from the CO and NO2 sensors

In addition, we include a function to write data to an AWS S3 bucket if the user has configured the `aws.env` file correctly that was created in `/lib/systemd/system/` when running the [`install_rpi.sh`](https://github.com/intelligent-environments-lab/bevo_iaq/blob/master/rpi_install.sh) script. The following lines should be included based on your AWS S3 bucket:

```
AWS_ACCESS_KEY_ID='<access_key>'
AWS_SECRET_ACCESS_KEY='<secret_access_key>'
BUCKET_NAME='<bucket_name>'
```

Regardless if this information is supplied or not, the device will still store data on the SD card. 