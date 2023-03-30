# Reactjs 
```class Button extends React.Component{

  constructor(props) {
    super(props);
    // Missing line
  }

  handleClick() {...}
}
```

then
```
this.handleClick = this.handleClick.bind(this);
```
https://forum.freecodecamp.org/t/what-does-this-handleclick-this-handleclick-bind-this-exactly-do/377737/2