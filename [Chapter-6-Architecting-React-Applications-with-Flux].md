# Flux 

- React의 중심철학은 한방향의 Data flow.
- 그러나 중첩되고 복잡한 Application 을 구현시에 이런 철학을 지켜내기는 어려움.
- React의 Tree 구조에서 하위 노드로의 props 전달을 위해서는 많은 단계의 callback 함수를 생성 처리해야함.
- Application 이 커짐에 따라 어떻게 React 컴포넌트 트리 구조간의 Callback 관리와 Data 전달및 접근을 효과적인 처리에 대한 해답.

# Flux Achitecture
- Facebook에서 Application achitectural guideline 으로 제시.
- React와 별개의 구조. React에 종속적이지 않다?
- Flux의 포인트는 Application의 Data 의 흐름을 한방향으로 유지 시켜주는것 

![](https://facebook.github.io/flux/img/flux-simple-f8-diagram-explained-1300w.png)

## Store
- Data를 View 에 전달 하는 역할.
- 현재 Application의 상태값을 저장하고 있고 이를 반환만 해준다.
- Black Box 로 되어 있고 Data를 접근 하는 부분만 공개되어있다.
- Store에서 Event를 통하여 View의 데이터를 갱신.
- Action 에 대한 처리 정의.
- Data 갱신.

```javascript
import {EventEmitter} from 'fbemitter';
import AppDispatcher from './AppDispatcher';
import Constants from './Constants';

const UPDATE_EVENT = "update";
let __emitter = new EventEmitter();
let jobList = [];

let DoStore = {
	
	getState(){
		return jobList;
	},	
	addLitener(callback){
		return __emitter.addListener(UPDATE_EVENT, callback);
	}
	
};

DoStore.dispatchToken = AppDispatcher.register((action) => {
		switch(action.type){
			case Constants.DO_CREATE :
				jobList = [];
				__emitter.emit(UPDATE_EVENT);
				break;
			case Constants.DO_INSERT :
				jobList.push(action.job);
				__emitter.emit(UPDATE_EVENT);
				break;
			case Constants.DO_DELETE :
				jobList = jobList.filter(function(val, index){
					return index !== action.jobIndex;
				});
				__emitter.emit(UPDATE_EVENT);
				break;
		}
	});

export default DoStore;
```

## Action
- Appication의 동작을 정의.
- Click 이나, Ajax, Socket 이벤트 등등의 동작.
- 모든 액션은 type 과 옵션 payload 로 구성된다.
- dispatcher 를 통해 Store 에 Data를 전달.

```javascript
import AppDispatcher from './AppDispatcher';
import Constants from './Constants';

let DoAction = {

	createList(){
		AppDispatcher.dispatch({
			type : Constants.DO_CREATE
		});
	},

	createDo(jobStr){
		AppDispatcher.dispatch({
			type : Constants.DO_INSERT,
			job : jobStr
		});
	},

	deleteDo(jobIndex){
		AppDispatcher.dispatch({
			type : Constants.DO_DELETE,
			jobIndex : jobIndex
		});
	}
};

export default DoAction;
```

## Dispatcher
* Action 과 Store를 연결하는 중개자.
* 여러 Store 사이의 순서를 제어.
* 비동기의 여러 Store 동작이 필요할때 처리순서에 대한 제어를 수행.
* Action 별 Callback 에대한 등록.
 * Store당 하나의 ID에 맵핑되는 Callback을 등록. 해당 Callback실행을 통해 Data 전달.

```javascript
import {Dispatcher} from 'flux';

class AppDispatcher extends Dispatcher{
	dispatch(action = {}){
		console.log("DISPATCH", action);
		super.dispatch(action);
	}
}

export default new AppDispatcher();
```




## View 
- Store의 State 데이터를 사용하여 View 를 그려줌.
- React Component
- Store의 이벤트 리스너 등록.

```javascript
import React, { Component } from 'react';
import { render } from 'react-dom';
import DoStore from './DoStoreExStore';
import DoAction from './DoAction';

class App extends Component {
	constructor(){
		super(...arguments);
		DoAction.createList();
		this.state = {
			jobList : DoStore.getState()
		};
	}
	
	componentDidMount(){
		this.storeSubscription = DoStore.addListener(data => this.handleStoreChange(data));
	}

	componentWillMount(){
		if(this.storeSubscription){
			this.storeSubscription.remove();
		}
	}

	handleStoreChange(){
		this.setState({jobList : DoStore.getState()});
	}

	_createJob(event){
		DoAction.createDo(this.refs.text.value);
		this.refs.text.value = "";
	}
	_deleteJob(event){
		event.preventDefault();
		let index = event.target.getAttribute("data-index");
		DoAction.deleteDo(Number(index));
	}
	_getJobList(){
		const jobList = this.state.jobList;

		return jobList.map((job, index) => {
			return (<li key={ index }> {job} <span><a href="#" data-index={ index } onClick={ this._deleteJob.bind(this) }>Delete</a></span></li>)
		});
	};
	

	render(){
		return (
			<div>
			<header>ToDO App</header>
		<span>do Action : </span><input type="text" ref="text" name="job"/> <button onClick={ this._createJob.bind(this) }>Insert</button>
		<ul>
			{ this._getJobList() }			
		</ul>
			</div>
		);
	}
}


render(<App />, document.getElementById('root'));
```

# Flux Util
 
## Store
- flux 기본 Store 구조 구현 
- EventEmitter 내장.
- __onDispatch 함수 구현을 통해  Dispatcher 등록.

## Reduce Store
* 특별한 종류의 Store
* reduce 라는 함수를 통해 현재의 State 를 재구성
* 몇가지 state에 대한 제약 사항이 따름
* Single primitive values
 * Array primitive (ex [1,2,3,4])
 * Object primitive (ex { name : "sshyun", age : "38"})
 * React immutable helper들을 사용하여 만든 중첩 Object.

## Map Store
- ReduceStore 의 변종.
- Single Value 대신 key / value Store 를 지원.

## Container
* Store 의 변경에 따라 App 의 state 를 자동으로 업데이트 해주는 Continer
* APP pure 한 Container 역할
 * create {pure : true} 옵션.
 * UI Rendering은 하지 않음.
* 어떤 Props 에도 접근이 불가.
* Store의 Event Listening 자동 처리.
* WillMount / Unmount시의 동작 내장.


# Asynchronous Flux

- React에서는 Ajax 처리와 같은 비동기 처리를 Dispatcher 에 waitFor 함수를 사용해서 실행 순서를 보장한다.
```javascript
var flightDispatcher = new Dispatcher();

// Keeps track of which country is selected
var CountryStore = {country: null};

// Keeps track of which city is selected
var CityStore = {city: null};

// Keeps track of the base flight price of the selected city
var FlightPriceStore = {price: null};

CountryStore.dispatchToken = flightDispatcher.register(function(payload) {
  if (payload.actionType === 'country-update') {
    CountryStore.country = payload.selectedCountry;
  }
});

CityStore.dispatchToken = flightDispatcher.register(function(payload) {
  if (payload.actionType === 'country-update') {
    // `CountryStore.country` may not be updated.
    flightDispatcher.waitFor([CountryStore.dispatchToken]);
    // `CountryStore.country` is now guaranteed to be updated.

    // Select the default city for the new country
    CityStore.city = getDefaultCityForCountry(CountryStore.country);
  }
});

FlightPriceStore.dispatchToken =
  flightDispatcher.register(function(payload) {
    switch (payload.actionType) {
      case 'country-update':
      case 'city-update':
        flightDispatcher.waitFor([CityStore.dispatchToken]); // CityStore 에서 처리후에 다음 단계 실행.
        FlightPriceStore.price =
          getFlightPriceStore(CountryStore.country, CityStore.city);
        break;
  }
});
``` 



