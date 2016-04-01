# Animation

## CSS Transition

```css
.button:hover {
  background-color: #ee2222;
  box-shadow: 0 4px #990000;
  transition: 0.5s;
}
```

## Keyframe Animation
```css
@keyframes pulsing-hear {
  0% {transform: none;}
  50% {scale(1.4);}
  100% {transform: none;}
}

.heart:hover {
  animation: pulsing-heart .5s infinite;
  transform-origin:center;
}
```

## React CSS TransitionGroup

mount/unmount 시점과 같은 컴포넌트 라이프 사이클 시점과 같은 특정 순간에 CSS 애니메이션을 유발

특정 시점에 css class 명을 규칙에 맞게 스와핑하는 정도의 역할이라고 보면된다.

### ReactTransitionGroup 적용해보기

#### 방법

animate 하려는 자식 element 를 ReactCSSTransitionGroup 으로 감싼다

```js
class AnimatedShoppingList extends Component {
  //..
  
  render() {
    let shoppingItems = this.state.items.map((item, i) => (
      <div key={item.id} className="item" onClick={this.handleRemove.bind(this, i)}>{item.name}</div>
    ));
    return(
      <div>
        <ReactCSSTransitionGroup transitionName="example"
                                 transitionEnterTimeout={300}
                                 transitionLeaveTimeout={300}
                                 transitionAppear={true}
                                 transitionAppearTimeout={300}>
          {shoppingItems}
        </ReactCSSTransitionGroup>
        <input type="text" value={this.state.newItem} onKeyDown={this.handleChange.bind(this)}/>
      </div>
    );
  }
}
```

#### 동작방식
  - 마운트와 언마운트 시점에 -enter, -enter-active 의 postfix 가 붙은 CSS 클래스명으로 대체

```css
.example-enter {
  opacity: 0;
  transform: translateX(-250px);
}

.example-enter.example-enter-active {
  opacity: 1;
  transform: translateX(0);
  transition: 0.3s;
}
```

  - enter, leave, appear 시점에 대해서 컨트롤 가능
    - componentDidMout (appear), componentDidUpdate(enter, leave) (TransitionGroup)

```js
ReactTransitionGroup = React.createClass({
//...
  componentDidMount: function() {
    var initialChildMapping = this.state.children;
    for (var key in initialChildMapping) {
      if (initialChildMapping[key]) {
        this.performAppear(key);
      }
    }
  }
});
```

# Drag & Drop

HTML5 drag and drop API 기반위에서 동작한다. HTML5 의 Drag & Drop 스펙이 구현된 브라우저 환경(PC)에서는 드래깅하는 대상에 대한 "drag preview" 처리, File 처리등을 처리해주기 때문이다.

(책에 없는 내용)
근데 React-Dnd 내부적으로는 `backend` 플러그인 구현 방식을 취하고 있다. 모든 브라우저에서 drag & drop API 를 지원하는 것이 아니기 때문에 내부적으로 DOM 이벤트를 내부 (Flux) 액션으로 변환하여 React 방식으로 처리할 수 있도록 정의해 놓고 플러그인 방식으로 구현체를 꼽아 쓰는 방식을 적용하는 것이다. 이런 구현체를 Dnd 에서는 back 라고 칭하고 있다.

참고로 책의 예제에서는 html5 backend 를 사용하고 있다.

## React DnD 오버뷰

higher-order component(HOC) 를 이용하여 구현

HOC?
  - 컴포넌트를 파라미터로 받고
  - 기능 확장 컴포넌트를 반환하는 함수

참고로 HOC 는 다음과 같은 형태로 구현되어 있다.
즉, 
  - 인자로 주어진 컴포넌트를 래핑
  - 추가적인 작업들을 처리하고
  - 추가 props 를 컴포넌트에 전달할 수 있게 하는 구현 형태

```js
function connectToStores(Component, stores, getStateFromStores) {
  const StoreConnection = React.createClass({
    getInitialState() {
      return getStateFromStores(this.props);
    },
    componentDidMount() {
      stores.forEach(store =>
        store.addChangeListener(this.handleStoresChanged)
      );
    },
    componentWillUnmount() {
      stores.forEach(store =>
        store.removeChangeListener(this.handleStoresChanged)
      );
    },
    handleStoresChanged() {
      if (this.isMounted()) {
        this.setState(getStateFromStores(this.props));
      }
    },
    render() {
      return <Component {...this.props} {...this.state} />;
    }
  });
  return StoreConnection;
};
```

## React DnD 의 3가지 HOC

  1. DragSource: "draggable"한 element 의 기능을 갖는 컴포넌트로 반환
  2. DropTarget: 드래그 된 element 를 처리하는 기능을 갖는 컴포넌트로 반환
  3. DragDropContext: Drag & Drop 이 동작하는 상위 컴포넌트를 wrapping 하여 반환

## React Sample 구현

3가지 컴포넌트로 구성

  1. Snack (draggable) - DropSource
  2. ShoppingCard - DropTarget
  3. Container - DragDropContext

### DragSource/DropTarget 사용법

3가지 파라미터가 필요

```js
export default DragSource(constants.SNACK, snackSpec, collect)(Snack);
```

####  1. type
컴포넌트 이름 (각 컴포넌트를 구분)

`constants.SNACK` 에 해당

#### 2. Spec Object
Drag&Drop 이벤트 핸들러 정의한 객체

```js
const snackSpec = {
  beginDrag(props) {
    return {
      name: props.name
    };
  },

  endDrag(props, monitor) {
    const dragItem = monitor.getItem();
    const dropResult = monitor.getDropResult();

    if (dropResult) {
      console.log(`You dropped ${dragItem.name} into ${dropResult.name}`);
    }
  }
};
```

#### 3. collect function

컴포넌트에 props 를 injection

```js
let collect = (connect, monitor) => {
  return {
    connectDragSource: connect.dragSource(),
    isDragging: monitor.isDragging()
  };
}
```

위와 같이 사용하면 render 함수에서 props 로서 injection 된 connectDragSource 와 isDragging 을 접근할 수 있게 된다.

collecting function 없이 (상태 변경시마다) 내부적으로 props 로 업데이트 할 수도 있겠지만,
collecting function 을 제공 함으로 서 props 가 inject 되기 전의 전처리나 값을 변경하는 처리등의 가능해진다.


### connector / monitor 는 또 뭐야?

#### connector
  * DOM 노드에게 정의된 역할(drag source, drag target, drag preview)을 할당(using connector)
  * backend 에서는 어떤 노드가 이벤트를 감지하고 있는지 판단할 수 있게 함.
  * collecting function 에서 수집

connectDropTarget 역할을 부여하겠다는 의미
```js
function collect(connect, monitor) {
  return {
    highlighted: monitor.canDrop(),
    hovered: monitor.isOver(),
    connectDropTarget: connect.dropTarget()
  };
}

render: function () {
  var highlighted = this.props.highlighted;
  var hovered = this.props.hovered;
  var connectDropTarget = this.props.connectDropTarget;

  return connectDropTarget(
    <div className={classSet({
      'Cell': true,
      'Cell--highlighted': highlighted,
      'Cell--hovered': hovered
    })}>
      {this.props.children}
    </div>
  );
}
```


#### monitor

  * 상태 값에 대한 내부 저장소
  * drag & drop 상태 변경 시 monitor 가 갱신되며,
  * collection function 을 통해 컴포넌트의 props 를 업데이트 할 수 있게 해줌.

아래와 같은 일들을 할 수 있음.
```js
monitor.getItem()
monitor.getDropResult()
monitor.isDragging()
monitor.canDrop()
monitor.isOver()
```

## 실전 예제


### ShoppingCart Component

  * collecting function 의 구현 
  * (collecting function, render) <div 를 반환하지 않고 connectDropTarget 에 래핑한 점
  * export as a higher-order component

```js
let collect = (connect, monitor) => {
  return {
    connectDropTarget: connect.dropTarget(),
    isOver: monitor.isOver(),
    canDrop: monitor.canDrop()
  };
}

class ShoppingCart extends Component {
  render() {
    const { canDrop, isOver, connectDropTarget } = this.props;
    const isActive = canDrop && isOver;

    let backgroundColor = '#FFFFFF';
    if (isActive) {
      backgroundColor = '#F7F7BD';
    } else if (canDrop) {
      backgroundColor = '#F7F7F7';
    }

    const style = {
      backgroundColor: backgroundColor
    };

    return connectDropTarget(
      <div className='shopping-cart' style={style}>
        {isActive ?
          'Hummmm, snack!' :
          'Drag here to order!'
        }
      </div>
    );
  }
}

ShoppingCart.propTypes = {
  connectDropTarget: PropTypes.func.isRequired,
  isOver: PropTypes.bool.isRequired,
  canDrop: PropTypes.bool.isRequired
}

export default DropTarget(constants.SNACK, ShoppingCartSpec, collect)(ShoppingCart);
```

### Snack Component

  * spec 객체의 구현
  * collecting function 의 구현
  * connectDropSource
  * export as a higher-order component

```js
const snackSpec = {
  beginDrag(props) {
    return {
      name: props.name
    };
  },

  endDrag(props, monitor) {
    const dragItem = monitor.getItem();
    const dropResult = monitor.getDropResult();

    if (dropResult) {
      console.log(`You dropped ${dragItem.name} into ${dropResult.name}`);
    }
  }
};

let collect = (connect, monitor) => {
  return {
    connectDragSource: connect.dragSource(),
    isDragging: monitor.isDragging()
  };
}

class Snack extends Component {
  render() {
    const { name, isDragging, connectDragSource } = this.props;
    const opacity = isDragging ? 0.4 : 1;

    const style = {
      opacity: opacity
    };

    return (
      connectDragSource(
        <div className='snack' style={style}>
          {name}
        </div>
      )
    );
  }
}

Snack.propTypes = {
  connectDragSource: PropTypes.func.isRequired,
  isDragging: PropTypes.bool.isRequired,
  name: PropTypes.string.isRequired
};

export default DragSource(constants.SNACK, snackSpec, collect)(Snack);
```

### Styling
```css
.snack {
  display: inline-block;
  padding: .5em;
  margin: 0 1em 1em 0.25em;
  border: 4px solid #d9d9d9;
  background: #f7f7f7;
  height: 5rem;
  width: 5rem;
  border-radius: 5rem;
  cursor: pointer;
  line-height: 5em;
  text-align: center;
  color: #333;
}
.shopping-cart {
  border: 5px dashed #d9d9d9;
  border-radius: 10px;
  padding: 5rem 2rem;
  text-align: center;
}

```

### Refactor

```js
export default {
 SNACK: 'snack'
};
```

## Kanban 에 활용해 보세요~
