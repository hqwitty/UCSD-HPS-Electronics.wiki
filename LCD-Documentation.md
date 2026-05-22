# Circuitry
## Pin Layout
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

## Required Libraries - Download `.zip` files and unpack in the Arduino IDE.
[**Adafruit GFX**](https://github.com/adafruit/Adafruit-GFX-Library)
- General graphics library for LCD boards. 

[**Modified Adafruit RA8875**](https://github.com/kento-bushey/UCSD-HPS-Electronics/tree/main/libraries/Adafruit_RA8875)
- Library specifc to the driver boards we are using. We are currently using a modified version found in `./libraries/` that contains an added function for drawing Bezier curves. You can download the .zip file directly, and unpack it inside the Arduino editor.

[**Adafruit BusIO**](https://github.com/adafruit/Adafruit_BusIO)
- IO communication library used for communicating with the driver board.   


## Main Code Files
[**/Code/25-26/LCD_DisplayWidgets/**](https://github.com/kento-bushey/UCSD-HPS-Electronics/tree/main/Code/25-26/LCD_DisplayWidgets)
- Directory containing the current Arduino C++ files for the LCD display. You can git clone the entire repo, or for testing download each of the files individually and put them into the arduino sketch folder. 

## Documentation
- Documentation for the main RA8875 library can be found [here](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-gfx-graphics-library.pdf).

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

<br><br>
# LCD Layout & Adding New Sensors
![pilot display](https://github.com/kento-bushey/UCSD-HPS-Electronics/blob/main/Notes/SubLCDLayout.png)
The current design for the pilot's LCD layout for sensor data

## Widgets

Each of the above sensor displays is a `Widget`.

`Widget.h` lays out a framework for drawing and "undrawing" widgets.<br> Any new widget will be a new subclass of `Widget`.<br>
Eg, `class SensorDisplay : public Widget {  /*Specific behavior in here*/ };`

The `Widget` class already implements:
- `void UnDraw()`,
- `void UnDraw(backgroundColor)`,
- `void Draw(sensorValue, color1)`,
- and `void Draw(sensorValue, color1, color2)`

by referencing the virtural method `void Draw(sensorValue, color1, color2, color3)`.
<br><br>This method is the only one that needs to be overridden when creating a new widget. 
<br>It should draw the widget on the screen showing the sensor reading for a given value, using up to 3 color options.
<br>It's important that only colors passed into the method get drawn, otherwise erasing with `UnDraw` will not work.

The `Widget` class gets initialized with the following member variables that should get used in each specific implementation of `Draw()`:
- `Adafruit_RA8875* screen` (this is usually just `tft` in the main program, and should always be passed into the constructor)
- `struct Point pos` ( {x,y} pair referenced via `pos.x` and `pos.y`)
- `int w,h` (width and height respectively. Default value is 100px)
- `int previousValue` (the previous drawn value. Always set this to `val` at the end of `Draw(val)`, so that `UnDraw()` can erase properly.)

eg, you might call `screen->drawRect(pos.x, pos.y, pos.x + w, pos.y + h, color1)` to draw a box around the widget. 

There is also an optional method that you can override, `DrawBackground(color1, color2, color3)`, which can be used to draw a constant background that does not change with sensor readings. This saves time by not redrawing features like bounding boxes or sensor labels. Single-color and two-color methods are also implemented already, in the same way as the single color `Draw` method.

### Calling widgets:
The main .ino program contains an array of `Widget*` pointers. 
Once a new widget is implemented, it can be initialized then added to the array. Each time a relevant sensor reading is taken, the widget will draw it and undraw the previous value. 
