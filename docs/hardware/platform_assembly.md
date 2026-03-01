# Platform Assembly

This document describes the steps required to assemble the car hardware from the ground up.

!!! warning "These steps have been completed for you"
    Prior to the FRI course, these steps have been completed for you, but are included here for completeness.

## Bill of Materials

## Power Board
TODO: Soldering PCB

## Flashing VESC
TODO  

## Flashing Orin
TODO  

## Chasis Motor
Strip all parts, including removing original motor, and all screws.  
Put flipped M3 x 10 mm Socket Head Cap Screw as shown
![Screw](../img/screw_placement.jpeg)
in the places where the standoffs go, seen below, including adding 2 M3 mm x 14mm x 5 mm standoff male - female at the bottom
![Standoffs](../img/standoff_place.jpeg)  
Attach new AR390228 BLX 3656 3S bldc motor as shown with washer and m3 x 16mm Socket Head Hap Screw
![Motor Placement](../img/motor_placement.jpeg)

## VESC Controller
From the 3 wires that are coming out from the mosfets on the VESC, solder the other side to 4mm female Gold Bullet Connectors (C131-20) with heat shrink on top of it

![Bullet Connectors](../img/bullet_connectors.jpeg)

Solder other 2 wires on the other side to female TRX Connectors, [Demonstration](https://www.youtube.com/watch?v=2ubV0QAkhqM)

![TRX Connectors](../img/trx_connectors.jpeg)

TODO: JST-ST 3 pin on left over cables from VESC  
Remove all inner and outter screws from motor controller case  
Insert VESC into case as shown, ensuring MOSFETS lay on top of the cussions
![VESC_Placement](../img/vesc_placement.jpeg)
Secure VECS with inner m3 x 8mm given screws, ensuring not squishing any wire  
Now secure VESC with case cover with given m3 x 8mm screws  
Connect Mini-USB side of Mini-USB to USB cable to VESC  
Tap the 4 most outer holes for an m5 screw  
Screw motor controller to wooden plate as show below with m5 x 12mm flat head socket cap screw  
Your bottom plate should now look like this
![VESC Attached](../img/vesc_attached.jpeg)


## Wiring
From your lidar, on the 6-pin JST connector cable, for this purpose we can remove all cables except the brown and blue (12V and GND). Strip and connect to corresponding entrance on the screw terminal marked LiDAR. 

From your 2.5 mm x 5.5mm DC barrel jack pigtail, screw in on corresponding sides in the screw terminal marked JETSON

Create two 14AWG TRX male connector pigtails (demonstration above) and connect them to the corresponding side of the screw terminals marked BAT and VESC  
Your final power board should look like below
![Power1](../img/power1.jpeg)
![Power2](../img/power2.jpeg)


## Mounting
M3 tap the two corner holes of the LiDAR and attach 3d printed piece by screw in M3 x 8mm allen flathead as shown below
![LIDAR Place 1](../img/lidar_placement_1.jpeg)
M3 tap four corner holes of the bottom part of the 3d printed piece, and also tap the corresping holes for the other 3d printed part. Attach with 4 M3 x 8mm allen flathead screw. 
![LIDAR Place 2](../img/lidar_placement_2.jpeg)  
Attach LiDAR with 3d printed mount to plate as shown below with m3 screw from the bottom
![LIDAR Place 3](../img/lidar_placement_3.JPG)  

Atach Orin to plate with allen M2.5 x 11 mm socket head cap screw in the shown location
![Orin Placement](../img/orin_placement.jpeg)  

Put two 8mm f-f standoffs on the bottom of the power supply board with an m3 x 6mm pan head screw in the holes that sit on the sides of the BAT and VESC terminals

Attach power board to plate by screwing two holes without standoffs to the orin 3d printed mount using m3 screws, and the other side with m3 flat head screw through the bottom of the plate, connecting to the standoffs as seen bellow  
![Power Placement](../img/power_placement.jpeg)  

Screw in IMU by screwing the last 2 holes of the 3d printed LiDAR mount close to the Jetson with the two holes of the IMU, using a M3 x 4 mm flathead screw, then connect the following pins to jetson pins with f-f jumper wires  
VCC->1  
GND->3  
SCL->5  
SDA->6
![IMU Placement](../img/imu_place.jpeg)

Mount USB hub by placing it on the gap left on the other side of the LiDAR mount, and securing it using the two 3d printed clamps by screwing them in into the plate as such
![USBHub_Place](../img/usbhub_placement.jpeg)

## Connecting
Connect VESC TRX connector from power supply to the TRX connector coming from the VESC on the bottom of the plate  
Connect Jetson barrel jack from power supply to Orin  
Connect LiDAR ethernet cable into Jetson  
Connect USB Hub into Jetson with attached cable  
Connect one end of your HDMI cable into the Jetson

![Ports](../img/ports.jpeg)

## Camera
Screw in camera with m2 x 4mm flat head countersunk screw on the flat side of the 3d prined part
![Camera1](../img/camera1.jpeg)
Then screw in mount at the front of the car with m3 x 16mm pan head screw
![Camera2](../img/camera2.jpeg)
Then slide in cover
![Camera3](../img/camera3.jpeg)

## Mounting Plate
Mount the plate, alliged with the standoffs we put at the beginning and screw in with m3 x 8mm flathead countersink screws  
Cross over the TRX connector coming out of BAT from the power supply board to the other side of the plate on the bottom as we are going to place the battery on the empty gap in the chasis  
Connect Gold bullet connectors from VESC to motor  
Connect JST-SM 3 pin connector from VESC to JST-SM 3 to motor controller on chasis  
Connect rasbery pi camera cable to CAM0, sliding it through slit in plate  
![Camera Place](../img/camera_place.jpeg)


## Screen
TODO: Switch solder and attached to 3d printed 

Screw in two m3 screws in the hole, as to leave thread hanging out of screen as such
![Screen1](../img/screen1.jpeg)

Connect micro usb side of cable to screen, connect the other USB side to the USB hub. Now place screen on mount, alligning the ports  
Screw in screen with m3 screws
![Screen2](../img/screen2.jpeg)  
Connect USB coming out from the screen to USB Hub on plate  
Now put the screen on designated spot on the plate, sliding BAT and VESC cables through the bottom of the plate using the slit, and sliding in the switch from the power supply in the hole on the screen mount. Screw in with the m3 screws from above that were left hanging  
Connect HDMI cable from Orin to screen  
Connect pin from screen switch cable to e-stop on power supply board  
![E-Stop](../img/estop.jpeg)  
![Complete Car](../img/complete_car.jpeg)