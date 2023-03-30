# Reactjs 
```class Button extends React.Component{

  constructor(props) {
    super(props);
    // Missing line
  }

  handleClick() {...}
}```


```
this.handleClick = this.handleClick.bind(this);
```