###Analog and Digital  
  Watch these videos
	<a href="https://www.youtube.com/watch?v=WxJKXGugfh8" target="_blank">What does Analog and Digital mean?</a>  
	<a href="https://www.youtube.com/watch?v=XCu6L4kQF3k" target="_blank">Analog vs Digital sound</a>   

###Review voltage dividers  
  In a circuit with two series resistors the voltage across the resistors(V1 and V2) must add up to the supply voltage(Vin)
  ![Voltage Divider Equation](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/VoltageDividerEquation.png) 

  If we use two 10k Ohm resistors and a 5 volt supply. What will be the voltage across each resistor? Use the following equation.  
  ![Voltage Divider Equation](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/VoltageDividerEquation.png)   

###Measure voltage from divider  
  Now set up the following circuit, then plug your Arduino board into your computer. You do not need to program anything.  
  ![Voltage Divider Circuit](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/VoltageDividerVoltmeter.png)  

###Analog to digital conversion  
  When the potentiometer is turned all the way one way the middle wire (wiper) will be at 5 volts, when it is turned all the way around in the opposite direction it will be 0 volts.  
  We will read the voltage from the wiper into the Arduino's Analog-to-Digital Converter.  
  
  How many different positions can we turn the potentiometer knob? Is this an Analog or Digital signal? 
  
  The arduino can't read in analog voltages so we need to change the Analog voltage from the potentiometer to digital values.  

  We will be using a 10-bit Analog to Digital Converter. This means that we will get 2 to the 10th power number of combinations. Multiply 2 x 2 x 2 x 2 x 2 x 2 x 2 x 2 x 2. What do you get?  
      This will be the highest value that the arduino will read in from our voltage divider.    
  
  When the arduino reads 5 volts from the potentiometer the Analog-to-Converter will convert that to 1023. 0 volts will be 0. To get all the values in between we will use this equation:  

  ![ADC Equation](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/ADC_Equation.png)  

  So if we turn the knob to where the voltage reads 3 volts we would get 1023 x (3/5), what does that equal?  

  If we use 3 volts, 1.2 volts, and 2.4 volts we would put them into the equation like this:  

  ![ADC Equation](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/ADC_Equation_Examples.png)  

  If you graphed our input and our output it might look like this:  
  
  ![ADC Equation](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/AnalogToDigitalGraph.png)  

###Using the Serial Monitor    
  

###Read AnalogRead value using serial monitor  
####Make a logical flow diagram
  

###PWM introduction    
  

###PWM handout  
  
