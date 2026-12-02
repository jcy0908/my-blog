---
title: 콜백도 then도 아니다, async/await로 비동기 코드 읽기
date: 2026-12-03
tags: [JavaScript, 비동기]
---

오늘은 프로미스 체인을 `.then()`으로 이어 쓰다가 코드가 옆으로 길어지는 게 불편해서 `async/await` 문법을 다시 짚어봤다. 결국 프로미스를 대체하는 게 아니라, 프로미스를 동기 코드처럼 읽게 해주는 문법이라는 점이 핵심이었다.

## async 함수는 항상 프로미스를 반환한다

함수 앞에 `async`를 붙이면 그 함수는 항상 프로미스를 반환한다. 함수 안에서 일반 값을 `return`해도 자동으로 그 값을 담은 성공 프로미스로 감싸준다. 그래서 `async` 함수를 호출한 쪽에서도 `.then()`이나 다른 `await`로 결과를 받을 수 있다.

## await는 그 자리에서 결과를 기다린다

`await`는 프로미스가 처리될 때까지 함수 실행을 멈추고, 성공하면 그 값을 바로 꺼내준다. `.then()` 콜백을 따로 만들 필요 없이 다음 줄에서 값을 바로 쓸 수 있어서, 여러 비동기 작업이 순서대로 이어질 때 코드가 위에서 아래로 읽힌다.

```js
async function loadUser(id) {
  const res = await fetch(`/api/users/${id}`);
  const user = await res.json();
  return user;
}
```

## 에러 처리는 try/catch로

프로미스가 거부(reject)되면 `await`는 그 자리에서 에러를 던진다. 그래서 `.catch()` 대신 익숙한 `try/catch`로 감싸면 된다.

```js
async function loadUserSafe(id) {
  try {
    const res = await fetch(`/api/users/${id}`);
    return await res.json();
  } catch (err) {
    console.error("유저 로딩 실패", err);
    return null;
  }
}
```

결국 `async/await`는 프로미스 위에 얹힌 문법일 뿐, 내부적으로는 여전히 프로미스가 돌아간다. 다만 콜백이나 체인 대신 순차적인 코드처럼 쓸 수 있어서 가독성이 크게 좋아지고, 에러 처리도 기존 동기 코드의 방식 그대로 가져올 수 있다는 게 가장 큰 이득이다.
