# 시차이 도구함 (Sichai Tools)

설치·회원가입 없이 브라우저에서 바로 쓰는 무료 웹 도구 허브입니다.
모든 파일과 입력값은 **기기 브라우저 안에서만** 처리되며 서버로 전송되지 않습니다.

- 라이브 사이트: <https://suilchai139-cell.github.io/sichai-tools/>
- 호스팅: GitHub Pages (정적 사이트, 서버비 0원)

## 포함된 도구 18종

| 도구 | URL | 설명 |
| --- | --- | --- |
| 초간단 PDF | `/tools/pdf/` | 사진(JPG·PNG)→PDF, PDF 합치기, 페이지 추출 |
| 간편 엑셀 뷰어 | `/tools/excel-viewer/` | xlsx·xls·CSV 열어보기, 시트 전환·검색·정렬·CSV/이미지 저장 |
| 길일 달력 | `/tools/goodday-calendar/` | 2026~2028 양력·음력, 손 없는 날, 목적별 길일 등급, 메모·D-day |
| 오늘의 타로 | `/tools/tarot/` | 메이저 아르카나 22장, 총운·연애운·재물운·이직·학업운 |
| 국가자격증 가이드 | `/tools/license-guide/` | 인기 국가자격증 24종 응시자격·시험 방식·진로·국비지원 팁, 검색·필터·즐겨찾기·체크리스트(localStorage) |
| 여행 생존 회화 | `/tools/travel-phrases/` | 12개국(영·일·중·태·베·스·프·이·독·인니·포·튀) 생존 필수 문장 50개·한글 발음·음성 듣기·큰 글씨 보여 주기 카드·즐겨찾기(localStorage)·긴급 연락처 카드(일본 110·119, 중국 110·120, 미국 911, 유럽 112, 태국 191·1669, 베트남 113, 인도네시아 110, 영사콜센터) |
| 우리동네 할인지도 | `/tools/discount-map/` | 전국 착한가격업소 12,935곳(대표 메뉴·가격) + 온누리상품권 가맹점 208,185곳·4,387개 시장·상점가, 시도·시군구·업종·검색 필터, 카카오맵·네이버지도 링크, 주소 복사, Leaflet·OSM 시군구 중심 지도 |
| 대본 계산기 | `/tools/script-calc/` | 숏폼·오디오 대본 글자 수(공백 포함·제외·UTF-8·EUC-KR·단어·문장·문단·줄), 속도별 낭독 시간(숏폼 420자·TTS 기본 속도 분당 약 280자·일반 350자·수면 280자 + 슬라이더 120~600자), 목표 시간(15초·30초·60초·3분·10분·직접) 초과·부족 게이지, 3초 훅 구간, TTS·프롬프터용 1문장 1줄 호흡 컷, 특수문자·해시태그·URL 제거, 샘플 프리셋 3종, 결과 텍스트·이미지 저장, localStorage 자동 저장 |
| 구독료 컷 | `/tools/subcut/` | 인기 구독 프리셋 38종, 카드 결제 문자(한 줄·여러 줄, 구글페이먼트코리아 등 결제대행사 이름 → 구독 연결, USD 해외 결제 참고 환율 1,340원/USD 환산)에서 가맹점·금액·결제일 자동 추출, 월·연 구독료 합계, 결제 D-Day·7일 알림, 결제일 달력, 해지 체크리스트, 절약액·절약 리포트 PNG, localStorage 자동 저장 |
| 인테리어 견적표 | `/tools/homeq/` | 평수(10~80평)·주거 유형·등급·연식 30초 예상 견적 범위, 12개 공정별 최소~최대 금액과 금액 직접 조정, 예비비·부가세 10%, 업체 A·B·C 비교(적정·낮음·높음), 계약 전 체크리스트 12항목, 예산 요약표 PNG, localStorage 자동 저장 |
| 사장님 순이익 장부 | `/tools/profit/` | 매출·지출 10초 기록, 채널 7종 수수료율 자동 차감·설정, 오늘 요약·채널별 순이익·지출 비중·6개월 추이, 하루 본전(손익분기) 매출, 일반·간이과세 부가세·종합소득세 적립금 참고 계산, 월간 리포트 PNG, localStorage 자동 저장 |
| 우리집 관리비 분석기 | `/tools/aptfee/` | 관리비 항목 입력·고지서 텍스트 자동 입력, ㎡당·평당·1인당 단가와 계절별·난방 방식별 참고 범위 진단, 항목별 비중 TOP 3, 절약 팁 체크리스트, 월별 추이, 장기수선충당금 반환 계산·반환 요청 문구, localStorage 자동 저장 |
| 수수료 0원 포장 메뉴판 | `/tools/zero-menu/` | 동네 매장 포장·QR 메뉴판 빌더. 업종 프리셋 5종(카페·분식·한식·반찬·베이커리·치킨·피자), 가게 정보·메뉴 등록·수정·순서 변경·품절 토글, URL `#data=` 압축 인코딩 공유 링크(서버 없음), 손님용 장바구니·픽업 시간·요청사항·전화(tel:)·문자(sms:)·주문서 복사(카톡), 배달앱 수수료 7.8% 대비 절약 표시, 내장 오프라인 QR(qrcode-generator MIT)로 만드는 A5 포스터(1240×1754)·정사각 카드(1080×1080) PNG, 단독 실행 menu.html 다운로드, 링크 글자 수·QR 초과 경고, localStorage 자동 저장 |
| 나·우리 아이 꿈 로드맵 | `/tools/dream-roadmap/` | 직업 64종(초·중·고 인기 꿈 40종 + 성인 전직·자격증 24종) 정적 JSON DB. 직업별 학교→학과→자격증→실습→입직 5단계 추천 트랙·자격증·연봉 참고·작은 실천 3단계·공식 확인처(커리어넷·Q-net·고용24). 대상 토글·8개 관심 분야 필터·키워드 검색·저장한 꿈만 보기, 체크리스트 진행률(localStorage), 1080×1080 ‘나의 꿈 로드맵’ PNG 저장, `#job=` 링크 공유, 국가자격증 가이드 내부 링크 |
| AI·스마트폰 보안 점검 & 개인정보 가리개 | `/tools/ai-guard/` | 4개 탭의 브라우저 내 예방·점검·마스킹 도구(서버 전송 0건·외부 API 0건). ① AI 프롬프트 개인정보 가리개(이름·전화번호·주민번호·계좌번호·카드번호·이메일·사업자번호·도로명주소·API 키 9종 자동 탐지, 항목별 ON/OFF, 하이라이트 미리보기·원클릭 복사·메모리 내 매핑으로 `[전화번호]` 등 원문 복원, 예시 3종) ② 스미싱·피싱 문자·링크 위험 신호 진단기(단축 URL·IP 직접 링크·`@` 위장·비정상 TLD·브랜드 사칭 도메인·원격제어/APK 유도·협박/유혹 키워드 규칙 점수 0~100, 주의/경고/고위험·탐지 사유·강조 표시·공식 대처 순서 118·112·1332·계좌 지급정지) ③ AI·스마트폰 보안 점검표 20항목(4개 분야, 체크 상태만 `sichai_ai_guard_checks_v1`에 localStorage 저장, 보안 점수 0~100·등급·핵심 추천 3개) ④ 안전 비밀번호 생성(`crypto.getRandomValues`, 길이 10~32·문자 조합·유사 글자 제외)·로컬 강도 체크(엔트로피·연속 문자·키보드 배열·흔한 단어·반복·연도 패턴). 원문·문자·비밀번호는 저장하지 않음 |
| 우리동네 공식 기부·나눔 가이드 & 세액공제 계산기 | `/tools/local-giving/` | 17개 시·도별 공식 기부·나눔 확인처(사랑의열매 착한가게·전국푸드뱅크·국가동물보호정보시스템·고향사랑e음·1365 자원봉사포털·대한적십자사·국세청·홈택스, 공식 도메인 확인 기관만). 2026년 기준 고향사랑기부금(10만원까지 100%·10~20만원 44%·20만원 초과 16.5%, 특별재난지역 33%)·특례기부금·일반기부금 세액공제 간이 계산(지방소득세 포함, 2025년 이전 기부분 비교, 소득금액 한도), 나눔 체크리스트 16항목(localStorage 키 `sichai_local_giving_v1`)과 1080×1080 기부 인증 카드 PNG 생성·저장, 기부 전 사칭·사기 안전 점검 10항목. 직접 모금·결제·후원 중개 0건, 개인 계좌번호·사설 모금함 링크 없음, 서버 전송 0건·외부 API 0건 |
| 사진 보안·중고폰 점검 | `/tools/cleanphone/` | 사진 EXIF·GPS 위치정보·촬영 정보 검사(순수 JS JPEG/PNG 메타데이터 파서: EXIF IFD0·Exif IFD·GPS IFD, XMP·IPTC·COM, PNG eXIf·tEXt·tIME)와 Canvas 재렌더링으로 메타데이터를 모두 제거한 JPG·PNG 저장·정리 전/후 비교, 브러시·사각형 모자이크·블러(강도·굵기 선택, 실행 취소) 후 메타데이터 없이 저장, 중고폰 판매 전 갤럭시·아이폰 20항목 초기화 체크리스트(localStorage 키 `cleanphone80:state:v1`)·진행률·1080×1080 초기화 완료 체크표 PNG 카드, 데모 사진(서울 좌표 EXIF 내장). 100% 기기 내 처리·서버 전송 0건·외부 API 0건, 백신·해킹 차단·복구 앱 아님 고지 |
| 문서 워터마크·가리개 | `/tools/watermark/` | 신분증·문서 사진에 제출처 이름·오늘 날짜가 들어간 반투명 반복 워터마크(프리셋 6종·직접 입력, 글자 크기·투명도·기울기·간격·색상 조절)와 민감정보 가리개(검정 바·회색 바·모자이크·블러, 실행 취소·전체 초기화), 흑백 사본 변환, 캔버스 재렌더링으로 EXIF·GPS 정보 없는 PNG·JPG 저장(긴 변 2400px 상한). 제출 전 체크리스트 6항목(localStorage 키 `sichai_watermark_checks_v1`)·설정 저장(`sichai_watermark_settings_v1`). 사진·가린 영역은 저장 안 함, 서버 전송 0건·외부 API 0건 |

## 사이트 구성

```
index.html            허브 메인 (도구 카드 18종·FAQ·JSON-LD)
about.html            사이트 소개
privacy.html          개인정보처리방침 (로컬 처리 원칙·광고 쿠키 안내)
contact.html          문의 (suilchai139@gmail.com)
sitemap.xml           검색엔진 사이트맵 (22개 URL)
robots.txt            크롤링 허용 + sitemap 안내
ads.txt               Google AdSense 게시자 확인 (pub-1042313847602855)
assets/               site.css, favicon.svg, og-image.png, apple-touch-icon.png
tools/{slug}/index.html   도구별 단일 HTML (CSS·JS 인라인 번들)
tools/discount-map/data/  우리동네 할인지도 정적 데이터 (meta.json, goodprice/{시도}.json, onnuri/{시도}.json, onnuri/stores/{시도}-{시군구}.json)
.nojekyll             Jekyll 빌드 건너뛰기
```

도구 페이지는 기존 앱인토스 미니앱(`pdftool80`, `sheet80`, `goodday80`, `tarot80`, `talk80`)의
검증된 React 소스를 토스 SDK 없이(브라우저 API + localStorage 브리지로 교체) 번들한 것이고,
국가자격증 가이드(`/tools/license-guide/`)와 대본 계산기(`/tools/script-calc/`)는 순수 HTML·CSS·JS 단일 파일로 새로 제작했습니다.
대본 계산기는 외부 라이브러리·CDN 없이 브라우저 로컬에서만 계산하며(서버 전송 0건), 대본은 localStorage에만 자동 저장됩니다.
9~12호(`/tools/subcut/`, `/tools/homeq/`, `/tools/profit/`, `/tools/aptfee/`)는 기존 앱인토스 미니앱(`subcut80`, `homeq80`, `profit80`, `aptfee80`)의
검증된 React 소스를 `work/hub-build/build-9-12.mjs`로 토스 SDK 없이(웹 전용 브리지: localStorage·클립보드·PNG 다운로드) 번들한 단일 HTML입니다.
각 페이지에는 허브 상단바·히어로·가이드·표·FAQ(JSON-LD FAQPage)가 포함되고, 앱 하단 탭바는 `position: sticky`로 웹 페이지 안에서 동작합니다.
브리지에서 토스 SDK 의존성을 제거했는지 빌드 요약의 `hasTossSdk: false`로 확인합니다.
결과 이미지 저장은 브라우저 내장 `<canvas>`로 PNG를 만들어 내려받습니다.
13호 수수료 0원 포장 메뉴판(`/tools/zero-menu/`)은 `work/zero-menu/`의 부품(헤드·본문·앱 스크립트)과 MIT 라이선스 `qrcode-generator` v2.0.4 축소본(20.8KB)을 합쳐 만든 순수 HTML·CSS·JS 단일 파일입니다(외부 요청 0건). 메뉴판 데이터는 JSON→deflate-raw→Base64URL로 링크 `#data=z.…`에 담기며, 손님 화면은 같은 스크립트를 단독 `menu.html`로 내려받을 수 있도록 함수 단위로 분리했습니다. QR 포스터는 캔버스에 직접 그려 PNG로 저장합니다.
14호 나·우리 아이 꿈 로드맵(`/tools/dream-roadmap/`)은 `work/dream-roadmap/`의 `jobs.json`(직업 64종 정적 DB)·`faq.json`·`template.html`을 `build.py`로 합쳐 만든 순수 HTML·CSS·JS 단일 파일입니다(외부 요청 0건, 서버·외부 API 0원). 입시 정원·시험 제도·응시자격·보수는 참고 정보로만 표기하고 커리어넷·Q-net·고용24 등 공식 확인처를 함께 안내합니다. 꿈 카드 PNG는 브라우저 캔버스에서 1080×1080으로 그려 내려받습니다.
15호 AI·스마트폰 보안 점검 & 개인정보 가리개(`/tools/ai-guard/`)는 `work/ai-guard/`의 `faq.json`(8문항)·`template.html`을 `build.py`로 합친 순수 HTML·CSS·JS 단일 파일입니다(외부 요청 0건, 서버 전송 0건·외부 API 0건). 해킹 차단·백신·100% 보호를 표방하지 않는 예방·점검·마스킹 도구이며, localStorage에는 보안 점검표 체크 상태(`sichai_ai_guard_checks_v1`)만 저장하고 원문·치환 매핑·붙여넣은 문자·비밀번호는 저장하지 않습니다. 비밀번호 생성은 `crypto.getRandomValues`(rejection sampling)를 사용합니다.
16호 우리동네 공식 기부·나눔 가이드 & 세액공제 계산기(`/tools/local-giving/`)는 `work/local-giving/`의 `faq.json`(8문항)·`template.html`을 `build.py`로 합친 순수 HTML·CSS·JS 단일 파일입니다(외부 요청 0건, 서버 전송 0건·외부 API 0건, 직접 모금·결제·후원 중개 0건). 공식 확인처는 실제 운영 중인 공식 도메인만 연결하며 개인 계좌번호·사설 모금함 링크·개별 업체 연락처·수수료 안내는 포함하지 않습니다. 세액공제는 2026년 귀속 기준(조세특례제한법 제58조 2026년 개정, 소득세법 제59조의4, 지방세특례제한법 제167조의2 한시 조항)의 참고용 간이 계산이며 연도별 기준 변동 가능을 고지합니다. localStorage에는 나눔 체크리스트 체크 상태와 닉네임(선택)만 저장하고 계산기 입력 금액·기부 전 안전 점검 체크는 저장하지 않습니다. 기부 인증 카드 PNG는 브라우저 캔버스에서 1080×1080으로 그려 내려받습니다.
18호 문서 워터마크·가리개(`/tools/watermark/`)는 `work/watermark-web/`의 `custom.css`·`app.js`·`build.py`로 15호와 같은 허브 공통 프레임 CSS에 전용 스타일·본문·순수 JS를 합친 단일 HTML·CSS·JS 파일입니다(외부 요청 0건, 서버 전송 0건·외부 API 0건, 와플 SDK 미삽입). 샘플 신분증은 캔버스로 그린 가상 데이터(홍길동·000000-0000000)로만 제공합니다. 저장 파일은 캔버스에 다시 그려 EXIF·GPS가 없는 새 PNG/JPG이며, localStorage에는 워터마크 설정값(`sichai_watermark_settings_v1`)과 체크리스트 체크 상태(`sichai_watermark_checks_v1`)만 저장합니다.
여행 생존 회화(`/tools/travel-phrases/`)는 `apps/talk80` 소스를 `apps/talk80/tools/build-web.mjs`로
웹 전용 브리지와 함께 번들한 단일 HTML입니다(토스 SDK 의존성 0건, 서버 전송 없음).
우리동네 할인지도(`/tools/discount-map/`)는 공공데이터포털의 행정안전부 착한가격업소 등록현황(2026-09-30 기준, 12,935곳)과
소상공인시장진흥공단 전국 온누리상품권 가맹점 현황(2026-10-31 기준, 208,185곳·4,387개 시장·상점가) 실제 CSV를
시도별 경량 JSON으로 가공해 정적 호스팅했습니다(둘 다 이용허락범위 제한 없음). 지도는 Leaflet·OpenStreetMap 무료 타일을 쓰며,
CDN이 막히면 지도만 숨고 목록·필터·지도 링크는 그대로 동작합니다.
가이드의 시험 일정·응시료·합격률 등은 "참고 기준"이며 Q-net·주관기관 공식 공고 확인을 안내합니다.

## 배포 메모

GitHub Pages가 `gh-pages` 브랜치(/)에서 배포되도록 설정되어 있습니다.
사이트를 수정할 때는 `main`과 `gh-pages` 브랜치를 같은 내용으로 함께 푸시하거나,
저장소 Settings → Pages → Source를 `main`으로 바꾸면 `main`만 푸시해도 됩니다.

```bash
git push origin main
git push origin main:gh-pages
```

## 문의

이메일: <suilchai139@gmail.com>
