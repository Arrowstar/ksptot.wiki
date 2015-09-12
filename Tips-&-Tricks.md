There are plenty of things you can do with KSPTOT/Mission Architect and its accompanying suite of tools that you may not think off at first blush. Here are a collection of things I've discovered so far.

## High-Precision Orbital Period

Mission Architect will give you the orbital period of your vessel's current initial and final state in the text box that pops up when you hover the cursor over either state info box. However this is only to 1-2 significant digits if the whole number is large, since there is a limited amount of space. Too big a number and you're looking at scientific notation.

To get the full value for the orbital period, copy the True Anomaly of your current State event and add a True Anomaly Coast event immediately afterwards in which you paste the True Anomaly and set the Revs Prior to 1. Save the event then re-open it and change the event type to Delta Time - the text box will update and you'll have the number of seconds to complete one orbit out to 8 significant digits and easily copyable. You can paste it into one of the KSPTOT time fields to get the value of the orbital period in years, days, hh:mm:ss - note however that a value of 0 = 1y, 1d!

## Multi-Plot Graphing

A "feature" of the Graphical Analysis tool in Mission Architect is that, independent of the data being run by the tool, everything is output to the _same window_. So, if you open a mission file and tell MA to graph the craft's altitude over time, then leave the output window open, open another mission file and tell MA to graph that craft's altitude over time, a second line will appear on the graph. This also works for the same mission file data, for example if you want to see your ship's distance to Duna and Eve, first tell the Graphical Analysis tool to plot for Duna, then leave open the output window and change the Reference Celestial Body setting to Eve. A basic example would be to find out when your interplanetary craft has come close to its destination than its origin:

![](http://i.imgur.com/VuFqMqk.png)

But you can also take this further and plot out some pretty awesome graphs - like this one telling you exactly when contact will be lost with the last communications satellite around Kerbin your craft can see while speeding off towards Mun if its antenna ranges are 500km and 2.5Mm:

![](http://i.imgur.com/1tVKFTv.png)

## Plotting the Planets/Moons

Want to know exactly where in its orbit Duna will be on y3 d156? Mission Architect can tell you that, if you simply treat Duna as a vessel for it to plot around the sun:

1. Make sure Mission Architect is closed
2. Open the Rendezvous Maneuver Sequencer from the KSPTOT->Tools->Maneuver Planning menu
3. Change "Orbiting About" to the parent of the body you want to plot (in this case the Sun for Duna)
4. Select your body from the drop-down box under Initial Orbit Info
5. Right-click and select Copy Orbit to Clipboard
6. Close RMS and go to your KSPTOT install folder and open bodies.ini
7. Delete the entire entry for Duna and Save As bodies_edited.ini
8. Goto KSPTOT->File-Load Bodies from File and select bodies_edited.ini
9. Open Mission Architect, open the Initial State, right-click and select Paste Orbit from Clipboard
10. Ensure that the drop-down box under Orbit correctly contains the parent body (Sun, in this case for Duna)
11. Save the event and create a Coast event
12. Select "Go to UT" from the drop-down and right-click the text value box to enter in a date/time
13. Save the Coast event for y3 d156

You now have not only the current position of Duna, but through the Graphical Analysis tool you can also find its relative distance/speed to any other body in the Kerbol system, for starters. Note that by deleting Duna you prevented Mission Architect from thinking you were impacting the center of Duna, and even after you restore the proper bodies.ini file the Mission Architect save file will still remember that Duna has been deleted.

Couple this with the previous tip and you can find out things like exactly when and where planets/moons will line up for conjunctions/oppositions, eclipses, etc:

![](http://i.imgur.com/gxpKXDD.png)

## Non-Obvious Features of the Figure Window

Whenever you output a graphical analysis or pop-out the orbital display you get a Figure window, with a toolbar that includes a rotation tool, data point tool, zoom in/out tools, pan tool, color bar and legend displays. These can all be used in _a lot_ of ways that don't seem obvious. First rule - right-click and explore the extra options each tool can offer. For example you can set the Data Point cursor Selection Style from Snap to Mouse Position to get more fine-grained data. 

You can also Alt+Left-click to create additional data point cursors that can be moved/deleted independently and stay snapped to whatever line they were originally created on. (Create one on an Ap/Pe marker line and you can drag it down to the altitude plot line to get the exact Ap/Pe value & time)

When looking at a 3D graph like an orbital plot display, selecting a zoom tool and clicking will move your view in/out, but you can also click and drag for much finer zoom movement.

If you select the Rotation tool, right-click and choose the "Go to X-Y view" preset, you can then select the Zoom In tool and drag a box that will crop the field of view so if you go back to Rotate, you'll now only see what is in that box. (as you may have guessed, X-Y is the default view for 2D line graphs)

If you have a Legend box displayed, you can click the currently-selected tool to _unselect it_ and then double-click on the names of the data lines to edit them. Or drag the box to a new location (same for Colorbars).

Yes, you can indeed save and load the figures that you create.

## Changing Orbit Line Colors

If there is a particular sequence in your mission you would like to save as an image to show to others and are annoyed by the low-contrast colors of some of the orbital lines (I'm looking at you, Cyan and Yellow) making them difficult to see, simply add 0 second Delta Time coast events into your mission prior to the lines you want to change. Each event will not change anything about your mission plan other than to add a new event, which will re-arrange the order the colors are drawn for the plot lines. Add as many as needed where needed to get the color combo you want.