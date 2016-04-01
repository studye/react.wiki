# Routing

라우팅은 웹 앱의 현 state를 반영한다고 생각할 수 있다. 즉, URL이 웹앱이 어디쯤 진행되고 있는지 알려주기도 하며, 이를 복사해서 나중에 그 진행지점까지 도달하는데 쓸 수도 있다.

## 무식한 라우팅법
node.js express와 같으면 URL에 View를 매칭 시키는 방식이지만, react의 경우는 (클라이언트 사이드, SPA를 고려하기 때문에) 컴포넌트를 매칭, 교체하는 방식이다.
```javascript
import React, { Component } from 'react';
import { render } from 'react-dom';

import About from './About';
import Home from './Home';
import Repos from './Repos';

class App extends Component {
  constructor() {
    super();
    this.state = { route: window.location.hash.substr(1) };
  }
  componentDidMount() {
    window.addEventListener('hashchange', () => {
      this.setState({ route: window.location.hash.substr(1) });
    });
  }
  render() {
    var Child;
    switch (this.state.route) {
      case '/about': Child = About; break;
      case '/repos': Child = Repos; break;
      default: Child = Home;
    }
    
    return (
      <div>
        ...
        <Child />
      </div>
    );
  }
}

render(<App />, document.getElementById('root'));
```
SPA에서 일반 페이지 방식을 흉내내게 되어 URL에 `http://localhost:8080/#/about` 와 같은 `#`가 들어간 패턴이 생기는 경우가 있다.

## React Router
(책에서와 달리 router와 history에 버전 1을 강제하지 않아도 동작이 가능하며 `import {Router, Route, IndexRoute, Link, hashHistory} from 'react-router';`와 같이 `react-router`의 `hashHistory` 를 import  해야한다.)
URL변경시 Component의 mount/unmount를 자동화 해주는 모듈.

### 설치
`npm i -S react-router history`

### code

소스에서 `import {Router, Route, Link} from 'react-router';` 로 모듈을 추가하고
`<a href="#/about">about</a>` 대신에 `<Link to="/about>about</Link>`로 링크를 생성한다.
라우팅 테이블은 다음과 같이 정의할 수 있다.
```javascript
render((
    <Router>
        <Route path="/" component={App}>
            <Route path="about" component={About} />
            <Route path="repos" component={Repos} />
        </Route>
    </Router>
), document.getElementById('root'));
```
즉, 앱을 Router 객체화 한 다음, 각각을 Route 트리 구조화 시키고 자기의 자식 객체를 `{this.props.children}`의 형태로 접근한다.

```javascript
return (
    <div>
        <header>App</header>
        <menu>
            <ul>
                <li><Link to="/about">About</Link></li>
                <li><Link to="/repos">Repos</Link></li>
            </ul>
        </menu>
        {this.props.children}
    </div>
);
```

### named components
Router 객체내에서 component를 지정할때 객체로 한 번더 감싸면 이름을 지정할 수 있다.
```javascript
render((
    <Router>
        <Route path="/" component={App}>
            <Route path="groups" component={{sidebar: GroupsSidebar, content: Groups}} />
            <Route path="users" component={{sidebar: UsersSidebar, content: Users}} />
        </Route>
    </Router>
), document.getElementById('root'));

...

render() {
    return (
    <div>
        {this.props.children.sidebar}-{this.props.children.content}
    </div>
    );
}
```

하지만 아직은 이 방법으로는 무식한 방법에서 했던 디폴트로 Home 컴포넌트를 연결하는 방법을 구현하지 못한다.

## Index Route
디폴트 컴포넌트는 `<Indexroute>`컴포넌트를 사용할 수 있다.
```javascript
<Router>
    <Route path="/" component={App}>
        <IndexRoute component={Home} />
        <Route path="about" component={About} />
        <Route path="repos" component={Repos} />
    </Route>
</Router>
```

## Parameter 사용하기
'Route` 컴포넌트의 `path` 속성에서 `:`를 사용하여 parameter를 동적인 값으로 활용할 수 있다. 이를 URL 파라미터로 하여 React Router가 Route 컴포넌트의 `prop`에 삽입하여 전달하게 된다.
우선 라우팅 맵에 다음과 같이 손자 Route 컴포넌트를 nest하여 파라미터를 추가한다.
```javascript
<Router>
    <Route path="/" component={App}>
        <IndexRoute component={Home} />
        <Route path="about" component={About} />
        <Route path="repos" component={Repos}>
            {/* Add the route, nested where we want the UI to nest */}
            <Route path="details/:repo_name" component={RepoDetails} />
        </Route>
    </Route>
</Router>
```

손자 컴포넌트에서는
```javascript
componentDidMount() {
    // The Router injects the key "repo_name" inside the params prop
    let repo_name = this.props.params.repo_name;
    this.fetchData(repo_name);
}
componentWillReceiveProps(nextProps) {
    // The Router injects the key "repo_name" inside the params prop
    let repo_name = nextProps.params.repo_name;
    this.fetchData(repo_name);
}
```
컴포넌트 최초 마운트시 - componentDidMount, 이후 URL 파라미터 변경 시에는 componentWillReceiveProps 메서드를 사용하여 `props.params` 객체안에 전달된 `repo_name` 과 같은 파라미터에 접근할 수 있다.

## Active Link
Link Component 에  activeClassName 속성을 사용하면해당 링크가 활성화 될때에만 HTML  클래스 명을 줄 수 있다. css 에  활성화된 요소의 스타일을  정의하여 사용하는 경우 유리.

```javascript
<li><Link to="/about" activeClassName="active">About</Link></li>
<li><Link to="/repos" activeClassName="active">Repos</Link></li>
```

## Props  전달
Route  컴포넌트에 props 객체를 통해 데이터를 전달하는 방법은 
1. Route configuration (라우팅 테이블)에 직접 정의하는 법
2. 자식의 clone 에 속성을 주입하는 법
두 가지가 있다.

### Route Configuration 에 props 선언
```javascript
<Route path="about" component={About} title="About Us" />
```
Router  선언시 위와 같이 선언하고  Route  화된 컴포넌트에서는 다음과 같이 `this.props.route.해당프로퍼티`  의 형태로 접근해서 사용한다.
```javascript
<h1>{this.props.route.title}</h1>
```

### this.props.children 을 클론하여 동적으로  props  주입
```javascript
let child = this.props.children && React.cloneElement(this.props.children, {repositories: this.state.repositories})
return (
    <div>
        <h1>Github Repos</h1>
        <ul>{repos}</ul>
        {child}
        </div>
);
```
위와 같이 상위  Component 에서  `React.cloneElement(this.props.children, {주입할 프로퍼티})`  하여 자식 Component 를 복제한후 프로퍼티를 전달한다. 이때 자식은 일반적인 경우와 마찬가지로 `this.props.주입된프로퍼티` 의 형태로 접근하여 사용할 수 있다.

위 샘플의 경우, 모든 repository 정보를 부모에게서 전달받으므로 자식은 fetch 할 필요가 없어지게 된다. 이 방식은 라우팅 테이블에 선언하는 방식보다 복잡한 프로퍼티를 전달하는데 사용될 수 있다.

## URL <-> UI  분리
지금 구조로는 React Component 의 depth 가  URL 의  depth 에 1:1 매칭이되고 있는 상황이다. `/repo/details/리파지토리이름`의 URL 대신에  `/repo/리파지토리이름` 의 형태가 되도록 하기 위해 하기와 같은 절대 경로를 사용할 수 있다.
```javascript
// Route Configuration 에서
// <Route path="details/:repo_name" component={RepoDetails} /> 대신에
<Route path="/repo/:repo_name" component={RepoDetails} /> //절대경로 사용
```

```javascript
// 해당 Route Component 를 호출하는 Link 도 절대경로로 수정
<Link to={"/repo/" + repo.name}>{repo.name}</Link>
```

## 정적으로 선언하지않고 라우팅하기
네트워크 패널을 보면 알 수 있듯이 Router 모듈도 해쉬태그를 사용해서 SPA에서 URL을 흉내내고 있다. 하지만, 알아서  history object를 각 컴포넌트에 삽입하여 주어 브라우저 history stack을 관리해준다.
`history` 객체에는 ` pushState`, `replaceState`, `goBack`, `goForward`, `Go`, `createHref`  등의 메서드가 있다.

이를 활용하면, 앱에서 에러가 발생하는 경우, ` this.props.history.pushState(null, '/error');`와 같이 라우팅하여
```javascript
<Router history={hashHistory}>
    <Route path="/" component={App}>
        <IndexRoute component={Home} />
        <Route path="about" component={About} title="About Us" />
        <Route path="repos" component={Repos}>
            {/* Add the route, nested where we want the UI to nest */}
            <Route path="/repo/:repo_name" component={RepoDetails} />
        </Route>
        <Route path="error" component={ServerError} />
    </Route>
</Router>
```
라우팅 테이블에 선언된 에러 페이지를 호출할 수 있다.

### router2 warning 없이 사용하기
라우터를 `<Router history={hashHistory}>` 와 같이 선언하고 `this.props.history` 대신에 `this.context` 를 사용한다. 이 `context` 객체를 사용하기 위하여는 해당 컴포넌트에 `contextTypes`로 선언을 해주어햐 한다. (일종의 mixin 을 es6 에서 사용하는 방식인지?) 예를 들어 `Repos` 객체에서 사용하는 경우,
```javascript
Repos.contextTypes = {
  router: React.PropTypes.object.isRequired
};
```
와 같이 선언하고 생성자에서 `context` 를 인자로 받아 `super` 에도 전달하여야 한다.
```javascript
constructor(props, context) {
    super(...arguments);
    ...
}
```
 그리고 `this.props.history.pushState(null, '/error');` 대신에 `this.context.router.push('/error');`  를 사용한다.

## Hash 히스토리 피하기
IE8, 9 같은 구형 브라우저를 꼭 지원해야하는 상황이 아니라면 # 없는 URL을 사용할 수 있다.
```javascript
import createBrowserHistory from 'history/lib/createBrowserHistory';
```
위와 같이 `createBrowserHistory`를 임포트하여 `Router` 의 `history` 속성에 사용하면 된다.
```javascript
<Router history={createBrowserHistory()}>
```
react router 버전 2 이상을 쓰는 경우는 react-router 에서 직접 `browserHistory` 를 임포트하여 `<Router history={browserHistory}>` 와 같이 선언하여 사용할 수 있다.
