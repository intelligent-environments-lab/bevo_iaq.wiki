The Total Volatile Organic Compound (TVOC) sensors required a more simplistic approach to calibrate because of their varied sensitivity to different compounds. Rather than calibrate these sensors by comparing to a reference or through the use of a gas standard, we instead calibrated the sensors to each other to ensure they were reporting similar values. We conduct calibration efforts in only the controlled, environmental laboratory chamber.

# Environmental Chamber
We use TVOC data gathered during [calibration efforts for CO2](https://github.com/intelligent-environments-lab/bevo_iaq/wiki/Calibrating-Carbon-Dioxide-Sensors) since the researcher we use as a source for CO2 also works as a source for VOCs. Most TVOC sensors are used in occupancy detection and therefore are sensitive to compounds that come from exhaled breath.

![chamber_setup](https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/images/chamber_setup.png)

Each of the four experiments (3 for model generating, 1 for testing) were conducted in the following manner:
1. Start data collection on the Beacons and reference monitor
2. Run for 30 minutes with no source
3. Researcher enters the space (source) at minute 30 and works in a seated position, respiring normally
4. Researcher exits the chamber, closing the door behind them, at minute 60.
5. Run for 30 minutes with no source
6. Door to the chamber is opened slightly at minute 90 to increase the penetration of lab space air
7. Experiment ended at minute 120

During the experiment, one rotating house fan is used to induce mixing and the ventilation system is _not_ active -- the only ventilation provided to the space is by infiltration through small cracks between the double doors. 

Univariate, linear least-squares regression models are created for each of the first three experiments and the two model parameters -- intercept and slope -- are averaged across these three experiments. We used the averaged output from all devices we tested as the reference concentration. The models are then applied to data from a fourth experiment to assess the model's performance. The image below represents an example outcome from the TVOC calibration efforts in the environmental chamber.

![tvoc_chamber_example](https://github.com/intelligent-environments-lab/bevobeacon-RD/blob/main/images/calibration-tvoc-timeseries_comparison-wcwh_s21.png)