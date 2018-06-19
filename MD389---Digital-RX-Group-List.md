## Digital RX Group List

| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 250              |
| First Record offset (octets)  | 0xED20-0x14AE0   |
| Record Length (octets)        | 0x60             |
| Number of Records             | 250              | 

### Entries

*Fields Format:*

| Name                        | Type           | Offset bits | Len bits | Notes                                  |
|:----------------------------|:---------------|------------:|---------:|:---------------------------------------|
| Rx Group Name               | UTF16Le        | 0           | 256      |  Default: 0                            |
| Contact Index (x32)         | UInt16LE       | 256+(x*32)  | 16       |  Little Endian, Default: 0x0000 (None) |
