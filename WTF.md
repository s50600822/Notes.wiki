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