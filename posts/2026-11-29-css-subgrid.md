---
title: 부모의 격자를 그대로 물려받기, CSS Subgrid
date: 2026-11-29
tags: [CSS, 레이아웃]
---

카드 리스트를 만들 때마다 카드마다 제목 줄 높이가 달라서 내용 줄이 들쭉날쭉한 게 늘 불편했다. 각 카드를 또 다른 grid로 만들면 되지 않을까 싶었지만, 자식 grid는 부모의 트랙을 전혀 모른다는 걸 오늘 subgrid를 보며 알게 됐다.

## 자식 grid가 독립적인 이유

보통 `display: grid`인 자식 요소는 부모 grid의 셀 하나를 차지할 뿐, 그 안에서는 완전히 새로운 트랙을 정의한다. 그래서 카드마다 내부 제목·본문 높이가 제각각으로 어긋난다. 부모의 행 트랙과 맞추고 싶어도 연결할 방법이 없었다.

## grid-template-rows: subgrid

이럴 때 자식에 `grid-template-columns: subgrid` 또는 `grid-template-rows: subgrid`를 주면, 자식은 자신만의 트랙을 만들지 않고 부모가 정의한 트랙을 그대로 물려받는다.

```css
.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: subgrid;
  grid-row: span 3;
}

.card {
  display: grid;
  grid-row: span 3;
  grid-template-rows: subgrid;
}
```

부모가 3개의 행 트랙을 갖고 있다면 자식도 똑같은 3개의 행 트랙을 공유하게 되어, 제목·본문·버튼 줄이 카드마다 자동으로 정렬된다.

## 주의할 점

subgrid는 span한 트랙 개수와 부모의 실제 트랙 개수가 맞아야 동작하며, 아이템 배치는 여전히 부모가 아니라 자식 내부 기준으로 이뤄진다. 또한 Firefox와 최신 Chromium 계열은 지원하지만 구형 브라우저에서는 그냥 일반 grid로 동작하므로 점진적 향상으로 접근하는 게 안전하다.

## 요약

subgrid는 자식 grid가 부모의 트랙 정의를 그대로 이어받게 하는 기능으로, 카드형 레이아웃처럼 형제 요소끼리 줄을 맞춰야 할 때 추가 JS나 고정 높이 없이 자연스러운 정렬을 만들어준다.
