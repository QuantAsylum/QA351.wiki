The QA351 provides two channels of measurements: A high-resolution main channel (uV resolution) and a lower-resolution aux channel (mV resolution).

The QA351 is NOT designed to measure high-energy circuits. High-energy circuits are circuits that are connected to the grid. The QA351 is a CAT I device, which is the "weakest" designation for measurement devices. This means you must take external measures to ensure transient events (such as a lightening strike) are clamped and are NOT propagated through the device you are measuring. 

The main screen of the QA351 is shown below:
![](https://user-images.githubusercontent.com/27789827/69012585-3cb61b80-092c-11ea-9711-244a5779783c.png)

The two measurement channels are shown, stacked atop each other. The buttons for each channel accomplish the following:

**+/-50V** This sets the maximum input of the high resolution channel. This channel exhibits 10M ohm input impedance with a +/-5V input range in the low range with about 1uV of resolution. In the high-range, the channel exhibits 2.2Mohm input impedance with a +/-50V input range and 10uV of resolution. The AUX input doesn't have this button, because it's range is +/-50V always (with a 2M ohm input impedance).

**Toggle Graphs** This will enable or disable the displayed graphs for that particular channel.

**Reset** This button resets the collected statistics and re-starts collection process.

**Config** This button will open a configuration menu, as shown below:![](https://user-images.githubusercontent.com/27789827/69012675-265c8f80-092d-11ea-8ef8-d5d12b4229d9.png)

In the channel settings dialog, you can edit the Y axis (dislay in PPM, mV or uV), the depth of the history (in samples) and also customize the channel name and math. This allows you to use an external sense resistor, for example, to display current.

# Logging
Logging is enabled in the File menu. When logging is toggled, you will be asked to specify the log file and also the logging interval (5 seconds or more). Inside the log, you will see output similar to the following:

```
#QA351 Data Log
#Logging file Created on 11/14/2019 11:07 AM
#Logging Interval: 5 seconds
#Main Calibrated: True
#Aux Calibrated: True
#System Time, time since start (seconds), Main Value (volts), Aux Value (volts), QA351 temperature (C)
11/17/2019 11:07:14 AM, 0.00, 2.499995, 0.000, 23
11/17/2019 11:07:19 AM, 5.02, 2.499997, 0.000, 23
11/17/2019 11:07:24 AM, 10.04, 2.499997, 0.000, 24
11/17/2019 11:07:29 AM, 15.06, 2.499997, 0.000, 23
11/17/2019 11:07:34 AM, 20.08, 2.499997, 0.000, 23
```

The output above shows that every 5 seconds (or whatever your specified logging interval is), there will be a time stamp, a delta time (from logging start), and the readings of the main channel, aux channel, and the QA351 temperature.

The QA351 temperature should be considered somewhat coarse: There is 2-4 degrees of offset error. But the temperature is monotonic with no missing codes.

# Reflashing
When a new version of the QA351 is installed, upon launch it will verify the firmware in the QA351 matches the firmware expected by the new install. If not, you will be prompted to download new firmware to the QA351. During the download, do not unplug the QA351. The update should take under 1 minute. After updating, you should re-plug the QA351 and re-launch the QA351 application. 



