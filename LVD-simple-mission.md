WIP - 

[KSPTOT 1.6 announcement](https://forum.kerbalspaceprogram.com/index.php?/topic/33568-winmaclinux-ksp-trajectory-optimization-tool-v167-lvd-kos-integration/&do=findComment&comment=3485527)

Launch LVD

Launch vehicle>Edit Initial State
To define the orbit as we usually do select Keplerian Orbit Elements and Body Centered Inertial at the top.

You can copy the orbit of an existing ship from the save or directly from the game (although this needs to previously set up aconnection with the game)with right click.

Settings>Integration Settings>Max. Simulation Time. Insert a number in seconds that covers the whole duration of your planned mission.

Double click the existing event under Insert sequential event. Rename it ejection burn. Bottom left Add Action>Add Impulsive Delta-V. Double click. Delta-V Frame>Orbit Frame. Set prograde to 5000, tick opt, limits (o,10000). Normal 0, opt, (-3000,3000).Radial 0,opt,(-3000,3000)

Add a second even. Name it "leave Kerbin SOI". Set termination to 200000s. Don't tick opt.



