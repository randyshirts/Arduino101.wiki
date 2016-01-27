###Grab the latest updates  
Open Github Desktop  
Select 'Arduino101' on the left  
Select the 'master' branch and then press 'sync'   
Select your branch, press 'Update from master'  

###Analog and Digital  
  Watch these videos
	<a href="https://www.youtube.com/watch?v=WxJKXGugfh8" target="_blank">What does Analog and Digital mean?</a>  
	<a href="https://www.youtube.com/watch?v=XCu6L4kQF3k" target="_blank">Analog vs Digital sound</a>   

###Review voltage dividers  
  In a circuit with two series resistors the voltage across the resistors(V1 and V2) must add up to the supply voltage(Vin).  
  ![Voltage Divider Equation](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/VoltageDividerEquation.png)  
    
  If we use two 10k Ohm resistors and a 5 volt supply. What will be the voltage across each resistor?   
    
###Measure voltage from divider  
  Now set up the following circuit, then plug your Arduino board into your computer. You do not need to program anything.  
  ![Voltage Divider Circuit](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/VoltageDividerVoltmeter.png)  

  Use a voltmeter to measure the voltage as shown in the picture above. Does your measurement come close to what you calculated using the voltage divider equation?  

  Switch out a 10K ohm resistor with a 330 ohm resistor. Calculate the voltages for both the 10k and 330 ohm resistor. Then measure them with a voltmeter.  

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
  <a href="https://www.youtube.com/watch?v=-r3X_ZsW38w" target="_blank">Watch this video</a>. We want to do something similar so we can see the value that the Arduino sees as we turn the potentiometer.  

  To use the serial monitor we have to put the following code in our Setup section:

      void Setup{  
      Serial.begin(9600);   
      }  
    
  Then to print something to the serial monitor use the following code:  
      
      int potValue = AnalogRead(5);   
      Serial.print("Potentiometer Voltage - ");   
      Serial.println(potValue);  
    
  This line makes or declares a variable called potValue which is an integer.  
  `  
  int potValue  
  `  

  The next part of the same line does an analog to digital conversion on analog port 5.  
  `  
  AnalogRead(5);  
  `  
  
  The '=' sign sets potValue to the value of the analog to digital conversion.  

  The following line will print the part within the quotes(" ") to the serial port. It will not create a new line however.  
  `  
  Serial.print("Potentiometer Voltage - ");  
  `  

  The following line will print to the serial port and create a new line.  
  `  
  Serial.println(potValue);  
  `  

###Build the Circuit  
  Open your Arduino101 folder on your computer. Open the Circuit_02 folder and open the SIK_Lesson2 file.  
  
  Build the circuit in the lesson.   

  The voltage divider is the potentiometer in this circuit. One side of the potentiometer is one resistor and the other side is another resistor. The middle lead(wire) from the potentiometer is the wiper which will always be in the middle of the two resistors. We are measuring the middle lead.    

###Write the code  
  Let's make a flow diagram to help us figure out what we need to tell the Arduino to do.  
  A flow diagram uses:  
    - __Circles__ for the beginning and end of a program  
	- __Squares__ for actions with only one result  
	- __Diamonds__ for decisions or questions with more than one outcome.  
	- __Lines__ to show the possible paths  

  Here is a sample flow diagram:  
  ![Sample Flow Diagram](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/Flow_Chart_Example.jpg)  

  Put the following blocks in the right places on the diagram. Draw your own diagram.   
  - Start  
  - Read Analog Port and set variable, name variable potValue   
  - Turn on and off LED with a delay of potValue      
  - Run setup code 
  - Send variable value to serial port   
  - Send "PotValue: " message to serial port and create a new line  

  ![Flow Diagram](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/flowDiagramBlank.png)  
  
  Open Ardublock:  
  a. Open the Arduino IDE  
  b. Select 'Tools' on the top menu.  
  c. Select 'Ardublock'  

  Take your flow diagram and start in the loop section of your program with block number 1  
  a. Use a 'Set Number Variable' block, name the variable potValue, and use the 'analog pin #' as the value  
  
  Use block number 2 for the next line in the loop section  
  a. Use 'set digital pin', remember that the LED is on pin 13   
  b. Don't forget to add a delay for potValue milliseconds each time you set the digital pin  
	
  Use block 3 for the next line in the loop section  
  a. Use the 'Serial Print' block in the communications section.    
  b. Replace message with 'PotValue: '  
  c. Set 'new line' to false  

  Use block 4 for the final line in the loop section  
  a. Use the 'Serial println' block  
  b. Use the 'glue' block with the arrow at the end instead of message  
  c. Attach potValue to the glue block  

  Press 'Save As' and save it in your Arduino101/Circuit_02/ folder  

  Plug your Arduino into your computer  

  Remember to set your port number by going to the Arduino IDE, selecting 'Tools' and 'Port', then select the port with the highest number  
  
  Press 'Upload to Arduino'  
  
  If you get errors uploading you may go to Arduino101/Circuit_02/ and open Ardublock_Circuit02 and compare with your ardublock and see if you made any mistakes.  
       If all else fails upload the Ardublock_Circuit02 to your Arduino.  
	
  Go to the arduino IDE and press the button that looks like a magnifying glass in the top right. This will open the serial monitor.  
      Notice how the potValue on the serial monitor is a value between 0 and 1023. This is because of our analog to digital conversion. 0 represents 0 volts  
      and 1023 represents 5 volts, and all the values in between represent values between 0 and 5 volts.  

  Compare the code that ardublock created in the IDE with the blocks from your ardublock design. Notice how arduBlock created extra lines that are unnecessary.  
       Like setting up the serial port twice, and having extra serial print lines for spaces (" "). Ardublock writes inefficient code which is hard to understand.  
	   Which is why we are going to learn more about editing code in the IDE in our next lessons.  

  Have fun, play around with your code and your circuit. How else can you use your potentiometer value to change how the LED lights up?  
  
  Go to Github Desktop, click on the changes tab, Enter a commit summary and press 'Commit to (your name)', then press 'sync'  

  You are done. Great work!  

    
  

 
  
