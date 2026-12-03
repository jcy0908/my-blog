---
title: 괄호 하나로 꺼내 쓰기, 구조 분해 할당
date: 2026-12-04
tags: [JavaScript]
---

API 응답 객체에서 필드를 하나씩 `obj.name`, `obj.age`로 꺼내던 코드가 길어 보여서 구조 분해 할당(destructuring assignment)을 다시 살펴봤다. 객체나 배열의 값을 변수로 바로 풀어낼 수 있어서 코드가 훨씬 짧아진다.

## 객체 구조 분해

객체는 키 이름으로 변수를 뽑는다. `const { name, age } = user;`처럼 쓰면 `user.name`, `user.age`를 각각 변수로 만든 것과 같다. 다른 이름으로 받고 싶으면 `{ name: userName }`처럼 콜론 뒤에 새 이름을 쓰고, 값이 없을 때를 대비해 `{ age = 0 }`로 기본값도 줄 수 있다.

```js
const user = { name: "지은", age: 28 };
const { name, age = 0 } = user;
```

## 배열 구조 분해

배열은 순서대로 변수를 받는다. `const [first, second] = list;`는 인덱스 0, 1번 값을 각각 가져온다. 앞부분을 건너뛰고 싶으면 `const [, second] = list;`처럼 콤마만 남겨두면 된다. `useState`가 `[value, setValue]`를 반환하는 것도 이 문법을 쓴 것이다.

## 함수 매개변수에서 바로 풀기

함수 인자로 객체를 받을 때도 구조 분해를 쓰면 함수 안에서 매번 `options.xxx`를 쓰지 않아도 된다.

```js
function createUser({ name, age = 20 }) {
  return `${name}(${age})`;
}
```

## 나머지 요소 모으기

`...` 문법을 함께 쓰면 나머지 값을 따로 모을 수 있다. `const { name, ...rest } = user;`는 `name`을 뺀 나머지 속성을 `rest` 객체로 묶어준다. 배열도 `const [first, ...others] = list;`처럼 똑같이 동작한다.

구조 분해 할당은 새로운 기능이라기보다 값을 꺼내는 방식을 줄여 쓰는 문법이라, 리액트의 props나 API 응답을 다룰 때 특히 자주 보인다. 기본값과 나머지 요소 문법까지 같이 쓰면 방어 코드 없이도 안전하게 값을 꺼낼 수 있어서 실무 코드에서 가독성이 크게 좋아진다.
