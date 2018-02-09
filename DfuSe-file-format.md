RDT files use the DfuSe file format by STM to store codeplugs. The information in this wiki page is extended by the [DfuSe File Format. Specification (UM0391)](http://rc.fdr.hu/UM0391.pdf) document published by STMicro.

```
+---------------------+
| DFU prefix          |
+---------------------+
|                     |
| DFU images          |
|                     |
+---------------------+
| DFU suffix          |
+---------------------+
```

## Prefix

The DFU prefix placed as a header file is the first part read by the software application, used
to retrieve the file context, and enable valid DFU files to be recognized. The Prefix buffer is
represented in Big Endian order

```
  0   1   2   3   4   5    6   7   8   9   10
+---+---+---+---+---+----+---+---+---+---+----+
| D | f | u | S | e | 01 | DFUImageSize  | 01 |
+---+---+---+---+---+----+---+---+---+---+----+
     bVersion---------^                    |
                             bTargets -----+
```
* **DFUImageSize:**  four-byte coded, presents the total DFU file length in bytes.

RDT in CPS V1.36 for MD390
DFUImageSize = 0x25010400 => 0x00040125 (262437) bytes

* **bVersion:** RDT files use version 1.
* **bTargets:** Number of images stored in the file. RDT files only contain 1 target.

## Suffix

The DFU Suffix, as specified in the DFU specification, allows the host software to detect and
prevent attempts to download incompatible firmware. The Suffix buffer is represented in
Little Endian order

| Offset | Field Name             | Default | Notes                                          |
|--------|------------------------|---------|------------------------------------------------|
| 0      | bcdDeviceLo            | 0x00    | firmware version contained in the file, or 0xFFFF if ignored|
| 1      | bcdDeviceHi            | 0x02    | firmware version contained in the file, or 0xFFFF if ignored|
| 2      | idProductLo            | 0x11    | idProduct field give the Product ID  of the device that the file is intended for, or 0xFFFF if the field is ignored.|
| 3      | idProductHi            | 0xDF    | idProduct field give the Product ID  of the device that the file is intended for, or 0xFFFF if the field is ignored.|
| 4      | idVendorLo             | 0x83    | idVendor field give the Vendor ID  of the device that the file is intended for, or 0xFFFF if the field is ignored.|
| 5      | idVendorHi             | 0x04    | idVendor field give the Vendor ID  of the device that the file is intended for, or 0xFFFF if the field is ignored.|
| 6      | bcdDFULo               | 0x1A    | fixed to 0x011A, gives the DFU specification number. This value differs from that specified in standard DFU rev1.1 |
| 7      | bcdDFUHi               | 0x01    | fixed to 0x011A, gives the DFU specification number. This value differs from that specified in standard DFU rev1.1 |
| 8,9,10 | ucDfuSignature (UFD)   | U,F,D   | fixed string of three unsigned characters (44h, 46h, 55h). In the file they appear in reverse order, allowing valid DFU files to be recognized |
| 11     | bLength                | 0x10    | Length of the DFU suffix. Fixed to 0x10 (16) |
| 12,13,14,15 | dwCRC             | ```12 71 65 8E``` | As per the specification this should take the whole file except the CRC and calculate the CRC but it's not implemented and looks to be fixed for MD380/M390/MD2017 |

## DFU Images

MD390 CPS files only contain a single DFU Image. Each image is composed by a Target prefix and 1 or more **Image elements**.

### Target Prefix

| Offset  | Field Name               | Size | Default    | Notes |
|---------|--------------------------|------|------------|-------|
| 0..5    | szSignature              | 6    | "Target"   | 6-byte coded, fixed to “Target”. |
| 6       | bAlternateSetting        | 1    | 0x01       | gives the device alternate setting for which the associated image can be used. |
| 7..10   | bTargetNamed             | 4    | 0x01000000 | boolean value which indicates if the target is named or not. |
| 11..265 | szTargetName             | 255  | "SPI Flash: M25P16\0\0..." | Target name |
| 266..269| dwTargetSize             | 4    | 0x00040008 | whole length of the associated image excluding the Target prefix. |
| 270..273| dwNbElements             | 4    | 0x00000001 |  number of elements in the associated image. |

### Image Element

| Offset  | Field Name               | Size | Default    | Notes |
|---------|--------------------------|------|------------|-------|
| 0..3    | dwElementAddress         | 4    | 0x00000000 | field gives the 4-byte starting address of the data |
| 4..7    | dwElementSize            | 4    | 0x00040000 | size of the contained data |
| 8..(dwElementSize+8) | data        | dwElementSize |   | data  |

## MD390 Codeplug

After removal of all encapsulation specified by DfuSe standard the codeplug starting address is ```0x000125``` and end address is ```0x40224``` for a total of 0x400FF bytes.

*I still don't know where those extra 0xFF bytes come from.*