## Reconciliation Process
- React 컴포넌트의 state를 변경할때마다, rendering을 다시한다.
- React는 state를 반영한 UI의 Virtual DOM을 새로 만들고, 이를 이전 Virtual DOM과 비교한다.


### 1.Batching
- setState를 호출할때 바로 반영하지 않는다.
```js
/* 
 * ...
 * There is no guarantee that `this.state` will be immediately updated, so
 * accessing `this.state` after calling this method may return the old value. 
 * 
 * There is no guarantee that calls to `setState` will run synchronously,
 * as they may eventually be batched together.  You can provide an optional
 * callback that will be executed when the call to setState is actually
 * completed.
 */
ReactComponent.prototype.setState = function (partialState, callback) {
  this.updater.enqueueSetState(this, partialState);
  // ...
};

// updater
var ReactUpdateQueue = {
	enqueueSetState: function (publicInstance, partialState) {
	  // ...
	  var queue = internalInstance._pendingStateQueue || (internalInstance._pendingStateQueue = []);
	  queue.push(partialState);
	  enqueueUpdate(internalInstance);
	}
}
```
- React Component를 dirty 체킹하고, 일괄적으로 랜러딩하기 위해, 이벤트 루프를 이용한다.
```js
function enqueueUpdate(component) {
  // ...
  if (!batchingStrategy.isBatchingUpdates) {
    batchingStrategy.batchedUpdates(enqueueUpdate, component);
    return;
  }
  dirtyComponents.push(component);
}
```
- 이벤트 루프는 모든 이벤트 핸들러와 라이프 사이클 메소드를 체크하며 무기한 계속 유지한다.
- 이벤트 루프 하나당 딱 한번 DOM이 반영된다.


### 2.Sub-Tree Rendering
![](https://facebook.github.io/react/img/docs/should-component-update.png)  
> 녹색 : true, 빨강색 : false  
  https://facebook.github.io/react/docs/advanced-performance.html#shouldcomponentupdate-in-action  

- dirty 컴포넌트를 rerendering 한다. 이때. 해당 컴포넌트의 자식 컴포넌트 또한 rerendering 한다.
- `자식 컴포넌트의 변경이 없다하더라도 rerendering 한다.` 비효율적으로 보이지만, Virtual DOM이기 때문에 빠르다.
- 자식 컴포넌트의 rerendering을 미세 조정하기 위해서, `SCU(shouldComponentUpdate)`를 사용한다.
```js
// updateComponent
// 강제로 forceUpdate한 경우, shouldComponentUpdate가 구현되지 않은 경우, shouldComponentUpdate의 반환값이 true인 경우, 업데이트 대상이 된다.
var shouldUpdate = this._pendingForceUpdate || !inst.shouldComponentUpdate || inst.shouldComponentUpdate(nextProps, nextState, nextContext);
```
- React는 자식 컴포넌트를 rerendering 하기 전에 `SCU`를 물어본다. React는 `SCU`를 자주 요청한다. 따라서, SCU는 굉장히 가볍게 만들어야만 한다.

> SCU를 사용하는 것은 코드를 복잡하게 하고 디버깅이 어렵다. 때문에 정말 필요한 상황 (critical-path)에서 사용한다. 좋은 접근법은 성능 개선을 해야하는 부분을 프로파일해 보는 방법이다. 

## React의 성능을 결정 짓는 요소.
 - Virtual DOM의 비교 비용 `어떻게 하면 빠르게 비교할수 있나?` ==> `immutable.js`
   - 원리
      - 컴포넌트 다른 타입이 다르면... 
      - 동일 레벨별로 비교하여 다르면... `노드의 이동은 좌우로 변한다` 라는 전제.
      - 리스트인 경우, key 프로퍼티로 구분.
   - 참고 
      - https://facebook.github.io/react/docs/reconciliation.html
      - http://calendar.perfplanet.com/2013/diff/
      - https://youtu.be/iAJCdfgYQtw (25:00 ~ 31:20)
 - Virtual DOM을 비교할 필요가 없는 것은 하지 말자 ==> `SCU(shouldComponentUpdate)`




## React Perf
React 성능 프로파일이 가능한 add-on https://facebook.github.io/react/docs/perf.html
### 설치
```sh
npm install react-addons-perf --save-dev
```
### Method
- Perf.start() / stop() : 측정 범위 지정
- Perf.printInclusive() : 총 경과시간과 생성된 VirtualDOM instance 수 확인에 적합
- Perf.printExclusive() : 총 경과시간과 세부적인 정보 출력
  - exclussive : 컴포넌트 마운트에 관련된 시간은 포함되지 않는 시간
- Perf.printWasted() : UI랜더링이 아닌, VirtualDOM을 불필요하게 생성하여 비교한 시간
 `즉, SCU로 제어하면 개선할수 있는 시간`
- Perf.printDOM() : DOM 변경에 관한 정보. 
- Perf.getLastMeasurements() : 상세 정보가 배열로 반환

## 성능과 관련된 React add-on
### shallow-compare
https://facebook.github.io/react/docs/shallow-compare.html  
- props와 state를 비교하는 add-on
- props나 state값이 다른경우, true를 반환.
```js
function shallowCompare(instance, nextProps, nextState) {
  return (
    !shallowEqual(instance.props, nextProps) ||
    !shallowEqual(instance.state, nextState)
  );
}
```

### pure-render-mixin
https://facebook.github.io/react/docs/pure-render-mixin.html
- shallow-compare를 사용하여 SCU가 구현된 add-on
```js
var ReactComponentWithPureRenderMixin = {
  shouldComponentUpdate: function(nextProps, nextState) {
    return shallowCompare(this, nextProps, nextState);
  },
};
```
- render만 있는 컴포넌트에 사용하면, 성능향상에 도움이 됨.

> shallow equal : 키에 해당하는 value의 값을 비교
> - 1depth의 비교(키와 value비교)가 아닌, 2 depth이상의 비교인 경우, React Immutability Helper (https://facebook.github.io/react/docs/update.html) 나 immutable.js를 사용해야 한다.


## immutable.js 에 넘겨줄 이야기들.
http://jlongster.com/Using-Immutable-Data-Structures-in-JavaScript  
https://auth0.com/blog/2016/03/23/intro-to-immutable-js/
- Structural Sharing. 오래된 객체들을 최대한 재활용.
- DAG(Directed Acyclic Graph) 구조로 구현. Acyclic은 단방향 참조. 자식노드는 부모를 참조하지 않는다.
> All updates return new values, but internally structures are shared to drastically reduce memory usage 
- 오래된 객체와 새로운 객체를 동시에 유지.
- Mori는 무엇인가?
http://jsperf.com/plain-js-vs-immutable-vs-mori/2








