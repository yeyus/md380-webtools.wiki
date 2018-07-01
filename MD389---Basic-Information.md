## Basic Information

| Key                           | Value            |
|-------------------------------|------------------|
| First Record offset (octets)  | 0                | 

*Fields Format:*

| Name                | Type           | Offset bytes| Len bytes | Notes                                          |
|:--------------------|:---------------|------------:|---------:|:-----------------------------------------------|
| Model Name          | String         | 0x0         | 6        | See table                                      |
| unknown             | Byte           | 0x10        | 1        | ```20``` id MD380/390, ```21``` in MD2017      |
| Band 1 index        | binary         | 0x11        | 1        | [Band encoding](https://github.com/yeyus/md380-webtools/wiki/MD380-390-Codeplug-format#band-encoding) |
| Band 2 index        | binary         | 0x12        | 1        | [Band encoding](https://github.com/yeyus/md380-webtools/wiki/MD380-390-Codeplug-format#band-encoding) |
| unknown             | ?              | 0x13        | 1        | ```52``` in MD380/MD390/MD2017, ```33``` in DR780 |
| Band 1              | BCD            | 0x14        | 4        | [Band encoding](https://github.com/yeyus/md380-webtools/wiki/MD380-390-Codeplug-format#band-encoding) |
| Band 2              | BCD            | 0x18        | 4        | [Band encoding](https://github.com/yeyus/md380-webtools/wiki/MD380-390-Codeplug-format#band-encoding) |
| Hardware Version    | String         | 0x34        | 4        | 0x00010000 -> V01.00                           |
| MCU Version         | BCD            | 0x40        | 4        | 0x53 0x01 0x30 0x20 => "S013.020"              |
| Unique Device ID(1) | Byte           | 0x48        | 5        | 0x45004E0005 (LE) => 21479948357               |
| Unique Device ID(2) | String         | 0x4D        | 7        | 0x51353438333835 (LE) => "Q548385"             |
| Last Program Date   | BCD Date       | 0x2101      | 7        | 0x20 0x17 0x10 0x05 0x19 0x50 0x23 => "2017-10-05 19:50:23" |
| CPS Software Ver.   | BCD            | 0x2108      | 4        | 0x00 0x01 0x03 0x06 => "V01.36" |

** Unique Device ID **: Composition rule is reverse(UDID2) + "00" + integer(UDID1)

### Model Name

| Value             | Radio Model   |
|-------------------|---------------|
| MD390             | MD390         |
| 2017              | MD-2017       |
| DR780             | ?             |

### Band encoding

| Value             | Band Limits   | Band Index |
|-------------------|---------------|------------|
| ```FF FF FF FF``` | Band disabled | FF         |
| ```60 13 40 17``` | 136-174Mhz    | 0          |
| ```00 35 00 40``` | 350-400Mhz    | 1          |
| ```00 40 00 48``` | 400-480Mhz    | 2          |
| ```00 45 00 52``` | 450-520Mhz    | 3          |

For MD380/MD390 only **Band 1** is used meanwhile **Band 2** is disabled. Both bands are set for MD2017.