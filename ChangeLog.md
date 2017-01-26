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