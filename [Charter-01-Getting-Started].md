React는 Facebook에서 만든 오픈소스 프로젝트. UI를 구성하는데 초점이 맞춰져있다. 공부하기 전 몇가지 미리 알아야한다.

### Node.js and npm
* http://nodejs.org

### JavaScript ES6
react와 함께 쓰면 좋은 ES6 문법 몇가지
* arrow functions
* classes
* spread operator 
* template literal
* map, reduce, assign

## React를 정의해보자
* React is an engine for building composable user interfaces using JavaScript and (optional) XML

### React의 장점
* rendering is simple
* component-oriented
* 

### React App 빌드하기
* JSX
* transpilation

### React 개발 환경
* source folder
* index.html
* package.json
* module packager or build tool

### React 시작하기
* 패키지 사용하기
http://gitbug.com/pro-react/react-app-boilerplate
* 직접해보기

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
import ReactDOM from 'react-dom';

class Hello extends Component {
    render() {
        return (
            <h1>Hello World</h1>
        )
    }
}

ReactDOM.render(<Hello />, documnet.getElementById('root'));    
```

### Dynamic Values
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

### 컴포넌트 조합
...