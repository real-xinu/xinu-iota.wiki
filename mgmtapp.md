**Management application** is a Linux based application which is written using C programming language that can be used by a testbed operator to setup, manage and control a set of node, testbed server, and an emulation scenario. 

The management app is named **tbed**, and can be  invoked in three different ways that are explained as follows:
* `./tbed  command_file   -f | -s`: it reads commands from a script file and writes output to the stdout (-s) or a result file (-f). 
* `./tbed  testbed server's IP `:  It reads commands from stdin and print the results in stdout.

