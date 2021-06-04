Information from  https://www.labviewmakerhub.com/doku.php?id=learn:libraries:linx:reference:firmware:devicefamily and the MakerHub/LINX github repository.
## DeviceFamily
An unsigned char numeric value that defines the device family (ex. Arduino, chipKIT, Raspberry Pi, etc).

|DeviceFamily    | Name |
| ----------- | ----------- |
|0	| National Instruments |
|1	| Digilent |
|2	| Arduino |
|3	| PJRC |
|4	| Raspberry Pi |
|5	| Sparkfun |
|6	| Texas Instruments |
|7	| Espressif Systems ESP32 |
|0xFE	| Unknown Device Family |
|0xFF	| Custom Device Family |


## DeviceID
An unsigned char numeric value that defines the specific device within a device family defined by DeviceFamily.
|DeviceID     | Name |
| ----------- | ----------- |
|0	      | Arduino Uno |
|0	      | Digilent Chip kit Uno32 |
|0	      | ESP 8266 |
|0	      | Sparkfun Redboard |
|0	      | Espressif Systems ESP 32 [(see tanakamasayuki / LinxESP32 on github)](https://github.com/tanakamasayuki/LinxESP32)|
|1	      | Arduino Mega 2560 |
|1	      | Digilent Chip kit Uc32 |
|1	      | BeagleBoneBlack |
|2	      | Arduino Leonardo |
|2	      | Digilent Chip kit Max32 |
|2	      | Pjrc Teensy30 |
|3	      | Digilent Chip kit Wf32 |
|3	      | Pjrc Teensy31 |
|3	      | Raspberry Pi 2B |
|4	      | Digilent Chip kit Wifire Wf32 |
|5	      | Arduino Nano 328 |	
|9	      | Arduino Pro Micro |


_(AndyLB 04/06/2021)_