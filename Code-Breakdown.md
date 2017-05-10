## Smart Car
![car](https://github.com/youngwae/ECE387-RealFinal/blob/master/Car.JPG)

The code for making the car autonomously drive is called autoDrive and can be found in the code tab of the repository.

The only library needed for this code is the servo library. It is important to note that although there are 4 separate motors, the way that they are wired to the arduino allows for the right side to be controlled by one pin and the left side to be controlled by one pin. This would be ENA(right) and ENB(left) that correspond to pins 5 and 11 respectively. Other important pins to note are stopped and moving which are 12 and 2 respectively.

There are four different functions that control the motion of the car: forward(), turnLeft(), turnRight(), and stopCar().
For forward(), I digitalWrite both the left and right side motors high, I also write the pin moving high. For stopCar(), I digitalWrite the left and right motors low and I write the stopped pin high. The states of moving and stopped are important because those pins are connected to the transmitter node arduino and being read in. When those pins are high they trigger interrupts that are in the transmitter node's code. For turnLeft(), I write the left motors high and the right motors low. I include a delay of 300ms--this is enough time so that the car executes about a 90 degree turn. For turnRight, I digitalWrite the right motors high and the left motors low, and again I include that delay. 

I then have three functions that control the ultrasonic/servo sensor to detect if there are objects: scanAhead(), scanLeft(), and scanRight(). In my function scanAhead(), i set the position of the servo to 60 so that the ultrasonic is facing straight ahead of the car. Then I activate the ultrasonic by writing the Trig pin low and high. Writing the trig pin low then high is what sends out the sonic burst (the sound wave that will be reflected back to the sensor if there is an object in its path). Need to have delays between writing high and low so that the sensor has time to process the data.
The echo pin uses the command pulseIn to determine the amount of time it took for the sound wave to be reflected back to the sensor. I then use a function microsecondsToInches to convert the amount of time it takes the sound wave to travel to the object. Sound travels at approximately 1 inch every 74 microseconds and we need to divide this value by 2 to get the distance to the object that was detected, otherwise we get the round trip value. All of the scan functions are the same except for the direction in which the ultrasonic is facing which is controlled by the servo motor by using the command myservo.write(). 

My void loop starts by scanning ahead. If it detects an object that is less than 15 inches away then it stops, scans right then scans left. I had to include delays between scans so that the servo has time to turn the ultrasonic the entire way. It then compares the distance to the next object it detected from the right and from the left and turns in the direction that has the larger distance. In simple terms if an object is close to its left side but there is open space on the right, the car will turn right. However, when it is scanning ahead if no object is detected within 15 inches then it will continue to drive forward.



## Transmitter Node
![transm](https://github.com/youngwae/ECE387-RealFinal/blob/master/transmitter.JPG)

The code for the transmitter node is called TransmitterInterrupt and can be found in the code tab of the repository. The purpose of the transmitter node is to get input from the car and read in what state the car is in--turning, forward, stopped--and then send that data to the receiver node where the state will be displayed on an LCD screen.

The receiver node is comprised solely of an arduino uno and RF24 chip. The RF24 chip requires the libraries SPI and RF24 to be included. I attach the RF24 module control pins to 7 & 8 and set an address for the communication pipe. The data that I will be sending is called movement and is of type int. In order to read in what state the car is in I used two interrupts. One to tell when the car is moving forward and one for when the car is stopped, they are attached to the arduio pins 2 and 3 respectively. 

In the setup, I need to activate the RF24 by using the command radio.begin() and set it to communicate on the same channel as the transmitter, radio.setChannel(). Then I tell the RF24 that it is going to be writing on the first pipe,  radio.openWritingPipe(pipe1). Next, I attach my interrupts. I have both set to rising mode, which means they are triggered when the pin goes from low to high. If a high signal is sent to the forward pin, then movement becomes equal to 1. If a high is sent to the stopped pin, then movement becomes equal to 4. I am then transmitting this data to the receiver node, where it will be interpreted, by using the command radio.write().

I added the interrupts to my code because the state of the car was changing quickly and would not transmit the correct state. The interrupts fixed this and now the code runs smoothly.

### Receiver Node
![rec](https://github.com/youngwae/ECE387-RealFinal/blob/master/receiver.JPG)

The code for the receiver node is called receiverInterrupt and can be found in the code tab of the repository. I will walk throught my code for it here.

Since the receiver node uses the RF24 and LCD screen, there are a few libraries that needed to be included: SPI, RF24, and LiquidCrystal. Then I need to declare which pins on the arduino are being used for the LCD screen (10,9,6,5,4,3). Next I attach the RF24 module control pins to 7 & 8 and set an address for the communication pipe. Then I declare my variables. I have two flags of boolean type: forward and stopped to indicate the state the car is in. I also declare the variable that I will be reading in via the RF module--I call this int movement like I did above. This is all done before the setup.

In the setup void I need to activate the RF24 by using the command radio.begin() and set it to communicate on the same channel as the transmitter, radio.setChannel(). Then I tell the RF24 that it is going to be receiving on the first pipe and to begin listening. The commands used are radio.openReadingPipe(1,pipe1); and radio.startListening(). 

Now for the code in the loop void. We start with the if statement: if (radio.available()). This tells the arduino to only enter this section of code if there is data to read. Meaning that the RF modules are communicating with each other. Then I want to read in the data that is being sent, so I use the command radio.read(). Then I use two case statements that are essentially saying if your are receiving a 1 then bool forward is true and if you are receiving a 4 then bool stopped is true. Depending on whether these variables are true or false determines the message that is printed on the LCD. To do this I use two separate if statements. If stopped is true then print "Stopped" and if forward is true then print "Forward". I also include the command lcd.clear() in the beginning of both if statements so that the screen resets each time.




