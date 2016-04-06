# Isomorphic Applications
* 코드가 client와 server 간 공유해서 사용
* (주로 페이지의 시작 때) server side에서 HTML을 작성하여 client에게 전달 하므로 더 빠르게 완성된 화면을 볼 수 있으며,
  client side 에서 HTML을 작성 할 때는 사용자 반응에 더 빠르게 반응 할 수 있어 두 가지 장점을 모두 취할 수 있음.

***

`본 문서에서 사용하는 코드는 전체 코드의 일부분으로, 전체 코드는 https://github.com/studye/react/tree/master/day05/Chapter8에서 볼 수 있습니다.`

### 1. ejs 기초 예제
ejs는 node js 에서 사용하는 여럿 template engine 중 하나로 (그외 handlebars등..), 간략한 사용법에 대해 살펴 봅니다.

**index.ejs**
```html
<h1><%= message %></h1>
```

**server.js** (node js 파일)
```javascript
app.get('/', (request, response) => { // 사용자의 요청에 의한 index 페이지 반환.
  response.render('index', {message: 'Hello World'}); // message 에 'Hello World' 문자열 할당.
});
```
단순 문자열 치한 기능 외에도 loop, condition 등 다양한 기능이 있지만, 
여기서는 위와 같은 단순 문자열 치환 기능에 대해 살펴보고 넘어 갑니다.

### 2. nodejs에서 react 사용하기

[ReactDOMServer.renderToString](https://facebook.github.io/react/docs/top-level-api.html#reactdomserver)

React element를 HTML 문자열로 변환해 줍니다.
단순한 HTML로 변경되지는 않고, data-reactid 등 react에서 사용하는 attribute가 추가된 HTML로 변환합니다.
**이 함수로 변환된 HTML에 대해서는 browser에서 ReactDOM.render를 불렀을 때, HTML을 다시 작성하지 않고 event만 추가 합니다.** 

사용 예)

index.ejs
```html
<div id="root"><%= content %></div>
```

server.js
```javascript
import { renderToString } from 'react-dom/server'; // renderToString 함수 불러오기
//일부 중략
const contacts = JSON.parse(fs.readFileSync('./contacts.json', 'utf8')); //화면에 출력할 데이터
const ContactsAppFactory = React.createFactory(ContactsApp); // react component 생성

app.get('/', (request, response) => {
  let componentInstance = ContactsAppFactory({contacts: contacts}); // react element 생성
  response.render('index',{
    content: renderToString(componentInstance) // 변환된 HTML 문자열을 ejs 파일 내 '<%= content %>' 문자열과 치환
  });
```

### 3. browser에서도 동일한 component 사용하기
이 문서에서는 browser에서 HTML을 작성하는 과정을 두 가지로 보여 줍니다.

1. `<script type="application/json">출력하려는 데이터</script>` script tag내에 json데이터를 삽입하고 이를 browser에서 읽어 render 수행.
2. browser에서 필요시에 ajax로 데이터를 요청해 render 수행.

이번 단락에서는 첫 번째 방법으로 예제를 보입니다.

index.ejs
```html
<div id="root"><%= content %></div>

//추가 되는 코드
<script id="initial-data" type="application/json">
        <%- reactInitialData %>  // 이 위치에 nodejs에서 출력할 데이터(json형식)을 삽입 합니다.
</script>
<script type="text/javascript" src="bundle.js"></script> // browser에서 필요로 하는 react 등 을 bundle화 한 코드
```

server.js
```javascript
const contacts = JSON.parse(fs.readFileSync('./contacts.json', 'utf8')); //화면에 출력할 데이터

app.get('/', (request, response) => {
  let componentInstance = ContactsAppFactory({contacts: contacts});
  response.render('index',{
    reactInitialData: JSON.stringify(contacts), // browser에서 사용할 데이터를 HTML내에 삽입
    content: renderToString(componentInstance)
  });
```

browser.js
```javascript
let initialData = document.getElementById('initial-data').textContent; // 삽입된 데이터 읽어오기
if (initialData.length > 0) {
  initialData = JSON.parse(initialData);
}

// React Element render.
render(<ContactsApp contacts={initialData} />, document.getElementById('root'));
```

정리하면, 
nodejs에서 HTML에 데이터 삽입. => 삽입된 데이터를 React Element에 넘김 => render

**위에서 적었지만, 이미 nodejs에서 HTML을 작성 하였기 때문에 browser에서 HTML을 다시 작성하지는 않는다고 합니다. 이게 isomorphic app으로서 react의 성능향상 키 포인트인듯 합니다.**

### 4. Routing
이번 단락에서는 routing을 하는 방법에 대한 자세한 설명은 생략하고,
isomorphic을 사용해 routing을 구현 함으로 어떻게 사용자 경험을 향상 시킬 수 있는지에 대해 설명 합니다.

sample.com/, sample.com/a 라는 두 개의 페이지를 가진 web application이 있다고 가정 했을 때,
일반적인 방식인 JSP, EJS 등 을 사용해 server에서 HTML을 작성하는 방식은 처음 불러오는 반응은 빠르지만 다른 페이지로 넘어 갈 때 SPA 방식 보다는 사용성이 떨어집니다.
하지만 SPA는 처음 방문 했을 때의 사용성이 떨어지죠.

그런데 isomorphic react를 사용해 routing을 구현하면 위 두 단점을 보완 가능 합니다.

간략하게 동작 방식을 설명하면 다음과 같습니다.
* 사용자가 url을 입력한 경우(http get요청)는 server에서 온전한 HTML을 만들어 응답합니다.
* 사용자가 url을 입력하지 않은 경우(user interaction을 browser에서 routing한 경우)는 ajax로 data를 가져와 React로 browser에서 render 합니다.
* 여기서 어떤 url로 사용자가 먼저 접근하는지는 중요하지 않습니다. (index페이지만 nodejs가 만들고 다른 페이지는 browser에서 만들면 애매한 isomorphic application이 되겠죠.)

이를 위해 React Application의 Component 에는 아래와 비슷한 코드가 들어 갑니다.
```javascript
componentDidMount() {
  if (!this.props.data) { // 1) nodejs에서 HTML을 작성 하지 않았고, 필요한 데이터를 props로 넘겨 주지 않은 경우 입니다.
     // 부모로 부터 넘겨 받은 데이터가 없다면, ajax요청을 통해 data 받음.
     App.requestData().then(contacts => {this.setState({data})}); 
  } else { // 2) nodejs에서 이미 HTML을 작성 하였고, 해당 데이터를 props로 넘겨 준 경우 입니다.
    // do nothing.
  }
}

render() {
  return (
    <div> // 부모로 부터 혹은 ajax 요청을 통해 받은 데이터를 render.
      <List contacts={this.props.data || this.state.data}/>
    </div>
)}
```

여타 nodejs 및 brower에서 동작하는 코드는 지면 관계상 생략합니다.

 사용자가 url을 직접 입력한 경우(http get요청)는 위 코드에서 2번 과정을 거칩니다. 그렇지 않은 경우는 1번 과정을 거치고요.
nodejs와 browser에서 react코드를 공유 함으로서 좋은 것은 1번 과정을 거치는 url과 2번 과정을 거치는 url을 구분 할 필요가 없다는데에 있습니다.

 다시 sample.com/, sample.com/a 로 돌아 가서, 사용자가 '/'로 먼저 접근하면 '/' 페이지는 nodejs에서 render를 해 빠르게 보여 주고 user interaction을 통해 '/a'로 접근하면 ajax로 부드럽게 넘어 갈 수 있습니다. 
그 반대의 경우도 동일하게 성립합니다. 
 이런것이 (손쉽게) 가능한 이유는 위에도 언급했듯이 nodejs - browser간 코드를 공유하기 때문입니다.

### 정리하며..
 사실 (이 wiki내에서의) 3단락 까지는 isomorphic react가 어떤 장점을 가지는지 선뜻 이해가 가지 않았습니다.
저는 routing을 하면서 조금 씩 느낌이 왔습니다. 아, 써봐야 겠다..
 그리 중요한 부분을 코드 10줄도 안되게 써놔서 민망하네요.(_._)
 Pro React 책에 있는 코드를 조금 수정하여 https://github.com/studye/react/tree/master/day05/Chapter8 에 올려 놨으니 직접 돌려 보시면서 수정해 보시고 하면 더 쉽게 와 닿지 않을까 합니다. :D

