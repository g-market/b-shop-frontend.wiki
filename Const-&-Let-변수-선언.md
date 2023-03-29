기존의 var은 블록 단위 `{}`에 상관없이 스코프가 설정된다. 즉, static한 느낌이다.

```js
var sum = 0

for (var i = 1; i <= 5; i++) {
  sum += i
}

console.log(sum) // 15
console.log(i) //6
```

- 블록 단위 `{}`로 변수의 범위가 제한되었음
- `const`: 한번 선언한 값에 대해서 변경할 수 없음(상수)
- `let`: 한번 선언한 값에 대해서 다시 선언할 수 있음

## Hoisting([ES 5의 특징])

- Hoisting 이란 선언한 함수와 변수를 해석기가 가장 상단에 있는 것처럼 인식한다.
- js 해석기는 코드의 라인 순서와 관계 없이 `함수선언식과 변수를 위한 메모리 공간을 먼저 확보`한다.
- 따라서, `function a()`와 `var`는 코드의 최상단으로 끌어 올려진 것(hoisted) 처럼 보인다.

```js
// 함수 선언식(functino statement)
function willBeOveridden() {
  return 10
}

willBeOveridden() // 5
function willBeOveridden() {
  return 5
}

// 함수 표현식(functino expression)
const sum = function () {
  return 10 + 20
}
```

그렇다면... 아래와 같은 코드를 실행할 때 자바스크립트 해석기가 어떻게 코드 순서를 재조정할까요???

```js
var sum = 5
sum = sum + i

function sumAllNumbers() {
  // ...
}

var i = 10
```

위의 코드는 오류가 나지 않습니다. 어.. `sum = sum + i`는 i 변수가 선언되지 않았는데 사용되는 것이 `자바`를 사용하는 저희에게 이해가 안되는 부분입니다.

1. Hoisted가 되어 `var i` `function statement`가 위로 끌어 올려집니다. (메모리 할당)
2. 이후에 연산과 할당이 이뤄집니다.

```js
// #1 - 함수 선언식과 변수 선언을 Hoisting
var sum
function sumAllNumbers() {
  // ...
}
var i

// #2 - 변수 대입 및 할당
sum = 5
sum = sum + i
i = 10
```

즉, 이러한 간극을 해결하는 방법은 ES6 - {} 단위로 변수의 범위를 제한하는 `const, let`을 사용하는 것 입니다.

```js
let sum = 0
for (let i = 1; i <= 5; i++) {
  sum += i
}

console.log(sum) // 15
console.log(i) // Uncaught ReferenceError: i is not defined
```

즉 let과 const를 써서 JS를 구성하자!