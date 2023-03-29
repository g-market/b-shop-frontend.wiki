
- 복잡한 애플리케이션의 컴포넌트들을 효율적으로 관리하는 Vuex 라이브러리
- Vuex 라이브러리의 Flux 패턴
- Vuex 라이브러리의 주요 속성인 state(data), getters(computed), mutations(methods), actions(async methods)
- Vuex를 도와주는 Helper
- Vuex로 프로젝트를 구조화하는 방법과 모듈 구조화 방법

## Vuex란?

- 무수히 많은 컴포넌트의 데이터를 관리하기 위한 상태 관리 패턴이자 라이브러리
- React의 Flux 패턴에서 기인함

## Flux란?

- MVC 패턴의 복잡한 데이터 흐름 문제를 해결하는 개발 패턴 - Unidirectional data flow
- 데이터의 흐름이 단방향!!!(데이터의 흐름을 제한)

### MVC 패턴

![MVC 패턴](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FALrHe%2FbtqBTMSuHfN%2FZlW9i9ET34e90APgCRChk1%2Fimg.png)

즉 컴포넌트가 변경되는 Model자체를 가지고 있어 중앙 집권화되지 않았고 분리되어 추후 애플리케이션이 커지면 관리하기 어려운 단점이 존재합니다.

- 기능 추가 및 변경에 따라 생기는 문제점을 예측할 수가 없음
- 앱이 복잡해지면서 생기는 업데이트 루프
- 모델이 여러 뷰에 걸려있고, 뷰도 모델에 여러 걸려있기에 추적이 안된다

### Flux 패턴

![Flux 패턴](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FlmfPW%2FbtqBQnTPgIs%2FZ1jmHHdNcOTNiu93kQ9gMk%2Fimg.png)

1. action: 화면에서 발생하는 이벤트 또는 사용자의 입력
2. dispatcher: 데이터를 변경하는 방법, 메서드
3. model: 화면에 표시할 데이터
4. view: 사용자에게 비춰지는 화면

- 데이터의 흐름이 여러 갈래로 나뉘지 않고 단방향으로만 처리

## Vuex가 왜 필요할까?

복잡한 애플리케이션에서 컴포넌트의 개수가 많아지면 컴포넌트 간에 데이터 전달이 어려워진다.

### 이벤트 버스로 해결?

- 어디서 이벤트를 보냈는지 혹은 어디서 이벤트를 받았는지 알기 어려움
- **컴포넌트 간 데이터 전달이 명시적이지 않음**

```js
// Login.vue
eventBus.$emit('fetch', loginInfo)

// List.vue
eventBus.$on('display', (data) => this.displayOnScreen(data))

// Chart.vue
eventBus.$emit('refreshData', charData)
```

## Vuex로 해결할 수 있는 문제

1. MVC 패턴에서 발생하는 구조적 오류
2. 컴포넌트 간 데이터 전달 명시
3. 여러 개의 컴포넌트에서 같은 데이터를 업데이트 할 때 동기화 문제

## Vuex 컨셉

- State: 컴포넌트 간에 공유하는 데이터 `data()`
- View: 데이터를 표시하는 화면 `template`
- Action: 사용자의 입력에 따라 데이터를 변경하는 `methods`

![Vuex 컨셉](https://joshua1988.github.io/images/posts/web/vuejs/vuex-1/vuex-state-one-way-data-flow.png)

> View(화면)에서 버튼을 클릭 -> Actions 특정 데이터를 변경하거나, 이벤트를 발생 -> State(data)를 변경

## Vuex 구조

컴포넌트 -> 비동기 로직 -> 동기 로직 -> 상태

![Vuex 구조](https://joshua1988.github.io/images/posts/web/vuejs/vuex-1/vuex-diagram.png)

- Actions: 비동기 로직
- Mutations: 동기 로직

## Vuex 기술 요소

- state: 여러 컴포넌트에 공유되는 `data`
- getters: 연산된 state 값을 접근하는 속성 `computed`
- mutations: state 값을 변경하는 이벤트 로직 `methods`
- actions: 비동기 처리 로직을 선언하는 메서드 `async methods`

### state란?

여러 컴포넌트 간에 공유할 데이터 - **상태**

```js
// Vue
data() {
  return {
    message: 'Hello World!'
  }
}

// Vuex
state: {
  message: 'Hello World!'
}
```

```html
<!-- Vue -->
<p>{{ message}}</p>

<!-- Vuex state -->
<p>{{ this.$store.state.message }}</p>
```

### getters란?

state 값을 접근하는 속성이자 `computed()` 처럼 미리 연산된 값을 접근하는 속성

```js
// store.js
state: {
  num: 10
},
getters: {
  getNumber(state) {
    return state.num
  },
  dobuleNumber(state) {
    return state.num * 2
  }
}
```

```html
<p>{{ this.$store.getters.getNumber}}</p>
<p>{{ this.$store.getters.getDoubleNumber}}</p>
```

### mutations란?

- state의 값을 변경할 수 있는 **유일한 방법**이자 메서드
- mutations은 `commit()`으로 동작시킨다.
- 첫 번째 인자는 state를 받는다. (규약)
- [여러개의 인자를 뒤로 보낼 때는 payload Object로 보낸다.](https://vuex.vuejs.org/guide/mutations.html#commit-with-payload)

```js
// store.js
state: {num : 10},
mutations: {
  printNumbers(state) {
    return state.num
  },
  sumNumbers(state, anotherNum) {
    return state.num + anotherNum
  }
}

// App.vue
this.$store.commit('printNumbers')
this.$store.commit('sumNumbers', 20)
```

### mutations의 commit() 형식

- state를 변경하기 위해 mutations를 동작시킬 때 인자(payload)를 전달할 수 있음

```js
// store.js
state: { storeNum: 10 },
mutations: {
  modifyState(state, payload) {
    console.log(payload.str)
    return state.storeNum += payload.num
  }
}

// App.vue
this.$store.commit('modifyState', {
  str: 'passed from Payload',
  num: 20
})
```

### 왜 mutations로 상태를 변경해야 하는가?

- 여러 개의 컴포넌트에서 아래와 같이 state 값을 변경하는 경우 **어느 컴포넌트에서 해당 state를 변경했는지 추적하기가 어렵다.**

```js
method: {
  increaseCounter() {
    this.$store.state.counter++
  }
}
```

- 특정 시점에 어떤 컴포넌트가 state를 접근하여 변경한 건지 확인하기 어렵기 때문이다.
- 따라서, 뷰의 반응성을 거스르지 않게 명시적으로 상태 변화를 수행. **반응성, 디버깅, 테스팅 혜택**

### actions란?

- 비동기 처리 로직을 선언하는 메서드. 비동기 로직을 담당하는 mutations
- 데이터 요청, [Promise](https://joshua1988.github.io/web-development/javascript/promise-for-beginners/), ES6 async과 같은 [비동기 처리](https://joshua1988.github.io/web-development/javascript/javascript-asynchronous-operation/)는 모두 actions에 선언

```js
// store.js
state: {
  num: 10
},
mutations: {
  doubleNumber(state) {
    state.num * 2
  }
},
actions: {
  delayDoubleNumber(context) {
    // context로 store의 메서드와 속성 접근
    // mutations를 접근
    context.commit('doubleNumber')
  }
}

// App.vue
this.$store.dispatch('delayDoubleNumber')
```

#### actions 비동기 코드 예제 1

```js
mutations: {
  addCounter(state) {
    state.counter++
  }
},
actions: {
  delayedAddCounter(context) {
    setTimeout(() => context.commit('addCounter', 2000))
  }
}

// App.vue
method: {
  incrementCounter() {
    this.$store.dispatch('delayedAddCounter')
  }
}
```

- mutations은 commit API를 통해 호출
- dispatch API를 통해 actions를 호출

```js
// store.js
mutations: {
  setData(state, fetchedData) {
    state.product = fetchedData
  }
},
actions: {
  fetchProductData(context) {
    return axios.get('https://domain.com/products/1')
                .then(res => context.commit('setData', res))
  }
}

// App.vue
method: {
  getProduct() {
    this.$store.dispatch('fetchProductData')
  }
}
```

### 왜 비동기 처리 로직은 actions에 선언해야 할까?

- 언제 어느 컴포넌트에서 해당 state를 호출하고, 변경했는지 확인하기가 어려움

### Reference

- https://beomy.tistory.com/44
- https://joshua1988.github.io/
