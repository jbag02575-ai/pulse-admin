# Pulse Admin — 지환님용 초간단 설정 안내서 (4단계)

`PulseCare` · `PulseLingo` · `PulseMiles` 삼총사를 **무료($0)**로 관리하는 관리자 콘솔이에요.
`work/pulse-admin/` 폴더의 파일은 딱 3개예요.

| 파일 | 역할 |
|---|---|
| `index.html` | 모바일 우선 단일 파일 관리자 콘솔 (비밀값 하드코딩 **0건**) |
| `firestore.rules` | 삼총사 통합 보안 규칙 (관리자만 읽기·삭제) |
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

**이렇게 바뀌어요 (기존 기능은 그대로)**

- `fold_leaderboard`: 앱 사용자는 지금처럼 읽기(로그인) + 본인 기록만 만들기/수정. **삭제는 `jbag02575@gmail.com` 관리자만** 가능
- `support_tickets`(PulseCare): 앱 사용자는 지금처럼 **보내기만** 가능. **읽기·삭제는 관리자만**, 수정은 아무도 못 함
- `lingo_tickets`(PulseLingo) · `miles_tickets`(PulseMiles): `support_tickets`와 동일한 스키마(+선택 필드 `app`)로 **미리 준비**해 둠
- 그 밖의 모든 경로는 기본 거부(`allow read, write: if false`)

---

## ② Firebase Auth → Google 로그인 켜기

1. 왼쪽 메뉴 **Build → Authentication** → 처음이면 **시작하기**
2. **Sign-in method** 탭 → **Google** 클릭 → **사용 설정** 켬 → 프로젝트 지원 이메일 **`jbag02575@gmail.com`** 선택 → **저장**
3. ⚠️ **익명(Anonymous)은 끄지 마세요.** 삼총사 앱의 순위표 등록과 오류함 전송이 지금도 익명 로그인을 써요.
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

- **탭 4개**: `🏆 폴드 순위표` · `🩺 PulseCare` · `🎙️ PulseLingo` · `🏁 PulseMiles`
  - 폰에서는 화면 아래 **하단 4탭**, PC(≥840px)에서는 **왼쪽 슬림 사이드바**로 자동 전환돼요.
- **검색**: 입력하면 바로 필터돼요. (순위표 = 닉네임·기기명 / 문의함 = 메시지·기기·버전·OS·언어 등)
- **문의함 필터**: `🚨 크래시만` 버튼으로 크래시 문의만 볼 수 있어요.
- **새로고침**: 각 탭 오른쪽 위 ↻ 버튼. 다른 탭에 갔다 오면 1분이 지났을 때 자동으로 새로 불러와요.
- **삭제(2단계 확인)**:
  - 순위표 `삭제` → ① "순위표 기록을 삭제할까요? (1/2)" → **다음 단계** → ② "정말 삭제할까요? (2/2)" → **영구 삭제**
  - 문의함 `처리완료·삭제` → ① 문의 내용 미리보기 확인 → **다음 단계** → ② **처리완료·삭제**
  - 삭제하면 Firebase 서버에서 바로 지워지고 목록에서 사라져요. (되돌릴 수 없음)
- **진단 로그**: `진단 로그 보기`로 펼치기/접기, `로그 복사`로 문의 내용 + 진단 로그 전체를 클립보드에 복사
- **⚙ 설정**: 연결된 `projectId` / `authDomain` / `appId` / 마스킹된 `apiKey` 확인, 새 설정 붙여넣기, **설정 초기화**

---

## 문제 해결 (FAQ)

| 화면에 뜨는 메시지 | 원인·해결 |
|---|---|
| `권한이 거부됐어요 (permission-denied)` | ① `firestore.rules` 게시 확인 ② `jbag02575@gmail.com`으로 로그인 확인 ③ `email_verified`가 true인 Google 계정인지 확인 |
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
- **이중 차단**: 콘솔 화면에서도 관리자가 아닌 이메일은 즉시 로그아웃시켜요.
- **앱 사용자 권한은 그대로**: 익명 인증 사용자는 `fold_leaderboard` 읽기 + 본인 기록 쓰기, `*_tickets` 생성만 가능해요. 오류함 읽기·삭제·수정은 앱에서도 불가.
- **비밀값 0건**: `index.html`에는 API 키·비밀번호·토큰이 하드코딩돼 있지 않고, Firebase 웹 앱 설정은 브라우저 localStorage에만 사용자가 직접 넣어요. Public 저장소에 올려도 안전해요. 검색엔진에는 `noindex` 메타로 색인되지 않게 해 두었어요.
- **XSS 안전**: Firestore에서 읽은 모든 값(닉네임·메시지·진단 로그 등)은 `textContent`/DOM 생성으로만 그려요. (`innerHTML` 사용 0건)
- **외부 요청 최소화**: Firebase 공식 CDN ESM(`firebase-app.js`, `firebase-auth.js`, `firebase-firestore.js` 10.14.1) 3개뿐. 폰트·이미지·분석·광고 스크립트 0건.
