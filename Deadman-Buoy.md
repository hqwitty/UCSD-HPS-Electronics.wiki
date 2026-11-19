<h2>Deadman Buoy Initial Diagram</h2>
<img width="374" height="207" alt="Deadman Buoy Initial Sketch" src="https://github.com/user-attachments/assets/23b3331a-06da-494c-a690-cab605425f5c" />

<h2>Functionality of Buoy</h2> 
<p>The buoy is held down by the pilot for the entirety of the journey. The program is initialized when the button is first pressed. If the button is released the Arduino will start a five second countdown. If the button is not re-pressed within that five seconds, the electromagnet will turn off and release the buoy. The accounts for failures in the electronics systems because if there is a power failure the buoy will automatically be released.
</p>

<h2>Buoy Switch 3D Model</h2>
<img width="487" height="209" alt="3D Model Squeeze Trigger Buoy" src="https://github.com/user-attachments/assets/9b209609-0f28-419f-b8dc-9796ea981dd5" />

<p>The design was slightly adjusted to make it easier to hold by just grabbing the handle instead of pressing a button. This also allows for easier implementation of a <a href="https://en.wikipedia.org/wiki/Hall_effect_sensor" target="_blank" rel="noopener noreferrer">hall-effect sensor</a>  which is used to detect the magnet, placed in the trigger on the handle, and sense when its squeezed or released.</p>


<h2>3D Printed Buoy Switch Connected to Arduino</h2>
<img width="543" height="659" alt="3D Printed Buoy Connected to Arduino" src="https://github.com/user-attachments/assets/8665f616-e36d-4e0e-9547-09c599cf46f1" />

<h2>Buoy Box Setup 05/26</h2>
<img width="843.5" height="632" alt="image" src="https://github.com/user-attachments/assets/b3ed84de-f23a-4c2d-aa85-e401953e61a5" />

<h2>Schematic</h2>
<img width="593" height="419" alt="Screenshot 2026-05-23 at 11 24 56" src="https://github.com/user-attachments/assets/1a5c4cf0-72d7-410d-b9bc-eeb42de86304" />
<p> <a href="https://github.com/hqwitty/UCSD-HPS-Electronics/blob/main/Circuit-Schematics/Deadman%20buoy%20Schematic.kicad_sch">Deadman Buoy Circuit Schematic</a> </p>

<h2>Deadman Buoy Dimensions<h2>
<p>
110 mm total width

73 mm width of extension  

143 mm length (long part body)  

119 mm length (short part body)  

174 mm length (top)  

5 mm height (top)  

98 mm total height  
<p>


