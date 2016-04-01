JSX는 XML과 비슷한 JavaScript 문법 확장. 기본적으로 JavaScript 문법에 가깝다고 생각하면 된다.

## JSX
- 이벤트 핸들링은 마크업에 인라인으로 on이벤트=핸들러표현 으로 지정. ```<div onClick={this.toggleDetails.bind(this)}>```
- 태그 속성은 캐멀케이스로 쓴다 (Camel-Cased)
- 모든 요소들은 닫혀있어야 한다 (XHTML 같이)
  - `<br>`->`<br/>`
  - `<img>`->`<img/>`
- 속성(attribute) 이름은 실제 HTML 속성이 아니라 React DOM API 속성이다.
  - CSS className 을 지정하는 HTML 속성 class 는 className 으로 써야 한다 
  - `<div className="css-clss"></div>`
- 반환하는 엘리먼트는 단일한 노드여야 한다. (자바스크립트의 return 은 오직 하나의 값만 반환할 수 있기 때문)
  - `return (<h1>test</h1><h2>test</h2>)` (X)
  - `return (<div><h1>test</h1><h2>test</h2></div>)` (O)
- 조건문
  - `{if (condition) { "value" }}` 형태로 인라인으로 쓸 수는 있지만 권장하지 않는다
  - 간단한 조건이라면 3항연산을 사용하거나 `<div className={condition ? "a" : "b"}></div>`
  - 아예 조건문을 밖으로 빼서 활용할 것을 권함 

    ```javascript
       let className;
       if (condition) {
          className = "a";
       }
       return (<div className={className}></div>)
    ```
- 줄바꿈 문자는 공백으로 표현하지 않는다. 명시적으로 공백을 넣으려면 `{" "}` 형태로 빈 문자열을 삽입
- 주석은 `//line` 또는 `/* block */` 형태로 자바스크립트 주석과 동일한 문법
- `{함수(변수)}` 처럼 동적인 결과도 포함할 수 있다
  - `dangerouslySetInnerHTML={{__html: '<some>HTML</some>'}}` 을 이용하면 직접 innerHTML 을 설정할 수도 있다 

## JSX 를 사용하지 않는 경우
[React.createElement](https://facebook.github.io/react/docs/glossary-ko-KR.html)('nodeName', objAttributes, 'content string') 또는
`React.createElement('nodeName', objAttributes, childElement1, childElement2 ...);` 형태로 직접 JavaScript 구문을 이용해 Virtual DOM 을 생성/제어할 수 있다.

팩토리를 사용할 수도 있고 `React.DOM.form({}, React.DOM.input({}), React.DOM.input({}) ...);`
필요하다면 직접 팩토리를 만들수도 있다.

## 스타일 지정
elementNode.style 에 지정할 수 있는 key-value 형태의 객체를 style attribute 에 지정해줄 수 있다.
```javascript
let st = {width: 100, height: 30, backgroundColor: '#f00'};
return (<div style={st}></div>)
```

## 폼 활용 예
- `<input>`에 onChange 이벤트 핸들러에서 this.setState() 를 호출하여 상태제어
- `<textarea>`는 `<textarea>String</textarea>`가 아닌 `<textarea value="String"/>`으로 표현한다.
- `<select>`에서 기본 선택된 값은 option 태그에 selected 속성을 넣는 대신 select 에 value attribute 로 지정
   - `<select><option value="A" selected>String A</option></select>` (X)
   - `<select value="A"><option value="A">String A</option></select>` (O)
- submit 이벤트 핸들러에서 각 필드 값은 evt.target[fieldname].value 형태로 접근

## Virtual DOM Under the Hood
DOM 트리의 노드를 비교할 때 
- 두 노드가 서로 다른 타입이면(div vs. span): React 는 서로 다른 두 서브트리로 취급, 이전의 노드를 버리고 새로운 노드를 빌드하여 삽입할 것이다. 이 로직은 사용자정의 컴포넌트(custom components)도 동일하다.
- 두 노드가 서로 같은 타입이면:
  - DOM 엘리먼트인 경우: attributes/styles 만 바꾸고 엘리먼트 트리에서의 변화는 없다.
  - 사용자정의 컴포넌트인 경우: 컴포넌트를 교체하지 않고 새로운 속성(properties)를 현재 마운트 된 컴포넌트에 보낼 것이다. 이 작업은 컴포넌트의 render()를 다시 호출하는 결과를 가져올 것이다.

## Refs
왠만하면 실제 DOM을 직접 건드리지 마라. 분명 React model 안에서 충분히 깔끔한 방법이 있을테니 직접 건드리기 전에 두번 세번 생각해라. 그러고도 굳~이 꼭 해브투 슈드비 맘대로 수정해야만 한다면 ref 속성으로 실제 DOM 엘리먼트의 레퍼런스를 얻어서 조작할 수 있다.
```javascript
<input ref="myInput">

let input = this.refs.myInput;
console.log(input.value, input.getBoundingClientRect());
```

## 요약
React는 가상 DOM을 구현하여, 실제 DOM의 변화를 최소화하는 방향으로 DOM노드 조작을 내부적으로 최적화했다.(React 의 DOM 추상화)
되도록 JSX 및 가상 DOM 을 활용하여 마크업/DOM트리를 구성하고 제어하는 것이 빠른 성능을 얻을 수 있을 것이다.

## 참조링크
- [dangerouslySetInnerHTML](https://facebook.github.io/react/tips/dangerously-set-inner-html.html)
- [JSX 깊이보기](https://facebook.github.io/react/docs/jsx-in-depth-ko-KR.html)
- [JSX Gotchas](https://facebook.github.io/react/docs/jsx-gotchas-ko-KR.html)