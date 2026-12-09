# 김홍식 (PAPKY)

안녕하세요. 풀스택 개발자 김홍식입니다.

주로 Vue.js와 Node.js로 웹 애플리케이션을 개발합니다. 클린 코드와 UI/UX를 중요하게 생각합니다.

(주)에스티씨네트웍스

[![Solved.ac Profile](https://mazassumnida.wtf/api/v2/generate_badge?boj=papky)](https://solved.ac/ko/u/papky)

## Skills

| | |
| --- | --- |
| Languages | JavaScript, TypeScript, Python, Dart, HTML5, CSS3, SCSS |
| Web | Vue.js, Nuxt, Nuxt UI, Node.js, Express.js, Bootstrap, Flutter |
| Data | MySQL, SQLite |
| Tools | Git, Docker, Electron, PyTorch, Cursor, Google Colab |

## Projects

### 개인 서버에 배포한 웹 서비스

#### [papky.net](https://papky.net) — 쇼케이스 포털

직접 만든 서브도메인 사이트를 한곳에서 모아 보여 주는 입구입니다. 카드를 누르면 해당 사이트가 새 탭에서 열리고, GitHub로 로그인한 관리자는 쇼케이스 카드를 관리할 수 있습니다.

`Nuxt` `Nuxt UI`

<img src="docs/images/portal-home.jpg" alt="papky.net 쇼케이스 포털 메인 화면" width="720">

#### 서버 대시보드

개인 서버의 CPU·메모리·디스크·부하와 상위 프로세스를 한 화면에서 확인하는 모니터링 대시보드입니다. 실시간 갱신과 코어별 사용률, 시간 흐름 차트를 제공합니다. 외부 공개 URL은 두지 않았습니다.

`Nuxt` `Node.js`

<img src="docs/images/server-dashboard.jpg" alt="서버 대시보드 개요 화면 (민감정보 모자이크)" width="720">

#### [PAPKY WebLLM](https://llm.papky.net)

로컬 Ollama 모델로 동작하는 AI 채팅 서비스입니다. Nuxt 4와 Nuxt UI Chat으로 스트리밍 채팅을 구현했고, 자동입력방지문자를 거친 게스트 입장과 GitHub·Google 로그인을 지원합니다. 계정으로 로그인하면 대화가 서버와 동기화되고, 이미지 첨부 시 비전 모델로 요청을 넘깁니다. 관리자 화면에서 사용량과 서버 상태를 확인하고 전역 모델을 전환할 수 있습니다.

`Nuxt 4` `Nuxt UI` `Ollama` `PM2`

<img src="docs/images/webllm.jpg" alt="PAPKY WebLLM 채팅 화면" width="720">

#### [전광판 표출 시스템](https://display.papky.net)

전광판에 띄울 콘텐츠와 스케줄을 브라우저에서 관리하고 표출하는 웹 애플리케이션입니다. 표출 화면을 더블클릭하면 관리 패널이 열리며, 이미지·동영상·텍스트 콘텐츠 관리, 문안 작성, 표출 영역 좌표 설정, 여러 줄 마퀴 모드(날짜·시간, 환율·증권 API)를 제공합니다.

`Nuxt 3` `Nuxt UI` `Nitro` `PM2`

<img src="docs/images/display.jpg" alt="전광판 표출 시스템 관리 패널" width="720">

#### 예약 웹 사이트 — [reserv.papky.net](https://reserv.papky.net)

스터디룸 예약 시스템을 구현한 웹사이트입니다. 사용자 예약, 관리자 대시보드, 댓글이 달리는 게시판, 마이페이지를 갖추고 있으며 세션 기반으로 로그인합니다.

`Vue 3` `Vite` `TypeScript` `Pinia` `Bootstrap`

<img src="docs/images/reservation.jpg" alt="예약 웹 사이트 메인 화면" width="720">

#### [Keyform](https://keyform.papky.net) — 3D 입체 계산기 스튜디오

하드웨어 테마와 3D 인터랙션을 갖춘 계산기입니다. 6종 테마마다 섀시 질감과 디스플레이, 키캡이 다르고, Web Audio로 기계식 타건음을 실시간 합성합니다. 일반·공학 계산 모드와 계산 기록, 물리 키보드 입력을 지원합니다. React(Vite) 원본을 Nuxt로 옮긴 정적 사이트입니다.

`Nuxt 4` `Tailwind CSS` `Web Audio`

<img src="docs/images/keyform.jpg" alt="Keyform 메인 화면" width="720">

#### [SOLARI](https://solari.papky.net) — 3D 플립 시계 스튜디오

1970년대 기계식 스플릿 플랩 시계에서 영감을 받은 플립 시계입니다. 평면 2D 시계와 Three.js로 만든 3D 기계식 모델 사이를 전환할 수 있고, 실시간 시계·포모도로·스톱워치·세계 시간 모드와 마감재, 조명, 카메라 프리셋을 제공합니다.

`Nuxt 4` `Three.js` `Web Audio`

<img src="docs/images/solari.jpg" alt="SOLARI 메인 화면" width="720">

#### [키꾸타이핑](https://kikkutyping.papky.net) — 키보드 꾸미기 + 타자 연습

3D 커스텀 키보드와 한글·영어 타자 연습을 한곳에서 쓰는 웹앱입니다. 키캡 테마, 스위치, 하우징 재질을 고르면 입력에 맞춰 3D 키가 눌리고 조합별 타건음이 재생됩니다. 연습 기록과 설정은 브라우저에 저장됩니다.

`Nuxt 4` `three.js`

<img src="docs/images/kikkutyping.jpg" alt="키꾸타이핑 메인 화면" width="720">

### 회사 홈페이지

#### [에스티씨안산](https://www.stcansan.co.kr)

교통정보(ITS), 항공운항정보(FIDS), 체육시설·풀컬러 LED 전광판을 다루는 회사 소개 사이트입니다.

`Nuxt 4` `Nuxt UI` `Pinia` `MySQL`

<img src="docs/images/stcansan.jpg" alt="에스티씨안산 홈페이지 메인" width="720">

#### [에스티씨네트웍스](https://www.onstc.co.kr)

지능형교통정보(ITS), 항공기운항안내(FIDS), LED 디지털 사이니지, 스포츠·스마트 디스플레이를 다루는 회사 소개 사이트입니다.

`Nuxt 4` `Nuxt UI` `Pinia` `MySQL` `Redis`

<img src="docs/images/onstc.jpg" alt="에스티씨네트웍스 홈페이지 메인" width="720">

### 회사 프로젝트 (STCN-Inc, 비공개)

| 프로젝트 | 설명 |
| --- | --- |
| STCN Show | 전광판 표출 클라이언트. 스케줄 기반 무중단 표출과 전광판 전원·밝기·GPS 제어 (Electron, Nuxt 4) |
| STCN Show Manager | 여러 표출 단말을 원격 관제하고 화면 레이아웃·스케줄·실시간 데이터를 편집·배포하는 운영 프로그램 (Electron, Nuxt 4) |
| litter-detector | 차량·보행자의 쓰레기 투척을 실시간으로 감지하는 프로그램 (LibreYOLO, TensorRT, DXNN·RKNN) |
| LitterManager | 엣지 노드·NVR·DB를 한 화면에서 관리하는 쓰레기 투척 운영 프로그램 (Nuxt, Electron) |
| DATASET_EDITER | YOLO·COCO 등 데이터셋 라벨 편집과 자동 라벨링을 제공하는 GUI 프로그램 (Python) |
| WebManager | 두 회사 홈페이지의 콘텐츠, 방문 통계, 서버 상태를 관리하는 웹 관리자 (Nuxt 4, MySQL) |
| EMWaveManager | 전자파 신호등 모니터링과 원격 관리를 위한 운영 프로그램 (Nuxt 4, Electron) |

| STCN Show — 스크린 설정 | STCN Show Manager — 페이지 메이커 |
| --- | --- |
| <img src="docs/images/stcn-show.jpg" alt="STCN Show 제어 화면"> | <img src="docs/images/stcn-show-manager.jpg" alt="STCN Show Manager 페이지 메이커"> |

#### EMWaveManager

전자파 신호등 관리 화면입니다.

<img src="docs/images/emwave.jpg" alt="EMWaveManager 전자파 신호등 관리 화면" width="720">

#### WebManager

두 회사 홈페이지의 콘텐츠, 방문 통계, 서버 상태를 관리하는 웹 관리자입니다.

사이트 선택 화면입니다.

<img src="docs/images/webmanager-select.jpg" alt="WebManager 사이트 선택 화면" width="720">

방문자 모니터링 화면입니다.

<img src="docs/images/webmanager-monitor.jpg" alt="WebManager 방문자 모니터링 화면" width="720">

### 공개 레포지토리

#### [stcN](https://github.com/rlaghdtlr/stcN)

GitHub Pages로 공개한 레포지토리 사이트입니다. 외부 조도 기준 색도좌표 그래프를 보여 주는 [색도좌표](https://rlaghdtlr.github.io/stcN/chromaticity/) 페이지와 [전광판 표출](https://rlaghdtlr.github.io/stcN/electronic-display-new/) 페이지를 담고 있습니다.

<img src="docs/images/stcn-chromaticity.jpg" alt="stcN 색도좌표 페이지" width="720">

#### [auto-doc](https://github.com/rlaghdtlr/auto-doc)

엑셀 시트의 데이터를 워드 기본 파일에 채워 워드 문서를 만들어 주는 메일머지 웹앱입니다. 태그 클릭 복사, 진행 표시, 실시간 파일명 미리보기를 지원하며 [GitHub Pages](https://rlaghdtlr.github.io/auto-doc/)에서 바로 쓸 수 있습니다.

<img src="docs/images/auto-doc.jpg" alt="auto-doc 메일머지 화면" width="720">

## Contact

- Naver · [rlaghdtlrjkl@naver.com](mailto:rlaghdtlrjkl@naver.com)
- Gmail · [rlaghdtlrjkl@gmail.com](mailto:rlaghdtlrjkl@gmail.com)
