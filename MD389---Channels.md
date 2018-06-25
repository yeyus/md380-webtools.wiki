## Channels

| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 1000             |
| First Record offset (octets)  | 0x1EF00-0x2E900  |
| Record Length (octets)        | 0x40             |
| Number of Records             | 1000             | 

### Entries

*Fields Format:*

| Name                        | Type           | Offset bits | Len bits | Notes                                  |
|:----------------------------|:---------------|------------:|---------:|:---------------------------------------|
| Mode                        | Bit            | 0           | 2        | See table                              |
| Fixed                       | Bit            | 2           | 1        | `0`                                    |
| Bandwidth                   | Bit            | 3           | 1        | 0: 12.5Khz (default), 1: 25Khz         |
| Auto Scan                   | Bit            | 4           | 1        | 0: Off (default), 1: On                |
| Squelch                     | Bit            | 5           | 1        | 0: Tight (default), 1: Normal          |
| Fixed                       | Bit            | 6           | 1        | `1`                                    |
| Lone Worker                 | Bit            | 7           | 1        | 0: Off (default), 1: On                |
| Allow Talkaround            | Bit            | 8           | 1        | 0: Off (default), 1: On                |
| Rx Only                     | Bit            | 9           | 1        | 0: Off (default), 1: On                |
| Slot 1                      | Bit            | 10          | 1        | 0: Off , 1: On (default)               |
| Slot 2                      | Bit            | 11          | 1        | 0: Off (default), 1: On                |
| Color Code                  | Bit            | 12          | 4        | 0 to 15, default: 0                    |
| Key Index                   | Bit            | 16          | 4        | 0 to 15 (basic), 0 to 7 (enhanced), default: 0 |
| Privacy Type                | Bit            | 20          | 2        | See Table                              |
| Private Call Confirmed      | Bit            | 22          | 1        | 0: Off (default), 1: On                |
| Data Call Confirmed         | Bit            | 23          | 1        | 0: Off (default), 1: On                |
| Rx Ref Frequency            | Bit            | 24          | 2        | See Table                              |
| Fixed                       | Bit            | 26          | 1        | `0`                                    |
| Emergency Alarm Ack         | Bit            | 27          | 1        | 0: Off (default), 1: On                |
| Fixed                       | Bit            | 28          | 2        | `10`                                   |
| Compressed UDP Data Header  | Bit            | 30          | 1        | 1: Off (default), 0: On                |
| Display PTT ID              | Bit            | 31          | 1        | 1: Off (default), 0: On                |


| Signal Hold Time (ms)       | Byte           | 312         | 8        | 2 <= x*25 <= 255, Default: 20, Incr: 1 |
| Priority Sample Time (ms)   | Byte           | 320         | 8        | 3 <= x*250 <= 31, Default: 8, Incr: 1  |
| Fixed                       | Fixed          | 328         | 8        | `FF`                                   |
| Channel Index (x31)         | UInt16LE       | 336+(x*31)  | 16       | Little Endian, Default: 0x0000 (None)  |

| Channel Name                | UTF16Le        | 256         | 256      | Default: 0                             |

*Mode:*

| Value | Description |
|------:|:------------|
| 00    | ?           |
| 01    | Analog      |
| 02    | Digital     |
| 03    | Channel Unset (default) |

*Privacy Type:*

| Value | Description |
|------:|:------------|
| 00    | Disabled (default) |
| 01    | Basic       |
| 02    | Enhanced    |

*Rx Ref Frequency:*

| Value | Description |
|------:|:------------|
| 00    | Low (default) |
| 01    | Medium      |
| 02    | High        |