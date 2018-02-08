## Basic Information
TODO

## General Setting
TODO

## Menu Item
TODO

## Button Definitions
TODO

### One Touch Access
| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 6                |
| First Record offset (octets)  | 0x2330           |
| Record Length (octets)        | 0x4              |
| Number of Records             | 6                | 
| All records range             | 0x233A - ?       |
| Default zero value            | ?                |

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
| Call Type         | Binary         | 6           | 2        | mode=analog => DTMF from 1 to 4 encoded as (0-3). 
mode=digital => 00=call, 01=text message. mode=none => 0x00 |
| Message/Encode    | Binary         | 8           | 8        | when mode=digital => TextPreset Index 0x00-0xFF. when mode=analog => DTMF Encode Index 0x00-0xFF |
| Call              | Binary         | 16          | 8        | When in mode=digital => Contact Index 0x00-0xFF, when mode=analog => defaults to 0x01 and field is *disabled* |
| Outro             | Fixed          | 24          | 8        | 0x00                                           |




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
