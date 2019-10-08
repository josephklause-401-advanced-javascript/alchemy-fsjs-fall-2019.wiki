### Event Driven Applications
All objects that emit events in node are members of EventEmitter class. These objects expose an eventEmitter.on() function that allows one or more functions to be attached to named events emitted by objects.

You can add event listeners, remove event listeners

### Socket.io
Socket.IO is a JavaScript library for real-time web applications. It enables real-time, bi-directional communication between web clients and servers. It has two parts: a client-side library that runs in the browser, and a server-side library for node.js. Both components have an identical API.

Sockets work based on events. 
There are some reserved events, which can be accessed using the socket object on the server side.
  Connect
  Message
  Disconnect
  Reconnect
  Ping
  Join
  Leave

The client-side socket object also provides us with some reserved events, which are −
  Connect
  Connect_error
  Connect_timeout
  Reconnect

### Socket.io Rooms and Namespaces
Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths. This is a useful feature to minimize the number of resources (TCP connections) and at the same time separate concerns within your application by introducing separation between communication channels.

#### Rooms:
Each namespaces can also define arbitrary channels that sockets can join and leave which allows different sockets to communicate to other sockets if it is subscribed to the same room.

#### Communicating outside of the socket
In some cases, you might want to emit events to sockets in Socket.IO namespaces / rooms from outside the context of your Socket.IO processes.

There’s several ways to tackle this problem, like implementing your own channel to send messages into the process
To facilitate this use case, we created two modules:
socket.io-redis
socket.io-emitter