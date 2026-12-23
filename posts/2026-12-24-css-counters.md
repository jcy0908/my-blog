---
title: 번호 매기기를 JS 없이, CSS 카운터
date: 2026-12-24
tags: [CSS]
---

목차나 단계별 가이드에 번호를 붙일 때마다 `<ol>`을 쓰거나 JS로 인덱스를 계산했는데, 알고 보니 CSS만으로도 임의의 요소에 자동 번호를 매길 수 있었다. 바로 CSS 카운터다.

## counter-reset과 counter-increment

`counter-reset`으로 카운터 변수를 선언하고, 각 항목에서 `counter-increment`로 값을 1씩 증가시킨다. 두 속성 모두 카운터 이름을 직접 정할 수 있다.

```css
.guide {
  counter-reset: step;
}

.guide h2 {
  counter-increment: step;
}

.guide h2::before {
  content: "Step " counter(step) ". ";
}
```

`<ol>`처럼 보이지만 실제로는 `h2` 태그일 뿐이라 레이아웃 제약 없이 번호를 붙일 수 있다.

## 중첩 카운터와 counters()

섹션 안에 하위 섹션이 있다면 `counters()` 함수로 "1.1", "1.2" 같은 계층형 번호도 만들 수 있다. 구분자로 쓸 문자열을 두 번째 인자로 넘기면 된다.

```css
.toc {
  counter-reset: section;
}
.toc li {
  counter-increment: section;
}
.toc li::before {
  content: counters(section, ".") " ";
}
```

중첩된 `li`마다 부모의 카운터 값까지 이어 붙여 보여준다.

오늘은 `counter-reset`, `counter-increment`, `content: counter()`만으로 순수 CSS 번호 매기기가 가능하다는 걸 정리했다. 리스트 마커를 커스터마이징하거나 시각적으로는 리스트가 아닌 요소에 순번을 매겨야 할 때 유용하게 쓸 수 있을 것 같다.
