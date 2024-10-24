In the hydrometry solution of Denmark's Environmental Portal, information on both relative and elevation-corrected water levels can be found.

_Below is Environmental Data, where Water Level can be displayed both as elevation corrected and relative:_

<p align="center">
<img src="https://github.com/user-attachments/assets/0b2c7565-716e-45dc-942e-b8a59ad7309a" width="400">
</p>

_Below is Swagger, where the API can return both Result and ResultElevationCorrected_

<p align="center">
<img src="https://github.com/user-attachments/assets/3ef34d0d-8009-4c78-b764-eeeed54683f5" width="300">
</p>
# Reporting of Water Level and Elevation Measurements
In the hydrometry solution of Denmark's Environmental Portal, information on both relative and elevation-corrected water levels can be found.

Below is Environmental Data, where Water Level can be displayed both as elevation corrected and relative:

_Below is Swagger, where the API can return both Result and ResultElevationCorrected:_

<p align="center">
<img src="https://github.com/user-attachments/assets/2feaea54-b031-459d-8f89-ed1fff8c0a20" width="400">
</p>

As shown above, no elevation-corrected Water Level is calculated if there is no prior elevation setting. On January 15, an elevation setting is made, and from this point onwards, the elevation-corrected Water Level is calculated.

# Elevation Control
If, in our previous example, an elevation control is later performed, resulting in a new elevation setting, the elevation-corrected water level is calculated as a linear interpolation between the two elevation settings.

**_Below is an example of how the elevation-corrected water level is calculated when a later elevation control is performed:_**

<p align="center">
<img src="https://github.com/user-attachments/assets/50de62b0-ee31-404a-a293-f235c6db93bd" width="500">
</p>

The elevation setting reported for February 15 must have a cause code = 3 (elevation control, reasoncode=3), so the elevation-corrected water level for February 1 is calculated as a linear interpolation.

# New Benchmark
If the elevation measurement is not an elevation control but the establishment of a completely new benchmark (the old one may have been removed), then the cause code should be = 2 (new scale pole/benchmark).

If it is a new benchmark, there is no interpolation between the old and the new elevation setting.

_Below is an example of how the elevation-corrected water level is calculated when a new benchmark is established:_

<p align="center">
<img src="https://github.com/user-attachments/assets/c3e030e8-e394-45d6-b2a7-074bf954fa56" width="500">
</p>

# Questions and Answers
**_Q:_** Our logger measures in elevation-corrected water levels; how should I handle this?
<br>
**_A:_** In the system, you should create an elevation setting (21 Elevation level) with an elevation = 0. The date for this measurement must be before the first water level measurement.

**_Q:_** Our loggers are set up and report data before the elevation is set. How do we ensure that all data is displayed as elevation-corrected?
<br>
**_A:_** You can do this by backdating your first elevation measurement to the time the logger was set up. When you report the elevation setting, make sure to do so with a date that is before the first water level measurement.


