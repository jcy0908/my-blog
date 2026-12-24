---
title: 배경을 흐리게, CSS backdrop-filter
date: 2026-12-25
tags: [CSS, 시각효과]
---

모바일 앱의 반투명 흐림 네비게이션 바를 CSS로 흉내 내려고 반투명 배경색만 줬더니 뒤에 있는 글자가 그대로 비쳐서 지저분했다. 알고 보니 뒤쪽 콘텐츠 자체를 흐리게 만드는 `backdrop-filter` 속성이 따로 있었다.

## filter와 무엇이 다른가

`filter`는 요소 자신과 그 자식을 흐리게 만들지만, `backdrop-filter`는 요소 뒤에 깔린 배경(다른 요소들)에 효과를 적용한다. 그래서 반투명한 패널 아래로 지나가는 배경만 블러 처리하고, 패널 위 텍스트는 또렷하게 남길 수 있다.

```css
.navbar {
  background: rgb(255 255 255 / 0.6);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
}
```

배경색에 알파 값을 줘야 뒤쪽이 비쳐 보이면서 블러 효과도 함께 드러난다. 사파리 지원을 위해 `-webkit-` 접두사도 같이 적어주는 게 안전하다.

## blur 외에 쓸 수 있는 값

`blur()`뿐 아니라 `brightness()`, `saturate()`, `contrast()` 같은 다른 filter 함수도 그대로 쓸 수 있고, 공백으로 여러 개를 이어 적용할 수도 있다.

```css
.glass-card {
  backdrop-filter: blur(16px) saturate(180%);
}
```

`saturate(180%)`를 더하면 배경이 흐려지면서도 색이 과도하게 탁해지지 않고 오히려 또렷해 보이는, 흔히 말하는 "유리 효과"에 가까워진다.

정리하면 `backdrop-filter`는 요소 자체가 아니라 그 뒤에 있는 배경에 블러나 채도 같은 필터를 적용하는 속성으로, 반투명 배경색과 함께 써야 효과가 눈에 보인다. 다만 렌더링 비용이 꽤 크다고 하니 큰 영역이나 스크롤이 잦은 곳에 남발하지 않도록 주의해야겠다.
