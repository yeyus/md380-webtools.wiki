## Text Message

| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 50               |
| First Record offset (octets)  | 0x2280           |
| Record Length (octets)        | 0x120 (288)      |
| Number of Records             | 0x32             | 
| All records range             | 0x2280 - 0x5AC0  |

Default state: 
```
0x0000...
```
*Fields Format:*

| Name              | Type           | Offset bits | Len bits | Notes                                          |
|:------------------|:---------------|------------:|---------:|:-----------------------------------------------|
| Text              | Unicode        | 0           | 2304     | 144 characters                                 |