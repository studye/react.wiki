React는 Facebook에서 만든 오픈소스 프로젝트이며 view를 구성하는데 초점이 맞춰져있다. 공부하기 전 몇가지 미리 알아야한다.

### Node.js and npm
* http://nodejs.org

### JavaScript ES6
react와 함께 쓰면 좋은 ES6 문법 몇 가지 (ToDo, 예제)
* [arrow functions, spread operator](https://medium.com/@sculove/es6-playing-with-syntax-653d5f06daf#.te616qwuo)
* [classes](https://medium.com/@kennyd98/test-84871b82f990)
* template literal
```
var str = 'world';
console.log(`Hello ${str}!!!`);
```
* [map, reduce, assign](http://cryto.net/~joepie91/blog/2015/05/04/functional-programming-in-javascript-map-filter-reduce/)

### React App 빌드하기
* JSX: 
  * JavaScript 안에 template 형태의 HTML tag가 포함된 확장문법
  * JSX의 사용은 필수적이지 않으나 직관적인 컴포넌트 코드를 작성할 수 있음
  * JavaScript로의 transpilation 단계가 필요함

* React 개발 환경
  * source folder: React component js의 모음
  * index.html: React 실행의 인입점, component와 바인딩 되는 DOM 정의
  * package.json: npm manifest file
  * module packager or build tool: webpack 등

### React 시작하기
* 패키지 사용하기
  * http://gitbug.com/pro-react/react-app-boilerplate
  * npm install > npm start
* 직접 환경 구성해보기
  * [React-빌드하기](https://github.com/studye/react/wiki/React-%EB%B9%8C%EB%93%9C%ED%95%98%EA%B8%B0 )

### Component 만들기
```
import React from 'react';
import ReactDOM from 'react-dom';
class Hello extends React.Component {
    render() {
        return (
            <h1>Hello World</h1>
        )
    }
}

ReactDOM.render(<Hello />, documnet.getElementById('root'));    
```

### 타이핑 좀 줄이기
```
import React, { Component } from 'react';

class Hello extends Component {
    render() {
        return (
            <h1>Hello World</h1>
        )
    }
}
```

### Dynamic Values
JSX에서는 중괄호{value}를 사용하여 HTML안에 값을 넘길 수 있다.
```
import React, { Component } from 'react';
import ReactDOM from 'react-dom';

class Hello extends Component {
    render() {
        var place = 'World';
        return (
            <h1>Hello {place}</h1>
        )
    }
}

ReactDOM.render(<Hello />, documnet.getElementById('root'));    
```

### 컴포넌트 조합해보기
```
import React, { Component } from 'react';
import { render } from 'react-dom';

// Parent Component
class GroceryList extends Component {
  render() {
    return (
      <ul>
        <ListItem quantity="1" name="Bread" />
        <ListItem quantity="6" name="Eggs" />
        <ListItem quantity="2" name="Milk" />
      </ul>
    );
  }
}

// Child Component
class ListItem extends Component {
  render() {
    return (
      <li>
        {this.props.quantity}× {this.props.name}
      </li>
    );
  }
}

render(<GroceryList />, document.getElementById('root'));
```

`this.props.name`을 사용하는 대신, `this.props.children`을 사용하여 태그 사이의 값을 가져올 수 도 있다.

```
// Parent Component
class GroceryList extends Component {
  render() {
    return (
      <ul>
        <ListItem quantity="1">Bread</ListItem>
        <ListItem quantity="6">Eggs</ListItem>
        <ListItem quantity="2">Milk</ListItem>
      </ul>
    );
  }
}

// Child Component
class ListItem extends Component {
  render() {
    return (
      <li>
        {this.props.quantity}× {this.props.children}
      </li>
    );
  }
}

render(<GroceryList />, document.getElementById('root'));
```

### Kanban Board App (trello.com 같은 거) 만들어보기
![](https://cloud.githubusercontent.com/assets/33676/10969936/76e8f39e-83b2-11e5-8a36-0c5632850711.png)

* Component Hierarchy 정의하기
  * component는 가능한 작고, 단위 기능을 포함하도록 정의할 것
  * project wireframe과 layout을 분석해 보면 component hierarchy에 대해서 힌트를 얻을 수 있음
  * 한 개 data model 당 하나의 component 만들 것
![](https://cloud.githubusercontent.com/assets/877691/13779162/fdc97364-eafc-11e5-8ebd-b778c6165294.png)

### Props 의 중요성
* component 조합의 핵심
* parent -> child component로 데이터를 전달하기 위함
* parent가 소유하고 전달하는 props는 child component 안에서 를 바꿀 수 없음

### 소스보기 
* https://github.com/studye/react/blob/master/day02/public/index.html
* https://github.com/studye/react/blob/master/day02/app/App.js
* https://github.com/studye/react/blob/master/day02/app/KanbanBoard.js
* https://github.com/studye/react/blob/master/day02/app/List.js
* https://github.com/studye/react/blob/master/day02/app/Card.js
* https://github.com/studye/react/blob/master/day02/app/CheckList.js
* https://github.com/studye/react/blob/master/day02/public/styles.css

### State 에 대해서 알아보자.
* 위에서 본 component는 모두 immutable = static component
* `this.state`에 mutable한 데이터를 지정할 수 있으며, `this.setState()`를 사용해 업데이트 함
* state가 업데이트 되면 render() 함수가 호출 됨 (virtual DOM 사용해서 빠르다 bla bla bla)

예를 들어 아래와 같이 생성자에 `showDetail`이란 state가 초기화 되고
```
// Togglable Cards
class Card extends Component {
  constructor() {
    super(...arguments);
    this.state = {
      showDetails: false
    }
  };
  
  render() {
     return ( ... );
  }
}
```
아래와 같이 `render()`함수에 해당 state를 보고 화면에 그릴지를 판단한다. onClick 이벤트 핸들링도 어떻게 하는지 잘 보자. 
```
  render() {
    let cardDetails;
    if (this.state.showDetails) {
      cardDetails = (
        <div className="card__details">
          {this.props.description}
          <CheckList cardId={this.props.id} tasks={this.props.tasks} />
        </div>
      );
    };
    return (
      <div className="card">
        <div className="card__title" onClick={
          ()=>this.setState({showDetails: !this.state.showDetails})
        }>{this.props.title}</div>
        {cardDetails}
      </div>
    );
  }
```