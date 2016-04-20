# Redux 
* 상태예측 컨데이너
* Flux의 구조를 변경해서 구현.
* Dan Abramov(Facebook) 개발
* http://dobbit.github.io/redux/index.html

# 목적
* javascript App 구현시 복잡한 UI에 따라 많은 상태들을 유지해야하는 이슈가 생김
 * 수많은 UI.. 수많은 상태..
 * UI 상태가 변경되면 Data 변경..Data변경하면 UI상태 변경...
 * 3가지 이상의 화면이 연동될경우 상태 지옥에 빠짐
* React : 뷰레이어의 비동기 동작을 제거. 그러나 Data 변경에 대해서는 관여하지않음
* Redux는 상태 변화가 일어나는 시점에 제약을 두어 상태 변화를 예측 가능하게 만들고자 시도
 * 즉 Data의 관리 부분까지 제어하여 일관된 데이터흐름과 정확한 상태변경유도.
 * 상태변경시점의 시점까지 제어하도록 함.

# 3가지 원칙
## 하나의 소스
* 스토어는 하나로만 사용.
* State 는 하나의 객체 트리 구조만을 지원.
```javascript
console.log(store.getState());

{
  visibilityFilter: 'SHOW_ALL',
  todos: [{
    text: 'Consider using Redux',
    completed: true,
  }, {
    text: 'Keep all state in a single tree',
    completed: false
  }]
}
```
## 상태는 읽기 전용
* 상태를 변화시키는 유일한 방법은 Action
* 뷰나 네트워크 콜백에서 결코 상태를 직접 바꾸지 못 한다는 것을 보장
* 모든 액션은 엄격한 순서에 의해 하나하나 실행
* 평범한 Object 객체
 * 기록 및 직렬화 테스트에 용이.
```javascript
store.dispatch({
  type: 'COMPLETE_TODO',
  index: 1
});

store.dispatch({
  type: 'SET_VISIBILITY_FILTER',
  filter: 'SHOW_COMPLETED'
});
```
## 변경은 순수 함수
* Reducer : 액션에 의해 상태 트리를 변경하는 순수함수
* 이전 상태와 액션을 받아 다음 상태를 반환하는 함수
* 새로운 상태 객체를 생성해서 반환
```javascript
function visibilityFilter(state = 'SHOW_ALL', action) {
  switch (action.type) {
  case 'SET_VISIBILITY_FILTER':
    return action.filter;
  default:
    return state;
  }
}

function todos(state = [], action) {
  switch (action.type) {
  case 'ADD_TODO':
    return [...state, {
      text: action.text,
      completed: false
    }];
  case 'COMPLETE_TODO':
    return [
      ...state.slice(0, action.index),
      Object.assign({}, state[action.index], {
        completed: true
      }),
      ...state.slice(action.index + 1)
    ];
  default:
    return state;
  }
}

import { combineReducers, createStore } from 'redux';
let reducer = combineReducers({ visibilityFilter, todos });
let store = createStore(reducer);
```

# Simple 예제
```javascript
import { createStore } from 'redux';

/**
 * 이것이 (state, action) => state 형태의 순수 함수인 리듀서입니다.
 * 리듀서는 액션이 어떻게 상태를 다음 상태로 변경하는지 서술합니다.
 *
 * 상태의 모양은 당신 마음대로입니다: 기본형(primitive)일수도, 배열일수도, 객체일수도, 
 * 심지어 Immutable.js 자료구조일수도 있습니다. 오직 중요한 점은 상태 객체를 변경해서는 안되며,
 * 상태가 바뀐다면 새로운 객체를 반환해야 한다는 것입니다.
 *
 * 이 예시에서 우리는 `switch` 구문과 문자열을 썼지만, 여러분의 프로젝트에 맞게 
 * 다른 컨벤션을 따르셔도 좋습니다.
 */
function counter(state = 0, action) {
  switch (action.type) {
  case 'INCREMENT':
    return state + 1;
  case 'DECREMENT':
    return state - 1;
  default:
    return state;
  }
}

// 앱의 상태를 보관하는 Redux 스토어를 만듭니다.
// API로는 { subscribe, dispatch, getState }가 있습니다.
let store = createStore(counter);

// 업데이트를 직접 구독하거나 뷰 레이어에 바인딩할수 있습니다.
store.subscribe(() =>
  console.log(store.getState())
);

// 내부 상태를 변경하는 유일한 방법은 액션을 보내는 것뿐입니다.
// 액션은 직렬화될수도, 로깅할수도, 저장할수도 있으며 나중에 재생할수도 있습니다.
store.dispatch({ type: 'INCREMENT' });
// 1
store.dispatch({ type: 'INCREMENT' });
// 2
store.dispatch({ type: 'DECREMENT' });
// 1
```

# Flux 와의 차이점
## Store는 하나이다
* Flux의 Dispatcher 는 여러개의 Store를 허용.
* 이는 하나의 App이 여러 State 로 썪여 있을 수 있음.
* Store 를 직접 구현에 따라 여러가지 구성이 가능
 * 하나의 Store에서 다른 Store의 정보를 변경하는 구조라면 데이터 흐름이 일관되지 않을수도 있음
 * 하나의 Action이 Dispatcher를 통해 여러 Store를 변경할수 도 있음.
* Redux는 이런 문제를 원천적으로 봉쇄 하기 위해 하나의 Store 만이 존재.
* Dispatcher 과정없이 Reducer 로만 구성하여 상태를 변경.

## 함수 조합의 구성
* Reducer 자체는 함수의 조합만으로 구성.
* 함수는 특정 형식이 아닌 일반 함수.
* Action 의 타입은 필수이지만, 타입외의 객체는 무엇이든지 가능.
* 기존의 State를 변경하는것이아닌, 새로 생성 하여 반환해야함. (Immutable)
 * Flux Util의 ReducerStore 와 동일한 특징

## 상태는 Reducer 에 의해서만 재생성
* 객체의 상태값은 중간에 변경될수 없다.
* Reducer 함수에서 상태는 기존 상태를 확장하여 재생성
* Store 에서 중간 변경의 과정이 없음.
* store의 dispatcher 과정에서 다른 동작을 할수 있는 Middlewear 방식을 제공.

# 생각 해볼 문제들
* 하나의 Store를 사용하여 복잡한 비즈니스 로직처리가 가능 할까?
* 전역 상태의 State와 React 지역 상태의 State의 모호함.
 * 모든 상태를 하나의 전역으로 구성하는것이 효율적일까?



