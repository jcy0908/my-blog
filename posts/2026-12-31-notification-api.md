---
title: 탭을 보고 있지 않아도 알려주는 법, Notification API
date: 2026-12-31
tags: [JavaScript, 브라우저, 알림]
---

메신저 웹사이트가 다른 탭에 가 있어도 새 메시지를 데스크톱 알림으로 띄워주는 게 신기해서 찾아보니, 서비스 워커 없이도 브라우저 자체 알림을 띄울 수 있는 `Notification` API가 따로 있었다.

## 권한부터 물어봐야 한다

알림은 사용자 동의 없이는 절대 뜨지 않는다. `Notification.requestPermission()`으로 먼저 허락을 받아야 하고, 반환값은 `granted`, `denied`, `default` 세 가지다. 버튼 클릭 같은 사용자 동작 안에서 호출해야 거부당하지 않는다.

```
const result = await Notification.requestPermission();
if (result === 'granted') {
  new Notification('새 메시지가 도착했어요');
}
```

## 생성자 하나로 끝나는 알림

`new Notification(title, options)`만 호출하면 운영체제 알림 센터에 바로 뜬다. `body`, `icon`, `tag` 같은 옵션을 넣을 수 있는데, 특히 `tag`가 같으면 기존 알림을 새로 쌓지 않고 덮어써서 같은 종류의 알림이 중복으로 쌓이는 걸 막아준다.

## 탭이 떠 있을 때는 자제하는 게 좋다

`document.visibilityState`로 현재 탭이 보이는 중인지 확인해서, 사용자가 이미 보고 있는 화면이면 알림 대신 화면 안의 UI로만 알려주는 게 자연스럽다. 알림은 탭에서 눈을 뗀 순간을 위한 기능이라는 걸 체감했다.

Notification API는 권한 요청과 생성자 호출만으로 OS 알림을 띄울 수 있는 간단한 기능이지만, 사용자가 보고 있는지 여부를 가려서 꼭 필요할 때만 울리게 하는 판단이 실제 사용성을 가른다.
