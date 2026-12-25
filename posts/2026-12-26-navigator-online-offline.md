---
title: 인터넷이 끊겼다는 걸 어떻게 아는가, navigator.onLine과 online/offline 이벤트
date: 2026-12-26
tags: [JavaScript, 브라우저, 네트워크]
---

지하철에서 글을 쓰다가 와이파이가 끊겨도 아무 알림이 없어서 데이터가 날아간 적이 있다. 찾아보니 브라우저는 이런 상황을 위한 신호를 꽤 오래전부터 가지고 있었다.

## navigator.onLine의 함정

`navigator.onLine`은 true/false 값을 주지만, 실제로는 **랜선이 꽂혀 있는지** 정도만 확인한다. 와이파이는 켜져 있는데 공유기가 인터넷에 못 나가는 상황에서도 값은 그대로 true다. 그래서 이 값 하나만 믿고 "온라인이니 서버에 요청해도 된다"고 판단하면 안 된다.

## online/offline 이벤트로 변화 감지하기

대신 `window`에 이벤트 리스너를 걸면 상태가 바뀌는 순간을 잡을 수 있다.

```javascript
window.addEventListener('offline', () => {
  showBanner('오프라인 상태입니다');
});

window.addEventListener('online', () => {
  hideBanner();
  retryQueuedRequests();
});
```

## 진짜 연결 확인은 fetch로

네트워크가 실제로 살아있는지 확신하려면 작은 리소스에 `fetch`를 날려보고 실패 여부로 판단하는 편이 정확하다. 캐시를 피하려면 `cache: 'no-store'` 옵션을 함께 쓴다.

결국 `navigator.onLine`과 이벤트는 "링크 상태가 바뀌었다"는 신호일 뿐이고, 실제 통신 가능 여부는 요청을 보내봐야 안다는 점을 기억해두면 오프라인 UX를 다룰 때 헷갈리지 않는다.
