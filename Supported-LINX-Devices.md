## DeviceFamily

Source https://www.labviewmakerhub.com/doku.php?id=learn:libraries:linx:reference:firmware:devicefamily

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
|0xFE	| Unknown Device Family |
|0xFF	| Custom Device Family |


## DeviceID
An unsigned char numeric value that defines the specific device within a device family defined by DeviceFamily.
|DeviceID     | Name |
| ----------- | ----------- |
|0	      | Arduino Uno |
|1	      | Arduino Mega 2560 |
|1	      | Chip kit Uc32 |
|1	      | BeagleBoneBlack |
|2	      | Arduino Leonardo |
|2	      | Chip kit Max32 |
|2	      | Pjrc Teensy30 |
|3	      | Chip kit Wf32 |
|3	      | Pjrc Teensy31 |
|3	      | Raspberry Pi 2B |
|4	      | Chip kit Wifire Wf32 |
|5	      | Arduino Nano 328 |	
|9	      | Arduino Pro Micro |


_(AndyLB 04/06/2021)_