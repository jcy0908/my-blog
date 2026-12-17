---
title: 커스텀 속성 저장소, data-* 속성과 dataset API
date: 2026-12-18
tags: [HTML, JavaScript]
---

상태값을 저장하려고 숨겨진 input이나 전역 변수를 만들던 적이 있었다. HTML 요소 자체에 값을 붙이고 JS에서 바로 꺼내 쓸 수 있는 `data-*` 속성과 `dataset`을 정리해본다.

## data-* 속성 기본

태그에 `data-`로 시작하는 속성을 자유롭게 붙일 수 있다. 표준 속성이 아니라서 브라우저가 간섭하지 않고, CSS와 JS 양쪽에서 읽을 수 있다.

```html
<li data-user-id="42" data-role="admin">정우</li>
```

## dataset으로 읽고 쓰기

JS에서는 `element.dataset`으로 접근한다. 이때 속성 이름의 하이픈은 camelCase로 자동 변환된다. `data-user-id`는 `dataset.userId`가 된다.

```js
const li = document.querySelector('li');
console.log(li.dataset.userId); // "42"
li.dataset.role = 'editor'; // data-role 속성이 바뀜
```

값은 항상 문자열로 저장되므로 숫자나 불리언이 필요하면 직접 변환해야 한다.

## CSS에서 활용하기

`attr()`과 속성 선택자를 쓰면 CSS만으로도 data 속성 값을 조건으로 쓸 수 있다.

```css
li[data-role="admin"] { font-weight: bold; }
li::after { content: attr(data-role); }
```

## 언제 쓰면 좋은가

- 이벤트 위임에서 클릭된 항목의 식별자를 바로 꺼낼 때
- 클래스 하나로 표현하기 애매한 여러 상태값을 한 요소에 묶어둘 때
- 서버에서 렌더링한 값을 JS 초기화 코드에 전달할 때

---

`data-*`와 `dataset`은 별도 저장소 없이 DOM 요소에 바로 상태를 붙이는 가장 가벼운 방법이다. 다만 문자열만 저장된다는 점과, 많은 양의 구조화된 데이터에는 적합하지 않다는 점을 기억해두면 된다.
