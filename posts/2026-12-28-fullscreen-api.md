---
title: 비디오 플레이어의 그 버튼, Fullscreen API
date: 2026-12-28
tags: [JavaScript, 브라우저, UI]
---

동영상 플레이어나 이미지 뷰어에 있는 전체화면 버튼을 볼 때마다 "저건 CSS로 화면을 꽉 채우는 건가?" 싶었는데, 알고 보니 브라우저 자체의 기능을 호출하는 전혀 다른 메커니즘이었다.

## position: fixed와는 다르다

요소를 `position: fixed`로 뷰포트 전체에 깔아도 비슷해 보이지만, 주소창이나 탭 바는 그대로 남아있다. 진짜 전체화면은 운영체제 수준에서 브라우저 UI 자체를 걷어내는 동작이라 `Fullscreen API`가 따로 필요하다.

## requestFullscreen과 exitFullscreen

사용법은 간단하다. 전체화면으로 만들고 싶은 요소에서 `requestFullscreen()`을 호출하면 되고, 벗어날 때는 `document`에서 `exitFullscreen()`을 호출한다.

```javascript
const player = document.querySelector('.video-wrap');

player.requestFullscreen();

document.exitFullscreen();
```

두 메서드 모두 Promise를 반환하므로, 사용자가 전체화면을 허용하지 않는 환경(iframe의 allow 속성 미설정 등)에서는 `catch`로 실패를 잡아줘야 한다.

## 상태 추적과 접근성

지금 전체화면인지 아닌지는 `document.fullscreenElement`로 확인한다. 값이 있으면 그 요소가 전체화면 중이라는 뜻이다. 사용자가 Esc 키로 직접 빠져나갈 수도 있으므로, 버튼 아이콘을 전환하려면 클릭 이벤트가 아니라 `fullscreenchange` 이벤트를 구독해야 상태가 꼬이지 않는다.

```javascript
document.addEventListener('fullscreenchange', () => {
  button.textContent = document.fullscreenElement ? '축소' : '전체화면';
});
```

전체화면 버튼은 CSS 트릭이 아니라 브라우저 크롬 자체를 제어하는 API이며, 상태 전환은 사용자의 Esc 입력까지 포함해 `fullscreenchange` 이벤트 하나로 일관되게 처리하는 것이 핵심이다.
