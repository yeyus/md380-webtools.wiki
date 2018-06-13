## Digital Contact

### Entries
| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 1000             |
| First Record offset (octets)  | 0x6080           |
| Record Length (octets)        | 0x24             |
| Number of Records             | 1000             | 

*Fields Format:*

| Name                        | Type           | Offset bits | Len bits | Notes                                  |
|:----------------------------|:---------------|------------:|---------:|:---------------------------------------|
| Contact ID                  | Uint24LE       | 0           | 24       |  Little Endian, Default: 0xFFFFFF (None)      |
| Call Type                   | BitMask        | 24          | 2        |  See list                              |
| Fixed                       | Fixed          | 26          | 3        |  0b000                                 |
| Call Receive Tone           | Bit            | 29          | 1        |  0: Off 1: On                          |
| Fixed                       | Fixed          | 30          | 2        |  0b11                                  |
| Contact Name                | UTF16Le        | 32          | 256      |  Default: 0                            |

*Call Type:*

| Value | Description   |
|------:|:--------------|
| 00    | When not set    |
| 01    | Group Call (default) |
| 02    | Private Call  |
| 03    | All Call (when set Contact ID => 0xFFFFFF |