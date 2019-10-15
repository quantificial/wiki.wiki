# Quick Start

create application
```
create-react-app demo-react-app

npm start
```

sample code for showing how to use state and props

```js
import React from 'react';
import {Component} from 'react';
import logo from './logo.svg';
import './App.css';
import InnerApp from './InnerApp';

class App extends Component {

  state = { name: 'hello tom' }
  test = 10;

  componentDidMount() {
    this.setState({name: 'tom x'});
    this.setState( s => ( {name: `${s.name} chen`}));
  }

  render() {
    var {name} = this.state;

    return (
      <div className="App">
        <header className="App-header">{name}</header>
        <InnerApp name="{name}"></InnerApp>
       </div>
    )
  }
}

export default App;
```

```js
import React from 'react';
import {Component} from 'react';

class InnerApp extends Component {
    render() {
        const {name} = this.props;
        return (
            <div>
                InnerApp: {name}
            </div>
        );
    }
}
export default InnerApp;
```

## Resources
### React Tutorial

https://github.com/shiningjason/react-quick-tutorial

https://auth0.com/blog/react-tutorial-building-and-securing-your-first-app/