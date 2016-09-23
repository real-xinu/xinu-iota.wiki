Management applications supports the following commands:
* **inc file**: Include the specified text file. The idea is to allow a set of commands to be placed in a file, X, and then used from multiple command files. For example, a setup script can be prepared in advance and include in multiple simulation scripts. 

* **cleanup**: Remove any existing allocation of backends by stopping the operations of existing allocation of backends including the nodes that are not in the current active network topology.

* **download  n|t|b  NNN file**: Allocate NNN backends as wireless nodes, testbed server, or border router and perform the cs-console 'download' function for each, using the specified file.  The value of NNN must be greater than zero, and the total number of allocated nodes plus border routers must not exceed 46 (because border routers also receive a node ID). Furthermore, only one testbed server can be allocated.  
					