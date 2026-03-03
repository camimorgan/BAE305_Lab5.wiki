# Laboratory Report for Lab 5 of BAE305 Spring 2026

# Lab 5 – Let’s Switch: Transistors as Switches

By: Evie Hamilton and Cami Morgan

Submitted March 2, 2026

# Introduction

The purpose of this lab is to learn about diodes and transistors. To do this, we controlled the current running through an LED and a motor using a bipolar junction transistor (BJT) and a switch. We compared the results after putting the BJT into different operating modes. We built numerous different circuits to analyze the changes in voltage across each component included in the circuit and currents across different components. We also created graphs similar to i-v curve graphs to analyze changes in current and voltage values as we turned a potentiometer to receive different physical outputs such as LED brightness and motor speed.

# Materials

• Computer running Arduino IDE

• Digital Multimeter

• DC Power supply

• Resistors: 2.2Ω, 270Ω, 1kΩ

• Yellow LED

• Sliding switch

• Electric motor

• NTE 125 diode

• 1kΩ trimmer potentiometer

• TIP31C transistor

# Methods

Task 1: LED directly connected to a switch

Assembly: We built the first circuit in the laboratory manual (Figure 3 in the lab manual). This circuit includes a 270Ω resistor, a yellow LED, and a switch. Test Point 1 is connected to 5V and Test Point 4 is connected to ground.

Tests: We first measured the resistors to be used in our circuits and recorded their resistance values in Table 1 within the Results section. We measured the voltages at each test point with respect to ground within the circuit. We also calculated the Voltage Across Values from the voltage values we just measured. To do this, we took the measured value at the Test Point after the component and subtracted that from the measured voltage value at the Test Point before the component. Finally, we calculated the current across the different components of the circuit. These values are recorded in Table 2 within the Results section. These values were obtained by using the measured voltage across the component divided by its resistance value.

Task 2: LED driven by a transistor

Assembly: We built the second circuit in the laboratory manual (Figure 4 in the lab manual). This circuit includes a 270Ω resistor, a yellow LED, and a switch just like circuit 1, and in addition also includes a transistor and a 1kΩ resistor. Test Point 7 is connected to the 5VDC output, Test Point 1 is connected to the main output, and Test Point 4 is connected to ground.

Tests: We followed a similar procedure as the task above. We measured the voltages at each test point with respect to ground within the circuit, then used those values to calculate the voltages across values for each component. We also calculated the current through the LED with the switch on and off. These results are recorded in Table 3 within the Results section.

Task 3: Different brightnesses and currents of LED with a transistor

Assembly: We built the third circuit in the laboratory manual (Figure 5 in the lab manual). This circuit includes a 270Ω resistor, a yellow LED, a transistor and a 1kΩ resistor, just like circuit 2. This circuit is different from circuit 2 since we removed the switch and added a 1kΩ potentiometer. One end of the potentiometer and Test Point 1 are connected to 5V, and the other end of the potentiometer and Test Point 4 are both connected to ground.

Tests: First, we turned the potentiometer to make the LED as dim as we could get it to be without it turning off completely. We took the Dim LED measurements in the left column of Table 4 in the Results section, completing the same process from the previous tasks of measuring the voltages at each Test Point with respect to ground, calculating the voltage across each component, and calculating the current through each component. Then, we repeated this process with the Bright LED measurements on the right column of Table 4 in the Results section. This was obtained by turning the potentiometer to make the LED as bright as we could get it to be.  We hooked up a multimeter to Test Point 2 in the circuit to determine if the voltage was changing. This helped us identify the maximum and minimum points to use as endpoints for this task. Finally, we found two different midpoints between the Bright and Dim LED points by turning the potentiometer again. We measured and calculated the same values, and those are recorded in the middle two columns of Table 4 in the Results section. We then graphed 4 different graphs, which display IB, IC, Gain, and VCE vs. VT6. These graphs can be found in Figures 5-8 in the Results section.

Task 4: Different speeds and currents of motor with transistor

Assembly: We built the fourth circuit in the laboratory manual (Figure 6 in the lab manual). This circuit includes a 2.2Ω resistor, a 1kΩ resistor, a motor, a diode, a transistor and a 1kΩ potentiometer. Similar to the last circuit we made (circuit 3), one end of the potentiometer and Test Point 1 are connected to 5V, and the other end of the potentiometer and Test Point 4 are both connected to ground.

Tests: This task is designed to gather very similar data to the data from the previous task. Instead of changing the brightness of an LED, however, we changed the speed of a motor. We first we turned the potentiometer to make the motor go as fast as we could get it to go. We took the Fast Motor measurements in the right column of Table 5 in the Results section, completing the same process from the previous tasks of measuring the voltages at each Test Point with respect to ground, calculating the voltage across each component, and calculating the current through each component. Then, we repeated this process with the Slow Motor measurements on the left column of Table 5 in the Results section. This was obtained by turning the potentiometer to make the motor go as slow as it could go without stopping. We hooked up a multimeter to Test Point 2 in the circuit to determine if the voltage was changing. This helped us identify the maximum and minimum points to use as endpoints for this task. This task proved itself to be a challenge due to the sensitive and unreliable wires we used in our circuit. Finally, we found two different midpoints between the Slow and Fast Motor points by turning the potentiometer again. We measured and calculated the same values, and those are recorded in the middle two columns of Table 5 in the Results section. We then graphed 4 different graphs, which display IB, IC, Gain, and VCE vs. VT6. These graphs can be found in Figures 10-13 in the Results section.

# Results

![IMG_1](https://github.com/user-attachments/assets/4dd3d6ff-0aa6-426c-9fb8-0fb92570d914)

_Figure 1. Measuring resistance values of our resistors using a Digital Multimeter_

**Table 1. Real Values of Our Resistors**

Nominal Resistor Values | Actual Resistor Values
-- | --
270Ω | 268.8Ω
1kΩ | 0.982kΩ
2.2Ω | 2.4Ω

Task 1: LED directly connected to a switch

![IMG_2](https://github.com/user-attachments/assets/ec9fce50-a601-4df3-a170-ceee3dbdb7c3)

_Figure 2. Measuring the voltages at each test point of circuit 1 with the LED connected directly to a switch_

**Table 2. Measurements for LED Directly Connected to Switch**

Test Point | Voltage (Switch On) | Voltage (Switch Off)
-- | -- | --
T1 | 5.179V | 5.232V
T2 | 1.958V | 5.225V
T3 | 0V | 5.103V
  |   |  
Component | Voltage Across (Switch On) | Voltage Across (Switch Off)
R1 | 3.221V | 0V
LED1 | 1.958V | 0.122V
S1 | 0V | 5.103V
  |   |  
  | Current Through (Switch On) | Current Through (Switch Off)
LED1 | 7.28mA | 0.454mA

In our circuits, T1 is the voltage source, and T4 is at ground so its voltage is zero. Also, after comparing with other groups in our lab, we realized that different color LEDs have slightly different resistances, and therefore slightly different voltage drops. In this lab we used a yellow LED.

Task 2: LED driven by a transistor

![IMG_3](https://github.com/user-attachments/assets/44e3ae5d-f633-4cc7-a4eb-a46ae0a37dd2)

_Figure 3. Circuit 2 containing a yellow LED, a switch, a 270Ω resistor, a 1kΩ resistor, and a transistor_

**Table 3. Measurements With LED Connected to Transistor**

Test Point | Voltage (Switch On) | Voltage (Switch Off)
-- | -- | --
T1 | 4.963V | 5.016V
T2 | 1.97V | 5.015V
T3 (VCE) | 0.015V | 3.559V
T5 (VBE) | 0.687V | 0.001V
T6 | 4.874V | 0.001V
  |   |  
Component | Voltage Across (Switch On) | Voltage Across (Switch Off)
R1 | 2.99V | 0.001V
LED1 | 1.955V | 1.456V
R2 | 4.187V | 0V
S1 | 0.089V | 5.015V
  |   |  
  | Current Through (Switch On) | Current Through (Switch Off)
LED1 (IC) | 7.273mA | 0mA
R2 (IB) | 4.26mA | 0mA

We noted that the voltage drop across the transistor (V<sub>CE</sub>) is 0.015V when the LED is on, which is when the switch is on. 

Task 3: Different brightnesses and currents of LED with a transistor

![IMG_4](https://github.com/user-attachments/assets/9626ba84-cbdb-44be-8fad-39db9d8e841d)

_Figure 4. Circuit 3 containing a yellow LED, a transistor, a 270Ω resistor, a 1kΩ resistor, and a 1kΩ potentiometer_

**Table 4. Controlling LED Current and using Transistor**

Test Point | Voltage (Dim LED) | Voltage (Midpoint 1) | Voltage (Midpoint 2) | Voltage (Bright LED)
-- | -- | -- | -- | --
T1 | 5.001V | 5.001V | 4.996V | 4.979V
T2 | 4.739V | 4.904V | 4.606V | 3.913V
T3 (VCE) | 2.838V | 3.093V | 2.734V | 1.992V
T5 (VBE) | 0.556V | 0.526V | 0.563V | 0.590V
T6 | 0.484V | 0.519V | 0.573V | 0.631V
  |   |   |   |  
Component | Voltage Across (Dim LED) | Voltage Across (Midpoint 1) | Voltage Across (Midpoint 2) | Voltage Across (Bright LED)
R1 | 0.262V | 0.097V | 0.39V | 1.066V
LED1 | 1.901V | 1.811V | 1.872V | 1.921V
R2 | 0.072V | 0.007V | 0.01V | 0.041V
  |   |   |   |  
  | Current Through (Dim LED) | Current Through (Midpoint 1) | Current Through (Midpoint 2) | Current Through (Bright LED)
LED1 (IC) | 7.07mA | 6.74mA | 6.964mA | 7.146mA
R2 (IB) | 0.073mA | 0.0071mA | 0.0102mA | 0.0418mA
Gain (IC/IB) | 96.849 | 945.15 | 683.89 | 171.17

The following four graphs depict the relationships of IB, IC, Gain, and VCE vs the voltage at T6 for our circuit controlling the LED with the transistor. 

<img width="722" height="441" alt="image" src="https://github.com/user-attachments/assets/dc282375-0c01-45dd-8532-fc7397172e12" />

_Figure 5. Graph of IB vs T6_

<img width="722" height="441" alt="image" src="https://github.com/user-attachments/assets/1efc5897-8c35-45fc-bfe2-f61671b999c0" />

_Figure 6. Graph of IC vs T6_

<img width="723" height="435" alt="image" src="https://github.com/user-attachments/assets/a15ef7eb-bbdf-447e-a143-d2d7f7606a77" />

_Figure 7. Graph of Gain vs T6_

<img width="721" height="437" alt="image" src="https://github.com/user-attachments/assets/ba0fdc43-0b96-40f1-9bce-5957b75338bc" />

_Figure 8. Graph of VCE vs T6_

In this part, we had trouble with the potentiometer as we changed the current. Our circuit seemed finnicky because when we would get the LED to a certain brightness, sometimes the brightness would go in and out, and if any of the wires or components were touched or moved, the LED brightness would also change. This is probably why we don't get a clear trend for some of our measurements as we changed the brightness from low to high. However, there is still somewhat of a trend that we could see in these graphs if you look at what the majority of the points are doing. In the IB vs T6 graph, 3 out of 4 of the points show that as T6 increases, so does IB. In the IC vs T6 graph, the same is true. As T6 increases, so does IC. In the gain vs T6 graph, it shows that generally as T6 increases gain decreases. Lastly, for VCE vs T6, it generally shows that as T6 increases gain decreases.

Task 4: Different speeds and currents of motor with transistor

![IMG_4907](https://github.com/user-attachments/assets/d713909c-8b40-442d-a76f-ab60cdf131bf)

_Figure 9. Circuit 4 containing a 2.2Ω resistor, a 1kΩ resistor, a motor, a diode, a transistor, and a 1kΩ potentiometer_

**Table 5. Controlling Motor Current and Speed using a Transistor**

Test Point | Voltage (Slow Motor) | Voltage (Midpoint 1) | Voltage (Midpoint 2) | Voltage (Fast Motor)
-- | -- | -- | -- | --
T1 | 4.772V | 4.678V | 4.679V | 4.771V
T2 | 4.686V | 4.522V | 4.443V | 4.587V
T3 (VCE) | 0.321V | 0.582V | 0.243V | 0.272V
T5 (VBE) | 0.880V | 0.876V | 0.842V | 0.855V
T6 | 1.238V | 1.378V | 2.516V | 3.292V
  |   |   |   |  
Component | Voltage Across (Slow Motor) | Voltage Across (Midpoint 1) | Voltage Across (Midpoint 2) | Voltage Across (Fast Motor)
R1 | 0.086V | 0.156V | 0.236V | 0.184V
M1 | 4.365V | 3.94V | 4.2V | 4.308V
R2 | 0.358V | 0.502V | 1.674V | 2.437V
  |   |   |   |  
  | Current Through (Slow Motor) | Current Through (Midpoint 1) | Current Through (Midpoint 2) | Current Through (Fast Motor)
M1 (IC) | 1984.1mA | 1790.9mA | 1909.1mA | 1958.2mA
R2 (IB) | 0.3646mA | 0.5112mA | 1.705mA | 2.482
Gain (IC/IB) | 5441.85 | 3503.33 | 1119.71 | 788.96

The following four graphs depict the relationships of IB, IC, Gain, and VCE vs the voltage at T6 for our circuit controlling the motor with the transistor.

<img width="720" height="435" alt="image" src="https://github.com/user-attachments/assets/25480e2a-9fae-4702-bd14-1f189fdc9890" />

_Figure 10. Graph of IB vs T6_

<img width="723" height="439" alt="image" src="https://github.com/user-attachments/assets/c1f487b5-2e2e-4217-8c37-5ecc60f448b2" />

_Figure 11. Graph of IC vs T6_

<img width="723" height="438" alt="image" src="https://github.com/user-attachments/assets/7fd6b3a3-e117-4e59-80d4-02f902772f04" />

_Figure 12. Graph of Gain vs T6_

<img width="721" height="437" alt="image" src="https://github.com/user-attachments/assets/ac359568-aa39-4a27-9c9e-015bd666d479" />

_Figure 13. Graph of VCE vs T6_

Similar to the previous task with changing the brightness of the LED, we also had trouble changing the speed of the motor due to the same issues. Sometimes the motor would slow down or even stop if we moved the wires, and it was very tricky to try and get different speeds by turning the potentiometer with our finicky circuit. After analyzing our graphs, we could still see some general trends if we ignore the outlier points. For the IB vs T6 graph we could clearly see that as T6 increased, IB increased as well. For the graph IC vs T6 we see that generally as T6 increases, IC increases. For gain vs T6 we see that as T6 increases, gain decreases. For VCE vs T6 we see that as T6 increases, VCE generally decreases. Comparing these graphs to the graphs from the previous task, we see that the same trends occur. 

# Discussion

Discussion Question 1: How does the current through the LED compare between circuits 1 and 2? 

The current through the LED in circuit 1 is slightly larger than the current through the LED in circuit 2, but they are almost the same. I think this is because of the small voltage drop that goes across the transistor that is in series with the LED in circuit 2, which lowers the voltage across the LED slightly and therefore slightly lowers the current.  

Discussion Question 2: The datasheet mentions a maximum voltage drop (VCE) of 1.2V at saturation. We would like a much smaller value, such as the fraction of a volt that you measured in the first circuit across the switch, S1, when it is on. How does your measured VCE compare to the one listed in the datasheet? Do you think we are operating this transistor in the saturation region? 

Our measured VCE is 0.015V which is much less than the max voltage drop of 1.2V. Since this voltage is very small and less than the saturation point at 1.2V, we can assume our transistor is in the saturation region. 

Discussion Question 3: What is the voltage drop (VCE) across the transistor (Q1) when the motor is in the Fast setting? How does this compare with the circuit that drove the LED? 

The voltage drop across the transistor with the motor in the fast setting is 0.272V. This is less than the voltage across the transistor in the circuit that drove the LED, which was 1.992V when the LED was at its brightest setting. This may be because the motor requires a larger current than the LED. This makes a larger base current in the transistor, which makes a smaller VCE. 

Discussion Question 4: How much current is going through the motor in the Fast setting? How does this compare to the current that the LED circuit used? If the switch can handle up to 200mA and 30V, could it support the motor directly or would the transistor switch be required? 

The current through the motor in the fast setting was 1958.2mA. This is much greater than the current through the LED at its brightest setting, which was 7.146mA. If a switch can only handle up to 200mA, it could support the LED but could not support the motor directly because the motor's current is larger than 200mA. Therefore, a transistor would be required to support this motor. 

# Conclusion

The main takeaways from this lab are how to use diodes and transistors, how to use motor and LED driving circuits, how to use a potentiometer to change and control the LED brightness and motor speed, and compare measured and calculated values across the various components in these circuits. We also learned that the wires from the sparkfun kit may not be the most reliable, and when doing this lab in the future it would probably be better to use the wires provided in class. 
