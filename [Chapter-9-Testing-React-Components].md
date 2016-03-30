### 첫번째 예제 실행 방법
// 추가 설치  
`npm install --save-dev babel-core babel-preset-es2015`  

// .bablerc 파일 생성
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