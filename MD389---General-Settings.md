## General Setting

| Key                           | Value            |
|-------------------------------|------------------|
| Maximum number of lines       | 1                |
| First Record offset (octets)  | 0x2140           |
| Record length                 | 0x90 (144)       |
| Number of records             | 0x1              |
| All records range             | 0x2140-0x21D0    |

*Fields Format:*

| Name                | Type     | Offset bits | Len bits | Notes                                          |
|:--------------------|:---------|------------:|---------:|:-----------------------------------------------|
| Screen line 1       | Unicode  | 0           | 160      | 10 characters                                  |
| Screen line 2       | Unicode  | 160         | 160      | 10 characters                                  |
| Monitor Type        | Binary   | 515         | 1        | 0 => silent, 1 => open squelch                 |
| Disable All LEDS    | Binary   | 517         | 1        | 0 => off, 1 => on                              |
| Talk Permit Tone    | Binary   | 520         | 2        | 0 => none, 1 => digital, 2 => analog, 3 => booth |
| Password And Lock Enable | Binary | 522      | 1        | 1 => off, 0 => on                              |
| CH Free Indication Tone | Binary | 523       | 1        | 1 => off, 0 => on                              |
| Disable All Tone    | Binary   | 525         | 1        | 1 => off, 0 => on                              |
| Save Mode Receive   | Binary   | 526         | 1        | 0 => off, 1 => on                              |
| Save Preamble       | Binary   | 527         | 1        | 0 => off, 1 => on                              |
| Intro Screen        | Binary   | 531         | 1        | 0 => char string, 1 => picture                 |
| Radio ID            | Binary   | 544         | 24       | 0 to 16776415                                  |
| TX Preamble         | Binary   | 576         | 8        | preamble(ms) = X*60, where 0 <= X <= 144       |
| Group Call Hang Time | Binary   | 584        | 8        | hang time(ms) = X*100, where 0 <= X <= 70 increment by 5 |
TODO