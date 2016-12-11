Welcome to the ecs-monitoring wiki!
---
The system is based on the Arduino Yun. On the Yun, 3 temperature probes are connected. Each 10 minutes, a record is made with 6 fields, <tab> separated: date, time, pump activity and the 3 temperatures. Example:
`16/06/01	15:20:00	73	54.0	52.1	52.3`

One file is created per month, with the name composed of YYMMdata.txt, with: YY = Year, MM= Month (01..12). The file is stored on a SD card plugged to the Arduino Yun.

