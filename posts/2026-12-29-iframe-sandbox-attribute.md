---
title: 외부 iframe이 내 페이지를 조종하지 못하게, sandbox 속성
date: 2026-12-29
tags: [HTML, 보안]
---

광고 배너나 결제 위젯처럼 신뢰할 수 없는 외부 콘텐츠를 `iframe`으로 끼워 넣을 때, 그 안의 스크립트가 어디까지 할 수 있는지 궁금해서 `sandbox` 속성을 찾아봤다.

## 기본값은 사실상 전부 허용

`sandbox` 속성을 쓰지 않은 `iframe`은 내부 콘텐츠가 스크립트 실행, 팝업 띄우기, 폼 제출, 최상위 창 이동까지 거의 모든 걸 할 수 있다. 반대로 `sandbox=""`처럼 빈 값만 넣어도 이 모든 권한이 한 번에 차단된다.

## 필요한 권한만 토큰으로 되살리기

전부 막으면 대부분의 `iframe`이 깨지므로, 공백으로 구분한 토큰으로 필요한 것만 다시 허용한다.

```html
<iframe
  src="https://ads.example.com/banner"
  sandbox="allow-scripts allow-popups">
</iframe>
```

`allow-scripts`는 스크립트 실행을, `allow-popups`는 새 창 열기를 허용한다. 토큰을 하나씩 골라 넣을수록 공격 표면이 줄어든다.

## allow-scripts와 allow-same-origin을 같이 쓰면 위험

이 둘을 동시에 허용하면 `iframe` 안 스크립트가 부모와 같은 출처로 취급되면서 사실상 샌드박스를 우회할 길이 열린다. 신뢰할 수 없는 콘텐츠에는 두 토큰을 함께 켜지 않는 게 안전하다.

`sandbox`는 iframe을 쓰는 순간부터 기본적으로 달아두고, 꼭 필요한 권한만 토큰으로 하나씩 열어주는 최소 권한 원칙으로 다루는 게 핵심이다.
