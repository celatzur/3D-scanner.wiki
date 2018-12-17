Welcome to the 3D-scanner wiki!
<p align="center">
<img src="https://github.com/celatzur/3D-scanner/blob/master/images/3DScanner_v01.jpg" width="448" height="366" />
</p>
This is a turntable for a 3D scanner controlled with arduino, which also shoots, via bluetooth, a phone camera to later reconstruct the object with photogrametry on a computer.

Components:

   - Arduino Nano
   - 4 push buttons (play, shoot)
   - On/off switch for bluetooth
   - Cheap Bluetooth device
   - 28BYJ-48 Stepper Motor
   - ULN2003 driver for the motor

This is the schematic of the project:

<img src="https://github.com/celatzur/3D-scanner/blob/master/images/3DScanner_v02%20Sketch%202_schem.jpg" width="728" height="656" />

First version of the interior, without any circuitry, showing just the stepper motor and the hole for the mini-usb power input:

<img src="https://github.com/celatzur/3D-scanner/blob/master/images/3DScanner_inside_v01.jpg" width="416" height="312" />

Teardown of the bluetooth device that will be used to automatically take photos with a phone after each step of the motor:

<img src="https://github.com/celatzur/3D-scanner/blob/master/images/Bluetooth_original.jpg" width="416" height="312" />


Label for the device, made with InkScape. The white parts are meant to be cutted off, and the grey circles hopefully will mask enough the led light in order to no distort the photos.

<img src="https://github.com/celatzur/3D-scanner/blob/master/images/label_v06.png" width="412" height="331" />

Wood varnish to protect the housing:

<img src="https://github.com/celatzur/3D-scanner/blob/master/images/Housing_Varnish.jpeg" width="477" height="372" />