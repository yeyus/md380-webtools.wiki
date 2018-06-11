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
| First Record offset (octets)  | 0x2202           |
| Record Length (octets)        | 0x1              |
| Number of Records             | 4                | 

*Fields Format:*

| Name                        | Type           | Offset bits | Len bits | Notes                                          |
|:----------------------------|:---------------|------------:|---------:|:-----------------------------------------------|
| Remote Monitor Duration (s) | Byte           | 0 (0x5C96)  | 8        |  10 <= X <= 120, incr: 10                    |
| Tx Sync Wakeup TOT (ms)     | Byte           | 8           | 8        |  * See values table                            |
| Side Button 2 (Short Press) | Byte           | 16          | 8        |  * See values table                            |
| Side Button 2 (Long  Press) | Byte           | 24          | 8        |  * See values table                            |