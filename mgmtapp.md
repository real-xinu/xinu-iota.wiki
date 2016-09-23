**Management application** is a Linux based application which is written using C programming language that can be used by a testbed operator to setup, manage and control a set of node, testbed server, and an emulation scenario. 

The management app is named **tbed**, and can be  invoked in three different ways that are explained as follows:
* `./tbed  commands_file   -f | -s`: it reads commands from a script file and writes output to the stdout (-s) or a result file (-f). For this case, the setup script should be included in the script to setup the testbed server and obtain its IP address.

* `./tbed  testbed server's IP `:  It reads commands from stdin and writes the output to the stdout.

* `./tbed  commands_file  server's IP -f`: it reads commands from a script file but the setup script can be excluded from the script since

