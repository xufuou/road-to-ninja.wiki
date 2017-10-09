# The stack

Basically, the stack is an area of dwords (32-bit data areas) in memory at run-time which your application can use to store data temporarily. It has certain features and real advantages over other types of memory storage (data sections and run-time memory areas).

## Advantages

* The processor writes to and reads from the stack very rapidly since it is optimised to do so.
* The simple instructions **PUSH** and **POP** can be used to write to and read from the stack, and these instructions are very compact being only one byte each when using registers or five bytes when using memory labels or pointers to memory addresses.
* Under Windows, the stack is enlarged dynamically at run-time in 4K chunks. This avoids memory wastage.

## Use cases

* [Preserve register values in functions](#preserve-register-values-in-functions).
* [Preserve data in memory](#preserve-data-in-memory).
* Move data around without using registers.
* Reverse data order.
* Call other functions and return back afterward.
* Pass parameters to functions.

## Assembly - Registers

Processor operations mostly involve processing data. This data can be stored in memory and accessed from thereon. However, reading data from and storing data into memory slows down the processor, as it involves complicated processes of sending the data request across the control bus and into the memory storage unit and getting the data through the same channel.

To speed up the processor operations, the processor includes some **internal memory storage locations**, called **registers**.

The registers store data elements for processing without having to access the memory. A limited number of registers are built into the processor chip.

#### Processor Registers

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


### [Preserve register values in functions](#preserve-register-values-in-functions)
### [Preserving data in memory](#preserve-data-in-memory)


# References

[Understand the stack](http://www.godevtool.com/GoasmHelp/usstack1.htm#presr)

[Understanding the stack](https://www.cs.umd.edu/class/sum2003/cmsc311/Notes/Mips/stack.html)

[Assembly Registers](https://www.tutorialspoint.com/assembly_programming/assembly_registers.htm)