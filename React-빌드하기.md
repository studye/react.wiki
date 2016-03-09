# React 빌드하기

## Babel을 이용한 build

**Babel을 이용하여 react 소스를 js소스로 변환하는 방법**

> `npm install babel-cli` // babel comand 사용을 위해 babel-cli 설치  
`npm install babel-preset-react` // react -> js 변환 plugin 설치   
`babel --presets react "src" -- out-dir "build"` // 변환  

**ES2015 문법을 같이 사용한 경우의  변환 방법**
> `npm install babel-preset-es2015` // es2015 -> js 변환 plugin 설치  
`babel --presets react,es2015 "src" --out-dir "build"` // "react,es2015" 콤마 사이에 공백이 있으면 안됨.  

**간편하게 .babelrc 설정 파일을 이용하는 방법**

> // 다음과 같이 .babelrc 파일을 만든다.  
`{  
  "presets": ["react", "es2015"]  
 }`  
 `babel "src" --out-dir "build"` // 이제 preset 옵션을 생략할 수 있다.
 
 ---
 ##Babel + Webpack을 이용한 build
 
 webpack을 이용할 때 좋은 점 중의 하나는 build시 의존성을 자동으로 확인하여 적절하게 bundle.js를 만들어 준다.
 
 > // babel core와 loader 그리고 webpack을 설치해 준다.  
 // babel-cli는 설치 하지 않아도 된다.  
 `npm install babel-core babel-loader webpack`  
 // es2015와 react preset을 설치해 준다.  
 // 그리고 react와 react-dom도 설치해 준다.  
 `npm install babel-preset-es2015 babel-preset-react react react-dom`  

필요한 파일을 모두 설치하였으면 이제 .babelrc 파일을 만든다.

>// webpack에서 babel 실행 시 이 설정 파일을 참조한다.  
`{
  "presets": ["es2015", "react"]
}`
  
  다음으로 webpack.config.js 파일을 만들어 준다.
  
<script src="https://gist.github.com/denzelsN/ddaa4b59b616987e7030.js"></script>


```javascript
var path = require('path');

const PATHS = {
    src: path.join(__dirname, 'src'),    // 소스 파일은 src 폴더에 
    build: path.join(__dirname, 'build') // 변환 후 파일은 build 폴더에 
};
module.exports = {
    entry: PATHS.src,
    resolve: {
        extensions: ['', '.js', '.jsx']
    },
    output: {
        path: PATHS.build,
        filename: 'bundle.js'
    },
    module: {
        loaders: [{
            test: /\.jsx?$/,
            loaders: ['babel'],
            include: PATHS.src
        }]
    }
};
```
  
  앞서 webpack을 global로 설치했다면 `$webpack` command를 실행하여 바로 빌드할 수 있다.  
  local로 설치했다면 ( ./node_modules/.bin/webpack )
  package.json에 다음과 같은 설정을 추가한다.
  
  > ...
  `scripts: {
    "build": "webpack"
    }`,
    ...
    
이제 `npm run build` command로 webpack을 실행 시킬 수 있다.    