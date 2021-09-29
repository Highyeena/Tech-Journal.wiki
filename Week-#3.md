### Memory Management

**Partitioning** = sectioning out memory to allow for multitasking and multi-programming (handled by the OS)
* **Fixed Partitioning** = physical memory is partitioned for processes to be assigned to (can be equal or variable sizes) (causes internal fragmentation)
  *  Internal Fragmentation = when the process is smaller than the memory requested
* **Variable Partitioning** = allows partition sizes to be changed after creation (fixes the problem of internal fragmentation)
* **Virtual Memory** = gives the impression that it has an address space despite being fragmented in RAM. Helps efficiently use ram (handled by OS and CPU)
* **Paging** = dividing physical memory into equal sized page frames. Large programs are only partially loaded into memory. If a program tries to access an unloaded part of the program, the OS finds the data in storage, uses an empty page frame and loads the data then lets the program resume.
