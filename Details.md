# Technical details

## Performance

### Multithreading 
The server is implemented using the **IOCP**/Overlapped I/O paradigm. This means that send and receive operations are run **asynchronously** and multithreading is already established on the kernel side. Additionally there are two **thread pools**, one for send and one for receive operations handling the shared read and write buffers and calling ```WSASend``` and ```WSARecv```. The size of these thread pools can be adjusted with following program parameters:

 * --sendThreads=NS
 * --receiveThreads=NR

The task distribution for those thread pools is done by a single thread ```Server::run()```. This thread only calls ```GetQueuedCompletionStatus``` and enqueues read or write jobs with the ```SocketState``` objects that were bound to the IO completionPort. This is done by pushing to lockless queues implemented by the class ```ThreadSafeProducerConsumerQueue``` that are ```pop```'ed by the threads. 

#### ThreadSafeProducerConsumerQueue
This class stores a fixed size circular buffer and two pointers, one for read and one for write operations. As long as only one thread (producer) calls ```push``` and only one thread (consumer) calls ```pop``` this class provides a threadsafe queue without any locking as long as the queue is not empty (```pop``` will sleep) or completely full (```push``` will sleep).

To reduce the load a condition variable is used to communicate between ```push``` an ```pop```: If the queue is empty a ```pop``` will wait for the condition variable. The next ```push``` call will notify the condition variable and the pop thread will wake up. Vice versa for the queue being completely full.

### Shared read and write buffers
The class ```SocketState``` implements a **lockless** buffer that can be used by two threads concurrently: One producer (receive operations) and one consumer (send operations) thread. 

This is basically done by storing two pointers: the ```readPtr``` marks the first byte that has been written but not read yet and the ```writePtr``` marks the first byte that has not been written since the last read operation on it. If both pointer have the same value means that the buffer is empty (all data has been read). The method ```getWritableBuff``` returns a pointer to the first writable byte (```readPtr```) and the number of bytes that may be written from this position. This is either the difference between ```readPtr``` and ```writePtr``` or the space between ```writePtr``` and the end of the buffer (```buffSize```). The producer thread calls ```WSARecv``` with a buffer returned by ```getWritableBuff```. As soon as the receive operation has finished the producer thread calls ```SocketState::writeFinished``` which will move the ```writePtr``` to the last written Byte +1 and move a third pointer called ```nextMessagePtr```.

#### nextMessagePtr
This pointer always marks the first byte behind a completely received message. The method ```SocketState::getReadableBuff``` returns the buffer between the ```readPtr``` and ```nextMessagePtr```. This way the returned buffer always has only completed messages. This way ```WSASend``` can be called concurrently with the same socket withouth mixing messages. This is very important because otherwise the client may receive a message header with only a part of the message and then another message header. It will not be able to reproduce the messages and be in an unstable state instead.

As every SocketState buffer has to be used by always the same consumer and producer thread you can only have two threads per connection. This is done by moving operations on socket ```S``` to send thread ```S%NS``` or receive thread ```S%NR```.

This way sending and receiving on a socket is done concurrently and multitple connections are also handled concurrently. This enhances the performance handling a large number of clients.

### Latency - Nagle's algorithm
Generally the server is optimized for low latency. The client and the server can be run with the ```--nodelay``` flag which will deactivate the Nagle's Algorithm on the sockets used for message transportation. This might reduce the latency between calling ```client.sendMessage()``` and the actual time the message is received by the Server.

Please not that ```--nodelay``` comes with the drawback that the total throughput (messages per second) might also get reduced because the rate of IP datagrams gets increased leading to a higher interruption and memcpy rate in the Kernel and a less efficient data handling on the userland side!

#### Latency test
The client can run a basic round trip trip measurement by calling ```rtt <message Size>```. Please note that this only works if the server is running without the ```--noecho``` flag!
The ```rtt``` test sends a message to the server and waits until it has been echoed. Then another message will be sent until N messages have been sent. The time for these N round trip is measured and the round trip time value is approximated by the measrued time divided by N.

Please note that using ```--nodelay``` will not change the result of this measurement! The reason is simply because the ```rtt``` command sends always one single message after receiving another one. A message is only received when all outgoing messages have already been acknowledgetd by TCP. As the Nagle's Algorithm will send immediatelly if there is no fragment unacknowledged every message sent by ```rtt``` will be sent without any delay and you will not see any difference using the algorithm or not.```