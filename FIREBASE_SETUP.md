# 랭킹보드 설정 가이드 (Firebase)

이 게임은 여러 사용자가 함께 보는 랭킹보드를 위해 **Firebase Realtime Database**(무료)를 사용합니다.
아래 순서대로 진행하면 약 5~10분 안에 설정이 끝납니다.

---

## 1단계 — Firebase 프로젝트 만들기

1. https://console.firebase.google.com 접속 후 Google 계정으로 로그인
2. **"프로젝트 추가"** 클릭
3. 프로젝트 이름 입력 (예: `baseball-game`) → 계속
4. Google Analytics는 **사용 안 함**으로 선택해도 무방 → **프로�트 만들기**

## 2단계 — 웹 앱 등록

1. 프로젝트 콘솔 메인 화면에서 **`</>`(웹)** 아이콘 클릭
2. 앱 닉네임 입력 (예: `baseball-pwa`) → **앱 등록**
3. Firebase Hosting 설정은 체크하지 않아도 됩니다 (GitHub Pages를 이미 사용 중이므로)
4. 화면에 나오는 `firebaseConfig` 코드 블록을 복사해두세요. 다음과 같은 형태입니다.

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "baseball-game-xxxxx.firebaseapp.com",
  projectId: "baseball-game-xxxxx",
  storageBucket: "baseball-game-xxxxx.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef123456"
};
```

## 3단계 — Realtime Database 만들기

1. 왼쪽 메뉴에서 **빌드 → Realtime Database** 클릭
2. **데이터베이스 만들기** 클릭
3. 위치는 **United States (us-central1)** 등 기본값 선택
4. 보안 규칙은 일단 **테스트 모드**로 시작 (잠시 후 4단계에서 규칙을 교체합니다)
5. 데이터베이스가 생성되면 상단에 `https://baseball-game-xxxxx-default-rtdb.firebaseio.com` 같은 **databaseURL**이 보입니다. 이것도 복사해두세요.

## 4단계 — 보안 규칙 적용 (중요)

기본 "테스트 모드"는 30일 후 자동으로 잠기고 보안도 허술합니다. 첨부된 `firebase-rules.json` 내용으로 교체하세요.

1. Realtime Database 화면에서 **규칙(Rules)** 탭 클릭
2. 기존 내용을 모두 지우고 `firebase-rules.json` 파일의 내용을 붙여넣기
3. **게시(Publish)** 클릭

이 규칙은 다음을 보장합니다.
- 누구나 랭킹을 읽을 수 있음 (랭킹보드 표시용)
- 닉네임(1~12자), 시도횟수(1~10), 날짜가 모두 포함된 형식만 기록 가능
- 시도횟수 기준으로 빠른 정렬(인덱스) 지원

> 참고: 이 설정은 누구나 쓰기 가능한 공개 랭킹보드 구조입니다. 완전한 사용자 인증(로그인) 기반 보안이 필요하면 Firebase Authentication 도입이 필요하며, 추가로 안내해 드릴 수 있습니다.

## 5단계 — index.html에 설정값 입력

`index.html` 파일을 열어 다음 부분을 찾으세요 (약 280번째 줄 부근).

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  databaseURL: "https://YOUR_PROJECT_ID-default-rtdb.firebaseio.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

2단계에서 복사한 본인의 실제 값으로 모두 교체하고, `databaseURL`은 3단계에서 확인한 주소를 넣어주세요.

## 6단계 — GitHub에 업로드

기존 파일들(`index.html`, `manifest.json`, `sw.js`, `icons/`)을 덮어쓰기 형태로 다시 업로드하면 됩니다.
(이번에는 `icons` 폴더 전체와 `icon-192.png`, `icon-512.png` 둘 다 빠짐없이 올려주세요.)

업로드 후 1~2분 기다린 다음 `https://jc4006.github.io/baseball_game/index.html`로 접속해서 확인하세요.

---

## 새로 추가된 기능

- 🏆 **랭킹보드**: 게임 성공 시 닉네임을 입력하고 등록하면, 전체 사용자 중 시도 횟수가 적은 순으로 TOP 30이 표시됩니다.
- 📋 **내 기록**: 이 기기에서 플레이한 전체 기록(성공/실패, 정답, 시도 횟수, 날짜)이 저장되어 언제든 확인 가능합니다. (브라우저 로컬 저장소 사용, 기기별로 별도 저장됨)

## 문제 해결

- 랭킹보드에 "Firebase 설정이 필요합니다"라고 뜨면 → `firebaseConfig` 값이 비어있거나 잘못 입력된 상태입니다.
- 랭킹 등록이 안 되면 → Realtime Database 규칙이 제대로 게시되었는지, `databaseURL`이 정확한지 확인하세요.
- 내 기록이 비어있다고 나오면 → 정상입니다. 이 기기에서 게임을 끝까지 플레이한 적이 없는 경우입니다.
