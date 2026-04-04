# LCD Documentation

## Circuitry  - Pin Layout
 Arduino Pin | RA8875 Driver Board Pin
 -- | --
 9 | RST
 10 | CS
 11 | MOSI
 12 | MISO
 13 | SCK
 5V | VIN
 Gnd | Gnd

<img width="250" alt="IMG_4087" src="https://github.com/user-attachments/assets/702a202c-d585-44a3-af59-b09bb15f6cec" />
<img width="250" alt="IMG_4137" src="https://github.com/user-attachments/assets/18300c4a-bb8d-4f09-be58-eff7ac763a25" />
<img width="250" alt="IMG_4138" src="https://github.com/user-attachments/assets/ad01a1fb-8d8f-4e8d-a430-22ab9dc61d1d" />
<img width="250" alt="IMG_4154" src="https://github.com/user-attachments/assets/0bf8295e-90cf-41da-a866-69c67d27f69b" />
<img width="250" alt="IMG_4088" src="https://github.com/user-attachments/assets/ddd2240c-f6b5-4bf7-ba32-a189ff97c8f1" />

Note that when using a USB-B cable (4 wires, ground, V, and two data cables), the LCD functions normally. But using a portable charger and the barrel plug, the arduino LCD just flickers, likely because there is insufficient power from the portable charger (one of the data cables regulates voltage, without the data cables, the portable charger doesn't know what current to supply, so it just provides the minimum?) Someone can research and expand on this.

Further questions: 
* Can you charge the 6V battery (E) using any ground and voltage cable from any charger? or does it require the special one with the brick?
* Can the small wires inside a usbC cable handle the power that the brick charger supplies?

<br><br>
# Code

## Required Libraries
[**Adafruit GFX**](https://github.com/kento-bushey/UCSD-HPS-Electronics/tree/main/libraries/Adafruit_GFX_Library)
- General graphics library for LCD boards. 

[**Adafruit RA8875**](https://github.com/kento-bushey/UCSD-HPS-Electronics/tree/main/libraries/Adafruit_RA8875)
- Library specifc to the driver boards we are using. We are currently using a modified version found in `./libraries/` that contains an added function for drawing Bezier curves.

[**Adafruit BusIO**](https://github.com/adafruit/Adafruit_BusIO)
- IO communication library used for communicating with the driver board.   

## Documentation
- Documentation for the main RA8875 library can be found [here](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-gfx-graphics-library.pdf)

### drawBezier() method
In addition, the added method:

`drawBezier(struct Point start, struct Point end, struct Point control, uint16_t resolution, uint16_t color)`

draws a bezier curve between two points with the control point controlling the curvture.

![bezier](https://upload.wikimedia.org/wikipedia/commons/3/3d/B%C3%A9zier_2_big.gif)

In this image:
- P<sub>0</sub> and  P<sub>2</sub> are `start` and `end`.
- P<sub>1</sub> is `control`, meaning the curve will bend towards `control`.
- `resolution` controls the number of line segments the curve is broken up into

### The `Point` struct  
The RA8875 library contains a struct called `Point` that stores an x and a y coordinate (type `uint16_t`).

Create a new point using `struct Point myPoint = {x,y};`

You can access coordinates using `myPoint.x` and `myPoint.y`

### Drawing Paths
Currently, the code supports curves with 1 control point, so any path can be described with 3 arrays:
- `struct Point[] points`, the list of all endpoints and control points.<br>

- `unsigned int[] lines`, a list of point indices where every two consecutive elements, `a=lines[i]` and `b=lines[i+1]` define a line between points `points[a]` and `points[b]`.<br>

- `unsigned int[] curves`, a list of point indices where every three consecutive elements defines a curve, <br>so `points[curves[i]]`, `points[curves[i+1]]`, and `points[curves[i+2]]` define a bezier curve.<br>(Optionally, a 4th resolution element can define the resolution of each curve.)<br><br>

This way, the data for an image can be prepared compactly in advance, with the code calling a custom `drawPath(points, lines, curves)` function.


# Layout & Design - Widgets

![pilot display](https://github.com/kento-bushey/UCSD-HPS-Electronics/blob/main/Notes/SubLCDLayout.png)
The current design for the pilot's LCD layout for sensor data

