# Week 1 Homework  
  
##Preparing Github  
1. If you have not done so already - clone the Arduino101 repository to your computer and create your own branch(<a href="https://github.com/randyshirts/Arduino101/wiki/Cloning-From-Github-Using-Github-Desktop" target="_blank">Instructions</a>)  
  
1. Open Github Desktop - select Arduino101 on the left, change the branch to master then sync 
  
	![Change Branch](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/GithubDesktopBranchSelector.png)  
  
	![Sync](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/GithubDesktopSyncButton.png)  

1. Change the branch to your name then press 'Update from Master' 
  
	![Update from Master](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/GithubDesktopUpdateFromMaster.png)   
  
##Install Arduino and Ardublock (Skip if already completed)
1. Download the Arduino IDE(<a href="https://www.arduino.cc/en/Main/Software" target="_blank">Download</a>). Skip if you have already installed Arduino.  
  
1. Install ArduBlock (<a href="https://github.com/randyshirts/Arduino101/wiki/Installing-ArduBlock" target="_blank">Ardublock Instructions</a>)  
  
##Build circuit from lesson 1  
1. Build the circuit exactly as it is shown on page 5 of the lesson (<a href="https://github.com/randyshirts/Arduino101/blob/master/Circuit_01/SIK_Lesson1.pdf" target="_blank">Click here</a> or go to Arduino101/Circuit_01/ on your computer and open SIK_Lesson1.pdf)    
  
1. Find your /Arduino101/Circuit_01/ directory and open the Circuit_01.ino file  
  
	![Circuit_01 file](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/Circuit_01_Code.png)   
  
1. Connect your Arduino board to your computer using the red USB cable. Select 'Tools' then 'Port' and select the COM port with the highest number.  
   
	![Port Selection](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/ArduinoToolsPort.png)  
  
1. Press the 'Upload' button. 
  
	![Upload Button](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/ArduinoMenuUpload.png)  
  
1. Wait about 5 seconds and you should see your LED blinking.   
  
	a. If you see this screen an error occured during upload. Check to make sure your cable is connected tightly and that your port is correctly set (2 steps before this one). 
  
	![Upload Error](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/ArduinoUploadError.png)  
  
##Use ArduBlock to Program the Arduino  
1. Open Ardublock by selectiong 'Tools' then 'ArduBlock'. ArduBlock is a programming tool for Arduino that is similar to Scratch.   
  
	![Ardublock](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/ArduinoToolsArduBlock.png)  
  
1. Press the 'Control' button on the left of the screen. Choose the 'Program' block and drag it to the space on the right.    
  
1. Press the 'Pins' button on the left and select the 'Set Digital Pin' block and place it within the 'Loop' of the 'Program' block.  
  
1. Double-click on the '1' block to the right of the 'Set Digital Pin' block and change it to be '13'.  
  
1. Press the 'Control' button on the left of the screen. Use the scroll-bar to scroll down the list and select the 'Delay Milliseconds' block and drag it and place it under the 'Set Digital Pin' block.  
  
1. Press the 'Pins' button on the left and select the 'Set Digital Pin' block and place it under the 'Delay Milliseconds' block. 
  
1. Change the 'High' block on the 2nd 'Set Digital Pin' block to 'Low' by clicking the arrow next to the word 'High' and selecting 'Low'.  
  
1. Press the 'Control' button on the left of the screen. Use the scroll-bar to scroll down the list and select the 'Delay Milliseconds' block and drag it and place it under the 2nd 'Set Digital Pin' block.
  
1. Your code should look like this:  
  
	![Example](https://github.com/randyshirts/Arduino101/blob/master/Circuit_01/Circuit_01Ardublock.png)  
  
1. Save your code by pressing the 'Save' button. When the 'Save' box pops up find your Arduino101 folder then open the Circuit_01 folder and name your code Circuit_01.  
  
	![Saving](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/ArdublockSave.png)  
  
1. Press the 'Upload to Arduino' button.  Your LED should start blinking after a few seconds.  
  
1. Look at the code in the Arduino IDE that Ardublock created. Can you see which blocks of code relate to which lines of code in the Arduino IDE? See if you can figure it out. We will discuss this in class.  
  
1. Feel free to change the code and see what happens. Change the number on the delay block. Take away a block and see what happens. Experiment.  
  
##Push your changes to Github  
1. Save your code in the Arduino IDE. Make sure it is saved inside your Arduino102 directory.  
    
1. Open Github Desktop and select Arduino102 on the left.  
  
1. Make sure your branch is selected. Select the 'Changes' tab near the top of the screen. 
  
  ![Commit](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/GithubDesktopChanges.png)  
  
1. Enter some text to name your commit in the 'Summary' box near the bottom of the screen. Then press the 'Commit to (your name)' button. 
  
  ![Commit](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/GithubDesktopCommitFields.png) 
  
1. Press the 'Sync' button in the top right-hand corner of the screen.  
  
  ![Sync Button](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/GithubDesktopSyncButton.png)  
  
1. All finished!  