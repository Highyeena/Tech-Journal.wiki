## Storage Methods

* **Contiguous Allocation** = determines a file's maximum size and cannot go above its limit; simple
* Linked-List Allocation = creates a header that points to the first block of data in a list. Can grow incrementally by blocks. unreliable as sequential and random accesses suffer + a missing header causes the loss of the entire file
* **Segment-Based Allocation** = uses a table to allocate regions of contiguous blocks. A file header points to the begin and end blocks
* **Indexed Allocation** = User declares a max file size and the file system allocates the data into an array with pointers for every file block. Needs additional mechanisms to make sure data is grouped together to increase performance.
* **Multilevel Indexed Allocation** = allocation for linux; 12 pointers point to data blocks, while the last 3 pointers point to other pointers and goes from single to triple indirect blocks. triple indirect points to 1024 double indirects that point to 1024 single indirects that point to 1024 pointers for data blocks.

