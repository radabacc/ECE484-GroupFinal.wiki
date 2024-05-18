# ECE484-GroupFinal 

## Table of Contents
1. [Price of Components](https://github.com/radabacc/ECE484-GroupFinal/wiki#price-of-components)
2. [Paddles](https://github.com/radabacc/ECE484-GroupFinal/wiki#paddles)
3. [Playfield](https://github.com/radabacc/ECE484-GroupFinal/wiki#playfield)
4. [Game Display](https://github.com/radabacc/ECE484-GroupFinal/wiki#game-display)
5. [Launcher](https://github.com/radabacc/ECE484-GroupFinal/wiki#launcher)
6. [Video Demo](https://github.com/radabacc/ECE484-GroupFinal/wiki#video-demo)

## Price of Components 
Paddles: 2 2A/12V/20N solenoids = $30, 2 Arduino Uno Rev3 = $50, 10 Pack of Transistors = $18, 25 Pack of 1N4007 Diodes = $6, 2 2A/12V Power Supply = $20, Resistor Kit = $10. Total = $134 give or take. For more information about each component click [here](https://github.com/apathybc/Project484/wiki#components-of-the-circuit).
<br><br>
Playfield: 

3 vibration sensors = 6.99 (had to buy the pack)

Tubing 10 ft. = $12.89 

Electrical Tape = $2.99

DC Motor w Module = $5.50

Arduino Uno Rev 3 = $25.00

Wires = 15$ all together 

**Total = 61.38**

<br><br>
Game Display: 1 Arduino - 30$, ! I2C_LCD - 15$, 2 NRF4L01 chips - 5$, some various wires and buttons - 5$. 
<br><br>
Launcher: 1 2A/12V/20N solenoids = $30, 1 Arduino Uno Rev3 = $25, 10 Pack of Transistors = $18, 25 Pack of 1N4007 Diodes = $6, 2A/12V Power Supply = $10, Resistor Kit = $10. Total = $100 if all bought separately. For more information about each component click [here](https://github.com/runaroundsam/ECE484IndividualProj/wiki#components).

## Paddles
I could not properly electrify my part of the pinball machine. I would instead use the original cardboard paddles that came with the machine. They use a rubber band system, so when u press in the side paddle buttons the paddles move upward to hit the pinball. It is a very efficient and simple way of getting the paddles to operate. I also decorated them to match our beach theme. Read more about the paddles specifically [here](https://github.com/apathybc/Project484/wiki). Below is a picture of the paddles that I used in final product. ![](https://github.com/apathybc/Project484/blob/main/IMG_2056.jpeg)

## Play-field 
The play field is designed with tubes and vibration sensors on the ends to detect marbles. When marble rolls over the sensor it send high output to the display section. A separate Arduino is also used to power a DC Motor that turns a wheel on the play field. Holes on the play field enter the marble into the tubes that have the vibration sensors.

## Game Display 
The game display is made up using two Arduinos communicating with the NRF4L01 transceiver chips. The one reads in values from 3 piezo vibration sensors
to detect when a ball has gone in one of the holes. The "jackpot" hole increments then score by 3. The game is over when the score reaches 5, and it resets back to zero. 

## Launcher
The launcher is made up of a push pull solenoid with a golf tee and piece of solid wood hot glued to the end. This launcher system is operated by a single pushbutton. You place the marble in the marble holder and then press the button to launch. This section puts the ball into the playfield.    
![IMG_1600](https://github.com/radabacc/ECE484-GroupFinal/assets/14362851/611a264e-026e-4b19-aee2-bb3396be616f)

## Video Demo
Watch a video of our live demo [here](https://www.youtube.com/shorts/9jrbsHquFu4) and to see how our interactive display/playfield operate click [here](https://www.youtube.com/shorts/xEU9RR8MMG0) !