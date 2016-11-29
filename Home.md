## Smooth Zoom Documentation - Version 1.00
***
The Smooth Zoom Actor Component plugin allows for easy creation of smooth camera zoom on any Actor / Pawn / Character that has a spring arm and camera component. This plugin is in BETA form and could crash, but I've (and others) have tested and it appears to be working fine.  Once additional testing has been completed, I'll change the version to 1.00 and compile as SHIPPING.

To use this plugin, you will need to copy the contents into the PLUGINS folder inside of your project directory.  Start the editor and enable under the PLUGINS menu option under EDIT.

Before adding the SmoothZoom component to your Blueprint, be sure to go to your project settings and add the necessary InputActions (i.e. ZoomIn, ZoomOut).

There are a couple of things you will need to do to get this working...the first is to ADD COMPONENT on any Actor / Pawn / Character that has a SpringArm and Camera attached.  The name of the component is AC_SmoothZoom.  Once its added, click on it and you will notice properties to the right.  

- Min Target Length
- Max Target Length
- Zoom Smoothness (start with 9)
- Current Version
- Debug (this will display important information in your log)

You will need to create a float variable called ZoomUnits.  The ZoomUnits is the amount that will change each time you move your mouse wheel.  For example, if its set to 100, then when you hit the mouse up, your TargetArmLength will decrease by 100 units.  If you turn on the Debug you can see that in action.

Once your settings on the AC_SmoothZoom component and the ZoomUnits variable are set you can build create the necessary nodes.

A picture is worth a thousand words, so see below.

![Example BP](https://s19.postimg.org/hnzoh34hf/BPExamples.png)

Special thanks to Orfeas Eleftherior for guidance and also to Valkrysa for testing.  And, to VictorBurgos who said my first version sucked (and it did) which forced me to keep going!

Unreal Engine forum link [here.](https://forums.unrealengine.com/showthread.php?129845-Smooth-Zoom-Actor-Component-Plugin)


