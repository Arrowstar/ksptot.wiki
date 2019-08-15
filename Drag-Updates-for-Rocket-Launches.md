**This article is under construction throughout today and maybe into tomorrow**

The purpose of this article is to define guidelines for updating drag profiles during rocket ascents in Launch Vehicle Designer. The drag properties in question are the values in this window:

![](https://i.imgur.com/51ZmdoB.png)

Which can set both via Launch Vehicle->Edit Initial State->Edit Drag Properties and as an Action for either a sequential or non-sequential Event. The values in the above image are the default values that will be set when you start a new LVD project and represent a general rocket profile that can produce decent results. However if you want things to be as accurate as possible you will need to tweak these numbers to match your rocket as closely as possible.

For the Frontal Area value reference [this wiki page](https://github.com/Arrowstar/ksptot/wiki/Getting-Vehicle-Area-for-LVD-Drag-Force-Calculations). We will deal with both that and the Drag Coefficient (Cd) here.

### Getting the Drag Coefficients

There is no one Cd value for your entire ascent. The Cd value will change throughout the climb and you must account for this.

This article requires that you are using [Ferram Aerospace Research](https://forum.kerbalspaceprogram.com/index.php?/topic/179445-14-17-ferram-aerospace-research-continued-v015111-mach-230619/) so you can extract the Cd values from the game. You could also potentially calculate and log Cd yourself via [kOS](https://forum.kerbalspaceprogram.com/index.php?/topic/165628-173-kos-v1190-kos-scriptable-autopilot-system/) if using at least the v1.1.8.0 release that exposes the atmospheric data necessary. (How to do this is not yet covered in this article).

When using FAR, take video of the game screen during your ascent while the FAR window is open and displaying the flight data:

img

You will then have to go back through and transcribe the Cd values into a spreadsheet. To minimize the workload and still get reasonable results, enter the Cd value for every second of your ascent. If you don't have the data output already, also transcribe the altitude that corresponds to the Cd value.

### Altitude Drag Updates

My current update model is to update Cd at the following altitudes:

1-10km
12km
15km
20km
25km
30km
40km
50km
60km

