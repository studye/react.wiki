http://jsperf.com/plain-js-vs-immutable-vs-mori/2

http://jlongster.com/Using-Immutable-Data-Structures-in-JavaScript


Structural Sharing

All updates return new values, but internally structures are shared to drastically reduce memory usage 


오래된 객체들을 최대한 재활용.
- DAG(Directed Acyclic Graph) 구조로 구현.
Acyclic은 단방향 참조. 자식노드는 부모를 참조하지 않는다.

오래된 객체와 새로운 객체를 동시에 유지.
Trie를 사용하면 리스트를 key와 value로 처리할 수 있다.
IndexTrie는 리스트와 동일하게 처리할 수 있다. 하지만 더 빠르다.
HashTrie는 맵과 동일하게 처리할 수 있다. 하지만 더 빠르다.

Mori는 무엇인가?