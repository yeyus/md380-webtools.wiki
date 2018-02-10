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