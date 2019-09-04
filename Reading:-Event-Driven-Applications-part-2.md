# Event emitters 
* All objects that emit events are members of EventEmitter class. These objects expose an eventEmitter.on() function that allows one or more functions to be attached to named events emitted by the object.
* When the EventEmitter object emits an event, all of the functions attached to that specific event are called synchronously. All values returned by the called listeners are ignored and will be discarded.

## Handling event calls in Node.js:
The listener can be invoked only once using eventEmitter.once() method while every time the event is emitted using eventEmitter.on() method: