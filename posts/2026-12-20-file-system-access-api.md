---
title: 브라우저에서 로컬 파일을 직접 읽고 쓰는 법, File System Access API
date: 2026-12-20
tags: [JavaScript, 브라우저]
---

웹에서 파일을 다룰 때는 늘 `<input type="file">`로 업로드받고 다운로드 링크로 내보내는 식이었는데, Chrome 계열 브라우저는 사용자 허락 하에 실제 파일 핸들을 쥐고 같은 파일을 직접 읽고 쓸 수 있는 File System Access API를 제공한다.

## 파일 선택도 Promise 하나로 끝난다

`window.showOpenFilePicker()`를 호출하면 사용자가 고른 파일의 핸들 배열이 Promise로 돌아온다. 핸들에서 `getFile()`을 부르면 평범한 `File` 객체를 얻을 수 있다.

```js
const [handle] = await window.showOpenFilePicker();
const file = await handle.getFile();
const text = await file.text();
```

## 핸들을 들고 있으면 다시 쓸 수 있다

받은 핸들을 저장해두면 `createWritable()`로 쓰기 스트림을 열어 같은 파일에 바로 덮어쓸 수 있다. 매번 "다른 이름으로 저장" 창을 띄우지 않고도 에디터의 "저장" 동작을 흉내낼 수 있다.

```js
const writable = await handle.createWritable();
await writable.write('내용');
await writable.close();
```

## 권한과 지원 범위를 먼저 확인해야 한다

이 API는 보안상 클릭 같은 사용자 제스처 안에서만 호출할 수 있고, Safari와 Firefox는 아직 지원하지 않는다. `'showOpenFilePicker' in window`로 기능을 감지해, 지원하지 않는 브라우저에서는 기존 `input` 방식으로 되돌아가는 분기를 함께 준비해야 한다.

File System Access API를 쓰면 브라우저 안에서도 로컬 파일을 열고 같은 파일에 바로 덮어쓰는 "저장" 경험을 만들 수 있지만, 사용자 제스처 제약과 제한적인 브라우저 지원 때문에 기능 감지와 폴백 처리가 필수다.
