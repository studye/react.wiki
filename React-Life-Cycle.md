# React Life Cycle
React Life Cycle을 살펴보기 전에 잠시 react 맛보기

## React 맛보기
### React
- props :  `immutable 객체`. 상위 컴포넌트로 부터 전달 받은 property. 변경 불가

```html
<Comment author="Pete Hunt">This is one comment</Comment>
```

cf. React.PropTypes : props 타입 validation 처리
- state : `mutable 객체`. 컴포넌트 private 값. setState 에 의해 값 변경이 가능함. setState가 호출되어 state가 변경되면 render가 호출됨. `one-way binding`
https://facebook.github.io/react/docs/tutorial.html#reactive-state

```javascript
$.ajax({
      url: this.props.url,
      dataType: 'json',
      cache: false,
      success: function(data) {
        this.setState({data: data});
      }.bind(this),
      error: function(xhr, status, err) {
        console.error(this.props.url, status, err.toString());
      }.bind(this)
});
```

### react-dom
- render : 특정 엘리먼트에 React.Component를 그린다.

```jsx
ReactDOM.render(
	<Footer/>,
	document.getElementById("footer")
);
```

### react-router (추가 플러그인)  
https://github.com/reactjs/react-router

- Router : route들의 집합
- Route : 패스별 보여질 컴포넌트. `url로 계층구조 가능`
- IndexRoute : 계층 구조내에서 기본적으로 보여질 화면
- Link : route할수 있는 링크

```html
<Router>
    <Route path="/" component={Main}>
		<Route path="/page1" component={Page1} />
		<Route path="/page2" component={Page2} />
		<Route path="/*" component={NotFound} />
		<IndexRoute component={DefaultPage}/>
	</Route>
</Router>
```
https://github.com/reactjs/react-router-tutorial


# 본론
본격적으로 React Life Cycle에 대해 살펴보자.

예제 프로젝트 https://github.com/studye/react/tree/master/day01
```javascript
var Main = React.createClass({
	propTypes: {
	    title: PropTypes.string.isRequired,
	    pagelist: PropTypes.array
	},
	getDefaultProps:function() {
		console.info("[invoked once] => GetDefaultProps");
		return {
		    title: "React prototype (테스트)",
		    pagelist: [{
		    	url : "/page1",
		    	text : "페이지1로 이동"
		    }, {
		    	url : "/page2",
		    	text : "페이지2로 이동"
		    }]
		};
	},
	getInitialState:function() {
		console.info("[invoked once] => GetInitialState");
		return {
	   		message: "이 페이지는 react의 기능을 확인하기 위한 프로토타입 페이지입니다."
	   	};
    },
	componentWillMount:function() {
		console.info("[invoked once] => ComponentWillMount");
	},
	render:function() {
		console.warn("[invoked multiple times] => Render");
		var list = this.props.pagelist.map((v, i) => {
			return <li key={i}><Link to={v.url}>{v.text}</Link></li>
		});
		return (
			<div className="main-container">
				<h1>{this.props.title}</h1>
				<p>{this.state.message}</p>
				<nav className="navbar navbar-default" role="navigation">
					<div className="col-sm-7 col-sm-offset-2">
						{list}
					</div>
				</nav>
				{this.props.children}
			</div>
		);
	},
	componentDidMount:function() {
		console.info("[invoked once] => ComponentDidMount");
	},
	componentWillUnmount:function() {
		console.info("[invoked once] => ComponentWillUnmount");
	},
	componentWillReceiveProps:function(nextProps) {
		console.log("Step 1 => ComponentWillReceiveProps", nextProps);
	},
	shouldComponentUpdate:function(nextProps, nextState) {
		console.log("Step 2 => ShouldComponentUpdate");
		return true;
	},
	componentWillUpdate:function(nextProps, nextState) {
		console.log("Step 3 => ComponentWillUpdate", "nextProps:",nextProps,"nextState:",nextState);
	},
	componentDidUpdate:function(previousProps, previousState) {
		console.log("Step 4 => ComponentDidUpdate", "previousProps:",previousProps,"previousState:",previousState);
	}
});
```

## mounting/unmounting
### 단계1. getDefaultProps / getInitialState
`초기 props와 state를 설정`하기 위해서, 다른 life cycle 메소드가 불려지기 전에 딱 1번 발생한다.
getDefaultProps, getInitialState의 반환값으로 초기 props와 state를 지정한다.

#### ES6 사용시 주의사항
- ES6의 class를 사용시, constructor의 첫번째 파라미터에는 props, 두번째 파라미터에는 context, 세번째 파라미터에는 updater가 전달된다.
 https://github.com/facebook/react/blob/master/src/isomorphic/classic/class/ReactClass.js#L750
  
- ES6의 class를 사용시, getDefaultProps, getInitialState를 사용하면 warning이 발생한다.
> Warning: getInitialState was defined on Main, a plain JavaScript class. This is only supported for classes created using React.createClass. Did you mean to define a state property instead?
> Warning: getDefaultProps was defined on Main, a plain JavaScript class. This is only supported for classes created using React.createClass. Use a static property to define defaultProps instead

- ES6 class에서는  getDefaultProps는 함수 대신, static  변수를 선언하여 처리한다.
class 선언 후, 클래스명.defaultProps로 초기값을 설정을 한다. 뿐만아니라, props의 타입을 지정하기 위해서, 클래스명.propTypes을 함께 지정한다.
```javascript
Main.defaultProps = {
    title: "React prototype (테스트)",
    pagelist: [{
    	url : "/page1",
    	text : "페이지1로 이동"
    }, {
    	url : "/page2",
    	text : "페이지2로 이동"
    }]
};
Main.propTypes = {
    title: PropTypes.string.isRequired,
    pagelist: PropTypes.array
};
```

- getInitialState는 super 호출 이후, constructor에서 this.state 변수에 초기값을 설정한다.
```javascript
constructor(props) {
	super(props);
   	this.state = {
   		message: "이 페이지는 react의 기능을 확인하기 위한 프로토타입 페이지입니다."
   	};
}
```

### 단계2. componentWillMount
컴포넌트가 최초 랜더링 전에 딱 1번 발생한다. 즉, 컴포넌트는 DOM을 사용할 수 없는 단계이다. 이 단계에서는 `this.setState와 같은 메소드를 이용하여, state값을 변경할 수 있다.`

### 단계3. render
state또는 props 데이터가 변경되어, 랜더링이 필요할 때, 여러번 불러진다.
render는 단일 엘리먼트만을 반환할 수 있다. 즉, `최상위 wrapper로 둘러싸여진 엘리먼트를 반환해야한다.`
만약 render 함수의 반환값이 null 이거나 false일 경우, 컴포넌트는 랜더링되지 않는다.

render에서는 state와 props의 값에 의해 항상 같은 화면이 그려져야한다. 즉, `state나, props값을 변경하는 작업을 해서는 않된다.`

React 0.14.0 부터는 Stateless Functional Components가 도입되어, 상태를 관리할 필요가 없는 컴포넌트에 대해서는 render 함수의 내용을 반환하는 함수만으로 component를 구성할수 있다.  
https://facebook.github.io/react/blog/2015/10/07/react-v0.14.html#stateless-functional-components
```javascript
// A functional component using an ES2015 (ES6) arrow function:
var Aquarium = (props) => {
  var fish = getFish(props.species);
  return <Tank>{fish}</Tank>;
};

// Or with destructuring and an implicit return, simply:
var Aquarium = ({species}) => (
  <Tank>
    {getFish(species)}
  </Tank>
);
```
#### Stateless Functional Components VS React.Component

|**구분**|**Stateless Functional Components** | **React.Component** |
|-----|-----|------|
| **props** |O | O |
| **state** | X | O |
| **lifeCycle** | X (단, propTypes, defaultProps 속성으로 props를 초기 설정할 수 있다) | O |
| **기타** |불필요한 체크와 메모리 낭비를 방지 (예정) |N/A |

https://facebook.github.io/react/blog/2015/10/07/react-v0.14.html#stateless-functional-components

### 단계4. componentDidMount
컴포넌트가 mounting 되고, 최고 랜더링이 호출 된 이후, 딱 1번 발생한다.
이 단계에서는 `DOM변경을 하거나, 로직(ajax call,...)을 처리하기에 적합(데이터를 fetch하기에 적합)`하다.

### 단계5. componentWillUnmount
컴포넌트가 DOM에서 unmounting될때 딱 1번 발생한다.
이 단계에서는 `컴포넌트를 clear하기에 적합한 단계`이다.


## Update to state and props
컴포넌트의 state와 props가 변경될때 마다 매번 발생한다.

### 단계1. componentWillReceiveProps
컴포넌트의 `props가 변경되었을때 발생`한다.
부모 컴포넌트가 자식 컴포넌트에게 props를 전달하기 위한 목적임.
초기 mounting 할때에는 발생하지 않음.
`내부에서 this.setState가 호출되어, shouldComponentUpdate의 호출을 유도함`

#### 단계2. shouldComponentUpdate
사용자에게 랜더링이 필요한지 안한지를 물어보는 life cycle이다.
이 함수가  true를 반환하면, rendering을 다시 한다. 기본값은 true를 반환한다.
`사용자는 화면을 다시 rendering 하지 않고자 한다면 이 함수의 반환값을 false로 동적 제어할수 있다.`

### 단계3. componentWillUpdate / render / componentDidUpdate
#### componentWillUpdate
componentWillUpdate는 render 전에 발생한다. 
componentWillUpdate 시점에는 새로운 prop와 state가 갱신된 상태이기 때문에 변경된 값을 기준으로 판단이 가능한 시점이다.
이 단계에서는 `this.setState를 호출해서는 안된다.`

#### componentDidUpdate
render 발생 후에는 componentDidUpdate가 발생한다.


# 참조 문서
https://medium.com/@fay_jai/dissecting-reactjs-lifecycle-methods-be4fdea11c6d#.ih3to6pvm  
http://egorsmirnov.me/2015/06/14/react-and-es6-part2.html  
https://facebook.github.io/react/blog/2015/01/27/react-v0.13.0-beta-1.html  