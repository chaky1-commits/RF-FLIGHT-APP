Transit - 설치형 웹앱 (Main / Transit / Defer Status / CMS Warning)
- 하단 탭으로 4개 페이지를 오갑니다. 헤더(날짜·시계·UTC)는 모든 페이지가 공통입니다.
- Google 연동은 Main 페이지 아래쪽에서 한 번만 하면 Defer Status, CMS Warning, Fuel order가 모두 같은 로그인을 씁니다.
- 파일은 전체를 저장소에 올리세요 (index.html, mel-data.json, pdf.min.js, pdf.worker.min.js, sw.js, manifest.webmanifest, icon-*.png).

RF Flight Tool - 설치형 웹앱(PWA) + Google(Gmail) 직접 연동

=== 1. GitHub Pages로 올리기 ===
1) GitHub에 새 저장소를 만들고 이 폴더의 파일 전체를 올립니다.
   (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, icon-512-maskable.png)
2) Settings > Pages > Branch: main / (root) 로 켭니다.
3) 주소는 https://<아이디>.github.io/<저장소>/ 입니다.

=== 2. Google Cloud에서 Client ID 만들기 (한 번만) ===
1) https://console.cloud.google.com 에서 새 프로젝트를 만듭니다.
2) API 및 서비스 > 라이브러리 > "Gmail API" 를 사용 설정합니다.
3) API 및 서비스 > OAuth 동의 화면 (Google Auth Platform)
   - 사용자 유형: 외부 (회사 Workspace 프로젝트면 내부 가능)
   - 범위(Scopes)에 .../auth/gmail.readonly 추가
   - 테스트 사용자에 본인 Gmail 주소 추가
4) 사용자 인증 정보 > 사용자 인증 정보 만들기 > OAuth 클라이언트 ID
   - 애플리케이션 유형: 웹 애플리케이션
   - 승인된 JavaScript 원본: https://<아이디>.github.io   (경로 없이 도메인만)
   - 만들면 나오는 "클라이언트 ID" 를 복사합니다.

=== 3. 앱에서 연결 ===
1) 폰에서 위 주소를 열고 홈 화면에 추가합니다.
   - Android Chrome: 메뉴 > 앱 설치 / 홈 화면에 추가
   - iPhone Safari: 공유 > 홈 화면에 추가
2) 맨 아래 "Google 연동" 칸에 클라이언트 ID를 붙여넣고 [저장] > [연결 확인].
3) Google 로그인 창에서 Gmail 읽기 권한을 허용하면 "연결됨: 내메일주소" 가 나옵니다.
4) 이후 DEFER 조회 / CMS 조회 / Fuel order 메일 확인 버튼이 Gmail에서 바로 읽어옵니다.

=== 알아둘 점 ===
- 읽기 전용(gmail.readonly) 권한만 요청합니다. 메일을 보내거나 지우지 못합니다.
- 로그인 토큰은 메모리에만 두고 저장하지 않습니다. 앱을 새로 열면 첫 조회 때 로그인 창이 잠깐 뜰 수 있습니다.
- 동의 화면이 "테스트" 상태이면 약 7일마다 다시 동의해야 합니다. (게시 상태로 바꾸면 "확인되지 않은 앱" 경고만 뜨고 계속 사용 가능)
- 회사(Workspace) 계정이면 관리자가 외부 앱 접근을 막아 둘 수 있습니다. 이 경우 로그인 창에서 차단 메시지가 나옵니다.
- Fuel order(ORDER)는 Gmail 라벨 "03 KIX FLT PLAN" 안의 플라이트 플랜 메일(EOK317 / CFP NBR: 숫자)에 첨부된
  PDF 첫 페이지의 "RAMP ... KGS" 값을 읽어 해당 편 ORDER 칸에 넣습니다. (RF311 -> EOK311, RF317 -> EOK317 ...)
  - 화면에 표시된 날짜와 PDF의 DATE가 같은 가장 최근 메일만 사용합니다.
  - Reg 칸이 비어 있으면 PDF의 REG NR로 채웁니다. 이미 입력된 Reg는 바꾸지 않습니다.
  - 글자가 없는 스캔 PDF는 읽을 수 없습니다. 이 경우 "없음"으로 표시되고 ORDER는 직접 입력합니다.
  - pdf.min.js / pdf.worker.min.js 는 PDF 읽기 도구(pdf.js)이므로 함께 올려야 합니다.
- 입력값(시간/연료/편명)은 폰 안(localStorage)에만 저장됩니다. Claude 링크 버전과는 저장 공간이 따로입니다.
- iPhone의 홈 화면 앱(PWA)은 Google 로그인 팝업이 막히는 경우가 있습니다. 그때는 Safari에서 열어 쓰세요.

=== MEL 보기 (DEFER / CMS) ===
- mel-data.json : MEL_31JUL2026 (31 JUL 26) 개정판 데이터입니다. MEL ENTRIES, MEL ITEMS, MEL OPERATIONAL PROCEDURES가 들어 있습니다. 반드시 함께 올리세요.
- ecam-mel.js  : 하단 [MEL 대시보드 열기]를 눌렀을 때 쓰는 ECAM · MEL 검색 화면입니다. 같은 mel-data.json 과 선택한 편의 Reg를 사용합니다.
- DEFER의 MEL-F / MEL-C 항목: [MEL 확인] -> NO에 적힌 MEL 번호(예: 21-63-02C)와 같은 항목 하나만 표시합니다.
- CMS의 모든 항목: [MEL 확인] -> 경고 이름으로 MEL ENTRIES 표를 찾고, 표의 초록색 Item 번호를 누르면 A, B, C... 가 나옵니다.
- MEL ITEMS 본문의 초록색 "OpsProc 21-63-02A" 를 누르면 MEL OPERATIONAL PROCEDURES 내용이 그 아래에 표시됩니다.
- 선택한 편의 Reg에 해당(Applicable to)하는 항목만 보여줍니다.
- MEL 개정이 바뀌면 mel-data.json 만 새 파일로 바꿔 올리면 됩니다. 참고용이며 출발 판단은 공식 MEL 원문으로 확인하세요.
- (참고) 올려주신 sw.js 는 별도 대시보드 앱용이라 쓰지 않았습니다. 이 앱의 sw.js 를 그대로 사용하세요.
