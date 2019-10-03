# Thunkkkkk
* actions in Redux are dispatched synchronously, which is a problem for something that needs to communicate with an external API. 
* Redux allows middleware that sits between an action being dispatched and the action reaching the reducers.
* Redux **Thunk** is a middleware that lets you call action creators that return a function instead of an action object. That function receives the store’s dispatch method, which is then used to dispatch regular synchronous actions inside the body of the function once the asynchronous operations have completed. (a thunk is a concept in programming where a function is used to delay the evaluation/calculation of an operation.)


## Basic Usage

* for communicating asynchronously with an external API to retrieve or save data. Redux Thunk makes it easy to dispatch actions that follow the lifecycle of a request to an external API.
