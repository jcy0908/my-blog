---
title: this는 누가 정하는가, call·apply·bind
date: 2026-12-02
tags: [JavaScript, this]
---

같은 함수인데 어떻게 호출하느냐에 따라 `this`가 완전히 달라진다. 콜백으로 넘긴 메서드에서 `this`가 `undefined`가 되는 버그를 겪어보고서야, `this`는 함수를 "어떻게 불렀는지"가 정한다는 사실을 제대로 이해했다.

## this는 호출 방식이 정한다

객체의 메서드로 호출하면 `this`는 그 객체를 가리키지만, 함수를 변수에 담아 따로 호출하면 `this`는 끊어진다.

```js
const user = { name: "민지", greet() { return this.name; } };
const fn = user.greet;
fn(); // this가 사라져 에러
user.greet(); // "민지"
```

## call과 apply로 this를 직접 지정하기

`call`과 `apply`는 함수를 호출하면서 `this`로 쓸 객체를 명시적으로 넘긴다. 차이는 나머지 인자를 나열하는지, 배열로 묶는지뿐이다.

```js
function greet(greeting) { return `${greeting}, ${this.name}`; }
greet.call({ name: "민지" }, "안녕"); // "안녕, 민지"
greet.apply({ name: "민지" }, ["안녕"]); // "안녕, 민지"
```

## bind는 새 함수를 만든다

`bind`는 즉시 호출하지 않고, `this`가 고정된 새 함수를 반환한다. 이벤트 리스너나 콜백으로 메서드를 넘길 때 유용하다.

```js
const bound = user.greet.bind(user);
setTimeout(bound, 100); // 100ms 뒤에도 this는 여전히 user
```

결국 `call`, `apply`, `bind`는 모두 "이 함수의 `this`를 내가 정하겠다"는 같은 목적을 가진 도구이며, 바로 실행할지, 인자를 어떻게 넘길지, 나중에 실행할 함수를 만들지에 따라 골라 쓰면 된다.
