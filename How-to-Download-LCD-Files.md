
## Main Code Files
[**/Code/25-26/LCD_DisplayWidgets/**](https://github.com/kento-bushey/UCSD-HPS-Electronics/tree/main/Code/25-26/LCD_DisplayWidgets)
- Directory containing the current Arduino C++ files for the LCD display. 
- You can `git clone` the entire repo or download it as a zip, 
- Or for testing, download each of the files individually and put them into the arduino sketch folder. 
- If you want to commit changes, you will need to set up git with SSH or use GitHub Desktop, which requires downloading the entire repo



## Required Libraries - Download `.zip` files and unpack in the Arduino IDE.
[**Adafruit GFX**](https://github.com/adafruit/Adafruit-GFX-Library)
- General graphics library for LCD boards. 

[**Modified Adafruit RA8875**](https://github.com/kento-bushey/UCSD-HPS-Electronics/tree/main/libraries/Adafruit_RA8875)
- Library specifc to the driver boards we are using. We are currently using a modified version found in `./libraries/` that contains an added function for drawing Bezier curves. You can download the .zip file directly, and unpack it inside the Arduino editor.

[**Adafruit BusIO**](https://github.com/adafruit/Adafruit_BusIO)
- IO communication library used for communicating with the driver board.   



1) Download the .zip file "LCD_DisplayWidgets.zip" ([Here](https://github.com/kento-bushey/UCSD-HPS-Electronics/blob/main/Code/25-26/LCD_DisplayWidgets/LCD%20Display%20Widgets.zip), or navigate to the "LCD_DisplayWidgets" folder nested in the "Code" and "25-26" folders)

2) Extract the file

3) Open the "LCD_25-26" file with Arduino IDE

