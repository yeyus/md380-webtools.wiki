## Scan List

| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 250              |
| First Record offset (octets)  | 0x18960-0x1EEF0  |
| Record Length (octets)        | 0x68             |
| Number of Records             | 250              | 

### Entries

*Fields Format:*

| Name                        | Type           | Offset bits | Len bits | Notes                                  |
|:----------------------------|:---------------|------------:|---------:|:---------------------------------------|
| Scan List Name              | UTF16Le        | 0           | 256      | Default: 0                             |
| Priority Channel 1          | UInt16Le       | 256         | 16       | See table                              |
| Priority Channel 2          | UInt16Le       | 272         | 16       | See table                              |
| Tx Designated Channel       | UInt16Le       | 288         | 16       | See table                              |
| Fixed                       | Fixed          | 304         | 8        |  `F1`                                  |
| Signal Hold Time (ms)       | Byte           | 312         | 8        | 2 <= x*25 <= 255, Default: 20, Incr: 1 |
| Priority Sample Time (ms)   | Byte           | 320         | 8        | 3 <= x*250 <= 31, Default: 8, Incr: 1  |
| Fixed                       | Fixed          | 328         | 8        |  `FF`                                  |
| Channel Index (x31)         | UInt16LE       | 336+(x*31)  | 16       |  Little Endian, Default: 0x0000 (None) |

*Priority Channels:*

| Value | Description |
|------:|:------------|
| 00 00 | Selected Channel (default) |
| xx xx | Channel ID  |
| FF FF | None        |

*Tx Designated Channels:*

| Value | Description |
|------:|:------------|
| 00 00 | Selected Channel |
| xx xx | Channel ID  |
| FF FF | Last Active Channel (default) |