## Digit Emergency System

### Configuration

| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 1                |
| First Record offset (octets)  | 0x5B70           |
| Record Length (octets)        | 4                |
| Number of Records             | 1                | 

*Fields Format:*

| Name                        | Type           | Offset bits | Len bits | Notes                                          |
|:----------------------------|:---------------|------------:|---------:|:-----------------------------------------------|
| Radio Disable Decoder       | Bit            | 0           | 1        |  On: 1, Off: 0                         |
| Remote Monitor Decode       | Bit            | 1           | 1        |  On: 1, Off: 0                         |
| Emergency Remote Monitor Decode | Bit        | 2           | 1        |  On: 1, Off: 0                         |
| Fixed                       | Fixed          | 3           | 5        |  0b11111                               |
| Remote Monitor Duration (s) | Byte           | 8           | 8        |  10 <= X <= 120, incr: 10; Default: 10                    |
| Tx Sync Wakeup TOT (ms)     | Byte           | 16          | 8        |  125 <= X*25 <= 375, incr: 25; Default: 150 |
| Tx Wakeup Message Limit     | Byte           | 24          | 8        |  {1, 2, 3, 4}                            |


### Entries
| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 32               |
| First Record offset (octets)  | 0x5B80           |
| Record Length (octets)        | 0x2A             |
| Number of Records             | 32               | 

*Fields Format:*

| Name                        | Type           | Offset bits | Len bits | Notes                                  |
|:----------------------------|:---------------|------------:|---------:|:---------------------------------------|
| System Name                 | UTF16          | 0           | 256      |  Default: (System%d)                   |
| Revert Channel              | Byte           | 256         | 16       |  LittleEndian Default: none - 0x000    |
| Alarm Type                  | BitMask        | 272         | 2        |  See list                              |
| Fixed                       | Fixed          | 274         | 2        |  0b11                                  |
| Alarm Mode                  | BitMask        | 276         | 2        |  See list                              |
| Fixed                       | Fixed          | 278         | 2        |  0b01                                  |
| Impolite Retries            | Byte           | 280         | 8        |  0 <= X <= 15, Default: 15             |
| Polite Retries              | Byte           | 288         | 8        |  0 <= X <= 14, Default: 5, 15 => Infinite |
| Hot Mic Duration (s)        | Byte           | 296         | 8        |  10 <= X <= 120, Incr: 10, Default: 10 |
| Revert Channel              | Uint16LE       | 304         | 16       |  Little Endian, Default: 0 (None)      |
| Fixed                       | Fixed          | 320         | 16       |  0xFFFF                                |

*Alarm Type:*

| Value | Description |
|------:|:------------|
| 00    | Disabled    |
| 01    | Regular (default) |
| 02    | Silent      |
| 03    | Silent w/ Voice |

*Alarm Mode:*

| Value | Description |
|------:|:------------|
| 00    | Emergency Alarm (default) |
| 01    | Emergency Alarm w/call |
| 02    | Emergency Alarm w/voice to follow |