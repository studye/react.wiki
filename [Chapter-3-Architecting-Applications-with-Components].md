## Prop Validation
### Default Prop Values
 - [React-Life-Cycle의 ES6 사용시 주의사항](https://github.com/studye/react/wiki/React-Life-Cycle#es6-%EC%82%AC%EC%9A%A9%EC%8B%9C-%EC%A3%BC%EC%9D%98%EC%82%AC%ED%95%AD) 참조

### Built-in propType Validators
#### primitives
기본형식에 대한 validation
 - PropTypes.array, PropTypes.bool, PropTypes.func, PropTypes.number, PropTypes.object, PropTypes.string

#### combilned
 - PropTypes.oneOfType : Object가 가질수 있는 타입들 지정
```js
PropTypes.oneOfType([
    PropTypes.string,
    PropTypes.number,
    PropTypes.instanceOf(Message)
]);
```
 - PropTypes.arrayOf : prop는 array 이고, 그 구성 타입을 지정
```js
PropTypes.arrayOf(PropTypes.number);
```
 - PropTypes.objecOf : prop는 obejct 이고, 그 구성 타입을 지정(?)
```js
PropTypes.objectOf(PropTypes.number);
```
 - PropTypes.shape : Object의 타입을 명확히 지정
```js
PropTypes.shape({
    color: PropTypes.string,
    fontSize: PropTypes.number
})
```

#### specail
- PropTypes.node : prop는 랜더될수 있는 특정 value (number, string, element, array)일 수 있다.
- PropTypes.element : prop는 React Element이다
- PropTypes.instanceOf : pop는 주어진 클래스의 인스턴스이다.
- PropTypes.oneOf : prop를 특정 값으로 제한한다
```js
PropTypes.oneOf([ "News", "Photos" ])
```

### Custom PropType validator
80자 이하인 string인 여부를 확인하는 사용자 PropType `titlePropType`
```js
let titlePropType = (props, propName, componentName) => {
  if (props[propName]) {
    let value = props[propName];
    if (typeof value !== "string" || value.length > 80) {
       return new Error(`${propName} in ${componentName} is longer than 80 characters`);
    }
  }
}

class A extends React.Component {
}

A.propTypes = {
   title: titlePropType
};
```

## Component position strategies and best practice
### stateful components(state를 사용하는) VS pure components(state를 사용하지 않는)
 - 대부분의 컴포넌트를 stateless로 구성하라.
 - 그렇다면 어떤 경우에 state components를 사용하는가?
     - state에 기반하여 랜더링 되어야하는 경우
     - 공통적인 최상위 컴포넌트 or 높은 계층 구조의 컴포넌트

### Data Flow and Component communication
 - 상위 컴포넌트에서 state를 관리. 하위 컴포넌트에는 prop로 전달. (`상위에서 하위로`)
 - 상위 컴포넌트에서 event handler를 prop로 하위 컴포넌트에 전달.
    - event handler는 내부에서 `this.setState`를 사용
 - 하위 컴포넌트에서 handler를 onchange와 같은 이벤트 핸들러로 활용. (`하위에서 상위로`)

## Component Life Cycle
 - [React-Life-Cycle](https://github.com/studye/react/wiki/React-Life-Cycle) 참조

## A Brief Talk About Immutability
### Immutability in Plain JavaScript
`state를 직접적으로 접근해서는 안된다. => mutable 하게 사용하면 안된다. => immutable 하게 사용해야 한다.`

#### 왜 immutable 하게 사용해야하는가? 
1. React paradigm에 어긋난다.  
2. 성능 향상을 위해   
 - 데이터가 바뀐 이력을 빠르게 관리 하기 위해, 데이터 변경여부를 찾기 위해서는 비용이 크다. 
 - immutable 하게 관리하는게 좋다.
3. 이전 값을 관리하기가 좋다.

#### 어떻게 immutable 하게 사용할 수 있는가?
- 비파괴적인 메소드(clone, assign, concat, map, filter, ...)를 사용해야한다.  
  
잘못된예)
```js
let updatedPassengers = this.state.passengers;
updatedPassengers.push("son");
this.setState({
	passengers: updatedPassengers
});
```
잘된예)
```js
let updatedPassengers = this.state.passengers.concat("son");
this.setState({
	passengers: updatedPassengers
});
```
- 하지만, Object나 Array가 중첩으로 있는 구조면, 비파괴적인 메소드도 처리 불가.
그래서, React Immutability Helper를 사용한다.

### React Immutabliilty Helper
http://facebook.github.io/react/docs/update.html#available-commands

### immutable.js 참고자료
- [Immutable Data and React (1/3)](http://ohgyun.com/585)
- [Immutable Data and React (2/3)](http://ohgyun.com/586)
- [Immutable Data and React (3/3)](http://ohgyun.com/587)