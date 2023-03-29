- 함수를 정의할 때 `function` 이라는 키워드를 사용하지 않고 `=>`로 대체
- 흔히 사용하는 `콜백 함수`의 문법을 간결화
  - `콜백 함수`의 scope는 global scope여 호출 객체를 가리키지 않고 window 객체를 가리킨다.(주의)

```js
// ES5 함수 정의 방식
var sum = function (a, b) {
  return a + b
}

const sum = (a, b) => {
  return a + b
}

sum(10, 20)
```

### 화살표 함수 사용 예시

```js
let arr = ['a', 'b', 'c']
arr.forEach((val) => console.log(val))
```
