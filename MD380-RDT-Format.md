## Basic Information
TODO

## General Setting
TODO

## Menu Item
TODO

## Button Definitions
### Long Press Duration
| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 1                |
| First Record offset (octets)  | 0x2336           |
| Record Length (octets)        | 0x1              |
| Number of Records             | 1                | 

Default state: 
```
Mode = none
04 => 1000ms
```

*Fields Format:*

| Name                | Type           | Offset bits | Len bits | Notes                                          |
|:--------------------|:---------------|------------:|---------:|:-----------------------------------------------|
| Long Press Duration | Byte           | 4           | 4        | From 0x04 to 0x0F. Conversion from 1000ms(0x04) to 3750(0x0F) in 250ms increments |

### Radio Buttons
| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 4                |
| First Record offset (octets)  | 0x2327           |
| Record Length (octets)        | 0x1              |
| Number of Records             | 4                | 

*Fields Format:*

| Name                        | Type           | Offset bits | Len bits | Notes                                          |
|:----------------------------|:---------------|------------:|---------:|:-----------------------------------------------|
| Side Button 1 (Short Press) | Byte           | 0           | 8        |  * See values table                            |
| Side Button 1 (Long  Press) | Byte           | 8           | 8        |  * See values table                            |
| Side Button 2 (Short Press) | Byte           | 16          | 8        |  * See values table                            |
| Side Button 2 (Long  Press) | Byte           | 24          | 8        |  * See values table                            |

*Values:*

| Value | Description |
|------:|:------------|
| 00 | Unassigned (default) |
| 01 | All Alert Tones On/Off |
| 02 | Emergency On |
| 03 | Emergency Off |
| 04 | High/Low Power |
| 05 | Monitor |
| 06 | Nuisance Delete |
| 07 | One Touch Access 1 |
| 08 | One Touch Access 2 |
| 09 | One Touch Access 3 |
| 0A | One Touch Access 4 |
| 0B | One Touch Access 5 |
| 0C | One Touch Access 6 |
| 0D | Repeater/Talkaround |
| 0E | Scan On/Off |
| 15 | Tight/Normal Squelch |
| 16 | Privacy On/Off |
| 17 | VOX On/Off |
| 19 | Zone Toggle |
| 1A | Battery Indicator |
| 1E | Manual Dial For Private |
| 1F | Lone Work On/Off |
| 26 | 1750Hz |

### One Touch Access
| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 6                |
| First Record offset (octets)  | 0x2339           |
| Record Length (octets)        | 0x4              |
| Number of Records             | 6                | 
| All records range             | 0x2339 - 0x2350  |

Default state: 
```
Mode = none
C8 01 01 00
```

*Fields Format:*

| Name              | Type           | Offset bits | Len bits | Notes                                          |
|:------------------|:---------------|------------:|---------:|:-----------------------------------------------|
| Intro             | Fixed          | 0           | 2        | 0b11                                           |
| Mode              | Binary         | 2           | 2        | 0=none, 1=digital, 2=analog                    |
| Call Type         | Binary         | 6           | 2        | mode=analog => DTMF from 1 to 4 encoded as (0-3). mode=digital => 00=call, 01=text message. mode=none => 0x00 |
| Message/Encode    | Binary         | 8           | 8        | when mode=digital => TextPreset Index 0x00-0xFF. when mode=analog => DTMF Encode Index 0x00-0xFF |
| Call              | Binary         | 16          | 8        | When in mode=digital => Contact Index 0x00-0xFF, when mode=analog => defaults to 0x01 and field is *disabled* |
| Outro             | Fixed          | 24          | 8        | 0x00                                           |

### Number Key Quick Access Contact

| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 9                |
| First Record offset (octets)  | 0x2350           |
| Record Length (octets)        | 0x2              |
| Number of Records             | 9                | 
| All records range             | 0x2339 - 0x2350  |

Default state: 
```
?
```

*Fields Format:*

| Name              | Type           | Offset bits | Len bits | Notes                                          |
|:------------------|:---------------|------------:|---------:|:-----------------------------------------------|
| ?             | ?          | ?           | ?        | ?                                           |

## Text Message
TODO

## Privacy Setting
TODO

## Digit Emergency System
TODO

## Digital Contact
TODO

## Digital RX Group List
TODO

## Zone Information
TODO

## Scan List
TODO

## Channels
TODO

## DTMF Signaling
TODO

## GPS System
TODO
