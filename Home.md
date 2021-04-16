# Welcome to the MqClock wiki!

A few tips to prepare animation and sequences.

### Available formats:
+ H = hours (24-hour clock)
+ h = hours (12-hour clock)
+ M = minutes
+ Y = year (4-digit)
+ y = year (2-digit)
+ m = month
+ d = day of month
+ S = seconds
+ p = ping time (ms)
+ C = Temperature in Celsius
+ F = Temperature in Fahrenheit
+ X = display defined 'Text'
+ x = display Char ex. xW
+ b = binary numeric value ex. bHbMbS
+ v[1-6] = mqtt sensor
+ V[1-6] = as v1 with format ex. V2%4.1f
+ s[1-6] = use defined pattern for On/Off MQTT value
+ T = internal DS sensor
+ L = internal lighting sensor
+ i[0-25] = display icon
+ ! = flash ex. !:
+ : . * = and space

Examples:
+ H!:M - just display current hour and minutes with flashing :
+ !H:!M - all digits will be flash
+ V1%4.1f*xC - display value of defined first MQTT topic and format it, and xC display single character C
+ Hi10 M - display current time and candle icon

### Sequences
In one sequence can be use any settings (fomat, color, mode...)
Sequences are separated by "|" character and setting by ";"

Examples:
+ d=5;pFmt=H!:M;pFt=Extra Large|pFmt=wd-m;pFt=Medium

### Animations
Each sequence can launch animation (you can define default animation). Setting "a" define animation
Animation format:
a={action}{value1}[:{value2}]
[action]:
+ x - value1 = anime position x from value2 (if not define from last position) to value1
+ y - the same for y
+ d - delay between each step
Animation can contains a few action separated by ","

Examples (sequences with animation):
+ a=x0:-32,d80;d=5;pFmt=Hi10 M;pFt=Extra Large|a=x0:32,y0:30,d10;pFmt=wd-m;pFt=Medium


