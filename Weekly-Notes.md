Weekly Notes of meetings:

04/25/26
- Lost My very valuable butterknife Please I need it back
- Also tested magnet coffin and pulled out magnet from deadman buoy (very rusty)
- Portal questions

05/07/26
- Soldered short male wires to bulkhead for big box
- Soldered Servo to long, ~ 3m cable
- Science is green

05/09/26
- Epoxied servo/DMB box bulkheads and 3D printed wire holder
- Worked on fixing ultrasonic sensor code and wiring

05/10/26
- Pool test day
- DMB box did not leak, electromagnet strength is weak and buoy release is delayed
- Servo box leaked after 8 mins 14 ft underwater 1st attempt, did not leak after 5 mins 14 ft underwater 2nd attempt, electronics not attempted

Things to fix based on pool test:
- Bring weights that can attach more easily to the box
- When designing 3d models to attach to the outside of the box, make sure to leave slots to more easily attach the testing weights to the box.

Pooltest 5/10/26 Sunday 12-2pm
- https://a360.co/41Johjn
Slide In LCD Assembly
- Need Arduino, breadboard, 6V Battery, 
- Anything else (0.2mm tolerance)

05/14/26
- Realized the joysticks(Jituihom HKD-FW24) can only move in 4 directions, no diagonals. Testing resulted in no output and could not find a data sheet for the device.

05/16/26
- Could not get readings from joysticks(Jituihom HKD-FW24) using multimeters
- Practiced LCD widget coding
- Presented to high schoolers

05/30/26
- Electromagnet works with DMB circuit now!
- Room organization
- 3D printing guide page added

Pooltest 5/30 Weekend
- Stronger magnet, no residual magnetism
- Interior bulkhead coffins for resin

10/03/26
- Added new members to Github, Fusion (still need to add to Hub)
- Accounted for hall effect sensors, working 12V battery (6V batteries broken), LCD screen, DMB
- 4 Direction joysticks (need to be waterproofed):
https://tinkersphere.com/buttons-switches/1532-heavy-duty-joystick-schneider-electric-xd2pa24cr.html?srsltid=AU7gw4Vh7nyvZeR9zCr7BVrL8t3UYGDzswbe-g-RSXErRJUVjGI0n-Z3TO8
- (crazy expensive) https://africa.rsdelivers.com/product/eaton/178569-m22s-wjs4/eaton-m22-4-axis-joystick-stick-momentary-ip66/2721260


10/10/26
- New members added to Autodesk Fusion
- New member projects: Autodesk CADing and 3D printing + LCD screen code
- Considered using D-pad instead of joystick
  - Pros: Michael wants it, easier to waterproof, might be easier to fit/use
  - Cons: Need fifth button for mode and sixth button for DMB, must be mounted to sub and ergonomic + intuitive, may need button input instead of hall effect sensors

10/17/26
- (Mostly) had people download LCD code, setup fusion
- Printed d-pad prototype
- 

10/24/26
- Bambu printer in FAH doesn't work, need new thumb drive
- Got DMB working with 12V and new electromagnet
     - Left magnet on for 15 mins to test for residue
- CADed bigger holes for joystick (now works with heat inserts)

10/28/26
- DMB has been disappeared :(
- Got rubber sheet, probably needs to be thinned by half

10/31/26
- DMB has been found! :)
- Testing DMB for 30 mins
- Just buy waterproof button?

- [More expensive button](https://www.amazon.com/Momentary-Button-Switch-Waterproof-Stainless/dp/B0C891MN8F/ref=sr_1_1_sspa?dib=eyJ2IjoiMSJ9.4MrPbjRPUUGKek4S6BmY25cKNXkXkqoCa5ksqtYrVydf35x7BYmIvieYMrbopZ6-D7W9Sovm--NAZfheQmFufJpoD6xjHjwK8D9H0sOx85c9AnonVfAPOxjJOL2xGNzRXLWSDdCtkiX-stGcFe1KJJJiAFY3ZWEeCoLDzKcAY7xA6c9xy2XcZpy3m3PrdJfAMna6_ClKh-u8Lj4032HPGcO3JtMVAPitVOHdxjdziRA.zuE-awXSMHxb8kflSlkH_CzDWZ-FdlAdp2TiJrPy264&dib_tag=se&keywords=ip68+momentary+switch&qid=1793471873&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)

- [Cheaper metal button](https://www.amazon.com/Gebildet-Momentary-Waterproof-Suitable-Mounting/dp/B0FXX4MMQF/ref=sr_1_6?dib=eyJ2IjoiMSJ9.4MrPbjRPUUGKek4S6BmY25cKNXkXkqoCa5ksqtYrVydf35x7BYmIvieYMrbopZ6-D7W9Sovm--NAZfheQmFufJpoD6xjHjwK8D9H0sOx85c9AnonVfAPOxjJOL2xGNzRXLWSDdCtkiX-stGcFe1KJJJiAFY3ZWEeCoLDzKcAY7xA6c9xy2XcZpy3m3PrdJfAMna6_ClKh-u8Lj4032HPGcO3JtMVAPitVOHdxjdziRA.zuE-awXSMHxb8kflSlkH_CzDWZ-FdlAdp2TiJrPy264&dib_tag=se&keywords=ip68+momentary+switch&qid=1793471873&sr=8-6)
- Removed heat inserts from joystick print and tried drilling into it to widen holes :(

11/4/26
- New 3D printed holder for stronger electromag
       - Works with 9V battery and new steel discs, tested with 10 papers between to match thickness of epoxy and had decent strength
- Work on circuits for button matrix

11/7/26
- Workshopped DMB manual system w/ steering
- Current plan: Have string of manual system attached to DMB and EM magnet switch, if manual system goes off then battery turns off and is released, if electronic system goes off then battery turns off but DMB is held down by string, if manual and electronic system goes off buoy releases
    - Gives Michael a free hand potentially
- Need to make CAD for D-Pad

11/11/26
- 5 waterproof buttons tested, send input to Arduino UNO correctly
- CADed holder for new metal discs on DMB

11/22/26
- Full d-pad/dmb system tested without buttons + works
- Planned d-pad layout, still needs to be CADed
- Plan to try waterproof epoxying PCB, may be safer than using messy wires
- Need to add head inserts to DMB clamp + redesign for keeping buoy inside hull