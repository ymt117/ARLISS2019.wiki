# Wiring

||STM32(LQFP32)|ST-Link|
|:---:|:---:|:---:|
|1|VDD(1,5,17)|3.3V|
|2|SWCLK(24)|SWCLK|
|3|VSS(16,32)|GND|
|4|SWDAT(23)|SWDIO|
|5|NRST(4)|NRST|

# UART

||STM32(LQFP32)|ST-Link|
|:---:|:---:|:---:|
|1|TX(8)|RX|
|2|RX(9)|TX|

100kinSAT uses USART2 for Serial.

USART1 is connected with GPS sensor.