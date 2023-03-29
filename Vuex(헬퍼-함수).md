# 각 속성들을 더 쉽게 사용하는 방법 - Helper

Store에 있는 아래 4가지 속성들을 간편하게 코딩하는 방법

- state -> masState
- getters -> mapGetters
- mutations -> mapMutations
- actions -> mapActions

## 헬퍼의 사용법

- 헬퍼를 사용하고자 하는 vue 파일에서 아래와 같이 해당 헬퍼를 로딩
- `...` 는 ES6의 Object Spread Operator

```js
// App.vue
import { mapState, mapGetters, mapMutations, mapActions } from 'vuex'

export default {
  computed() {
    ...mapState(['num']), ...mapGetters(['countedNum'])
  },
  methods: {
    ...mapMutations(['clickBtn']), ...mapActions(['asyncClickBtn'])
  }
}
```

- `...mapState(['num'])`: `this.$store.state.num`
- `...mapGetters(['countendNum'])`: `this.$store.getters.countedNum`

### Object Spread Operator

```js
const A = {
  js: 'js',
  java: 'java',
  c: 'c'
}

let developer = {
  nation: 'Korea',
  ...A
}

console.log(A)

/**
 * [object Object] {
  c: "c",
  java: "java",
  js: "js"
  }
 */
```

## mapState

- Vuex에 선언한 state 속성을 뷰 컴포넌트에 더 쉽게 연결해주는 헬퍼
- **_$store.state를 기입하지 않아도 됨!_**

```js
// App.vue
import { mapState } from 'vuex'

computed() {
  ...mapState(['num'])
  // num() { return this.$store.state.num; }
}

// store.js
state: {
  num: 10
}
```

```html
<!-- <p>{{ this.$store.state.num }}</p> -->
<p>{{ this.num }}</p>
```

## mapGetters

- Vuex에 선언한 getters 속성을 뷰 컴포넌트에 더 쉽게 연결해주는 헬퍼

```js
// App.vue
import { mapGetters } from 'vuex'

computed() {
  ...mapGetters(['reversedMessage'])
}

// store.js
getters: {
  reversedMessage(state) {
    return state.msg.split('').reverse().join('')
  }
}
```

```html
<!-- <p>{{ this.$store.getters.reversedMessage }}</p> -->
<p>{{ this.reversedMessage }}</p>
```

## mapMutations

- Vuex에 선언한 mutations 속성을 뷰 컴포넌트에 더 쉽게 연결해주는 헬퍼

```js
// App.vue
import { mapMutations } from 'vuex'

methods: {
  ...mapMutations(['clickBtn']),
  authLogin() {},
  displayTable() {}
}

// store.js
mutations: {
  clickBtn(state) {
    alert(state.msg)
  }
}
```

```html
<button @click="clickBtn">popup message</button>
```

## mapActions

- Vuex에 선언한 actions 속성을 뷰 컴포넌트에 더 쉽게 연결해주는 헬퍼

```js
// App.vue
import { mapActions } from 'vuex'

methods: {
  ...mapActions(['delayClickBtn']),
  authLogin() {},
  displayTable() {}
}

// store.js
actions: {
  delayClickBtn(state) {
    setTimeOut(() => context.commit('clickBtn', 2000))
  }
}
```

```html
<button @click="delayClickBtn">delay popup message</button>
```

## 헬퍼의 유연한 문법

- Vuex에 선언한 속성을 그대로 컴포넌트에 연결하는 문법

```js
// 배열 리터럴
...mapMutations([
  'clickBtn', // 'cicckBtn': clickBtn
  'addNumber' // addNumber(인자)
])
```

- Vuex에 선언한 속성을 컴포넌트의 특징 메서드에다가 연결하는 문법

```js
// 객체 리터럴
...mapMutations({
  popupMsg: 'clickBtn'  // 컴포넌트 메서드 명: Store의 뮤테이션 명
})
```
