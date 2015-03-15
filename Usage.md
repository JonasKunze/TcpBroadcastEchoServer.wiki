#Usage
## Server
The server has to be called with the port number and a list of other servers it should connect to as parameter. The first parameter (port) is the port number for clients to connect to. Servers must connect to that port plus one! Otherwise you will have messages looping around your servers.

If you want to start three servers it might look like following:
```
AsyncIOEchoServer.exe port1 host2:port2+1 host3:port3+1
AsyncIOEchoServer.exe port2 host2:port1+1 host3:port3+1
AsyncIOEchoServer.exe port3 host2:port1+1 host3:port2+1
```

All other available parameters and descriptions are listed after calling ```AsyncIOEchoServer.exe --help```.

## Client
The client is started with a list of servers. It will connect only to one of those!

After starting the client you can execute several operation. Please type "help" to see a list of those with a corresponding description.
