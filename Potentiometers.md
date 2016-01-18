##Potentiometers  
  
###Guitar Volume Control
<a href="https://www.youtube.com/watch?v=uLUpB2JcrIs" target="_blank">Explanation of how potentiometers control guitar volume</a>  
  
###Inside a potentiometer  
<a href="https://www.youtube.com/watch?v=rUkrpqEmXb8" target="_blank">Inside a potentiometer</a>. Only watch to the 5:30 mark in the video, **you do not need to watch the whole thing**.  
   
How are potentiometers like resistors?  
How are they different?  
They are used all over the place and not just as volume controls. Can you think of other things that use potentiometers?  
  
###Voltage Dividers  
<a href="https://www.youtube.com/watch?v=Htk9xmfoQlg" target="_blank">Voltage Divider Math</a>. Watch until the 4:10 mark. **You do not need to watch the whole thing**
<a href="https://www.youtube.com/watch?v=EQtwsWJuUPs" target="_blank">Voltage Divider Tutorial</a>  
  
This can be a difficult concept, do not worry if it is difficult to understand.  
The main thing to remember is that in a circuit you have a Voltage Source (battery, wall adapter) and that there are voltage drops across all of the other components(resistors, LED, potentiometer)  
     in the circuit. The sum of the voltage drops is always equal to the power supply voltage. By changing the resistance of a potentiometer we can change the value of the voltage  
	 drops in a circuit by turning a simple knob. Since the voltage changes when we turn the knob of the potentiometer we can tell what the position(how much the knob is turned) by reading the  
	 voltage at that point. We will use this to measure the voltage between a resistor and a potentiometer to get an idea of what the position of the potentiometer is.  

  ![Voltage Divider](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/PotVoltageDivider.png)

###Read the lesson
Click on this link: <a href="https://github.com/randyshirts/Arduino101/blob/master/Circuit_02/SIK_Lesson2.pdf" target="_blank">Potentiometer Inventor's kit lesson</a>  
Or go to the Arduino101/Circuit_02/ folder on your computer and open SIK_Lesson2.pdf  

###Make the circuit in the simulator
Open the <a href="http://lushprojects.com/circuitjs/" target="_blank">Circuit Simulator</a>  
  
1. Click the link that says 'Click here to open the simulator in a full window'   
  
1. Go to 'circuits' and select blank circuit at the bottom.  
  
1. We are going to make this circuit.  
  
  ![Potentiometer Voltage Divider](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/PotSimulatorScreenshot.png)  

1. Press 'v' to get a two-terminal voltage source or go to 'draw', the voltage sources are in the 'inputs and sources' - Select 'Voltage Source (2-Terminal)'  
  
1. You have to click and drag to place each part at the spot where you want to place them, to move a component after it is placed press the space bar then click on the object and drag it.  
   
1. Press 'r' to get a resistor or find resistors by selecting the 2nd item on the list under draw. Place a resistor on the screen.  
  1. Change the resistance on this resistor to 500 ohms. Right-click on the resistor, select 'edit', enter 500 then press 'Ok'.  
     
1. The Potentiometers are in the 'Passive Components' section under draw, sixth part down. Place a potentiometer on the screen.   
     
1. Use wires (first item in the draw list) to connect your parts. 
  
1. Use the 'Resistance' slider on the far right of the screen to change the potentiometer wiper position. Change the potentiometer value so that its R1 and R2 values are both 500. You can see the  
      values of R1 and R2 by looking at the text that appears near the bottom of the screen as you change the slider.  
	  
  ![Voltage Divider Simulation](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/PotSimulatorVoltageDivHighlighted.png)  
    
1. Hover your mouse on top of the wire between the resistor and the potentiometer. Look at the V and I values near the bottom of the screen. You should see V=2.5 V and I=5 mA.  
       This is our Vout or the value which will be read to the arduino in our circuit we will build.  
	  
1. Do the math. Plug in the values from the simulator circuit into the voltage divider equation. Use a calculator but don't forget to add your resistors before you divide.  
  1. _Vin_ is your power supply voltage which is 5 in this case.  
  1. R2 is the resistor value which is 500 in this case.  
  1. R1 is the R1 value of the potentiometer which is 500 as of now.   
  
  ![Voltage Divider Equation](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/VoltageDividerEquation.png) 
  
1. Did you get _Vout_ = 2.5 V? If not make sure your order of operations are correct. Get help from a parent if you need to.  
  1. Change the value of the potentiometer slider. See how the voltage on the wire (_Vout_) changes as you move the slider.  
  1. Change the resistor value to 10K and the Potentiometer value to 10K (K means thousand, so 10K means 10,000). This will more fully represent our circuit we will build on our breadboard.  
  1. Put the slider in the middle so that R1 and R2 on the potentiometer both equal 5K.  
  1. What values do you get for V and I on _Vout_? Plug the values from our new circuit into the voltage divider equation. What is Vout now? 
    1. _Vin_ is still 5  
	1. R2 is now 10000  
	1. R1 is now 5000  
  1. Play around with the circuit any way you want. Experiment.  
  