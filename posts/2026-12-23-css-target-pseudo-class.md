---
title: 링크만으로 탭을 만들 수 있다, CSS :target
date: 2026-12-23
tags: [CSS, 선택자]
---

JS 없이 탭이나 아코디언을 만들 방법을 찾다가 `:target` 의사 클래스를 다시 보게 됐다. URL의 해시(`#id`)가 가리키는 요소를 CSS에서 직접 골라낼 수 있다는 걸 잊고 있었다.

## 동작 원리

`:target`은 현재 주소창의 `#fragment`와 `id`가 일치하는 요소에 적용된다. 앵커 링크를 클릭해 해시가 바뀌면 브라우저가 알아서 스타일을 다시 계산한다.

```html
<a href="#panel1">탭 1</a>
<a href="#panel2">탭 2</a>

<section id="panel1">내용 1</section>
<section id="panel2">내용 2</section>
```

```css
section { display: none; }
section:target { display: block; }
```

## 주의할 점

- 기본으로 하나도 선택되지 않은 상태를 대비해 `:first-of-type`이나 별도 `:not(:target)` 규칙으로 초기 화면을 정해줘야 한다.
- 해시 이동은 스크롤 점프를 동반하므로 `scroll-margin-top`으로 보정하거나, 같은 페이지 안에서만 쓰는 용도로 제한하는 게 안전하다.
- 뒤로 가기 버튼으로 이전 탭이 열리는 건 장점이자 단점이다. 히스토리에 상태가 남는 걸 원치 않으면 JS 기반 토글이 더 적합하다.

---

`:target`은 자바스크립트 없이 간단한 탭·토글·모달 열기를 구현할 수 있게 해주지만, 초기 상태 처리와 스크롤 이동까지 고려해야 실제로 쓸 만하다. 가벼운 정적 페이지에는 충분히 실용적인 선택지다.
