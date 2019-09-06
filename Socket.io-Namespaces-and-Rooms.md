# Socket.io Namespaces and Rooms
## Namespaces
* Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths.
* useful to minimize number of resources (tcp connections) and at the same time separate concerns within app by introducing separation between communication channels. 

## Default namespace
* We call the default namespace / and it’s the one Socket.IO clients connect to by default, and the one the server listens to by default.
* This namespace is identified by io.sockets or simply io
* Each namespace emits a connection event that receives each Socket instance as a parameter

## Custom namespaces
* the _of _function makes custom namespace.

## Rooms
Within each namespace, you can also define arbitrary channels that sockets can join and leave.

## Joining and leaving
You can call join to subscribe the socket to a given channel:

## Default room
* Each Socket in Socket.IO is identified by a random, unguessable, unique identifier Socket#id. For your convenience, each socket automatically joins a room identified by this id.
* This makes it easy to broadcast messages to other sockets


