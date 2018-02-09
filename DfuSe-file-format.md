RDT files use the DfuSe file format by STM to store codeplugs.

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
