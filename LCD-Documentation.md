## Libraries/Adafruit_GFX_Library
Includes the required graphics libraries to support the LCD_pitch_v0_2 code.

### Libraries for new LCD
- [Adafruit GFX Library](https://github.com/adafruit/Adafruit-GFX-Library)
- [Adafruit RA8875](https://github.com/adafruit/Adafruit_RA8875)
- [Adafruit BusIO](https://github.com/adafruit/Adafruit_BusIO)

### Documentation
- [Adafruit GFX Graphics Library PDF](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-gfx-graphics-library.pdf)

Driver configuration Arduino, pin layout:
 Arduino Pin | LCD Pin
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