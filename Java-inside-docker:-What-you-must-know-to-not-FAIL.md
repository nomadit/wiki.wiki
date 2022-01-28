Java processes running inside Linux containers (docker, rkt, runC, lxcfs, etc) don't behave as expected when we let the JVM ergonomics set the default values for the garbage collector, heap size, and runtime compiler.

Containers are more similar to isolation mechanisms where the resources (CPU, memory, filesystem, network, etc.) for one process are isolated from another. This isolation is possible due to a Linux kernel feature called cgroups.

However, some applications that collect information from the execution environment have been implemented before the existence of cgroups. Tools like 'top', 'free', 'ps', and even the JVM are not optimized for executing inside a container, a highly-constrained Linux process.

### The problem
For demonstration purposes, I've created a docker daemon in a virtual machine with 1GB of RAM using "docker-machine create -d virtualbox --virtualbox-memory '1024' docer1024". Next, I executed the command "free -h" in three different Linux distributions running in a container with 100MB of RAM and Swap as a limit. The result is that all of them show 995MB of total memory
![](https://developers.redhat.com/blog/wp-content/uploads/2017/03/Screenshot-2017-03-02-09.59.34.png)



https://developers.redhat.com/blog/2017/03/14/java-inside-docker