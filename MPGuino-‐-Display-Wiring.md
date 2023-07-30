# Direct wiring LCD diagrams
Basically, any HD44780 compatible LCD display may be used in 4-bit mode.
## LCD wiring diagram for Arduino Uno R3 (16x2, 20x2, 20x4)
![uno-16x2LCD](https://github.com/tvago1972/MPGuino/assets/36653481/2c3df953-4260-4026-b910-145463a394fa)
|LCD function|AVR|Arduino|Notes|
|---|---|---|---|
|DIR|PD4|Digital 4||
|DB4|PD7|Digital 7||
|DB5|PB0|Digital 8||
|DB6|PB4|Digital 12||
|DB7|PB5|Digital 13||
|Enable|PD5|Digital 5||
|Contrast|PD6|Digital 6|controlled by PWM on OC0A|
|Brightness|PB1|Digital 9|controlled by PWM on OC1A|

## LCD wiring diagram for Arduino Mega2560 (16x2, 20x2, 20x4)
![mega2560-16x2LCD](https://github.com/tvago1972/MPGuino/assets/36653481/6e071909-406a-4dce-841b-4061d2df83f1)
|LCD function|AVR|Arduino|Notes|
|---|---|---|---|
|DIR|PA4|Digital 26||
|DB4|PA3|Digital 25||
|DB5|PA2|Digital 24||
|DB6|PA1|Digital 23||
|DB7|PA0|Digital 22||
|Enable|PA5|Digital 27||
|Contrast|PB7|Digital 13|controlled by PWM on OC0A|
|Brightness|PB5|Digital 11|controlled by PWM on OC1A|

## LCD wiring diagram for Arduino Nano (16x2, 20x2, 20x4)
![nano-16x2LCD](https://github.com/tvago1972/MPGuino/assets/36653481/409912db-a806-40ab-89b6-4c23e205b10a)
|LCD function|AVR|Arduino|Notes|
|---|---|---|---|
|DIR|PD4|Digital 4||
|DB4|PD7|Digital 7||
|DB5|PB0|Digital 8||
|DB6|PB4|Digital 12||
|DB7|PB5|Digital 13||
|Enable|PD5|Digital 5||
|Contrast|PD6|Digital 6|controlled by PWM on OC0A|
|Brightness|PB1|Digital 9|controlled by PWM on OC1A|

# TwoWire (I2C) LCD diagrams
This enables the usage of Arduino TWI LCD shields that can use either the PCF8574 port expander IC or the MCP23017 port expander IC, with examples being as listed below:
* AdaFruit RGB LCD Keypad Shield (MCP23017)
* DFRobot DFR0009 LCD Keypad Shield (PCF8574)

## LCD wiring diagram for Arduino Uno R3 (16x2, 20x2, 20x4)
![uno-20x4TWILCD](https://github.com/tvago1972/MPGuino/assets/36653481/5ad8a10f-2aff-4fea-a9e4-26705813102f)
|LCD function|AVR|Arduino|Notes|
|---|---|---|---|
|SCL|SCL/PC5|Analog 5||
|SDA|SDA/PC4|Analog 4||

## LCD wiring diagram for Arduino Mega2560 (16x2, 20x2, 20x4)
![mega2560-20x4TWILCD](https://github.com/tvago1972/MPGuino/assets/36653481/dcfacd69-73a0-487c-9985-a0fa4b6cf84d)
|LCD function|AVR|Arduino|Notes|
|---|---|---|---|
|SCL|SCL/PD0|Digital 21||
|SDA|SDA/PD1|Digital 20||

## LCD wiring diagram for Arduino Nano (16x2, 20x2, 20x4)
![nano-20x4TWILCD](https://github.com/tvago1972/MPGuino/assets/36653481/400afa9e-bf67-437d-8554-178c9783987f)
|LCD function|AVR|Arduino|Notes|
|---|---|---|---|
|SCL|SCL/PC5|Analog 5||
|SDA|SDA/PC4|Analog 4||

# Parallax Serial LCD module diagrams
## LCD wiring diagram for Arduino Uno R3 (16x2, 20x4)
![uno-USARTLCD](https://github.com/tvago1972/MPGuino/assets/36653481/f45967cc-2a01-48a8-98f1-59213b4e3c4e)
|LCD function|AVR|Arduino|Notes|
|---|---|---|---|
|RX|TXD/PD1|Digital 1||

## LCD wiring diagram for Arduino Mega2560 (16x2, 20x4)
![mega2560-USARTLCD](https://github.com/tvago1972/MPGuino/assets/36653481/e30648c7-c9c7-4f52-997f-08ba55ebf7a6)
|LCD function|AVR|Arduino|Notes - if selected, only one of the below ports must be chosen|
|---|---|---|---|
|RX|TXD0/PE1|Digital 1||
||- or -|
|RX|TXD1/PD3|Digital 18||
||- or -|
|RX|TXD2/PH1|Digital 16||
||- or -|
|RX|TXD3/PJ1|Digital 14||

## LCD wiring diagram for Arduino Nano (16x2, 20x4)
![nano-USARTLCD](https://github.com/tvago1972/MPGuino/assets/36653481/a1cfbcc2-df95-4cc0-8d69-7621ddf3d926)
|LCD function|AVR|Arduino|Notes|
|---|---|---|---|
|RX|TXD/PD1|Digital 1||

