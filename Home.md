# Technical details

## Performance

### Multithreading 
The server is implemented using the IOCP/Overlapped I/O paradigm. This means that send and receive operations are run asynchronously and multithreading is already established on the kernel side. Additionally 

### Shared read and write buffers


### Latency - Nagle's algorithm
Generally the server is optimized for low latency. The client and the server can be run with the ```--nodelay``` flag which will deactivate the Nagle's Algorithm on the sockets used for message transportation. This might reduce the latency between calling ```client.sendMessage()``` and the actual time the message is received by the Server.

Please not that ```--nodelay``` comes with the drawback that the total throughput (messages per second) might also get reduced because the rate of IP datagrams gets increased leading to a higher interruption and memcpy rate in the Kernel and a less efficient data handling on the userland side!

#### Latency test
The client can run a basic round trip trip measurement by calling ```rtt <message Size>```. Please note that this only works if the server is running without the ```--noecho``` flag!
The ```rtt``` test sends a message to the server and waits until it has been echoed. Then another message will be sent until N messages have been sent. The time for these N round trip is measured and the round trip time value is approximated by the measrued time divided by N.

Please note that using ```--nodelay``` will not change the result of this measurement! The reason is simply because the ```rtt``` command sends always one single message after receiving another one. A message is only received when all outgoing messages have already been acknowledgetd by TCP. As the Nagle's Algorithm will send immediatelly if there is no fragment unacknowledged every message sent by ```rtt``` will be sent without any delay and you will not see any difference using the algorithm or not.