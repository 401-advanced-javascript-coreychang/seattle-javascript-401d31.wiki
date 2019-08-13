# about node.js

* Node is designed to build scalable network applications.
* node is in contrast to today's more common concurrency model where OS threads are employed, which is inefficient and difficult to use. 
* Node users are free from worries of dead-locking the process, since there are no locks. No blocking makes for scalable systems with node. 

* Node presents an event loop as a runtime construct instead of as a library.
* node has no start-the-event-loop call, it simply enters the loop after executing the input script. 
* It exits the event loop when there are no more callbacks to perform. 

* HTTP is a first class citizen in node, designed with streaming and low latency in mind, making it well suited for the foundation of a web library or framework. 