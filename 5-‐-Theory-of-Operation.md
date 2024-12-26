## 88-2 SERIAL INPUT/OUTPUT BOARD REV 1 OPERATION
The 88-2SIOR1 board is designed around an ACIA (an asynchronous communications interface adaptor). The ACIA (68B50 ICs U4 and U5) contains both the control register and the status register, so that most options are software selectable. The only two options under hardware control are the address select and the baud-rate select. Baud-rate select can also be altered under software control. Each board contains up to two ACIAs or "ports".

### BACKGROUND THEORY
NOTE: See block diagram on page 3.

The ALTAIR 8800 allows for up to 256 addresses reserved for Input/Output devices. The "IN" and "OUT" instructions to the central processing unit (CPU) distinguish I/O addresses from memory addresses, thus enabling the CPU to maintain full memory capability during I/O operations.

"IN" and "OUT" instructions work as follows: Each instruction contains two bytes and requires three machine cycles to execute. During machine cycles 1 and 2 (M1, M2) bytes 1 and 2 of the instruction uare fetched from memory by the CPU. Byte 1 is the instruction code ("IN" = 333, "OUT" = 323), and byte 2 is the device address (0-377).

During machine cycle 3 (M3), data is transferred as follows: During the first clock period'(T1) of M3, the I/O device address (byte 2 of the instruction) is p1aced on the "address" buss. Only 8 bits are used for I/O device addresses so that the address appears on both the lower lines (A0-A7) and the upper lines (A8-A15). The status signals of T2 distinguish device address operations from memory operations. During T2, the status information is latched and sent to the system buss. The status signal for "IN" instruction is "SINP" and the status signal for the "OUT" instruction is "SOUT". Except for the I/O status signal, T3 of M3 appears identical to a memory operation.

Data is strobed into the accumulator with PDBIN for "IN" operations. The accumulator is placed on the data buss and strobed out with /PWR for "OUT" operations. The device and interface are responsible for assuring that data is on the buss when the CPU requires it and that the device receives data during /PWR in an "OUT" operation.

### ADDRESS SELECTION

The 88-2SIOR1 board provides six address lines that enable address selection. These six lines provide 64 possible addresses which are selected in increments of four. The four addresses are the data transfer and control/status channels of Port 0 and Port 1. To illustrate, the first board includes addresses 0-3, the second 4-7, etc. up to addresses 252-255 (0FCH-0FFH). Note that address 255 (0FFH) is the front panel sense switch and should not be used.

The address selection chart on pages 21 and 22 of the Assembly Manual shows the correct switch settings for any desired address. The switches represent address lines A2-A7. Address lines A0 and A1 cause register selection and port selection respectively. These two address lines are software controlled and select registers and ports according to the following chart. This example shows selection for address 0 (00H).

| A0 | A1 | PORT # | OUPUT FUNCTION | INPUT FUNCTION |
| :---: | :---: | :---: | --- | --- | 
| 0  | 0 | 01 | Control Register | Status Register |
| 1  | 0 | 01 | Output Data | Input Data |
| 0  | 1 | 02 | Control Register | Status Register |
| 1  | 1 | 02 | Output Data | Input Data |

If, for example, address 16 (10H) is selected via jumpers, the four addresses for the board are as follows:

| Address | Function |
| --- | --- |
| 16 (10H) | 1st Port, Control/Status |
| 17 (11H) | 1st Port, Data In/Out |
| 18 (12H) | 2nd Port, Control/Status |
| 19 (13H) | 2nd Port, Data In/Out |

If "OUT, 18" or 323 Byte 1  
 022 Byte 2 (octa1 022 = 18 decimal)

were executed, the accumulator would be written into the control register of the second port on the 2SIOR1 board, which is strapped at location 16 (10H).

### SOFTWARE OPTIONS

Each port has an 8-bit software control register that allows port configuration under software control. Each bit is defined below.

| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| In<br />Interrupt | Out<br />Interrupt | Out<br />Interrupt | Transmission<br />Bits | Transmission<br />Bits | Transmission<br />Bits | Clock Divide<br />And Reset | Clock Divide<br />And Reset |

The first two data bits, 0 and 1, control the internal clock divide circuit and the master reset according to the following chart:

| BIT 1 | BIT 0 | FUNCTION |
| :---: | :---: | --- |
| 0 | 0 | &divide; Clock by 1 |
| 0 | 1 | &divide; Clock by 16 |
| 1 | 0 | &divide; Clock by 64 |
| 1 | 1 | Master Reset |

Normal operations output bits 0 and 1 as equal to 1, and reset the ACIA. Next, bits 0 and 1 are output as equal to 1 and 0 respectively, since the normal incoming clock frequency is 16 times the baud rate. (i. e. When any one of the eight baud rates that appear on the silk-screened board is desired, the Divide by 16 mode should be used.)

In order to select any one of the four additional baud rates, use the &divide; 64 mode (data bits 0 and 1 are equal to 0 and 1 respectively). Next, select the associated baud rate from the following chart:

| DESIRED BAUD RATE<br />&divide; 64 | SELECTED BAUD RATE |
| :---: | :---: |
| 27.5 | 110 |
| 37.5 | 150 |
| 75.0 | 300 |
| 600 | 2400 |

Note that the selected baud rate is four times greater than the desired baud rate, since the incoming frequency is 16 times the baud rate and is divided by 64 in the ACIA (64 &divide; 16 or 4).

The next three bits of the control register determine word length, parity, and number of stop bits. Consult your I/O device manual for the configuration required. Then, set the bits accordingly to the following table.

| BIT 4 | BIT 3 | BIT 2 | # of<br />Data Bits | # of<br />Stop Bits | Parity |
| :--: | :--: | :--: | :--: | :--: | :--: |
| 0 | 0 | 0 | 7 | 2 | Even |
| 0 | 0 | 1 | 7 | 2 | Odd |
| 0 | 1 | 0 | 7 | 1 | Even |
| 0 | 1 | 1 | 7 | 1 | Odd |
| 1 | 0 | 0 | 8 | 2 | None |
| 1 | 0 | 1 | 8 | 1 | None |
| 1 | 1 | 0 | 8 | 1 | Even |
| 1 | 1 | 1 | 8 | 1 | Odd |

The last three bits of the register control interrupts and I/0 device
handshake, as shown below:

| BIT 7 | BIT 6 | BIT 5 | Function |
| :---: | :---: | :---: | --- |
| X | 0 | 0 | /RTS = low (RTS high), transmitting interrupt disabled |
| X | 0 | 1 | /RTS = low (RTS high), transmitting interrupt enabled |
| X | 1 | 0 | /RTS = high (RTS low), transmitting interrupt disabled |
| X | 1 | 1 | /RTS = high (RTS low), transmits a break level on the transmit data output, Transmit interrupt disabled |
| 0 | X | X | Receive interrupt disabled |
| 1 | X | X | Receive interrupt enabled |

Ihe following table shows the initialization for a Teletype with 8 data bits, 2 stop bits and no parity. Both receive and transmit interrupts are enabled. This example illustrates the initialization when I/O address = 16 (10H).

| OCTAL CODE | ASM | FUNCTION |
| :---: | --- | --- |
| 076<br/>003<br />323<br />022 | MVI A,03H<br /><br />OUT 10H | Reset Port |
| 076<br/>261<br />323<br />022 | MVI A,0B1H<br /><br />OUT 10H | Set up for 8 data bits,<br />divide by 16 mode,<br />/RTS= low, transmit and<br />receive interrupts enabled. |

### STATUS REGISTER

Information on the status of the port is available by reading the ACIA Status Register. Information stored in this register indicates the status of the Transmit Data Register, the Receive Data Register and error logic, and the peripheral/modem status inputs of the port.

| BIT 7 | BIT 6 | BIT 5 | BIT 4 | BIT 3 | BIT 2 | BIT 1 | BIT 0 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| IRQ | PE | OVRN | FE | /CTS | /DCD | TDRE | RDRF |

Receive Data Register Full (RDRF), Bit 0 - Receive Data Register Full indicates that received data has been transferred to the Receive Data Register. RDRF is cleared after a read of the Receive Data Register or by a master reset. The cleared or empty state indicates that the contents of the Receive Data Register are not current. /Data Carrier Detect being high also causes RDRF to indicate empty.

Transmit Data Register Empty (TDRE), Bit 1 - The Transmit Data Register Empty bit being set high indicates that the Transmit Data Register contents have been transferred and that new data may be entered. The low state indicates that the register is full and that transmission of a new character has not begun since the last write data command.

/Data Carrier Detect (/DCD), Bit 2, - The /Data Carrier Detect bit will be high when the /DCD/input from a modem has gone high to indicate that a carrier is not present. This bit going high causes an Interrupt Request to be generated when the Receive Interrupt Enable is set. It remains high after the /DCD input is returned low until cleared by first reading the Status Register and then the Data Register or until a master reset occurs. If the /DCD input remains high after read status and read data or master reset have occurred, the /DCD status bit remains high and will follow the /DCD input.

/Clear-to-Send (/CTS), Bit 3 - The /Clear-to-Send bit indicates the state of the /Clear-to-Send input from a modem. A low /CTS indicates that there is a /Clear-to-Send from the modem. In the high state, the Transmit Data Register Empty bit is inhibited and the C/lear-to-Send status bit will be high. Master reset does not affect the /Clear-to-Send Status bit.

Framing Error (FE), Bit 4 - Framing error indicates that the received character is improperly framed by a start and a stop bit and is detected by the absence of the 1st stop bit. This error indicates a synchronization error, faulty transmission or a break condition. The framing error flag is set or reset during the receive data transfer time. Therefore, this error indicator is present throughout the time that the associated character is available.

Receiver Overrun (OVRN), Bit 5 - Overrun is an error flag that indicates that one or more characters in the data stream were lost. That is, a character or a number of characters were received but not read from the Receive Data Register (RDR) prior to subsequent characters being received. The overrun condition begins at the midpoint of the last bit of the second character received in succession without a read of the RDR having occurred. The Overrun does not occur in the Status Register until the valid character prior to Overrun has been read. The RDRF bit remains set until the Overrun is reset. Character synchronization is maintained during the Overrun condition. The Overrun indication is reset after the reading of data from the Receive Data Register. Overrun is also reset by the Master Reset.

Parity Error (PE), Bit 6 - The parity error flag indicates that the number of highs (ones) in the character does not agree with the preselected odd or even parity. Odd parity is defined to be when the total number of ones is odd. The parity error indication will be present as long as the data character is in the RDR. If no parity is selected, then both the transmitter parity generator output and the receiver parity check results are inhibited.

Interrupt Request (IRQ), Bit 7 - The IRQ bit indicates the state of the /IRQ output. Any interrupt condition with its applicable enable will  be indicated in this status bit. Anytime the /IRQ output is low, the IRQ bit will be high to indicate the interrupt or service request status.

* The material included under the heading "Status Register" is Copyright 1975 by Motorola, Inc., Semi-conductor products Division.

SPECIAL NOTE: MITS software assumes that the 2-SIO board is addressed at location 16 (10H) when used to interface the loading device (tape reader, etc.) A new bootstrap loader labeled "2SIO (for versions 3.2 and later only)" is located in the back of the software manuals. Octal address 005 of the 2SIO boot will initialize the 2SI0 port for your particular device. The octal codes 021 or 025 correspond to the address 005. Both of these codes set the clock divide to Divice by 16. Interrupts should not be enabled.

Note that if the 2-SIO boot loader is used, first start the program (push STOP/RUN switch to RUN), then start the reader.

### ELECTRONIC THEORY

Address Decoder

Address lines A2-A7 and the selected address at SW7 A2-A7 are fed to U10 and U11. If the incoming address matches the selected address, U11 P6 (BDSEL) goes high. BDSEL is then inverted by U15 and fed to /CS2 of U4 and U5.

Input/Output Data Bus and ACIA Enable

If an "IN" instruction is executed by the CPU, SINP * BDSEL sets U15 P8 (/DIEN) low which enables the DI0-DI7 buffers and disables the DO0-DO7 buffers U12 and U13. 

If an "OUT" instruction is executed by the CPU, SOUTP * BDSEL sets U15 P3 (/DOEN) low which disables the DI0-DI7 buffers and enables the DO0-DO7 buffers U12 and U13.

SOUTP is inverted by U13 and fed to R/W of U4 and U5.
