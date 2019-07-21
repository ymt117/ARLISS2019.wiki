# Wiring

　書き込み時の配線を表に示します．NUCLEOボードから基板を切り離さずにST-Linkとして使用する場合は，1枚目の画像に示したようにジャンパピンを外して使用します．

 UART用のTXピンとRXピンは書き込み時は接続しなくても良いです．

　The wiring at the time of writing is shown in the table. When using as a ST-Link without disconnecting the substrate from the NUCLEO board, remove the jumper pins as shown in the first image.

　The TX and RX pins for UART do not have to be connected at the time of writing.

|CanSat|ST-Link|
|:---|:---|
|1 3.3V|3.3V|
|4 SWCLK|2 SWCLK|
|2 GND|3 GND|
|3 SWDIO|4 SWDIO|
|1 RX|1 TX|
|2 TX|2 RX|

<div align="center">
<img src="https://raw.githubusercontent.com/ymt117/ARLISS2019/master/image/Upload3.png" alt="img" width="50%">
<img src="https://raw.githubusercontent.com/ymt117/ARLISS2019/master/image/Upload2.png" alt="img" width="50%">
<img src="https://raw.githubusercontent.com/ymt117/ARLISS2019/master/image/Upload4.png" alt="img" width="50%">
</div>

　実際に配線するとこのようになります．

　It will look like this when you actually wire it.

<div align="center">
<img src="https://raw.githubusercontent.com/ymt117/ARLISS2019/master/image/Upload5.JPG" alt="img" width="50%">
</div>

# Writing

　Arduino IDEから書き込むことができます．「ツール」→「Upload method:"STLink"」→「STLink」と設定を変更します．

　You can write from Arduino IDE. Change the setting from "Tool" → "Upload method:"STLink"" → "STLink".

<div align="center">
<img src="https://raw.githubusercontent.com/ymt117/ARLISS2019/master/image/Upload1.PNG" alt="img" width="50%">
</div>

<div align="center">
<img src="https://raw.githubusercontent.com/ymt117/ARLISS2019/master/image/Upload6.JPG" alt="img" width="40%">
<img src="https://raw.githubusercontent.com/ymt117/ARLISS2019/master/image/Upload7.JPG" alt="img" width="40%">
</div>