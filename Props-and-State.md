# Props and State
setState() is the only legitimate way to update state after the initial state setup.


The **reconciliation **process is the way React updates the DOM, by making changes to the component based on the change in state. When the request to setState() is triggered, React creates a new tree containing the reactive elements in the component (along with the updated state). 

## flow summary:

* We have a search component that displays a search term
* That search term is currently empty
* The user submits a search term
* That term is captured and stored by setState as a value
* Reconciliation takes place and React notices the change in value
* React instructs the search component to update the value and the search term is merged in

**The rule of thumb is to never mutate state directly. Always use setState() to change state. Modifying state directly, like the snippet below will not cause the component to re-render.**