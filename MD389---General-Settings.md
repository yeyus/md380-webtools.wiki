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
| Screen line 1       | UCS2     | 0           | 160      | 10 characters                                  |
| Screen line 2       | UCS2     | 160         | 160      | 10 characters                                  |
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
| Private Call Hang Time | Binary | 592        | 8        | hang time(ms) = X*100, where 0 <= X <= 70 increment by 5 |
| Vox Sensitivity       | Binary   | 600       | 8        | vox = X, where 1 <= X <= 10                    |
| Receiver Low Battery Interval | Binary | 624 | 8        | interval(s) = X * 5, where 0 <= X <= 127       |
| Call Alert Tone     | Binary   | 632         | 8        | 0 => continue, duration(s) = X * 5, where 0 <= X <= 240 |
| Lone Worker Response Time | Binary | 640     | 8        | time(min) = X, where 0 <= X <= 255             |
| Lone Worker Reminder Time | Binary | 648     | 8        | time(s) = X, where 0 <= X <= 255               |
| Scan Digital Hang Time | Binary | 664        | 8        | time(ms) = X * 100, where 5 <= X <= 100 , default 10 |
| Scan Analog Hang Time | Binary | 672         | 8        | time(ms) = X * 100, where 5 <= X <= 100 , default 10 |
| Back Light Time (s) | Byte     | 680         | 8        | 0 => Always, 1 => 5, 2 => 10, 3 => 15              |
| Keypad Lock Time    | Binary   | 688         | 8        | 1=5s, 2=10s, 3=15s, 0xFF=manual                |
| Operation mode      | Binary   | 696         | 8        | 0 = MR, 0xFF = Channel                         |
| Power On Password   | Reverse BCD | 704      | 32       | 8 digits                                       |
| Radio Programming Password | Reverse BCD | 736 | 32     | 8 digits                                       |
| PC Programming Password | ASCII | 768        | 64       | Converted to lower case; if not set, set all to 0xFF |
| Radio Name          | UCS2     | 896         | 256      | Max length. 16 char                            |

Information obtained from [IZ2UUF's website](http://www.iz2uuf.net/wp/index.php/2016/06/04/tytera-dm380-codeplug-binary-format/).
