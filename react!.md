# React!

## a simple example of react
`ReactDOM.render(`
  `<h1>Hello, world!</h1>,`
  `document.getElementById('root')`
`);`

## JSX
instead of artificially separating technologies by putting markup and logic in separate files, React separates concerns with loosely coupled units called “components” that contain both. 

### jsx example: 
`const element = <h1>Hello, world!</h1>;` 

### Embedding Expressions in JSX
`const name = 'Josh Perez';`
`const element = <h1>Hello, {name}</h1>;`
* declare a variable called name and then use it inside JSX by wrapping it in curly braces.
* You can put any valid JavaScript expression inside the curly braces in JSX.

### Specifying Attributes with JSX
* You may use quotes to specify string literals as attributes.
* You may also use curly braces to embed a JavaScript expression in an attribute.
* Don’t put quotes around curly braces when embedding a JavaScript expression in an attribute. You should either use quotes (for string values) or curly braces (for expressions), but not both in the same attribute.





