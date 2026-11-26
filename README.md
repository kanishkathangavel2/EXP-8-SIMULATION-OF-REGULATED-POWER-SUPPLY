# EXP-8-SIMULATION-OF-REGULATED-POWER-SUPPLY
Aim
To design and simulate a complete AC to DC power supply using LTspice, consisting of a transformer, bridge rectifier, smoothing capacitor, Zener diode, voltage regulator and load, and to observe the output waveform at each stage. 
Software Required
LTspice
Components Required
•	AC source 
•	Transformer 
•	Diodes – 4 
•	Smoothing capacitor 
•	Zener diode 
•	Series resistor 
•	Load resistor 
________________________________________
Procedure
1.	Double-click on the LTspice icon and open a new schematic window. 
2.	Pick and place the required components from the library and draw the transformer circuit using AC source, L1L_1, L2L_2 and coupling. 
3.	Run the simulation and observe the transformer secondary output. 
4.	Pick and place four diodes and draw the bridge rectifier circuit. 
5.	Run the simulation to obtain the rectified waveform. 
6.	Place the smoothing capacitor across the rectifier output. 
7.	Run the simulation again to observe the filtered DC waveform. 
8.	Add the Zener diode regulator with a series resistor and connect the load resistor. 
9.	Right-click each component and set the required values. 
10.	Save the file with a suitable name. 
11.	Click Run → Advanced → Transient Analysis and set the stop time, for example 60 ms. 
12.	Click Run and place the probe at each stage to observe: 
•	Transformer output 
•	Rectifier output 
•	Filter output 
•	Regulated output 
•	Load voltage

CIRCUIT DIAGRAM:
<img width="1600" height="365" alt="WhatsApp Image 2026-11-26 at 10 45 04 AM" src="https://github.com/user-attachments/assets/45ae1b1a-e959-43a8-bd4d-b2d5fc0806bb" />

AC INPUT WAVEFORM:
<img width="1600" height="475" alt="WhatsApp Image 2026-11-26 at 10 45 16 AM" src="https://github.com/user-attachments/assets/312b6064-eab2-44b2-b39e-cfa30ca2b843" />

OUTPUT GRAPH:
SIGNAL OUTPUT WITHOUT FILTER:
<img width="1600" height="900" alt="WhatsApp Image 2026-11-26 at 10 45 25 AM" src="https://github.com/user-attachments/assets/1f519b42-ab5b-4e78-a5fe-6cb0f5fffa23" />

SIGNAL OUTPUT WITH FILTER:
<img width="1600" height="900" alt="WhatsApp Image 2026-11-26 at 10 45 34 AM" src="https://github.com/user-attachments/assets/bc53ecc6-1152-4bb6-b72f-c3afecfff123" />

<img width="1131" height="611" alt="WhatsApp Image 2026-11-26 at 10 45 42 AM" src="https://github.com/user-attachments/assets/70f96270-e5b5-4761-8102-a33b090ea27a" />



Result:

Thus, the regulated power supply was simulated using LTspice. The output waveform at each stage was observed and analysed, and a stable regulated DC output was obtained at the load. 
