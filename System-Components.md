
## Elegoo Robot Car Kit
![kit](https://github.com/youngwae/ECE387-RealFinal/blob/master/carKit.JPG)

In order to build this car you will need to purchase the Elegoo Robot Car Kit. I bought it off of Amazon for about $70. It contains most of the components that you will need such as: the infrastructure of the car--wheels, motors, body--as well as a variety of sensors including the ultrasonic and servo motor that you will need. It also comes with an arduino uno and rechargeable battery pack. 



## Arduino Uno
![arduino](https://github.com/youngwae/ECE387-RealFinal/blob/master/arduino.JPG)

For this project I ended up using 3 arduino unos as my microcontrollers. One to read and write data to the car, one to act as a transmitter node, and one to be my receiver node. The transmitter node is reading in data from the car's arduino on what the car is doing, and then transmits that data via RF24 chip to the receiver node.

## Ultrasonic Sensor with Servo
![sonicServo](https://github.com/youngwae/ECE387-RealFinal/blob/master/ultrasonicServo.JPG)

The HR-SR04 UltraSonic Sensor is interfaced with the Arduino Uno. The HR-SR04 can be bought for around $3. The UltraSonic sensor is a sonar based and range finding chip. The chip contains a receiver and a transmitter which are easily located on the outside. The transmitter sends out 8 bursts of “pings” which are sent out and come back to the receiver. The receiver uses a timer and a clock cycle to determine how long the "ping" was sent out and returned back. The sensor is effective for detecting how far away objects are, and is desirable because it is not dependent on light. The range of this sensor is from about 2cm to 400cm.

The servo motor is interfaced with the Arduino Uno. It is able to rotate from 0 to 180 degrees. It can be bought for less the $6. The Servo motor uses 3 pins to control its functions. It requires a power supply pin (5V), ground pin, and a signal pin that goes to the microcontroller. For this project, I have mounted the ultrasonic sensor on top of the servo motor. This allows the ultrasonic to “sweep” back and forth scanning the room so that the car will not drive into anything.


## RF24
![rf](https://github.com/youngwae/ECE387-RealFinal/blob/master/RF24.JPG)

In order to allow the receiver and transmitter nodes to communicate with each other, I used radio frequency communication, via two nRF24L01+ (RF24) transceivers. The nRF24L01+ can be bought for around $1. It can act as both a transmitter and receiver. It operates using 3.3V and uses SPI protocol to interface with the Arduino’s registers. It has up to 6 unique communication channels called "pipes". Each one has a unique address which must be specified in the code for each module that is used. I used two RF24 chips, so my project only uses 1 pipe. 

For this project, I use the RF24 chips to send and receive data on the state that the car is in, specifically whether it is driving forward or if it has stopped. 




## LCD Screen
![lcd](https://github.com/youngwae/ECE387-RealFinal/blob/master/LCD.JPG)

I have included in my project an LCD screen to display a message whether the car is moving forward or if it has stopped. The LCD is part of the receiver node. It is connected to the arduino which is programmed to have the screen display one of the two messages depending on the data that it is receiving from the transmitter node. The messages are "Forward" and "Stopped". 