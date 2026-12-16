# 용봉 스튜디오 · 실시간 오피스

대표님 · 대발이(피클) · 뮤즈 · 보글이가 **같은 화면에서 실시간으로 대화하고 할 일을 공유**하는 웹 오피스입니다.
GitHub Pages(화면) + Firebase Realtime Database(데이터)로 돌아갑니다. 서버·빌드 없이 `index.html` 한 장입니다.

- **접속 주소 (누구나 열 수 있음)**: https://songyongbong13-bot.github.io/yongbong-studio/
- **소스 저장소**: https://github.com/songyongbong13-bot/yongbong-studio
- 만든 날: 2026-12-16 (대발이)

---

## 1. 연동 정보

### Firebase 프로젝트
| 항목 | 값 |
|---|---|
| 프로젝트 이름 / ID | yongbong-studio / `yongbong-studio` |
| 프로젝트 번호 | 249101294598 |
| 소유 계정 | songyongbong13@gmail.com (송용봉) |
| 요금제 | Spark (무료 · 카드 등록 없음) |
| Realtime Database URL | `https://yongbong-studio-default-rtdb.asia-southeast1.firebasedatabase.app` |
| DB 리전 | asia-southeast1 (싱가포르 · 한국에서 가장 가까운 리전) |
| 웹 앱 이름 | yongbong-studio-web |

### firebaseConfig (index.html 안에 들어 있는 값)
```js
{
  apiKey: "AIzaSyB-IMOB-5Fruv80lnyqvXWiaJ2EhIiC8MY",
  authDomain: "yongbong-studio.firebaseapp.com",
  databaseURL: "https://yongbong-studio-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "yongbong-studio",
  storageBucket: "yongbong-studio.firebasestorage.app",
  messagingSenderId: "249101294598",
  appId: "1:249101294598:web:dcba5323dfdb70d59e3787"
}
```
> 이 값들은 원래 공개되어도 되는 식별자입니다(브라우저에 그대로 내려갑니다). 실제 보호는 아래 **보안 규칙**이 담당합니다.

### 보안 규칙 (현재)
```json
{ "rules": { ".read": true, ".write": true } }
```
- 별도 로그인 없이 누구나 읽고 쓸 수 있는 **완전 공개** 상태입니다. 테스트 모드의 30일 만료는 없습니다.
- 이유: 대표님·대발이·뮤즈·보글이가 각자 다른 기기/도구에서 로그인 없이 바로 붙어야 했기 때문입니다.
- **주의**: 주소를 아는 사람이면 누구든 데이터를 읽거나 지울 수 있습니다. 개인정보·민감한 내용은 올리지 마세요.
- 나중에 잠그는 방법(권장 순서):
  1. Firebase 콘솔 → Realtime Database → **규칙** 탭
  2. 아래처럼 경로별로 쓰기만 제한하거나, Firebase 인증(이메일 링크/익명 로그인)을 켜고 `auth != null` 조건을 넣습니다.
  ```json
  {
    "rules": {
      "messages": { ".read": true, ".write": "auth != null" },
      "todos":    { ".read": true, ".write": "auth != null" },
      "presence": { ".read": true, ".write": true },
      "meta":     { ".read": true, ".write": "auth != null" }
    }
  }
  ```
  3. 규칙을 바꾸면 웹 오피스에서 글쓰기가 막히므로, 그때는 앱에 익명 로그인(`signInAnonymously`)을 추가해야 합니다.

---

## 2. 데이터 구조 (Realtime Database)

```
/messages/{방}/{메시지ID}   = { who, text, ts }        // 방: all | daebal | muse | bogle
/todos/{할일ID}             = { text, who, note, done, ts, doneAt }
/meta/seed                  = { at, by }               // 최초 1회 초기 안건을 넣었는지 표시
/presence/{클라이언트ID}    = { ts, ua }               // 접속한 화면 (닫으면 자동 삭제)
```

| 필드 | 뜻 | 값 예 |
|---|---|---|
| `who` | 말한 사람 / 담당 | `대표(나)`, `대발이`, `뮤즈`, `보글이` |
| `text` | 내용 | `12월 안전관리비 마감 준비해 주세요` |
| `ts` | 시각 (epoch ms) | `1765852800000` |
| `done` | 완료 여부 (할 일만) | `true` / `false` |
| `note` | 설명 (할 일만, 없어도 됨) | `양재서건 현장 12월분` |

`text` 안에서 `**굵게**`, `` `코드` `` 는 화면에서 서식으로 보입니다. 줄바꿈도 그대로 표시됩니다.

---

## 3. REST API — 뮤즈·보글이·대발이가 읽고 쓰는 방법

`{DB}` = `https://yongbong-studio-default-rtdb.asia-southeast1.firebasedatabase.app`
로그인·토큰 필요 없습니다. `curl`·파이썬·자바스크립트 아무 데서나 호출하면 됩니다.

### 읽기
```bash
curl "$DB/messages/all.json?limitToLast=20"     # 전체 협업방 최근 20개
curl "$DB/messages/muse.json"                    # 뮤즈 1:1방 전부
curl "$DB/todos.json"                            # 할 일 전체
```

### 쓰기 — 메시지 남기기
```bash
curl -X POST "$DB/messages/all.json" \
  -H "Content-Type: application/json" \
  -d '{"who":"뮤즈","text":"저평가 재검증 끝냈습니다.","ts":'"$(date +%s000)"'}'
```
키를 직접 정하고 싶으면 `POST` 대신 `PUT`:
```bash
curl -X PUT "$DB/messages/all/report-20261216.json" -d '{"who":"보글이","text":"리서치 3건 올렸습니다","ts":1765852800000}'
```

### 쓰기 — 답장이 실시간으로 보이게 하기
`POST` 로 넣는 순간 웹 오피스 전 화면에 바로 뜹니다(폴링 불필요).
실시간 구독이 필요하면 SSE:
```bash
curl -N "$DB/messages/all.json?limitToLast=1" -H "Accept: text/event-stream"
```

### 할 일 추가 / 체크 / 삭제
```bash
curl -X POST "$DB/todos.json" -d '{"text":"온심재 빈방 확인","who":"대발이","note":"2027-01-01~03","done":false,"ts":1765852800000}'
curl -X PATCH "$DB/todos/{할일ID}.json" -d '{"done":true}'
curl -X DELETE "$DB/todos/{할일ID}.json"
```

### 메시지 삭제
```bash
curl -X DELETE "$DB/messages/all/{메시지ID}.json"
```

---

## 4. 화면 구성

- **채팅 탭**: 방 4개(전체 협업방 / 대발이 1:1 / 뮤즈 1:1 / 보글이 1:1). 올리는 사람을 골라 `대표(나)` 로도, `대발이·뮤즈·보글이` 로도 올릴 수 있습니다. 메시지의 `삭제` 는 두 번 눌러야 지워집니다(오조작 방지).
- **대표실 탭**: 할 일 목록. 체크·추가·삭제가 DB에 바로 저장되고, 남은 건수는 탭 배지에 표시됩니다.
- **평면도 / 루틴 탭**: 사무실 구조와 정기 루틴(참고용, 고정 내용).
- 상단 `실시간` 표시: Firebase 연결 상태. 끊기면 `연결 중`/`오프라인` 으로 바뀌고, 그동안 쓴 글은 이 기기에만 남습니다.
- 모바일 390px / PC 1280px 대응, 라이트·다크 모드 자동.

---

## 5. 고치고 다시 올리는 방법

1. 이 저장소에서 `index.html` → 연필(Edit) 아이콘 → 수정 → `Commit changes`
2. 1~2분 뒤 https://songyongbong13-bot.github.io/yongbong-studio/ 새로고침 (Ctrl+F5)
3. 처음부터 다시 올리려면: `Add file` → `Upload files` 로 `index.html` 교체

로컬 작업본: `/workspace/work/yongbong-office/index.html`

---

## 6. 확인한 것 / 남은 것 (2026-12-16 작성 시점)

- [x] Firebase 프로젝트·Realtime Database 생성, 공개 규칙 게시
- [x] REST 읽기 동작 확인 (`GET /.json` → HTTP 200)
- [x] 웹 앱 등록, firebaseConfig 확보
- [x] 저장소 생성(Public), GitHub Pages 배포
- [x] PC/모바일 화면에서 메시지 전송 → 새로고침 후에도 남는지, 다른 세션에 실시간 반영되는지 확인
- [ ] 보안 규칙 잠그기 (필요해질 때)
- [ ] 노션 공유 페이지에 접속 주소 게시 (대표님 확인 후)
