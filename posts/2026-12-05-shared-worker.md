---
title: 탭이 여러 개라도 워커는 하나, SharedWorker
date: 2026-12-05
tags: [JavaScript, 브라우저]
---

같은 사이트를 여러 탭으로 열어두고 쓰다가, 탭마다 WebSocket을 새로 연결하거나 같은 데이터를 중복으로 계산하고 있다는 걸 깨달았다. Web Worker는 만든 탭에만 묶여서 뭔가 부족했는데, SharedWorker가 바로 이 문제를 위한 API였다.

## SharedWorker와 Worker의 차이

Worker는 생성한 탭에서만 붙잡을 수 있는 전용 워커지만, SharedWorker는 같은 origin의 여러 탭·iframe이 `name`만 같으면 동일한 인스턴스를 나눠 쓴다. 탭을 새로 열어도 워커가 다시 만들어지지 않고, 이미 떠 있는 워커에 연결만 하나 늘어난다.

## port로 통신한다

Worker는 `onmessage`로 바로 메시지를 받지만, SharedWorker는 연결마다 생기는 `port` 객체를 통해 주고받는다. 워커 쪽에서는 `onconnect` 이벤트로 새 연결을 받아 각 포트에 리스너를 달아줘야 한다.

```js
// worker.js
onconnect = (e) => {
  const port = e.ports[0];
  port.onmessage = (msg) => port.postMessage(`received: ${msg.data}`);
};
```

## 탭을 넘나드는 상태 공유에 쓴다

여러 탭이 WebSocket 연결 하나를 나눠 쓰거나, 로그인 상태나 캐시된 데이터를 한 곳에서 관리하고 싶을 때 적합하다. 다만 Safari 등 일부 브라우저의 지원이 아쉬워서, 쓰기 전에 지원 여부를 꼭 확인해야 한다.

오늘은 SharedWorker로 여러 탭이 하나의 워커 인스턴스를 공유하고, port를 통해 메시지를 주고받는 방식을 정리했다. 탭마다 중복 연결이나 중복 계산이 생기는 상황이라면, BroadcastChannel보다 SharedWorker가 더 근본적인 해법이 될 수 있다.
