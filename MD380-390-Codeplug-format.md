## Basic Information

| Key                           | Value            |
|-------------------------------|------------------|
| First Record offset (octets)  | 0                | 

*Fields Format:*

| Name                | Type           | Offset bytes| Len bytes | Notes                                          |
|:--------------------|:---------------|------------:|---------:|:-----------------------------------------------|
| Model Name          | String         | 0x0         | 6        | "MD390\0" null terminated string                                       |
| unknown             | ?              | 0x10        | 1        | ```20```, ```21``` in MD2017 |
| Band 1 index        | binary         | 0x11        | 1        | [Band encoding](https://github.com/yeyus/md380-webtools/wiki/MD380-390-Codeplug-format#band-encoding) |
| Band 2 index        | binary         | 0x12        | 1        | [Band encoding](https://github.com/yeyus/md380-webtools/wiki/MD380-390-Codeplug-format#band-encoding) |
| unknown             | ?              | 0x13        | 1        | ```52``` in MD380/MD390/MD2017, ```33``` in DR780 |
| Band 1              | BCD            | 0x14        | 4        | [Band encoding](https://github.com/yeyus/md380-webtools/wiki/MD380-390-Codeplug-format#band-encoding) |
| Band 2              | BCD            | 0x18        | 4        | [Band encoding](https://github.com/yeyus/md380-webtools/wiki/MD380-390-Codeplug-format#band-encoding) |
| Hardware Version    | String         | 0x34        | 4        | 0x00010000 -> V01.00                           |
| MCU Version         | BCD            | 0x40        | 4        | 0x53 0x01 0x30 0x20 => "S013.020"              |
| Unique Device ID(1) | Byte           | 0x48        | 5        | 0x45004E0005 (LE) => 21479948357               |
| Unique Device ID(2) | String         | 0x4D        | 7        | 0x51353438333835 (LE) => "Q548385"             |
| Last Program Date   | BCD Date       | 0x2101      | 7        | 0x20 0x17 0x10 0x05 0x19 0x50 0x23 => "2017-10-05 19:50:23" |
| CPS Software Ver.   | BCD            | 0x2108      | 4        | 0x00 0x01 0x03 0x06 => "V01.36" |

** Unique Device ID **: Composition rule is reverse(UDID2) + "00" + integer(UDID1)

### Band encoding

| Value             | Band Limits   | Band Index |
|-------------------|---------------|------------|
| ```FF FF FF FF``` | Band disabled | FF         |
| ```60 13 40 17``` | 136-174Mhz    | 0          |
| ```00 35 00 40``` | 350-400Mhz    | 1          |
| ```00 40 00 48``` | 400-480Mhz    | 2          |
| ```00 45 00 52``` | 450-520Mhz    | 3          |

For MD380/MD390 only **Band 1** is used meanwhile **Band 2** is disabled. Both bands are set for MD2017.

## General Setting
TODO

## Menu Item
TODO

## Button Definitions

### Long Press Duration
| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 1                |
| First Record offset (octets)  | 0x2211           |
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
| First Record offset (octets)  | 0x2202           |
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
| First Record offset (octets)  | 0x2214           |
| Record Length (octets)        | 0x4              |
| Number of Records             | 6                | 
| All records range             | 0x2214 - 0x222B  |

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
| First Record offset (octets)  | 0x222C           |
| Record Length (octets)        | 0x2              |
| Number of Records             | 9                | 
| All records range             | 0x222C - 0x223F  |

Default state: 
```
0x0000 => None
```
*Fields Format:*

| Name              | Type           | Offset bits | Len bits | Notes                                          |
|:------------------|:---------------|------------:|---------:|:-----------------------------------------------|
| Contact in key 0  | 16LE           | 0           | 16       | little endian 0xA01 is decimal 266, 0 is none  |
| Contact in key 1  | 16LE           | 16          | 16       | little endian 0xA01 is decimal 266, 0 is none  |
| Contact in key 2  | 16LE           | 32          | 16       | little endian 0xA01 is decimal 266, 0 is none  |
| Contact in key 3  | 16LE           | 48          | 16       | little endian 0xA01 is decimal 266, 0 is none  |
| Contact in key 4  | 16LE           | 64          | 16       | little endian 0xA01 is decimal 266, 0 is none  |
| Contact in key 5  | 16LE           | 80          | 16       | little endian 0xA01 is decimal 266, 0 is none  |
| Contact in key 6  | 16LE           | 96          | 16       | little endian 0xA01 is decimal 266, 0 is none  |
| Contact in key 7  | 16LE           | 112         | 16       | little endian 0xA01 is decimal 266, 0 is none  |
| Contact in key 8  | 16LE           | 128         | 16       | little endian 0xA01 is decimal 266, 0 is none  |
| Contact in key 9  | 16LE           | 144         | 16       | little endian 0xA01 is decimal 266, 0 is none  |

## Text Message

| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 50               |
| First Record offset (octets)  | 0x2280           |
| Record Length (octets)        | 0x120 (288)      |
| Number of Records             | 0x32             | 
| All records range             | 0x2280 - 0x5AC0  |

Default state: 
```
0x0000...
```
*Fields Format:*

| Name              | Type           | Offset bits | Len bits | Notes                                          |
|:------------------|:---------------|------------:|---------:|:-----------------------------------------------|
| Text              | Unicode        | 0           | 2304     | 144 characters                                 |

## Privacy Setting

### Basic Privacy

| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 16               |
| First Record offset (octets)  | 0x5B50           |
| Record Length (octets)        | 0x2              |
| Number of Records             | 0x10 (16)        | 
| All records range             | 0x5B50 - 0x5B6F  |

Default state: 
```
0xFFFF
```
*Fields Format:*

| Name              | Type           | Offset bits | Len bits | Notes                                          |
|:------------------|:---------------|------------:|---------:|:-----------------------------------------------|
| Key 1             | 16LE           | 0           | 16       |                                                |
| Key 2             | 16LE           | 16          | 16       |                                                |
| Key 3             | 16LE           | 32          | 16       |                                                |
| Key 4             | 16LE           | 48          | 16       |                                                |
| Key 5             | 16LE           | 64          | 16       |                                                |
| Key 6             | 16LE           | 80          | 16       |                                                |
| Key 7             | 16LE           | 96          | 16       |                                                |
| Key 8             | 16LE           | 112         | 16       |                                                |
| Key 9             | 16LE           | 128         | 16       |                                                |
| Key 10            | 16LE           | 144         | 16       |                                                |
| Key 11            | 16LE           | 160         | 16       |                                                |
| Key 12            | 16LE           | 176         | 16       |                                                |
| Key 13            | 16LE           | 192         | 16       |                                                |
| Key 14            | 16LE           | 208         | 16       |                                                |
| Key 15            | 16LE           | 224         | 16       |                                                |
| Key 16            | 16LE           | 240         | 16       |                                                |

### Enhanced Privacy

| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 8                |
| First Record offset (octets)  | 0x5AC0           |
| Record Length (octets)        | 0x10 (16)        |
| Number of Records             | 0x08             | 
| All records range             | 0x5AC0 - 0x5B3F  |

Default state: 
```
0xFFFFFFFF FFFFFFFF FFFFFFFF FFFFFFFF
```
*Fields Format:*

| Name              | Type           | Offset bits | Len bits | Notes                                          |
|:------------------|:---------------|------------:|---------:|:-----------------------------------------------|
| Key 1             | 16LE           | 0           | 128      |                                                |
| Key 2             | 16LE           | 128         | 128      |                                                |
| Key 3             | 16LE           | 256         | 128      |                                                |
| Key 4             | 16LE           | 384         | 128      |                                                |
| Key 5             | 16LE           | 512         | 128      |                                                |
| Key 6             | 16LE           | 640         | 128      |                                                |
| Key 7             | 16LE           | 768         | 128      |                                                |
| Key 8             | 16LE           | 896         | 128      |                                                |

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
