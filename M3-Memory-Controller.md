###Goals:
* Interleave memory chips in order to improve throughput.
* Manage memory space so that non-contiguous memory access is permitted.

###Explanation:
Since we are planning to use 8 M3 chips, interleaving these devices will permit 8 different 2-byte accesses to be carried out at the same time. This will improve throughput. We should probably simulate a system without interleaving in order to demonstrate the efficacy of interleaving. In order to achieve non-contiguous memory access, we will break each packet into 128-byte segments in order to store into 1 row of memory. We have proposed using an M1 memory device in order to store a lookup of segment locations that can be used to reassemble a packet larger than 128 bytes.

###Illustration 
put a picture here. 