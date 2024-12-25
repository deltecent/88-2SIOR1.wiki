### I/O PORT ADDRESS SELECTION

The base I/O port address is configured using SW7. The four hexadecimal addresses noted in the chart below represent the status/control and data channels of Ports 0 and 1. Even-numbered addresses indicate status/control channels and odd-numbered addresses indicate data channels. The first two addresses are Port 0 and the second two are Port 1, so that for addresses 00H-03H, 00H is the status/control channel of Port 0; 01H is the data channel of Port 0; 02H is the status/control channel of Port 1; and 03H is the data channel of Port 1.

#### SW7 I/O ADDRESS SELECTION CHART

| Address<br />Hexadecimal | A2 | A3 | A4 | A5 | A6 | A7 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 00-03 | OFF | OFF | OFF | OFF | OFF | OFF |
| 04-07 | ON | OFF | OFF | OFF | OFF | OFF |
| 08-0B | OFF | ON | OFF | OFF | OFF | OFF |
| 0C-0F | ON | ON | OFF | OFF | OFF | OFF |
| 10-13 | OFF | OFF | ON | OFF | OFF | OFF |
| 14-17 | ON | OFF | ON | OFF | OFF | OFF |
| 18-1B | OFF | ON | ON | OFF | OFF | OFF |
| 1C-1F | ON | ON | ON | OFF | OFF | OFF |
| 20-23 | OFF | OFF | OFF | ON | OFF | OFF |
| 24-27 | ON | OFF | OFF | ON | OFF | OFF |
| 28-2B | OFF | ON | OFF | ON | OFF | OFF |
| 2C-2F | ON | ON | OFF | ON | OFF | OFF |
| 30-33 | OFF | OFF | ON | ON | OFF | OFF |
| 34-37 | ON | OFF | ON | ON | OFF | OFF |
| 38-3B | OFF | ON | ON | ON | OFF | OFF |
| 3C-3F | ON | ON | ON | ON | OFF | OFF |
| 40-43 | OFF | OFF | OFF | OFF | ON | OFF |
| 44-47 | ON | OFF | OFF | OFF | ON | OFF |
| 48-4B | OFF | ON | OFF | OFF | ON | OFF |
| 4C-4F | ON | ON | OFF | OFF | ON | OFF |
| 50-53 | OFF | OFF | ON | OFF | ON | OFF |
| 54-57 | ON | OFF | ON | OFF | ON | OFF |
| 58-5B | OFF | ON | ON | OFF | ON | OFF |
| 5C-5F | ON | ON | ON | OFF | ON | OFF |
| 60-63 | OFF | OFF | OFF | ON | ON | OFF |
| 64-67 | ON | OFF | OFF | ON | ON | OFF |
| 68-6B | OFF | ON | OFF | ON | ON | OFF |
| 6C-6F | ON | ON | OFF | ON | ON | OFF |
| 70-73 | OFF | OFF | ON | ON | ON | OFF |
| 74-77 | ON | OFF | ON | ON | ON | OFF |
| 78-7B | OFF | ON | ON | ON | ON | OFF |
| 7C-7F | ON | ON | ON | ON | ON | OFF |
| 80-83 | OFF | OFF | OFF | OFF | OFF | ON |
| 84-87 | ON | OFF | OFF | OFF | OFF | ON |
| 88-8B | OFF | ON | OFF | OFF | OFF | ON |
| 8C-8F | ON | ON | OFF | OFF | OFF | ON |
| 90-93 | OFF | OFF | ON | OFF | OFF | ON |
| 94-97 | ON | OFF | ON | OFF | OFF | ON |
| 98-9B | OFF | ON | ON | OFF | OFF | ON |
| 9C-9F | ON | ON | ON | OFF | OFF | ON |
| A0-A3 | OFF | OFF | OFF | ON | OFF | ON |
| A4-A7 | ON | OFF | OFF | ON | OFF | ON |
| A8-AB | OFF | ON | OFF | ON | OFF | ON |
| AC-AF | ON | ON | OFF | ON | OFF | ON |
| B0-B3 | OFF | OFF | OFF | ON | OFF | ON |
| B4-B7 | ON | OFF | ON | ON | OFF | ON |
| B8-BB | OFF | ON | ON | ON | OFF | ON |
| BC-BF | ON | ON | ON | ON | OFF | ON |
| C0-C3 | OFF | OFF | OFF | OFF | ON | ON |
| C4-C7 | ON | OFF | OFF | OFF | ON | ON |
| C8-CB | OFF | ON | OFF | OFF | ON | ON |
| CC-CF | ON | ON | OFF | OFF | ON | ON |
| D0-D3 | OFF | OFF | ON | OFF | ON | ON |
| D4-D7 | ON | OFF | ON | OFF | ON | ON |
| D8-DB | OFF | ON | ON | OFF | ON | ON |
| DC-DF | ON | ON | ON | OFF | ON | ON |
| E0-E3 | OFF | OFF | OFF | ON | ON | ON |
| E4-E7 | ON | OFF | OFF | ON | ON | ON |
| E8-EB | OFF | ON | OFF | ON | ON | ON |
| EC-EF | ON | ON | OFF | ON | ON | ON |
| F0-F3 | OFF | OFF | ON | ON | ON | ON |
| F4-F7 | ON | OFF | ON | ON | ON | ON |
| F8-FB | OFF | ON | ON | ON | ON | ON |
| FC-FF | ON | ON | ON | ON | ON | ON |

NOTE: The front panel uses 0FFH for the sense switches.