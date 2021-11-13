# Elf Cube I/O Diagnostics Card

This project is part of the Elf Cube. A 1970's retro computer system based on the RCS CDP1802 8 bit microprocessor.

![Diagnostics Card image](images/DiagCard.jpg)

The I/O Diagnostics card latches the state of the data bus and N lines whenever an I/O operation occurs. This is then displayed on a series of LEDs:

| LED | Description |
| --- | --- |
| N1-N7 | Selected I/O Port |
| IN / OUT | Whether the operation was in INP or OUT instruction |
| Q | State of the 'Q' line when the I/O operation occurred |
| WAIT | State of the CPU WAIT line when SW1 is in the ON position |
| D7-D0 | State of the CPU Data Bus when the I/O operation occurred |

## Controls

| Control | Desctiption |
| --- | --- |
| SW1 (Wait) | When ON puts the processor into WAIT state on I/O |
| SW2 (Run) | Resets the WAIT state when SW1 is ON, allowing the CPU to continue running |

## Connectors

| Connector | Description |
| --- | --- |
| JP1 | Connection for an external WAIT switch |
| JP2 | Connection for an external RUN button |
