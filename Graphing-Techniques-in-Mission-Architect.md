If you want to provide visual analysis for your missions the Graphic Analysis tool can be the very useful obvious choice, but you can also get a lot of value out of the plot in the main MA window as well as from the Mission Animator tool. I've made [many visualizations](https://www.flickr.com/photos/kerbal_space_agency/albums/72157659922998400) for my [Kerbal Space Agency](http://www.kerbalspace.agency) roleplay, and I'm going to take several examples and break down how they were made to help give others an idea of what they can do. We'll start simple.

![](http://i.imgur.com/LcVU6qe.png)

This graph was created with the Graphical Analysis tool in two passes. Although it wasn't by design, if you happen to leave the figure window that the tool creates at the end of a plot and tell it to create another graph, it will be plotted atop the original. This works even if you load a new project - the Graphical Analysis tool will always output to the Figure 1 window. If that window has already been created, any additional plots will go over it.

Now, if you do this with two different types of plots (first speed and then altitude, for example) that can have wildly different x/y values you won't end up with a nice combination of the two (for that you need to tell the Graphical Analysis tool to plot them together but separately using the Subplots option). However if you plot distance twice but just change the spacecraft or target body, you'll end up with a graph shown above. Don't forget you need to manually change the line colors if you want them to vary.

The text labels were added with Paint.NET.

![](http://i.imgur.com/1tVKFTv.png)

Here's a more complicated example based on the above concept. Here we are using the Subplot feature to have the Graphical Analysis tool output two plots per run and each time it is run we change the Reference Spacecraft and line color. Looking at both distance from our current craft and line of sight, we can determine which communications satellites will be the last to talk to us from 500km and 2,500km omni antenna ranges. Every output window has the option to show a legend, and if you unselect all cursor tools you can double-click to edit the name of the various lines that were plotted. You can also right-click to edit the box's position and properties.

![](http://i.imgur.com/yEANkBU.png)

Here is an example using all the previous techniques in addition to the Marker Lines option that lets you place a horizontal or vertical reference line on the plot. If you are stacking plots note that you only have to remember to draw this reference line once, but you can draw it multiple times without issue. As of right now the reference line color cannot be changed. This plot is showing the results of finding an orbit that will place a third communications satellite as close to optimally-spaced between two others already in orbit.

**Be careful** when re-running the Graphic Analysis tool after it has been closed. It will re-open with default settings. If you make a plot in Mission Elapsed Time and then a second plot atop that in normal Time, your x-axis will get completely screwed up. Stacked plots need to be direct comparisons from a single point of reference.

![](http://i.imgur.com/UFLjJmm.png)

Mission Architect gives you a small plot window to show you trajectories, but if that's not big enough for you then you can click the Pop Out Orbit Display button below it and get a separate figure window that can be resized, scaling the figure within it as well. This lets you put a lot into a single figure and be able to make it large enough for it not to look jumbled.

The above image was created from SFS states that were saved after every time the craft was loaded in the game. Looking at the Mission Architect event window you would basically see Set State -> Coast -> Set State -> Coast -> Set State -> Coast etc, etc. The lines 