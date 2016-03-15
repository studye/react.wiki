React는 Facebook에서 만든 오픈소스 프로젝트이며 view를 구성하는데 초점이 맞춰져있다. 공부하기 전 몇가지 미리 알아야한다.

### Node.js and npm
* http://nodejs.org

### JavaScript ES6
react와 함께 쓰면 좋은 ES6 문법 몇 가지 (ToDo, 예제)
* arrow functions
* classes
* spread operator 
* template literal
* map, reduce, assign

### React App 빌드하기
* JSX: 
  * JavaScript 안에 template 형태의 HTML tag가 포함된 확장문법
  * JSX의 사용은 필수적이지 않으나 직관적인 컴포넌트 코드를 작성할 수 있음
  * JavaScript로의 transpilation 단계가 필요함

* React 개발 환경
  * source folder: React componet js의 모음
  * index.html: React component와 바인딩 되는 인입점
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