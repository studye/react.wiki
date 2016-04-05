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

**위에서 설명 하였지만, 이미 nodejs에서 HTML을 작성 하였기 때문에 browser에서 HTML을 다시 작성하지는 않는다고 합니다. 이게 isomorphic app으로서 react의 성능향상 키 포인트인듯 합니다.**

continue... 