---
title: 레이아웃 계산이 꼬이는 이유, CSS box-sizing
date: 2027-01-02
tags: [CSS, 박스모델]
---

카드 컴포넌트에 `width: 300px`를 주고 안쪽에 `padding: 20px`만 넣었는데 실제 너비가 340px이 되어 레이아웃이 깨진 적이 있다. 원인은 CSS 박스 모델의 기본 계산 방식, `box-sizing: content-box` 때문이었다.

## content-box, 패딩과 보더를 더한다

기본값인 `content-box`에서 `width`는 콘텐츠 영역만의 너비다. 패딩과 보더는 여기에 더해져 실제 렌더링 크기가 커진다. `width: 300px`에 `padding: 20px`, `border: 2px`가 있으면 실제 너비는 300 + 40 + 4 = 344px이 된다.

## border-box, 패딩과 보더를 포함한다

`box-sizing: border-box`를 주면 `width`가 패딩과 보더까지 포함한 전체 너비가 된다. 같은 조건이라도 실제 너비는 그대로 300px이고, 콘텐츠 영역이 줄어드는 방식으로 계산된다. 퍼센트 기반 레이아웃에서 패딩을 더해도 넘치지 않는 이유다.

## 전역으로 적용하는 관용구

대부분의 프로젝트는 아래처럼 전역 리셋을 건다.

```css
*, *::before, *::after {
  box-sizing: border-box;
}
```

이렇게 하면 width와 height가 눈에 보이는 크기와 일치해서 레이아웃을 예측하기 훨씬 쉬워진다.

패딩과 보더가 너비 계산에 끼어드는지 여부는 `box-sizing` 하나로 정해진다. 기본값인 `content-box`는 콘텐츠 너비만 고정하고, `border-box`는 보이는 전체 너비를 고정한다. 레이아웃이 예상과 다르게 틀어진다면 가장 먼저 이 속성부터 확인하면 된다.
