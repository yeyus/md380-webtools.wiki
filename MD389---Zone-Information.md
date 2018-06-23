## Zone Information

| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 250              |
| First Record offset (octets)  | 0x14AE0-0x18960  |
| Record Length (octets)        | 0x40             |
| Number of Records             | 250              | 

### Entries

*Fields Format:*

| Name                        | Type           | Offset bits | Len bits | Notes                                  |
|:----------------------------|:---------------|------------:|---------:|:---------------------------------------|
| Zone Name                   | UTF16Le        | 0           | 256      |  Default: 0                            |
| Channel Index (x16)         | UInt16LE       | 256+(x*16)  | 16       |  Little Endian, Default: 0x0000 (None) |
