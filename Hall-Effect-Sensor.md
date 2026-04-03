## Hall Effect Sensor

### Component Specifications
- Linear Hall effect sensor  
- Both sides are magnetically sensitive  
- Round side exhibits higher sensitivity than flat side  

Link to product: [A1302 Linear Hall Effect Sensors Chip](https://a.co/d/01TWotbW)

<img width="673" height="448" alt="Hall Effect Orientation" src="https://github.com/user-attachments/assets/d00cdb9a-e75d-4d18-bc9c-46259b988a68" />

---

### Pinout (Flat Face Toward You)

| Pin Position | Wire Color | Function |
|-------------|------------|----------|
| Left        | Green      | Signal   |
| Middle      | Black      | Ground   |
| Right       | Red        | VCC      |

<img width="673" height="448" alt="Soldered Hall Effect Sensor" src="https://github.com/user-attachments/assets/699d89bd-e8c7-4486-9849-56e9d2167d30" />

---

### Storage:

<img width="673" height="448" alt="Linear Hall Effect Sensor Specs" src="https://github.com/user-attachments/assets/09b56a1c-11bb-44b3-a54f-ed88bf6ba862" />

---

### Example Arduino Code


```
/*
                      ----- Power
Flatt side of sensor  ----- Ground
                      ----- Output
*/

/*
Round side is more sensitive to magnets (Both sides are sensitive). 
*/


const int hallPin = A0;
const int LEDPin = 2;

const int center = 125;

void setup() {
  Serial.begin(9600);
  pinMode(LEDPin, OUTPUT);
}

void loop() {
  int raw = analogRead(hallPin) >> 2;
  int val = raw - center;

  val = constrain(val * 100 / 125, -100, 100);

  Serial.println(val);

  if (val>35){
    digitalWrite(LEDPin,HIGH);
    Serial.print("ON");
  }else{digitalWrite(LEDPin,LOW);}

  delay(50);
}
```

---

### Waterproofing

Using two-part epoxy resin, fill a 'coffin' with the resin and leave overnight.

<img width="400" alt="IMG_3872" src="https://github.com/user-attachments/assets/42032142-c03e-4931-9f52-dfa443a09a2d" />  

<img width="400" alt="IMG_3878" src="https://github.com/user-attachments/assets/1b09a8ba-793c-4ba7-a1f3-8f798af9694b" />  

Video link of testing https://youtube.com/shorts/SlB_8biHOKQ

