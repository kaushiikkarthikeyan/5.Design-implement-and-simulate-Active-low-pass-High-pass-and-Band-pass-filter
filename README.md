# 5.Design-implement-and-simulate-Active-low-pass-High-pass-and-Band-pass-filter

**AIM:**
To design and obtain the frequency response of i)	First order Low Pass Filter (LPF) ii)	First order High Pass Filter (HPF) iii)	Band pass filter and also simulate it using LT-Spice.

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range
1.	Function Generator	3 MHz
2.	DSO	30 MHz
3.	Dual RPS	(0 – 30) V
4.	Op-Amp	µA741
5.	Bread Board	
6.	Resistors	1.6K,10K,5.86K,38.8K,7.9K
7.	Connecting wires and probes	As required
8.  LT SPICE software

**THEORY:**

**LOW PASS FILTER**

A LPF allows frequencies from 0 to higher cut of frequency, fH. At fH the gain is 0.707 Amax, and after fH gain decreases at a constant rate with an increase in frequency. The gain decreases 20dB each time the frequency is increased by 10. Hence the rate at which the gain rolls off after fH is 20dB/decade or 6 dB/ octave, where octave signifies a two fold increase in frequency. The frequency f=fH is called the cut off frequency because the gain of the filter at this frequency is down by 3 dB from 0 Hz. Other equivalent terms for cut-off frequency are -3dB frequency, break frequency, or corner frequency.
 
**HIGH PASS FILTER**

The frequency at which the magnitude of the gain is 0.707 times the maximum value of gain is called low cut off frequency. Obviously, all frequencies higher than fL are pass band frequencies with the highest frequency determined by the closed –loop band width all of the op-amp.

**BAND PASS FILTER**

A band pass filter has a pass band between two cutoff frequencies fH and fL such that fH > fL. Any input frequency outside this pass band is attenuated. There are two types of band-pass filters. Wide band pass and Narrow band pass filters. We can define a filter as wide band pass if its quality factor Q <10. If Q>10, then we call the filter a narrow band pass filter. A wide band pass filter can be formed by simply cascading high-pass and low-pass sections. The order of band pass filter depends on the order of high pass and low pass sections.

**DESIGN:LPF & HPF**

Given: fH = 1 KHz = 1/ (2πRC)
Let C = 0.1 µF, R = 1.6 KΩ
For n = 2, α (damping factor) = 1.414, Passband gain = Ao = 3 - α =3 – 1.414 = 1.586.
Transfer function of second order butterworth LPF as:
H(s) = 1.586/S2 + 1.414 s + 1
Now	Ao = 1 + (Rf / R1) = 1.586 = 1 + 0.586
Let Ri = 10 KΩ, then Rf = 5.86 KΩ

**DESIGN: BAND PASS FILTER**

Design a BPF to pass a band of 400Hz to 2KHz with a pass band gain of 4.
1.	Select the highest cut-off frequency of LPF as fH = 10 KHz and the lowest cut-off frequency of HPF as fL = 1 KHz.
2.	Design the HPF first by taking fL = 1KHz. Assume the value of C < 1μf.
3.	 Let C = 0.1μf.
4.	Calculate R from the expression. Given: fH = 2KHz = 1/ (2πR1C1)
5.	Let C1 = 0.1 µF, R1 = 7.9 KΩ
Given: fL = 400Hz = 1/ (2πR2C2)
Let C2 = 0.1 µF, R2 = 39.8 KΩ
Pass band Gain=4
Now		Ao = 1 + (Rf / R1) 2-1=(Rf / Ri)
Ri = Rf
Let Ri = Rf = 10 KΩ


**PROCEDURE - (LPF & HPF):**

1.	Connect the circuit as shown in the circuit diagram.
2.	Select the corresponding cut-off frequency (higher or lower) and determine the value of C&R. select the value of R1 & Rf depending on desired passband gain Af..
3.	Apply a constant voltage input sinusoidal signal to the non-inverting terminal of op-amp.
4.	Tabulate the output voltage Vo with respect to different values of input frequency.
5.	Calculate passband gain and plot the graph of frequency versus voltage gain & check the graph to get approximately the same characteristic as shown in the model graph.
 
**BAND PASS FILTER**

1.	Select the lower and higher cut-off frequency and calculate the value of R & C for the given frequencies.
2.	Design for LPF & HPF separately and then combine the circuit by first placing the HPF followed by a LPF (i.e) HPF in series with LPF.
3.	Connect the circuit as shown in the circuit diagram.
4.	Apply a constant voltage input sinusoidal signal to the non-inverting terminal of op-amp.
5.	Tabulate the output voltage Vo with respect to different values of input frequency.
6.	Calculate passband gain and plot the graph of frequency versus voltage gain & check the graph to get approximately the same characteristic as shown in the model graph.
 

**LPF:**
  **CIRCUIT DIAGRAM**

  <img width="435" height="178" alt="image" src="https://github.com/user-attachments/assets/d79665e8-a925-4487-a967-366fd3489c99" />



  **MODEL GRAPH:**

  <img width="390" height="215" alt="image" src="https://github.com/user-attachments/assets/0d26532f-ffcf-473d-9bd5-499db2ccb8b4" />

  <img width="837" height="1279" alt="image" src="https://github.com/user-attachments/assets/102cdd7e-14e4-46f6-b11b-f5ebb3413e1d" />




  **TABULATION:**

  <img width="403" height="287" alt="image" src="https://github.com/user-attachments/assets/f8290569-5821-4903-9baa-67e74ba113cc" />

 



**HPF:**
  **CIRCUIT DIAGRAM**
  <img width="420" height="328" alt="image" src="https://github.com/user-attachments/assets/3bb24b33-143c-4b76-b3d2-a66e0796e677" />



  **MODEL GRAPH:**
  <img width="367" height="187" alt="image" src="https://github.com/user-attachments/assets/657a7a4f-af64-4d81-801a-55811e980335" />

  <img width="816" height="1279" alt="image" src="https://github.com/user-attachments/assets/8db8a768-caf4-4afb-987a-917033d413a6" />




  **TABULATION:**

  <img width="432" height="383" alt="image" src="https://github.com/user-attachments/assets/f1502f08-f999-4375-87c7-3124cd8a872a" />


  **BPF:**
  **CIRCUIT DIAGRAM**

  <img width="491" height="252" alt="image" src="https://github.com/user-attachments/assets/167a66a0-5ddd-41d8-b093-b16790650054" />



  **MODEL GRAPH:**

  <img width="457" height="262" alt="image" src="https://github.com/user-attachments/assets/ed54d9c7-656c-415d-b108-74e901fabb3f" />

  <img width="868" height="1279" alt="image" src="https://github.com/user-attachments/assets/f924e1af-2c9d-473a-9af8-1951686b0b5a" />




  **TABULATION:**

  <img width="486" height="356" alt="image" src="https://github.com/user-attachments/assets/007a0882-c72e-4a7d-95aa-442e68268462" />


**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform**

  <img width="758" height="1279" alt="image" src="https://github.com/user-attachments/assets/f6320917-9511-4962-93a9-40bf34fa690d" />

  <img width="777" height="1280" alt="image" src="https://github.com/user-attachments/assets/be022515-ca92-4ae1-89f1-6b214e5d1a81" />

  <img width="443" height="532" alt="image" src="https://github.com/user-attachments/assets/6519a0bc-d1aa-446f-9e31-2eb2430377e4" />



  

**RESULT:**
Thus the Active Low pass, High pass and Band Pass Filters are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
 
