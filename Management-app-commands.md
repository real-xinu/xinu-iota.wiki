Management applications supports the following commands:
* **inc file**: Include the specified text file. The idea is to allow a set of commands to be placed in a file, X, and then used from multiple command files. For example, a setup script can be prepared in advance and include in multiple simulation scripts. 

* **cleanup**: Remove any existing allocation of backends by stopping the operations of existing allocation of backends including the nodes that are not in the current active network topology.

* **download  n|t|b  NNN file**: Allocate NNN backends as wireless nodes, testbed server, or border router and perform the cs-console 'download' function for each, using the specified file.  The value of NNN must be greater than zero, and the total number of allocated nodes plus border routers must not exceed 46 (because border routers also receive a node ID). Furthermore, only one testbed server can be allocated.

* **pcycle  t|b1|b2|NNN**: Powercycle a computer which is assigned as a testbed server (t), the first or second border router (b1, b2), or a node with ID NNN. Note that a testbed server must have been allocated previously with a download command, and the node ID NNN must be between 0 and NNN-1, where NNN was the number of wireless nodes allocated previously. 

 
* **delay K**: Delay for K msec. Delay will be important when a command changes the connectivity because RPL will need time to converge or we want to wait until some other change takes place. This command is useful when you want to wait for a specific period of time to make sure the testbed server and the nodes joined to the testbed successfully and ready to run the emulation scenarios.  

* **xoff  NNN|-all**: Send an XOFF to the node with ID (or name) NNN or to all nodes. This command is for stopping transmission of TYPE B frames between the nodes. 

* **xon  NNN|-all**: Send an XON to the node with ID (or name) NNN or to all nodes. This command is for resuming transmission of TYPE B frames between the nodes. 

* **nping  NNN|-all**: Send a PING message to the node with ID (or name) NNN or to all nodes. This command is for debugging purposes to obtain the status of a node which can be: **Alive**, **Not responding**, or **Not in the current active topology**. 


* **offline**: Send an OFFLINE message to the testbed server and cease all interaction with the nodes.

* **online**: Send an ONLINE message to the testbed server and resume all interaction with the nodes.

* **topdump**: Send a TOP_REQ message to retrieve a dump of the topology. The information elements in the dumped topology are listed as follows:
  * The Number of nodes in the current active topology
  * The node ID
  * The node's status
  * The multicast address of each node
  * The neighbors of each node 

* **newtop file**: Change the topology to use the specified file.  Retrieve a copy and also inform the testbed server to use the new topology.	To learn how to generate network topology files please refer to  [Topology generator](https://github.com/real-xinu/xinu-iota/wiki/topgen).			

* **ts_find**: Send a C_TS_REQ message to find testbed server(s) that are running.  The output is a list of IPv4 addresses of machines running testbed servers and the time the server has been running. 

* **ts_check**: Send a C_TS_REQ message to find testbed server(s) that are running.  The output is a list of IPv4 addresses of machines running testbed servers and the time the server has been running. If more than 1 respond, the management app exits with an error message.

* **tshutdown tserver file**: Send a C_SHUTDOWN message to testbed server and reboot the testbed server with an arbitrary image.

* **getmap**: Send a C_MAP message to testbed server to retrieve the mapping list between the nodes' name and IDs in the current active network topology. 

* **pingall**: Send a C_PINGALL message to testbed server to ping all of the backends which are running the node's image (including the nodes which are not in the current active network topology).

* **names**: it prints the list of names which are associated with the nodes in the current active network topology.