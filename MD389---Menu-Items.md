## Menu Item

| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 1                |
| First Record offset (octets)  | 0x21F0           |
| Record Length (octets)        | 5                |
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
| Utilities - Tone or Alert | Binary   | 16          | 1        | 0 => off, 1 => on                              |
| Utilities - Talkaround | Binary      | 17          | 1        | 0 => off, 1 => on                              |
| Call Log - Outgoing Radio | Binary   | 18          | 1        | 0 => off, 1 => on                              |
| Call Log - Answered | Binary         | 19          | 1        | 0 => off, 1 => on                              |
| Call Log - Missed   | Binary         | 20          | 1        | 0 => off, 1 => on                              |
| Scan - Edit List    | Binary         | 21          | 1        | 0 => off, 1 => on                              |
| Scan - Scan         | Binary         | 22          | 1        | 0 => off, 1 => on                              |
| Contacts - Program Key | Binary      | 23          | 1        | 0 => off, 1 => on                              |
| Utilities - Vox     | Binary         | 24          | 1        | 0 => off, 1 => on                              |
| Unknown             | Binary         | 25          | 1        | Fixed to ```0```                               |
| Utilities - Squelch | Binary         | 26          | 1        | 0 => off, 1 => on                              |
| Utilities - LED Indicator | Binary   | 27          | 1        | 0 => off, 1 => on                              |
| Utilities - Keyboard Lock | Binary   | 28          | 1        | 0 => off, 1 => on                              |
| Utilities - Intro Screen | Binary    | 29          | 1        | 0 => off, 1 => on                              |
| Utilities - Backlight | Binary       | 30          | 1        | 0 => off, 1 => on                              |
| Utilities - Power   | Binary         | 31          | 1        | 0 => off, 1 => on                              |
| Unknown             | Binary         | 32          | 1        | Fixed to ```1```                               |
| Unknown             | Binary         | 33          | 1        | Fixed to ```1```                               |
| Unknown             | Binary         | 34          | 1        | Fixed to ```1```                               |
| Unknown             | Binary         | 35          | 1        | Fixed to ```1```                               |
| Utilities - GPS     | Binary         | 36          | 1        | 0 => off, 1 => on                              |
| Utilities - Program Radio | Binary   | 37          | 1        | 0 => off, 1 => on                              |
| Utilities - Display Mode | Binary    | 38          | 1        | 0 => off, 1 => on                              |
| Utilities - Password and Lock | Binary | 39        | 1        | 0 => off, 1 => on                              |


