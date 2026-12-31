---
title: 권한 상태를 먼저 물어보는 법, Permissions API
date: 2027-01-01
tags: [JavaScript, 브라우저, 권한]
---

카메라나 위치 정보를 쓰는 기능을 만들 때, 무작정 `getCurrentPosition()`부터 호출하면 사용자가 이미 거부한 경우에도 똑같은 요청 UI가 뜬다. 거부당한 적이 있는지 미리 알 수 있다면 버튼을 비활성화하거나 안내 문구를 먼저 보여줄 수 있을 텐데, 이걸 가능하게 해주는 게 Permissions API다.

## 권한 상태를 미리 확인하기

`navigator.permissions.query()`에 권한 이름을 담은 객체를 넘기면, 실제 권한 요청 창을 띄우지 않고도 현재 상태를 알 수 있다.

```js
const status = await navigator.permissions.query({ name: 'geolocation' });
console.log(status.state); // "granted" | "denied" | "prompt"
```

`granted`면 바로 기능을 실행하고, `denied`면 브라우저 설정으로 안내하는 문구를 보여주고, `prompt`면 평소대로 요청을 진행하면 된다.

## 상태 변화도 감지할 수 있다

사용자가 페이지를 띄워둔 채로 브라우저 설정에서 권한을 바꾸는 경우도 있다. `status` 객체는 `change` 이벤트를 지원해서, 폴링 없이도 상태가 바뀌는 순간을 바로 알 수 있다.

```js
status.onchange = () => {
  console.log('권한 상태 변경:', status.state);
};
```

## 지원 범위의 한계

모든 권한 이름을 지원하는 건 아니다. 브라우저마다 지원하는 권한 종류가 다르고, 지원하지 않는 이름을 넘기면 에러가 난다. 그래서 실제로 쓰기 전에는 `try/catch`로 감싸거나 지원 여부를 먼저 확인하는 게 안전하다.

오늘은 권한 요청 UI를 띄우지 않고도 카메라나 위치정보 같은 권한의 현재 상태를 미리 확인하고, 변화까지 감지할 수 있는 Permissions API를 배웠다. 사용자 경험을 해치는 불필요한 권한 요청을 줄이는 데 유용하게 쓸 수 있을 것 같다.
