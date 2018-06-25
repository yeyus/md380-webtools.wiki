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
| Fixed                       | Bit            | 2           | 1        | `0b0`                                    |
| Bandwidth                   | Bit            | 3           | 1        | 0: 12.5Khz (default), 1: 25Khz         |
| Auto Scan                   | Bit            | 4           | 1        | 0: Off (default), 1: On                |
| Squelch                     | Bit            | 5           | 1        | 0: Tight (default), 1: Normal          |
| Fixed                       | Bit            | 6           | 1        | `0b1`                                    |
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
| Fixed                       | Bit            | 26          | 1        | `0b0`                                    |
| Emergency Alarm Ack         | Bit            | 27          | 1        | 0: Off (default), 1: On                |
| Fixed                       | Bit            | 28          | 2        | `0b10`                                   |
| Compressed UDP Data Header  | Bit            | 30          | 1        | 1: Off (default), 0: On                |
| Display PTT ID              | Bit            | 31          | 1        | 1: Off (default), 0: On                |
| Tx Ref Frequency            | Bit            | 32          | 2        | See Table                              |
| Reverse Burst/Turn Off Code | Bit            | 34          | 1        | 0: Off (default), 1: On                |
| QT Reverse                  | Bit            | 35          | 1        | 0: Off (default), 1: On                |
| Vox                         | Bit            | 36          | 1        | 0: Off (default), 1: On                |
| Power Setting               | Bit            | 37          | 1        | 0: Low (default), 1: High              |
| Admin Criteria              | Bit            | 38          | 2        | See Table                              |
| Fixed                       | Bit            | 40          | 8        | `0xC3`                                 |
| Contact Index               | UInt16LE       | 48          | 16       | Default: `0x0000`                      |
| TOT (s)                     | Byte           | 64          | 8        | 1 <= x*15 <= 37, Default: 0x0C, Incr: 1, when unset 0x00 |
| TOT Rekey Delay (s)         | Byte           | 72          | 8        | 0 <= x <= 255, Default: 0, Incr: 1     |
| Emergency System Index      | Byte           | 80          | 8        | Default: 0                             |
| Scan List Index             | Byte           | 88          | 8        | Default: 0                             |
| Rx Group List Index         | Byte           | 96          | 8        | Default: 0                             |
| Fixed                       | Byte           | 104         | 8        | `0x00` when unset, `0x01` when set     |
| Analog Decode               | BitSet         | 112         | 8        | 0-7 can be set independently           |
| Fixed                       | Byte           | 120         | 8        | `0xFF`                                 |
| Rx Frequency                | BCD LE         | 128         | 32       | `XXX.YYYYY`, Default: `0xFFFFFFFF`     |
| Tx Frequency                | BCD LE         | 160         | 32       | `XXX.YYYYY`, Default: `0xFFFFFFFF`     |
| CTCSS/DCS Decoding          | Tone BCD       | 192         | 16       | See Table                              |
| CTCSS/DCS Encoding          | Tone BCD       | 208         | 16       | See Table                              |
| Rx Signaling System         | Byte           | 224         | 8        | See Table                              |
| Tx Signaling System         | Byte           | 232         | 8        | See Table                              |
| Fixed                       | Byte           | 240         | 16       | `0xFFFF`                               |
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

*Tx/Rx Ref Frequency:*

| Value | Description |
|------:|:------------|
| 00    | Low (default) |
| 01    | Medium      |
| 02    | High        |

*Admin Criteria:*

| Value | Description |
|------:|:------------|
| 00    | Always (default) |
| 01    | Channel Free|
| 02    | Color Code  |

*CTCSS/DCS Encoding:*

| Value | Description |
|------:|:------------|
| `0xFFFF`| Unset (default) |
| `0x{0..7}YYY` | CTCSS `YYY.Y` (Hz) |
| `0x8ZZZ` | DCS D`ZZZ`N |
| `0xCZZZ` | DCS D`ZZZ`I |

*Rx/Tx Signaling System:*

| Value | Description |
|------:|:------------|
| 00    | None (default) |
| 1-4   | DTMF System Index |