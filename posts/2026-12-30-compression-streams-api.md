---
title: 브라우저에서 압축하기, Compression Streams API
date: 2026-12-30
tags: [JavaScript, 브라우저, 성능]
---

지금까지는 데이터를 압축하려면 라이브러리를 따로 불러와야 했다. `CompressionStream`은 gzip이나 deflate 압축을 브라우저 내장 기능만으로 처리하게 해준다. 네트워크로 큰 텍스트를 보내거나 로컬에 저장할 때 바로 쓸 수 있다.

## 기본 사용법

생성자에 압축 알고리즘 이름을 넣으면 스트림이 만들어진다. 입력 스트림을 파이프로 연결하면 압축된 바이트가 출력된다.

```js
const stream = new Blob(["안녕하세요".repeat(100)])
  .stream()
  .pipeThrough(new CompressionStream("gzip"));

const blob = await new Response(stream).blob();
```

## 되돌리기: DecompressionStream

압축을 풀 때는 `DecompressionStream`을 같은 방식으로 쓴다. 서버에서 받은 gzip 응답을 수동으로 해제하거나, IndexedDB에 압축 저장한 데이터를 다시 읽을 때 유용하다.

## 어디에 쓰면 좋을까

- 업로드 전 텍스트/JSON 페이로드 줄이기
- 오프라인 저장소에 데이터를 압축해 넣기
- fetch 응답을 스트리밍으로 받으며 바로 해제하기

별도 의존성 없이 스트림 API 하나로 압축·해제를 끝낼 수 있다는 점이 핵심이다. ReadableStream 기반이라 fetch, Blob과도 자연스럽게 연결되어, 작은 최적화를 위해 무거운 라이브러리를 들고 올 필요가 줄어든다.
