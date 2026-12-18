---
title: 응답이 다 올 때까지 기다리지 않는 법, ReadableStream으로 스트리밍 처리하기
date: 2026-12-19
tags: [JavaScript, 네트워크, 성능]
---

`fetch`로 큰 응답을 받을 때 `response.json()`이나 `response.text()`만 쓰면, 서버가 데이터를 다 보낼 때까지 화면은 아무것도 못 보여준다. 챗봇 답변이 한 글자씩 뜨는 효과나, 대용량 CSV를 받으면서 진행률을 보여주는 UI는 전부 `ReadableStream`을 직접 읽기 때문에 가능한 동작이다.

## response.body가 바로 스트림이다

`fetch` 결과인 `response`에는 `body`라는 속성이 있는데, 이미 `ReadableStream` 인스턴스다. 여기서 `getReader()`로 리더를 얻으면 `read()`를 반복 호출해 도착한 조각(청크)을 그때그때 꺼낼 수 있다.

```js
const res = await fetch('/large-data');
const reader = res.body.getReader();

while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  console.log('받은 바이트 수:', value.length);
}
```

## 왜 바로 쓰기 어려운가

`value`는 `Uint8Array`라서 문자로 보려면 `TextDecoder`로 디코딩해야 한다. 또 서버가 보낸 청크 경계와 의미 있는 단위(줄바꿈, JSON 한 덩어리)의 경계가 다를 수 있어서, 직접 버퍼에 이어 붙이며 완성된 부분만 잘라 쓰는 로직이 필요하다.

## 진행률 표시에 활용하기

`Content-Length` 헤더 값과 지금까지 받은 바이트 합을 비교하면 퍼센트 진행률을 계산할 수 있다. 헤더가 없다면 받은 바이트 수만 누적해서 보여주는 정도로도 "멈춘 게 아니다"라는 신호를 줄 수 있다.

> 스트림은 한 번만 읽을 수 있으므로, 같은 응답을 여러 곳에서 써야 한다면 `response.clone()`을 먼저 해둬야 한다.

오늘은 `fetch`가 끝나길 기다렸다가 통째로 처리하는 대신, `response.body`를 스트림으로 직접 읽어 청크 단위로 화면을 갱신하는 방법을 정리했다. 전체를 기다리지 않고 들어오는 대로 보여준다는 점에서, 체감 성능과 실제 완료 시점 사이의 간극을 줄여주는 기법이다.
