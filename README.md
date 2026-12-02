# 롤링페이퍼 (Vercel + Firebase)

계정 없이 링크만 받으면 누구나 한 장씩 남길 수 있는 롤링페이퍼예요. 전부 무료 요금제로 돌아가요.

## 파일
- `index.html` — 페이지
- `dandi.woff` — 부산단디손글씨 (자주 쓰는 글자 2,350자만 남긴 가벼운 버전)
- `firebase-config.js` — Firebase 설정을 붙여넣는 곳 (3단계)
- `firestore.rules` — Firebase 규칙 (2단계에서 붙여넣기)

## 1. Firebase 프로젝트 만들기
1. https://console.firebase.google.com 에 구글 계정으로 로그인 → **프로젝트 추가**
2. 이름 입력 (예: rolling-paper) → Google 애널리틱스는 꺼도 돼요 → 만들기

## 2. 로그인·데이터베이스 켜기
1. 왼쪽 메뉴 **빌드 > Authentication > 시작하기** → 로그인 방법에서 **익명** 사용 설정 → 저장
2. **빌드 > Firestore Database > 데이터베이스 만들기** → 위치는 아무거나(미국이면 nam5) → **프로덕션 모드**로 시작
3. Firestore의 **규칙** 탭 → 원래 내용을 모두 지우고 `firestore.rules` 내용을 붙여넣기 → **게시**

## 3. 설정값 넣기
1. 왼쪽 위 톱니바퀴 **프로젝트 설정** → 아래 "내 앱"에서 **</> (웹)** 클릭 → 앱 이름 입력 → 등록 (Hosting 체크는 안 해도 돼요)
2. 나오는 `firebaseConfig = { ... }` 안의 값을 `firebase-config.js`에 그대로 옮겨 붙여넣기

## 4. Vercel에 올리기
1. https://github.com 에서 새 저장소(New repository) 만들기 → **uploading an existing file** → 4개 파일을 끌어다 놓고 Commit
2. https://vercel.com 에 GitHub 계정으로 가입 → **Add New… > Project** → 방금 만든 저장소 **Import** → 설정은 그대로 두고 **Deploy**
3. 끝나면 `프로젝트이름.vercel.app` 주소가 생겨요
4. (안전하게) Firebase **Authentication > 설정 > 승인된 도메인**에 이 주소를 추가

## 5. 주인 등록 후 공유
1. 내 폰에서 **주소 뒤에 `#owner`를 붙여서 한 번** 열기 (예: `https://rolling-paper.vercel.app/#owner`)
   → "이 기기가 주인으로 등록됐어요"가 뜨면 성공. 가운데 "받는 사람"을 눌러 이름을 정할 수 있어요.
2. 친구들에게는 `#owner` **없는** 주소를 보내세요.

## 알아두기
- 주인 등록은 처음 한 번만 되고, 그 기기·브라우저에서만 주인이에요. 브라우저 기록을 지우면 주인 권한이 사라져요.
- 메시지도 기기마다 한 장이에요. 같은 폰·브라우저로 다시 열면 자기 사진을 고치거나 뗄 수 있어요.
- 주인은 다른 사람 사진도 뗄 수 있어요(이상한 메시지 정리용).
- 받는 사람마다 새 롤링페이퍼가 필요하면, Firebase 프로젝트를 하나 더 만들어서 같은 과정을 반복하면 돼요.
- 코드를 고친 뒤 GitHub에 다시 올리면 Vercel이 자동으로 새로 배포해요.
