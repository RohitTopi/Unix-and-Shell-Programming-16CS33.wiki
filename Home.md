Welcome to the Unix-and-Shell-Programming-16CS33 wiki!

**netcat** - Netcat is a simple Unix utility which reads and writes data across network connections, using TCP or UDP 
protocol.
Available as package named **`nc`**.

## **-u**
Description:\
Use UDP instead of TCP.\
UDP (User Datagram Protocol) is an alternative communications protocol to TCP (Transmission Control Protocol) used primarily for establishing low-latency and loss-tolerating connections between applications on the internet.
UDP connections are opened instead of TCP when **`-u`** is specified. 
 ( Cannot be used together with **`-c`** or **`-x`**. )

![](https://github.com/RohitTopi/Unix-and-Shell-Programming-16CS33/blob/master/capture_nc_u.PNG)

Output explanation:\
Two terminals: one acts as a server and another as a client.\
**`nc -l -u -p 80`**\
**`nc`** is now listening on port 80 for a connection. **`-u`** is to make the connection using UDP.

On a second console (terminal)
**`nc -u localhost 80`**
connect to the machine and port being listened on.

There is now be a connection between the ports. Anything typed at the second console will be concatenated to the first, and vice-versa.
 After the connection has been set up, **`nc`** does not really care which side is being used 
as a ‘server’ and which side is being used as a ‘client’. The connection may be terminated using an EOF (‘^D’).
UDP connections set-up can be verified by using **`netstat -au`** which lists all the open UDP connections.



## **-V** 
syntax: **-V** _rtable_

Description:\
Set the routing table to be used.\
A routing table is a set of rules, often viewed in table format, that is used to determine where data packets traveling over a network.
 Internet Protocol (IP) network will be directed.
 All IP-enabled devices, including routers and switches, use routing tables.
 Commonly used routing tables include the local and main routing tables while the kernel supports up to 252 additional routing tables.

![](https://github.com/RohitTopi/Unix-and-Shell-Programming-16CS33/blob/master/capture_nc_V_rtable.PNG)

Output explanation:\
Trying to set to use local route table.\
**`nc -v -V local`**\
 Here alternate routing table is not available.
 


## **-v**

Description:\
Produce more verbose output.
Gives additional information about the processes which maybe "silent" by default.
![](https://github.com/RohitTopi/Unix-and-Shell-Programming-16CS33/blob/master/capture_nc_v.PNG)

Output explanation:\
**`nc`** is now listening on port 80 for a TCP connection. It now gives deatiled information about the ongoing processes since **`-v`** is used.
 **`-v -v`** could be used to give much more detailed information.\
Here it gives info about the port connection and IP address and the port used.



## **-w**
syntax: **-w** _timeout_

Description:\
Connections which cannot be established or are idle  timeout after _timeout_ seconds.\
The **`-w`** flag has no effect on the **`-l`** option, i.e. **`nc`** will listen forever for a connection, with or without the **`-w`** flag. 
The default is no timeout.

![](https://github.com/RohitTopi/Unix-and-Shell-Programming-16CS33/blob/master/capture_nc_w.PNG)

Output explanation:\
**`nc`** is now listening on port 80 for a TCP connection with a timeout of 2 seconds:
**`$ sudo nc -l -u -w 2 -p 80`**
The connection timed out when the port was idle for 2 seconds.



## **-X** 
syntax: **-X** _proxy_protocol_

Description:\
Use _proxy_protocol_ when talking to the proxy server.\
Supported protocols are **`4`** (SOCKS v.4), **`5`** (SOCKS v.5) and **`connect`** (HTTPS proxy). 
If the protocol is not specified, SOCKS version 5 is used.


![](https://github.com/RohitTopi/Unix-and-Shell-Programming-16CS33/blob/master/capture_nc_X.PNG)


Output explanation:\
Connect to port 42 of 0.0.0.0 via an HTTP proxy at 10.2.3.4, port 8080.
**`$ nc -x 10.2.3.4:8080 -X connect 0.0.0.0 42`**\
Here network is unreachable.
