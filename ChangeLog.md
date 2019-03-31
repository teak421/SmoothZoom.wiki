## Version 1.50
- Added a nullprt check when the SpringArm has not been setup correct. (thanks to Beerbill).
- Added support for UE 4.22
## Version 1.40
- Added the ability to set the defaults in the PROJECT SETTINGS under GAME.
- Compiled WIN64 version.  Simply go to RELEASES and download the Version 1.40 and put into your engine plugins directory.
- Code cleanup.

## Version 1.32
- Improved tick checking to reduce calls... Thanks to Andre Lohan (dc5ala) for the good catch!

## Version 1.31
- 4.16+ only. No longer uses deprecated function in the build file. Use previous release for versions before 4.16.

## Version 1.3
- Changed AC_SmoothZoom category from Custom to Camera (inside the Actor Component drop down)
- Added default values on the actor component AC_SmoothZoom to prevent crashes if not set and play started.
- Added check on the Blueprint node 'SET SPRINGARM COMPONENT' to prevent compile when no SpringArm component is attached to the pin ASSIGNED SPRING ARM.  Prevents crashing when play started and no assignment has been set.

## Version 1.2 (from Cloud2004)

- Improved FInterpTo to only fire when needed
- Cleaned up unnecessary C++ code
- Cleaned up Check Min / Max of SpringArm

## Version 1.1

- Removed requirement for a ZoomUnits float variable as its been moved to the component itself.
- The calculation to ZoomOut is now done in C++ code rather than making a multiply BP node.
- Created custom UE_LOG category called ZoomLog.
- Removed DesiredArmLenght in the log as it was for me to debug
- Added to the log Smoothness.
- Determined that chickens do not like visiting KFC.
- Created function for logging rather than having it part of the SmoothCameraZoom function
- Removed unnecessary {}