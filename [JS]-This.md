# This

Javasciprt는 기본적으로 윈도우의 this를 바라본다. 즉, 전역이 브라우저 객체 `window`입니다.

## 변수

```js
var a = 10

console.log(a) // 10
console.log(window.a) // 10
```

## 기본 함수

```js
function sum(a, b) {
  console.log(this)
  return a + b
}

sum(10, 20) // this: window를 가리킴
```

즉, 함수 안에서도 this는 전역(`window`)을 가리킨다.

## 생성자 함수

```js
function Vue(el) {
  console.log(this)
  this.el = el
}

new Vue('#app') // 객체를 가리킴
```

## 비동기

- ES6 화살표 함수를 도입하면 비동기 처리를 사용한 객체를 가리킨다.

```js
function fetchNews() {
  return axios.get(`${config.baseUrl}/news/1.json`)
}

// VueComponent
import { fetchNews } from '../api'

export default {
  data() {
    return {
      users: []
    }
  },
  created() {
    console.log(this) // VueComponet 가리킴
    let vm = this
    fetchNews()
      .then(function (res) {
        console.log(this) // Undefined
        this.users = res.data
      })
      .catch((err) => console.log(this)) // VueComponent 가리킴
  }
}
```
