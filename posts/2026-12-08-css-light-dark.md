---
title: 미디어 쿼리 없이 라이트/다크 색 고르기, CSS light-dark()
date: 2026-12-08
tags: [CSS, 다크모드]
---

다크 모드를 지원하려고 `prefers-color-scheme` 미디어 쿼리 안에 똑같은 선택자를 두 번 쓰고 색상 값만 바꾸는 코드를 자주 짰다. CSS `light-dark()` 함수를 쓰면 값 하나로 라이트·다크 색을 한 줄에 선언할 수 있다는 걸 알았다.

## light-dark()의 동작 방식

`light-dark(라이트값, 다크값)` 형태로 두 색을 함께 적어두면 현재 색상 스킴에 맞는 값이 골라진다. 어떤 스킴을 쓸지는 `color-scheme` 속성이 결정한다.

```css
:root {
  color-scheme: light dark;
}

body {
  background: light-dark(#ffffff, #121212);
  color: light-dark(#111111, #eeeeee);
}
```

## prefers-color-scheme과의 차이

미디어 쿼리는 선택자 블록 전체를 다크 모드용으로 다시 써야 하지만, light-dark()는 속성값 안에서 바로 분기하므로 선택자를 중복하지 않는다. 다만 `color-scheme`을 선언하지 않으면 라이트 값만 적용되므로 루트에 꼭 함께 써야 한다.

## 커스텀 프로퍼티와 함께 쓰기

색상 변수를 light-dark()로 정의해두면 이후에는 변수만 참조하면 되고, 사용하는 쪽에서는 다크 모드를 신경 쓸 필요가 없어진다.

```css
:root {
  --bg: light-dark(white, #121212);
}
```

light-dark()를 써보니 다크 모드 대응이 "선택자를 복제하는 문제"가 아니라 "값을 고르는 문제"로 바뀐다는 걸 느꼈다. 색상 변수를 정의할 때 한 번만 분기해두면 나머지 CSS는 미디어 쿼리를 몰라도 된다.
