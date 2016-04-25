### Reference ###
* https://auth0.com/blog/2016/03/23/intro-to-immutable-js/
* http://jlongster.com/Using-Immutable-Data-Structures-in-JavaScript

### Immutable.js
* comes from Facebook and is one of the most popular implementations of immutable data structures
* All updates return new values, but internally structures are shared to drastically reduce memory usage
* "reference equality," where you can simply just compare pointers. 
"value equality," where you can check if two objects are identical by doing obj1.equals(obj2)
When things are immutable, you treat objects as just values.
* Immutable.js uses value equality for identities of objects. Anywhere that it wants to check if objects are the same, it uses value equality.
```
let map = Immutable.Map();
map = map.set(Immutable.Map({ x: 1, y: 2}), "value");
map.get(Immutable.Map({ x: 1, y: 2 })); // -> "value"
```