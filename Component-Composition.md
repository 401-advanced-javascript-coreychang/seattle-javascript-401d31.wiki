# intro to React’s props.children

* is that it is used to display whatever you include between the opening and closing tags when invoking a component.

**simple example:**
`const Picture = (props) => {`
  `return (`
    `<div>`
      `<img src={props.src}/>`
      `{props.children}`
    `</div>`
  `)`
`}`

* whenever this component is invoked, {props.children} will also be displayed (which is just a reference to what is going to be displayed)