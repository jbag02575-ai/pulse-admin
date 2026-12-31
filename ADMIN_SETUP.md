# Pulse Admin — 지환님용 초간단 설정 안내서 (4단계)

`PulseCare` · `PulseLingo` · `PulseMiles` · `PulseRecover`를 **무료($0)**로 관리하는 관리자 콘솔이에요.
`work/pulse-admin/` 폴더의 파일은 딱 3개예요.

| 파일 | 역할 |
|---|---|
| `index.html` | 모바일 우선 단일 파일 관리자 콘솔 (비밀값 하드코딩 **0건**) |
| `firestore.rules` | Pulse 통합 보안 규칙 (관리자만 읽기·삭제) |
| `ADMIN_SETUP.md` | 이 안내서 |

> 관리자 계정: **`jbag02575@gmail.com`** (Google 로그인)
> Firebase 프로젝트: **`pulsecare-db8a5`** (Spark 무료 플랜 그대로 사용, 카드 등록 불필요)
> 클린 필터 v1.0 점검 결과: **`[차단된 요소 없음]`** — 추천코드·제휴·배너·트래킹·외부 폰트 0건, 외부 리소스는 Firebase 공식 CDN(`www.gstatic.com`)뿐.

---

## ① `firestore.rules` 게시 (5분, 한 번만)

1. <https://console.firebase.google.com/> 접속 → **`pulsecare-db8a5`** 프로젝트 열기
2. 왼쪽 메뉴 **Firestore Database** → 위쪽 **규칙(Rules)** 탭
   - *아직 Firestore 데이터베이스가 없다면*: Firestore Database → **데이터베이스 만들기** → **프로덕션 모드** → 위치 **서울(`asia-northeast3`)** → 사용 설정
3. 규칙 편집기의 기존 내용을 **전부 지우고**, 이 폴더의 `firestore.rules` 내용을 **통째로 붙여넣기**
4. 오른쪽 위 **게시(Publish)** → "규칙이 게시됨" 확인

> ⚠️ **이전에 이미 규칙을 게시한 적이 있다면(v6 이하) 꼭 다시 붙여넣고 게시하세요.** v7에서 `recover_tickets`(PulseRecover 문의함) 규칙과 `app_notices`의 `PulseRecover` 앱 값이 추가됐어요. 다시 게시하지 않으면 PulseRecover 문의가 `permission-denied`로 거부되고 PulseRecover 공지도 저장되지 않아요.

**이렇게 바뀌어요 (기존 기능은 그대로)**

- `fold_leaderboard`: 앱 사용자는 지금처럼 읽기(로그인) + 본인 기록만 만들기/수정. **삭제는 `jbag02575@gmail.com` 관리자만** 가능
- `support_tickets`(PulseCare): 앱 사용자는 지금처럼 **보내기만** 가능. **읽기·삭제는 관리자만**, 수정은 아무도 못 함
  - *(v6+)* 선택 스크린샷 첨부 2키 추가 허용: `screenshotBase64`(450,000자 이하) · `screenshotMime`(`image/jpeg` · `image/webp` · `image/png`). 없던 기존 9키 문의는 100% 그대로 통과
- `lingo_tickets`(PulseLingo) · `miles_tickets`(PulseMiles) · **`recover_tickets`(PulseRecover, v7+)** : `support_tickets`와 동일한 스키마(+선택 필드 `app`)로 **미리 준비**해 둠 — 선택 스크린샷 2키도 동일하게 허용
  - PulseRecover(`com.pulserecover.app`)는 같은 `pulsecare-db8a5` 프로젝트의 Android 앱으로 등록해 `google-services.json`을 연결하고, 문의·오류함은 `recover_tickets` 컬렉션에 익명 인증으로 **생성만** 해요 (읽기·삭제는 관리자만)
- **`app_notices/{noticeId}`** *(신규 · 공지사항 · 업데이트 릴리즈 노트 통합 컬렉션)*
  - **읽기**: 관리자 또는 `published == true` — 공개한 공지·업데이트는 **로그인 없이 누구나** 읽어요. 앱은 `where('published','==',true)` 단일 필드 쿼리만 써서 복합 인덱스가 필요 없어요
  - **임시저장 초안(`published == false`)은 관리자만** 읽기 가능
  - **만들기·수정·삭제는 관리자만** — 값 검증(`isValidNotice`) 통과 시에만 저장
  - 허용 키: 필수 9키 `app`(`ALL`/`PulseCare`/`PulseLingo`/`PulseMiles`/`PulseRecover`) · `kind`(`notice`/`release`/`maintenance`) · `versionName`(32자 이하) · `title`(1~120자) · `body`(1~3000자) · `pinned` · `published` · `createdAt` · `updatedAt`(=`request.time`) + 선택 3키 `titleEn`(120자 이하) · `bodyEn`(3000자 이하) · `storeUrl`(500자 이하, 빈 문자열 또는 `https://`로 시작). 그 외 키는 `hasOnly` 화이트리스트로 거부
- **`redeem_codes/{codeHash}`** *(신규 · 1회용 리딤코드 · 무료 선물 쿠폰)*
  - 문서 ID = 평문 코드 정규화(`code.toUpperCase().replace(/[^A-Z0-9]/g, '')`) 후 **SHA-256 소문자 hex 64자**. 평문 코드는 DB에 저장하지 않음
  - **목록(`list`)은 관리자만** (일반 유저 스캔 100% 차단) / 정확한 해시 1건 조회(`get`)는 로그인한(익명 포함) 사용자만
  - 만들기·삭제는 관리자만 / 수정은 관리자 또는 **미사용·미만료 코드를 본인 uid로 `used=true` 전환**(`used` · `usedBy` · `usedAt` 3개 키만 변경)
  - `grantDays`(혜택 지속 일수, `0` = 평생) 포함
- **`admin_vip/{uid}`** *(신규 · VIP 명단)*
  - 조회(`get`)는 관리자 또는 본인 / 목록·삭제는 관리자만
  - 만들기·수정은 관리자 또는 **유효한 리딤코드를 사용(커밋 후 `used=true`, `usedBy=본인 uid`)한 본인만** — `pro` · `aiPass` · `adminBadge` · `app` · `grantDays`가 리딤코드 값과 일치해야 함
  - `vipExpiresAt`: `grantDays == 0`이면 `null`, `> 0`이면 Timestamp이며 `now + (grantDays + 1)일` 이하 (+1일 시계 오차 버퍼, 7일 쿠폰 → 평생 위조 차단)
- **`battery_certs/{certId}`** *(신규 · PulseCare 중고거래 QR 배터리 인증서 — 개인정보 0건 · write-once)*
  - 조회(`get`)는 **누구나** 가능 — QR 검증 페이지(`?cert={certId}`)가 로그인·API 키 없이 Firestore REST로 1건만 읽어요
  - 목록(`list`)·삭제(`delete`)는 관리자만 / **수정(`update`)은 아무도 불가** (위조 수정 100% 차단)
  - 만들기(`create`)는 로그인한(익명 포함) 사용자만 — 필수 3키 `model` · `healthPct` · `trustGrade` + 측정 시각(`measuredAt` 숫자 ms 또는 `createdAt == request.time`). 선택 필드 `cycleCount` · `cycles` · `appVersion` · `basis` · `designMah` · `estMah` · `hash` · `uid` 허용(있을 때만 타입·범위 검증)
  - **AI 종합 진단 소견(선택, PulseCare v1.6.2+)** — `aiSummary`(문자열 1~280자) · `aiCheckedAt`(정수 epoch ms 1~4102444800000) · `aiModel`(문자열 1~64자). 셋 다 선택이라 기존 6키 인증서와 100% 호환. 허용 키는 `hasOnly` 화이트리스트로 제한하며, 무결성 `hash`는 기존 6개 측정 키(`certId|model|healthPct|cycleCount|trustGrade|measuredAt`)만 서명해 AI 필드는 해시 대상에 넣지 않음
- 그 밖의 모든 경로는 기본 거부(`allow read, write: if false`)

---

## ② Firebase Auth → Google 로그인 켜기

1. 왼쪽 메뉴 **Build → Authentication** → 처음이면 **시작하기**
2. **Sign-in method** 탭 → **Google** 클릭 → **사용 설정** 켬 → 프로젝트 지원 이메일 **`jbag02575@gmail.com`** 선택 → **저장**
3. ⚠️ **익명(Anonymous)은 끄지 마세요.** Pulse 앱(PulseCare·PulseLingo·PulseMiles·PulseRecover)의 순위표 등록과 오류함 전송이 지금도 익명 로그인을 써요.
4. **Settings** 탭 → **승인된 도메인(Authorized domains)** → **`도메인 추가`** →
   - ④단계에서 GitHub Pages를 쓰면 **`jbag02575-ai.github.io`** 를 추가해요 (프로토콜·경로 없이 **호스트만**)
   - `localhost`는 기본으로 들어 있어요. `pulsecare-db8a5.firebaseapp.com` / `pulsecare-db8a5.web.app`도 기본 포함.

---

## ③ 웹 앱 `</>` 등록 → 설정 JSON 붙여넣기

1. Firebase 콘솔 왼쪽 위 **⚙ 프로젝트 설정** → 아래로 스크롤 → **내 앱**
2. **앱 추가 → 웹 앱 `</>`** 클릭 (이미 웹 앱이 있으면 그대로 사용)
   - 앱 닉네임 예: `Pulse Admin` → **앱 등록**
3. **SDK 설정 및 구성**에 나오는 `const firebaseConfig = { ... };` **전체를 복사**
   - ⚠️ Android 앱의 `google-services.json`이 아니라 **웹 앱의 `firebaseConfig`** 여야 해요. (`appId`에 `:web:`이 들어 있으면 정답)
4. 이 폴더에서 간단히 미리 보기:
   ```bash
   cd work/pulse-admin
   python3 -m http.server 8080
   ```
   브라우저에서 `http://localhost:8080/` 열기 → 첫 화면의 입력칸에 `firebaseConfig` **전체를 붙여넣기** → **저장하고 시작하기**
5. **Google 계정으로 로그인** → `jbag02575@gmail.com` 선택 → 콘솔 열림!
   - 설정 값은 **이 브라우저의 localStorage에만** 저장돼요. 페이지 소스에는 비밀값이 없어요.
   - 다른 기기·브라우저에서는 같은 `firebaseConfig`를 한 번 더 붙여넣으면 돼요. (⚙ 설정 → 변경 / **설정 초기화**)
   - 관리자 계정이 아닌 이메일로 로그인하면 **즉시 자동 로그아웃**되고 "관리자 계정이 아니에요" 화면이 나와요.

---

## ④ GitHub Pages 무료 배포 → 승인된 도메인 → 폰 홈 화면 추가

### A. GitHub Pages에 올리기 (무료, Public 저장소)

1. <https://github.com/new> → Repository name **`pulse-admin`** → **Public** → **Create repository**
   - *저장소만 만들어서 알려 주시면 피클이 파일을 올려 드릴 수 있어요.* (지금 연결된 GitHub 토큰에는 저장소 생성 권한만 없어요)
2. 저장소 페이지에서 **Add file → Upload files** → `index.html`, `ADMIN_SETUP.md` 업로드 (비밀값이 없어서 Public이어도 안전해요; `firestore.rules`는 굳이 올리지 않아도 돼요) → **Commit changes**
3. 저장소 **Settings → Pages** → Build and deployment
   - Source: **Deploy from a branch** → Branch: **`main`** / **`/ (root)`** → **Save**
4. 1~2분 뒤 주소 확인: **`https://jbag02575-ai.github.io/pulse-admin/`**
   - 저장소 이름을 다르게 만들었다면 주소도 그 이름이 돼요(`https://jbag02575-ai.github.io/저장소이름/`).

### B. Firebase에 배포 도메인 허용 (로그인에 꼭 필요)

- Firebase 콘솔 → **Authentication → Settings → 승인된 도메인 → 도메인 추가** → **`jbag02575-ai.github.io`** 추가
- 이걸 빼먹으면 로그인할 때 `auth/unauthorized-domain` 오류가 나요. (안내 문구가 화면에 그대로 떠요)

### C. 폰 홈 화면에 앱처럼 추가

- **Chrome**: 위 주소를 연 뒤 오른쪽 위 **⋮ → 홈 화면에 추가**(또는 **앱 설치**) → **추가**
- **삼성 인터넷**: 메뉴 **≡ → 페이지 추가 → 홈 화면** → **추가**
- 홈 화면 아이콘을 누르면 로그인 상태가 유지돼서 바로 관리자 콘솔이 열려요.

> 대안: Firebase 무료 호스팅(`firebase deploy --only hosting`)을 써도 돼요. 그때는 승인된 도메인에 `pulsecare-db8a5.web.app`이 이미 기본 포함이라 바로 로그인돼요.

---

## 사용법 (짧게)

- **탭 7개**: `🏆 폴드 순위표` · `🩺 PulseCare` · `🎙️ PulseLingo` · `🏁 PulseMiles` · `🛡️ PulseRecover` · `🎟️ 코드·VIP` · `📢 공지·업데이트`
  - 폰에서는 화면 아래 **하단 7탭**(`순위표` · `Care` · `Lingo` · `Miles` · `Recover` · `코드·VIP` · `공지`), PC(≥840px)에서는 **왼쪽 슬림 사이드바**로 자동 전환돼요.
  - `🛡️ PulseRecover` 탭은 `recover_tickets` 문의함이에요 — 검색 · `🚨 크래시만` · `📎 스크린샷만` · 스크린샷 라이트박스 · `[👑 VIP 부여]` · `처리완료·삭제`까지 다른 앱 문의함과 똑같이 동작해요.
- **📢 공지·업데이트 탭** (`app_notices` — 네 앱 공통 공지·업데이트 릴리즈 노트):
  - **앱 선택**: `ALL` · `PulseCare` · `PulseLingo` · `PulseMiles` · `PulseRecover` / **종류**: `📢 공지`(`notice`) · `🚀 업데이트`(`release`) · `🛠️ 점검·중요`(`maintenance`)
  - **앱 버전(`versionName`)**: `kind = release`(업데이트)일 때 입력 필수·강조 표시(예: `1.6.5`), 공지·점검은 선택
  - **제목(한국어)** 최대 120자 · **본문(한국어)** 최대 3000자 — 입력하는 대로 실시간 글자 수 표시
  - **`🌍 해외 사용자 영어 (선택)`** 펼침: `titleEn`(120자) · `bodyEn`(3000자)
  - **스토어 업데이트 링크(선택)**: `https://`로 시작하는 주소만 저장 가능(아니면 빨간 테두리 + 안내)
  - **토글**: `📌 상단 고정 (앱 홈 배너 노출)` · `👁️ 바로 공개`(끄면 임시저장 초안 — 관리자만 보임)
  - **`[🚀 릴리즈 노트 템플릿 채우기]`**: 선택한 앱·버전으로 제목·본문 초안을 채워 줘요(이미 내용이 있으면 덮어쓰지 않음)
  - **목록**: 앱 필터(`전체`/`ALL`/`PulseCare`/`PulseLingo`/`PulseMiles`/`PulseRecover`) · 종류 필터(`전체`/`공지`/`업데이트`/`점검`) · 검색(제목·본문·버전) / 정렬은 `📌 고정` 먼저, 그다음 최신순
  - **카드 배지**: 종류 · 앱 · 버전 · `📌 고정` · `임시저장`(미공개) · `🌍 EN` / 버튼: `[수정]` · `[📌 고정/해제]` · `[👁️ 공개]/[🙈 숨김]` · `[삭제]`(2단계 확인)
  - `permission-denied`가 뜨면 목록 위 노란 배너와 함께 `firestore.rules` 재게시를 안내해요
- **🎟️ 코드·VIP 탭** (관리자 1회용 리딤코드 + 무료 선물 쿠폰 + VIP 명단):
  - 정책 안내: *무료 선물·테스터·보상용 전용 (외부 유료 판매 시 Play 결제 정책 위반)*
  - **앱 선택**: `ALL(PA)` · `PulseCare(PC)` · `PulseLingo(PL)` · `PulseMiles(PM)` — 코드 접두사가 앱마다 달라요
  - **코드 유효기간(입력 마감)**: 10분 / 1시간 / 24시간 / 7일 / 30일
  - **발급 수량**: 자유 숫자 입력 `1~500` (빠른 칩 `1·5·10·50장`) — Firestore `writeBatch` 1회 최대 500개, 500 초과는 안내 후 차단
  - **혜택**: `PRO (온디바이스)`(기본 ON) · `AI 패스` · `관리자 배지`
  - **혜택 기간(`grantDays`)**: `7일 / 30일 / 90일 / 1년 / 평생(0)` 칩 또는 `직접 입력 (일)` (`0` = 평생, `1~3650`)
  - **메모 프리셋**: `관리자 본인` · `버그 보상` · `체험단·유튜버` · `지인 선물` 또는 직접 입력
  - **`[🎟️ 1회용 코드 발급]`** → 발급 직후 **평문 코드 1회 표시 박스**가 나타나요(새로고침하거나 `[화면에서 지우기]`를 누르면 다시 볼 수 없어요 · DB엔 SHA-256 해시만 저장):
    - 코드별 `[복사]` · **`[전체 복사]`** · **`[⬇️ CSV 저장]`** (UTF-8 BOM, 코드·앱·혜택·기간·유효기한·메모·codeHash)
    - **카톡/DM 선물 메시지** 자동 생성 + 편집 + **`[메시지 복사]`** (예: `🎁 [PulseMiles] PRO 30일 무료 쿠폰 / 코드: PM-XXXX-XXXX / 사용법: 앱 설정 → 무료 쿠폰·초대 코드 등록 / 유효기간: ~2027-01-27`)
  - **발급 코드 목록**: 상태 배지 `대기중` / `사용됨` / `만료됨`, 앱, 혜택, 혜택 기간, 메모, `[폐기/삭제]`(2단계 확인)
  - **VIP 목록 (`admin_vip`)**: UID 직접 입력 발급/수정(`PRO` · `AI 패스` · `관리자 배지` 체크, 혜택 기간, 메모) + 카드의 `[수정]` / `[회수]`(2단계 확인)
  - **문의 카드의 `[👑 VIP 부여]`**: `PulseCare` · `PulseLingo` · `PulseMiles` · `PulseRecover` 문의 카드에서 클릭 1번 → 해당 `uid`에 VIP(기본 PRO · 평생)를 바로 부여
- **검색**: 입력하면 바로 필터돼요. (순위표 = 닉네임·기기명 / 문의함 = 메시지·기기·버전·OS·언어 등)
- **문의함 필터**: `🚨 크래시만` · `📎 스크린샷만` 버튼으로 크래시 문의나 스크린샷이 첨부된 문의만 볼 수 있어요(둘 다 켜면 둘 다 해당하는 문의만).
- **문의 스크린샷 첨부(v6+)**: 앱 문의에 `screenshotBase64` + `screenshotMime`이 있으면 카드에 `📎 스크린샷` 배지와 썸네일(최대 높이 220px)이 떠요. 썸네일을 누르면 **전체화면 라이트박스**가 열려 원본 크기·대략 용량(KB)·MIME을 보여 주고 `[⬇️ 이미지 저장]`(`pulse-ticket-{문서ID}.jpg/png/webp`) · 닫기 버튼 · Esc · 배경 클릭으로 닫을 수 있어요. Firebase Storage 없이(Spark $0) Firestore 문서 안에 base64(45만 자 이하 ≈ 330KB 원본)로만 저장해요.
- **새로고침**: 각 탭 오른쪽 위 ↻ 버튼. 다른 탭에 갔다 오면 1분이 지났을 때 자동으로 새로 불러와요.
- **삭제(2단계 확인)**:
  - 순위표 `삭제` → ① "순위표 기록을 삭제할까요? (1/2)" → **다음 단계** → ② "정말 삭제할까요? (2/2)" → **영구 삭제**
  - 문의함 `처리완료·삭제` → ① 문의 내용 미리보기 확인 → **다음 단계** → ② **처리완료·삭제**
  - 삭제하면 Firebase 서버에서 바로 지워지고 목록에서 사라져요. (되돌릴 수 없음)
- **진단 로그**: `진단 로그 보기`로 펼치기/접기, `로그 복사`로 문의 내용 + 진단 로그 전체를 클립보드에 복사
- **⚙ 설정**: 연결된 `projectId` / `authDomain` / `appId` / 마스킹된 `apiKey` 확인, 새 설정 붙여넣기, **설정 초기화**
- **🔋 배터리 인증서 공개 검증 (`?cert={certId}`)**: PulseCare가 인증카드 QR에 넣는 주소 `https://jbag02575-ai.github.io/pulse-admin/?cert={certId}`로 열면 **Google 로그인 없이** 다크 리퀴드 글래스 「PulseCare 배터리 인증서」 카드가 바로 떠요. 기종 · 배터리 건강도(원형 게이지) · 충전 사이클 · 측정 신뢰 등급(`A`/`B`/`C` 배지 + 1줄 근거) · 측정 시각 · 앱 버전(있으면) · 설계/추정 용량(있으면) · 무결성 안내("서버 저장 원본 — 포토샵 위조 방지 · Android 기기 제공치 기준")를 보여 주고, 하단에 `관리자 홈으로 돌아가기` 링크가 있어요. (규칙에 `battery_certs` `allow get: if true` 게시 후 동작) 인증서에 `aiSummary`가 있으면 보라색 리퀴드 글래스 **`✨ AI 종합 진단 소견`** 카드(`aiSummary` · AI 검토 시각 `aiCheckedAt` · 모델 배지 `aiModel` · `AI 참고 의견 · 정식 서비스 점검 아님`)가 추가로 보이고, 없는 기존 인증서에서는 그 카드가 통째로 숨겨져요.

---

## 문제 해결 (FAQ)

| 화면에 뜨는 메시지 | 원인·해결 |
|---|---|
| `권한이 거부됐어요 (permission-denied)` | ① `firestore.rules` 게시 확인(v7은 `recover_tickets` · `app_notices`의 `PulseRecover` 포함 — 이미 게시했던 적이 있으면 **다시 붙여넣고 게시**) ② `jbag02575@gmail.com`으로 로그인 확인 ③ `email_verified`가 true인 Google 계정인지 확인 |
| `auth/unauthorized-domain` | ②-4 승인된 도메인에 배포 주소의 **호스트**(`jbag02575-ai.github.io`) 추가 |
| `auth/operation-not-allowed` | ② Google 로그인 **사용 설정**이 꺼져 있음 |
| `auth/configuration-not-found` | Authentication이 아직 시작 전 → 콘솔에서 **시작하기** |
| "이 appId는 웹 앱이 아니에요" | Android용 값이 아니라 **웹 앱 `</>`** 의 `firebaseConfig` 복사 |
| "authDomain은 ... 도메인 형식이어야" | `https://`나 `/`를 뺀 도메인만 (`pulsecare-db8a5.firebaseapp.com`) |
| 로그인 창이 바로 닫혀요 | 다시 시도해 주세요. 계속되면 ⚙ 설정에서 설정을 다시 저장해 보세요. |
| 설정을 잘못 넣어 아무것도 안 보여요 | 처음 설정 화면이나 ⚙ 설정 → **설정 초기화** → 다시 붙여넣기 |
| 데이터가 안 보여요 | Firebase 콘솔 → Firestore Database에 해당 컬렉션(`fold_leaderboard`, `support_tickets` 등) 문서가 있는지 확인. 컬렉션이 비어 있으면 "아직 ... 없어요"가 정상이에요 |
| 로그인 유지가 안 돼요 | 시크릿 모드/쿠키 차단이면 localStorage가 지워져요. 일반 브라우저 탭·홈 화면 추가 앱으로 사용해 주세요 |

**무료 한도 참고 (Spark 플랜)**: Firestore 무료 일일 한도(읽기 50,000 / 쓰기 20,000 / 삭제 20,000)와 Google 로그인(무료)만 사용해요. 카드 등록 없이 충분해요.

---

## 보안 메모

- **서버 차단**: `firestore.rules`의 `isAdmin()`이 `request.auth.token.email == 'jbag02575@gmail.com'` **그리고** `email_verified == true`일 때만 읽기·삭제를 허용해요. 주소를 알아도 남의 계정은 데이터를 못 읽고 못 지워요.
- **리딤코드는 해시만 저장**: `redeem_codes` 문서 ID는 정규화된 평문 코드의 SHA-256 hex이고 평문은 저장하지 않아요. 목록 조회는 관리자만 가능하고, 일반 사용자는 정확한 해시를 아는 1건만 조회할 수 있어요. 1회 사용(`used`)·본인 uid(`usedBy`)·미사용·미만료를 규칙에서 서버로 검증해 재사용을 막아요. `admin_vip`의 `grantDays`·`vipExpiresAt`도 리딤코드 값과 일치해야 하고 기간 상한(+1일 버퍼)을 넘으면 거부돼요.
- **이중 차단**: 콘솔 화면에서도 관리자가 아닌 이메일은 즉시 로그아웃시켜요.
- **앱 사용자 권한은 그대로**: 익명 인증 사용자는 `fold_leaderboard` 읽기 + 본인 기록 쓰기, `*_tickets` 생성만 가능해요. 오류함 읽기·삭제·수정은 앱에서도 불가.
- **비밀값 0건**: `index.html`에는 API 키·비밀번호·토큰이 하드코딩돼 있지 않고, Firebase 웹 앱 설정은 브라우저 localStorage에만 사용자가 직접 넣어요. Public 저장소에 올려도 안전해요. 검색엔진에는 `noindex` 메타로 색인되지 않게 해 두었어요.
- **XSS 안전**: Firestore에서 읽은 모든 값(닉네임·메시지·진단 로그·인증서 필드·공지 제목/본문 등)은 `textContent`/DOM 생성으로만 그려요. (`innerHTML` 사용 0건)
  - 스크린샷은 `screenshotMime`이 `image/jpeg` · `image/webp` · `image/png` 중 하나이고 `screenshotBase64`가 `/^[A-Za-z0-9+/=\s]+$/` · 45만 자 이하일 때만 `data:` 이미지로 그려요(아니면 무시)
  - `storeUrl`은 `https://`로 시작하고 URL로 해석되는 주소일 때만 `href`에 넣어요
- **공지·업데이트 공개 범위**: `app_notices`는 `published == true`인 문서만 로그인 없이 읽혀요(`allow read: if isAdmin() || resource.data.published == true`). 초안은 관리자만 읽고, 쓰기·삭제는 관리자만 가능해요. 공지·목록은 모두 텍스트(개인정보 없음)이며 Firebase Storage를 쓰지 않아 Spark 무료 플랜($0) 그대로예요.
- **배터리 인증서 공개 검증**: `battery_certs`는 개인정보 0건(기종·건강도·사이클·신뢰등급·측정일·해시)만 저장하고, 누구나 **정확한 `certId` 1건만 `get`** 가능해요. 목록 스캔은 관리자만, 수정은 규칙상 불가(`allow update: if false`)예요. 검증 페이지는 로그인·API 키 없이 `firestore.googleapis.com` 공개 REST GET 1건만 호출해요.
- **외부 요청 최소화**: Firebase 공식 CDN ESM(`firebase-app.js`, `firebase-auth.js`, `firebase-firestore.js` 10.14.1) 3개 + 배터리 인증서 공개 검증 시 Firestore 공식 REST(`firestore.googleapis.com`) 1건뿐. 폰트·이미지·분석·광고 스크립트 0건.
