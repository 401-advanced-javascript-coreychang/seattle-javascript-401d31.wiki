# Event-Driven Programming in Node.js
_Event-Driven Programming is a logical pattern that we can choose to confine our programming within to avoid issues of complexity and collision._

## Event-Driven Programming makes use of the following concepts:

* An Event Handler is a callback function that will be called when an event is triggered.
* A Main Loop listens for event triggers and calls the associated event handler for that event.

## EventEmitter
We access the EventEmitter class through the events module. Once imported we’ll need to create a new object from the class to start using it.

`const EventEmitter = require('events').EventEmitter;`
`const myEventEmitter = new EventEmitter;`

## Removing Listeners
* To remove event listeners in EventEmitter we can use the removeListener or removeAllListeners method. It’s important to note that in the EventEmitter that comes built-in with Node you must pass a reference to the exact function you wish to remove when using the removeListener method.


