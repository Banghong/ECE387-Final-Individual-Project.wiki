Welcome to the ECE387-Final-Individual-Project wiki!


                          **ECE387 Final Project pH sensor system** 
## Why i want to do this?
To be honest, the reason why i did this embedded system is because my father. My father love fish and cat, he has an medium size aquaponics system at home. And as you know, aquaponics system is racing and farming fish for consumption which is a miniature ecosystem and as with any ecosystem, you must make sure each element is in-balance. If anyone element gets off, the whole system could become unequalized. Thus it is important to measure elements such as temperature, nitrate levels and pH. So i decided to build this embedded system to my father and i think this could be a little achievement that i can show up to my parents...
![](http://a2.qpic.cn/psb?/V10WyXns3cMbV7/IAxemrXoGpfiaEeCTvYEjXRMnAkAufbzNvxOBEYqYBY!/b/dOUAAAAAAAAA&bo=gAJzAYACcwEFByQ!&rf=viewer_4)
## Why i choice this pH circuit?:
The Atlas Scientific EZO pH circuit is a very sensitive device. This sensitivity is what
gives the pH circuit its accuracy. This also means that the pH circuit is capable of reading
micro-voltages that are bleeding into the water from unnatural sources such as pumps or other sensors. 

Here is some features for EZO pH circuit 
                                                                               
**Features:**                                                                                                                                
 * Full range pH reading from .001 to 14.000                                                                                                                     
 * Accurate pH readings down to the thousands place (+/- 0.02)                                                                                                 
 * Temperature dependent or temperature independent readings                                                                                                 
 * Flexible calibration protocol supports single point, 2 point, or 3 point calibration                                                                                                 
 * Calibration required only once per year with Atlas Scientific pH probe                                                                                                 
 * Single reading or continuous reading modes                                                                                                 
 * Data format is ASCII     
                                                                                            
## How to build up this circuit?
![](http://a2.qpic.cn/psb?/V10WyXns3cMbV7/DTwusNNVmnridJVQ4Q6pGJMwgvpviEIe.jomWW3kA5I!/b/dAkBAAAAAAAA&bo=HwMAAgAAAAADBzw!&rf=viewer_4)
**Pin Out**                                                              
**GND** Return for the DC power supply                                                             
**Vcc** Operate on 3.3V-5.5V                                                             
**TX**  The default state is UART mode.In UART mode, this pin acts as the transmit (TX) line.                                                             
The default baud rate is 38400, 8 bits, no parity, no flow control, one stop bit.                                                              
**RX**  The default state is UART mode.In UART mode, this pin acts as the receive (RX) line.                                                             
**PRB** This pin connects to the output lead of a pH probe/sensor/electrode                                                              
**OGND**This pin connects to the ground lead of a pH probe/sensor/electrode                                                             
(This pin is not ground.)                                                             

## How much i cost in this system?
 * pH Sensor Kit - $129.95
 * SparkFun Serial Enabled 16x2 LCD - White on Black 3.3V - $24.95
 * Temperature Sensor - Waterproof(DS18B20) - $9.95
 * Push Button - $1.05
 * 9V Snap Connector - $1.25
 * 9V Alkaline Battery - $1.95
 (not include Arduino UNO)
Total = $167.85

## System SetUp
![](http://a3.qpic.cn/psb?/V10WyXns3cMbV7/BFehWk1BcyGm2FDLxxAT9*yAmMVCH0iXPxxoYXowoPA!/b/dIsBAAAAAAAA&bo=VQOAAkAGsAQFCA0!&rf=viewer_4)
## Citations/References:

https://www.sparkfun.com/products/10972

http://atlas-scientific.com/_files/code/Arduino_pH_sample_code.pdf

http://bildr.org/2011/07/ds18b20-arduino/

https://github.com/PaulStoffregen/OneWire

http://playground.arduino.cc/Learning/OneWire

http://www.all-about-ph.com/nonglass-ph-electrode.html

http://www.sparkyswidgets.com/portfolio-item/diy-ph-meter/