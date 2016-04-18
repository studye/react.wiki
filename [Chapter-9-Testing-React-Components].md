### Jest와 TestUtils
* [Jest](https://facebook.github.io/jest/)
  * Jasmine 기반.
  * React에 적합한 testing framework
  * 가짜 DOM을 만들어 테스트를 돌림( jsdom )
  * JSX를 잘 지원함(?)
* [TestUtils](http://facebook.github.io/react/docs/test-utils.html)
  * javascript testing framework에서 React 컴포넌트를 손쉽게 테스트 할 수 있도록 지원하는 Util
  
----------------
### Jest 로 테스트를 실행하려면...
* `package.json` 의 설정
````
  ...
  // jest의 configuration
  "jest": {
    "scriptPreprocessor": "<rootDir>/node_modules/babel-jest"
  },
  ...
````
* `__tests__` 폴더 
  * 테스트 파일들이 위치 할 기본 폴더

----------------

### 첫번째 예제 실행 방법 ( jest를 이렇게 쓴다 정도의 예제 )
* 책의 소스는 실행되지 않는다.

> // 기본 설치  
`npm install --save-dev babel-jest jest-cli`  
// 추가 설치 - babel-preset-es2015은 당장 필요한건 아님.
`npm install --save-dev babel-core babel-preset-es2015`  

// package.json의 [scriptPrepocessor](http://facebook.github.io/jest/docs/api.html#config-scriptpreprocessor-string)

// .bablerc 파일 추가 셋팅
```` javascript
{
    "presets": ["es2015"]
}

````
`sum-test.js`
````javascript
//jest.autoMockOff();  주석처리
jest.unmock('../sum'); // 대신 unmock 코드 추가
import sum from '../sum'; // import 구문 추가

describe('sum', function() {
    it('add 1 + 2 to equal 3', function() {
        //var sum = require('../sum'); // import 구문으로 대체
        expect( sum(1, 2) ).toBe(3);
    });
});
````

> jest.autoMockOff() ?   
 jest.unmock()? 

### React 컴포넌트의 테스트 예제

> // React 컴포넌트를 테스트하니 [TestUtils](http://facebook.github.io/react/docs/test-utils.html)를 추가로 설치한다.   
`npm install --save-dev react-addons-test-utils` 

* 소스는 [여기](https://github.com/studye/react/tree/master/day07-02)
* [renderIntoDocument](http://facebook.github.io/react/docs/test-utils.html#renderintodocument)
  * detached DOM node에 컴포넌트를 render
  * `let component = TestUtils.renderIntoDocument(<MyComponent/>);`

> 이건 뭐지 
  "unmockedModulePathPatterns": [  
      "<rootDir>/node_modules/react",  
      "<rootDir>/node_modules/react-dom",  
      "<rootDir>/node_modules/react-addons-test-utils",  
      "<rootDir>/node_modules/fbjs"  
    ]

* [scryRenderedDOMComponentsWithClass](https://facebook.github.io/react/docs/test-utils.html#scryrendereddomcomponentswithclass)
  * className을 가진 모든 component를 반환 
* [findRenderedDOMComponentWithClass](https://facebook.github.io/react/docs/test-utils.html#findrendereddomcomponentwithclass)
  * 하나만 반환
  * 결과가 여러개면 exception 던짐
* [scryRenderedDOMComponentsWithTag](https://facebook.github.io/react/docs/test-utils.html#scryrendereddomcomponentswithtag)
  * tagName을 가진 모든 component를 반환 
* [findRenderedDOMComponentWithTag](https://facebook.github.io/react/docs/test-utils.html#findrendereddomcomponentwithtag)
  * 하나만 반환
  * 결과가 여러개면 exception 던짐
* [scryRenderedComponentsWithType](https://facebook.github.io/react/docs/test-utils.html#scryrenderedcomponentswithtype)
  * componentClass와 같은 모든 component를 반환   
* [findRenderedComponentWithType](https://facebook.github.io/react/docs/test-utils.html#findrenderedcomponentwithtype)
  * 하나만 반환
  * 결과가 여러개면 exception 던짐

## Simulating Events
* 사용자 이벤트를 trigger 시킴.
* exam02
````
TestUtils.Simulate.change(
    TestUtils.findRenderedDOMComponentWithTag( checkbox, 'input' )
);
````
## Shallow Rendering
* 0.13 의 새로운 기능
* DOM node를 만들지 않고 컴포넌트의 virtual tree를 생성( object type의 )
* 장점
  * 객체 타입의 구조만 만드니 빠름
  * 하위 컴포넌트는 초기화 하지도 생성하지도 않음.
* 테스트 코드는 새로 짜야 함.
````
// exam03
// shallow.getRenderOutput()의 결과 
{ 
  '$$typeof': Symbol(react.element),
  type: 'label',
  key: null,
  ref: null,
  props: { children: [ [Object], 'Off' ] },
  _owner: null,
  _store: {} 
}
````

### React Shallow Test Utils
* 0.13, 0.14에서는 일부 기능이 동작 안함.
  * 컴포넌트의 mounted instance
  * TestUtils의 transversing and finding 함수
* 0.15에서는 지원할 예정인데 아직 안하고 있으니 `react-shallow-testutils`를 제공함.
  * Add-Ons: TestUtils.Simulate() now prints a helpful message if you attempt to use it with shallow rendering.
  * Shallow renderer now exposes getMountedInstance().
  * Shallow renderer now returns the rendered output from render().
* 0.15가 나왔으니 책의 예제는 무시하고 0.15를 이용하여 예제를 대체(해 볼 예정)