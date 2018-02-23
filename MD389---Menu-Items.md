## Menu Item

| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 1                |
| First Record offset (octets)  | 0x21F0 (0x2315)  |
| Record Length (octets)        | 0x1              |
| Number of Records             | 1                | 

Default state: 
```
```

*Fields Format:*

| Name                | Type           | Offset bits | Len bits | Notes                                          |
|:--------------------|:---------------|------------:|---------:|:-----------------------------------------------|
| Menu Hang Time      | Byte           | 0           | 8        | time(s) = X, where 1 <= X <= 30, default 10 and Hang => ```0x00``` |
| Contacts - Radio Disable | Binary    | 8           | 1        | 0 => off, 1 => on                              |
| Contacts - Radio Enable | Binary     | 9           | 1        | 0 => off, 1 => on                              |
| Contacts - Remote Monitor | Binary   | 10          | 1        | 0 => off, 1 => on                              |
| Contacts - Radio Check | Binary      | 11          | 1        | 0 => off, 1 => on                              |
| Contacts - Manual Dial | Binary      | 12          | 1        | 0 => off, 1 => on                              |
| Contacts - Edit     | Binary         | 13          | 1        | 0 => off, 1 => on                              |
| Contacts - Call Alert | Binary       | 14          | 1        | 0 => off, 1 => on                              |
| Text Messages       | Binary         | 15          | 1        | 0 => off, 1 => on                              |
| Contacts - Program Key | Binary      | 23          | 1        | 0 => off, 1 => on                              |


