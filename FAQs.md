## I cannot connect my TALON to Windows
* TALON uses BLE to connect. Please be sure you have a BLE adapter with your PC.
* [Steps to follow when connecting TALON in Windows](https://github.com/TalonRing/Talon-DevKit/wiki/TALON-SDK-for-Windows)

## I feel my TALON is drifting
* Please let your TALON rest on a table for 5-7 seconds. It will do self-calibration.
* If Step 1 doesn't work, please use TALON App to do the firmware calibration
  * Download and install [TALON App](https://github.com/TalonRing/Talon-DevKit/wiki) on your Andriod device
  * Download and save the [calibration firmware](https://www.dropbox.com/s/5g2kc12n6q1p8m7/TalonGYROCAL_OAD_V6.bin?dl=0) to Android device **/Download** folder
  * Download and save the [latest firmware](https://github.com/TalonRing/Talon-DevKit/wiki) to Android device **/Download** folder
  * Follow the steps in TALON App: Scan --> Connect --> OAD Service --> Select Image --> TalonGYROCAL_OAD_V6.bin --> Start Programming. 
  * After OAD update finish, your TALON will do the calibration for 10 seconds. Please be sure your TALON is not moving.
  * TALON App will automatically back to the scan page. Scan and Connect your TALON and follow the steps in TALON App to update the latest firmware.