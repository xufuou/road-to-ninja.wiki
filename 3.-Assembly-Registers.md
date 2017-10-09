# Introduction

Processor operations mostly involve processing data. This data can be stored in memory and accessed from thereon. However, reading data from and storing data into memory slows down the processor, as it involves complicated processes of sending the data request across the control bus and into the memory storage unit and getting the data through the same channel.

To speed up the processor operations, the processor includes some **internal memory storage locations**, called **registers**.

The registers store data elements for processing without having to access the memory. A limited number of registers are built into the processor chip.

## Processor Registers

There are **ten** 32-bit and **six** 16-bit processor registers in IA-32 architecture. The registers are grouped into three categories:
* General registers. 
  * Data registers.
  * Pointer registers.
  * Index registers.
* Control registers - the combination of instruction pointer register and flags registers.
* Segment registers.
  * Code Segment.
  * Data Segment.
  * Stack Segment.

# References
[Assembly Registers](https://www.tutorialspoint.com/assembly_programming/assembly_registers.htm)