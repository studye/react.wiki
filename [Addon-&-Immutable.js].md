
### Mutation? Immutability? ###
* What is a mutation?
    * Mutations are in-place changes to data or the data structures that contain it.
    * Visible mutations 
        * either modify the data or the data structure that contains it in a way that can be noted by outside observers through the API
    * Invisible mutations 
        * changes that cannot be noted through the API 
        * caching data structures are a good example of this
        * invisible mutations can be considered side-effects

* What is immutability?
    * after data being instanced: no mutations are allowed
    * makes a copy of such data and data structures whenever a change is required
    * note that we are already using something similar such as Array.map
    * 여기서 궁금증
        * clone 하는 작업이 원본을 수정하는 것보다 시간이 많이 걸리지 않나? => 물론 오래 걸린다. 
        * but, O(n)에 해당하는 시간이고 그것이 절대 너의 application에 이 연산이 병목이 되지 않는다.
        * 그리고 바뀌지 않는 구조는 최대한 재활용 한다. - structual sharing
  ![](https://cdn.auth0.com/blog/immutablejs/tree.svg)
    * benefits 
        * Locking for multithreading is no longer a problem: as data cannot change, no locks are needed to synchronize multiple threads.
        * Persistence (another key concept explored below) becomes easier.
        * Copying becomes a constant-time operation: copying is simply a matter of creating a new reference to the existing instance of a data structure.
        * deep value comparisons can become reference comparisons = interning 
    *  YOU ARE ALREADY USING AN IMMUTABLE DATA STRUCTURE: STRINGS
        * Strings in JavaScript are immutable. All methods in the String prototype perform either read operations or return new strings.
      ![](https://cdn.auth0.com/blog/immutablejs/interning.png)
    * IMMUTABILITY AND OBJECT.FREEZE()
        * force certain constraints on objects and data. `Object.freeze()` marks all properties as immutable

* Persistence
   * possibility of keeping older versions of a data structure after a new version is constructed.
   * add, push, map ...
   * Perform
ing a full copy of the whole data structure is therefore suboptimal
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
* provides many Persistent Immutable data structures including: 
    * List : https://facebook.github.io/immutable-js/docs/#/List
    * Stack : https://facebook.github.io/immutable-js/docs/#/Stack
    * Map : https://facebook.github.io/immutable-js/docs/#/Map
    * OrderedMap : https://facebook.github.io/immutable-js/docs/#/OrderedMap
    * Set : https://facebook.github.io/immutable-js/docs/#/Set
    * OrderedSet : https://facebook.github.io/immutable-js/docs/#/OrderedSet
    * Record : https://facebook.github.io/immutable-js/docs/#/Record
* These data structures are highly efficient on modern JavaScript VM
* Implementation : trie (https://www.youtube.com/watch?v=I7IdS-PbEgI&feature=youtu.be)
  이미지
* Lock free, Concurrency, removes complexity (object observe, dirty bit check)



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