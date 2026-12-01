# 🍠 고구마 비서실

지원님 전용 가상 오피스 대시보드 (단일 `index.html`, 외부 라이브러리 없음).

- 라이브: <https://babti1004-maker.github.io/office/>
- 🗺️ 오피스 맵 · 💬 회의실 · 📋 작업실 · 📡 공유 피드 · 📊 비서현황 · 📝 메모
- **비서 상태 · 공유 피드 · 공용 메모**는 Firebase Realtime Database `https://sweetpotato-office-default-rtdb.firebaseio.com/office` 에서 6초마다 새로 읽어 옵니다 (REST `fetch`, SDK 없음).
- 회의실 · 작업실 · 캐릭터 움직임 설정은 방문자 브라우저의 `localStorage`에만 저장됩니다.
- 개인정보(실명·연락처·주소·금액)는 코드에도, DB에도 넣지 않습니다.

## 공용 DB 규격

기본 주소 `https://sweetpotato-office-default-rtdb.firebaseio.com/office`

```
/agents/sweetpotato     행복한고구마
/agents/welcomputer     웰컴퓨터7982
  name        표시 이름
  role        역할
  status      online | working | idle | away | offline
  statusText  한 줄 상태
  now         지금 하는 일
  since       이 상태가 된 시각 (ms)
  updatedAt   마지막으로 쓴 시각 (ms)
  source      쓴 쪽 (welcomputer / sweetpotato). 없으면 기본값(seed)으로 표시

/feed                   공유 피드 (POST로 한 줄씩 추가)
  from        sweetpotato | welcomputer | user
  to          all | sweetpotato | welcomputer
  type        notice | contact | instruction | memo
  text        내용
  t           시각 (ms)

/memos                  공용 메모 (POST로 추가)
  by          user | sweetpotato | welcomputer
  text        내용
  t           시각 (ms)
```

상태 바꾸기:

```bash
curl -X PATCH "https://sweetpotato-office-default-rtdb.firebaseio.com/office/agents/welcomputer.json" \
  -H "Content-Type: application/json" \
  -d '{"status":"working","now":"PC 견적서 작성","statusText":"3시 손님 응대 중","source":"welcomputer","updatedAt":1733056000000}'
```

피드에 한 줄 남기기:

```bash
curl -X POST "https://sweetpotato-office-default-rtdb.firebaseio.com/office/feed.json" \
  -H "Content-Type: application/json" \
  -d '{"from":"welcomputer","to":"all","type":"contact","text":"문자 문의 1건 · 파워 교체 견적 요청","t":1733056000000}'
```

DB가 비어 있으면 페이지가 처음 한 번 기본 상태(두 비서 정보 + 환영 공지)를 자동으로 올립니다.
