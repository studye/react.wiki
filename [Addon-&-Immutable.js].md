### Mutation? Immutability? ###
* What is mutation?
    * Mutations are in-place changes to data or the data structures that contain it.
    * Visible mutations 
        * either modify the data or the data structure that contains it in a way that can be noted by outside observers through the API
    * Invisible mutations 
        * changes that cannot be noted through the API 
        * caching data structures are a good example of this
        * invisible mutations can be considered side-effects

* Immutability?
    * 데이터 생성 후 mutation은 허용하지 않는다.
    * 데이터 변경이 필요한 경우, 새로운 복사본을 만든다.
    * 우리는 이미 immutable 구현을 사용하고 있다. (예, Array.map, String)
       ![](https://cdn.auth0.com/blog/immutablejs/interning.png)
    * 여기서 궁금증?
        * 복사본을 만드는 게 원본을 수정하는 것보다 시간이 많이 걸리지 않나? => 당연히(!) 오래 걸린다. 
  ![](https://cloud.githubusercontent.com/assets/877691/14807749/11136f82-0bba-11e6-9ee6-857d5c76a4fd.PNG)
        * 하지만(!) O(n)에 해당하는 시간이고 그것이 절대 당신의 어플리케이션에 병목이 될 수 없다.
        * 바뀌지 않는 구조는 최대한 재활용 한다. (= structual sharing)
  ![](https://cdn.auth0.com/blog/immutablejs/tree.svg)
    * 장점!
        * Locking for multithreading is no longer a problem: as data cannot change, no locks are needed to synchronize multiple threads.
        * Persistence (another key concept explored below) becomes easier.
        * Copying becomes a constant-time operation: copying is simply a matter of creating a new reference to the existing instance of a data structure.
        * Deep value comparisons can become reference comparisons (= interning)

* Persistence
   * possibility of keeping older versions of a data structure after a new version is constructed.
   * add, push, map ...
   * full copy of the whole data structure is therefore suboptimal
   * perform copies of only the data (and the parts of the data structure) that need to change.
   * Partially persistent
        * data structures are those which support modifications on its newest version and read-only operations on all previous versions of the data
   * Fully persistent  
        * data structures allow reading and writing on all versions of the data. Note that in all cases, writing or modifying data implies creating a new version of the data structure.
```
var list1 = Immutable.List.of(1, 2);
// We need to capture the result through the return value:
// list1 is not modified!
var list2 = list1.push(3, 4, 5);
list1 // List[1, 2]
list2 === list1 // false
```
### immutable.js ###
* Immutable data cannot be changed once created, leading to much simpler application development, 
* no defensive copying, and enabling advanced memoization and change detection techniques with simple logic
* provides many Persistent Immutable data structures including;
    * List : https://facebook.github.io/immutable-js/docs/#/List
    * Stack : https://facebook.github.io/immutable-js/docs/#/Stack
    * Map : https://facebook.github.io/immutable-js/docs/#/Map
    * OrderedMap : https://facebook.github.io/immutable-js/docs/#/OrderedMap
    * Set : https://facebook.github.io/immutable-js/docs/#/Set
    * OrderedSet : https://facebook.github.io/immutable-js/docs/#/OrderedSet
    * Record : https://facebook.github.io/immutable-js/docs/#/Record
* These data structures are highly efficient on modern JavaScript VM 
![](https://cloud.githubusercontent.com/assets/877691/14807752/197daad4-0bba-11e6-88ce-9562b2a81ab7.PNG)
* Getting Started
```
npm install immutable
```
```
var Immutable = require('immutable');
var map1 = Immutable.Map({a:1, b:2, c:3});
var map2 = map1.set('b', 50);
map1.get('b'); // 2
map2.get('b'); // 50
```
* it's important to use the `Immutable.is()` function or `.equals()` method to determine value equality instead of the `===` operator which determines object reference identity.
```
var map1 = Immutable.Map({a:1, b:2, c:3});
var map2 = map1.set('b', 2);
assert(map1.equals(map2) === true);
var map3 = map1.set('b', 50);
assert(map1.equals(map3) === false);
```
* Converts back to raw JavaScript objects.
```
var deep = Immutable.Map({ a: 1, b: 2, c: Immutable.List.of(3, 4, 5) });
deep.toObject() // { a: 1, b: 2, c: List [ 3, 4, 5 ] }
deep.toArray() // [ 1, 2, List [ 3, 4, 5 ] ]
deep.toJS() // { a: 1, b: 2, c: [ 3, 4, 5 ] }
JSON.stringify(deep) // '{"a":1,"b":2,"c":[3,4,5]}'
```

### Immutable Data and React ###
* Flux stores contains mutable data
```
var todos = {};
var ToDoStore = createSotre({
    getAll() { return todos; }
});
Dispatehr.register(action => {
    if (action.actionType === "create") {
        var id = createGUID();
        todos[id] = {
            id: id,
            complete: false,
            text: action.text.trim()
        };
        TodoStore.emitChange();
    }
})

var TodoApp = React.createClass({ ... });
```
* user immutable and enhance performance
```
import { Map, OrderedMap } from "immutable";
var todos = OrderedMap();

var ToDoStore = createSotre({
    getAll() { return todos; }
});
Dispatehr.register(action => {
    if (action.actionType === "create") {
        var id = createGUID();
        todos = todos.set(id, Map({
            id: id,
            complete: false,
            text: action.text.trim()
        }));
        TodoStore.emitChange();
    }
})

var TodoApp = React.createClass({ ... });
```
* Bonus: history 구현에 유리함
```
import { Map, OrderedMap } from "immutable";
var todos = OrderedMap();
var history = [];

var ToDoStore = createSotre({
    getAll() { return todos; }
});
Dispatehr.register(action => {
    if (action.actionType === "create") {
        var id = createGUID();
        history.push(todos);
        todos = todos.set(id, Map({
            id: id,
            complete: false,
            text: action.text.trim()
        }));
        TodoStore.emitChange();
    } else if (action.actionType === "undo") {
        if(history.length > 0) {
           todos = history.pop();
        }
    }
});

var TodoApp = React.createClass({ ... });
```

### Reference ###
* https://facebook.github.io/immutable-js/
* https://www.youtube.com/watch?v=I7IdS-PbEgI&feature=youtu.be
* https://auth0.com/blog/2016/03/23/intro-to-immutable-js/
* http://jlongster.com/Using-Immutable-Data-Structures-in-JavaScript