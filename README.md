# Marker plotter arm

An interactive 3D marker pen plotter arm, built with three.js in a single HTML file.

- **Shoulder:** NEMA 17 stepper with a 3:1 toothed belt
- **Elbow:** NEMA 17 stepper, direct drive
- **Pen lift:** small hobby servo raising a marker carriage on two rods

Pick a drawing, type words, or draw on the sheet with your pointer. The ink follows the
joint angles after they are rounded to whole motor steps, so changing the microstepping
setting changes the line quality.

## Run it

Live page: https://jtwebguy.github.io/marker-plotter-arm/

Or open `index.html` in a browser. It needs an internet connection, because three.js r128,
OrbitControls and the font load from CDNs.

## Parts

The Bill of materials tab lists the parts with Amazon links. Ticked parts are remembered in your browser.

## Dimensions

| Part | Value |
|---|---|
| Upper arm and forearm | 150 mm each |
| Sheet | 210 x 148 mm (A5) |
| Steps per joint turn at 1/16 | 9,600 shoulder, 3,200 elbow |
| Servo | 90 degrees pen down, 120 degrees pen up |

## G-code

"Copy G-code" exports the sheet as X/Y moves in mm, with `M3 S` commands for the servo.
It needs firmware with SCARA kinematics and has not been tested on real hardware.
