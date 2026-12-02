# 01. HTML · CSS · JavaScript — 웹 화면의 기초

웹 페이지를 이루는 세 가지 언어를 **"자기소개 페이지 하나를 점점 키워 가며"** 배웁니다.
같은 페이지를 HTML로 뼈대를 세우고 → CSS로 꾸미고 → JavaScript로 움직이게 만든 뒤,
[02_Github_Pages](../02_Github_Pages/README.md)에서 **인터넷에 실제로 공개**합니다.

> 🎯 **이 모듈을 마치면 할 수 있는 것 한 가지**
> 브라우저에서 **F12(개발자 도구)** 를 열고 "이 글자는 왜 빨간색이지? / 이 버튼은 왜 안 눌리지? / 이 요청은 왜 실패했지?" 를
> **Elements · Console · Network 탭으로 직접 찾아낼 수 있습니다.**

---

## 왜 백엔드 개발자도 이걸 배워야 하나?

이 교육과정의 대부분은 자바·스프링(백엔드)입니다. 그런데도 HTML/CSS/JS로 시작하는 이유는, 뒤에서 만날 거의 모든 것이 여기에 기대고 있기 때문입니다.

| 뒤에서 만나는 장면 | 여기서 배우는 개념 | 문서 |
|---|---|---|
| 스프링 컨트롤러의 `@RequestParam("name")` | `<input name="name">` 의 **name 속성**이 서버로 가는 "키"가 된다 | 01 |
| 타임리프 `th:text`, `th:each` ([Spring/Thymleaf](../Spring/Thymleaf/README.md)) | 서버가 "HTML에 데이터를 끼워 넣는 것"일 뿐 — 결국 결과물은 HTML | 01 |
| 공공·SI 현장의 JSP 화면 수정 | 화면 깨짐의 원인 대부분은 CSS 명시도·레이아웃 | 02 |
| React가 API를 호출하는 코드 ([Spring/Front-Back](../Spring/Front-Back/README.md)) | `fetch`, `async/await`, JSON, `res.ok` 확인 | 03 |
| 실시간 채팅의 `WebSocket` 코드 ([ETC/실시간채팅](../ETC/실시간채팅/README.md)) | 이벤트, JSON, DOM 조작 | 03 |
| "화면엔 아무것도 안 떠요" 라는 문의 | Console의 빨간 에러, Network의 4xx/5xx 읽기 | 03 |

> 💡 백엔드 개발자에게 필요한 수준은 "멋진 화면을 디자인하는 능력"이 아니라
> **"화면이 서버와 어떻게 대화하는지 이해하고, 깨졌을 때 원인을 찾는 능력"** 입니다.

---

## 학습 순서

| 순서 | 문서 | 핵심 질문 | 필수/선택 | 예상 시간 |
|---|---|---|---|---|
| 1 | [HTML — 문서의 뼈대](./01_html.md) | 브라우저는 어떻게 글자를 "제목", "버튼", "입력칸"으로 알아보나? | **필수** | 2시간 |
| 2 | [CSS — 모양과 배치](./02_css.md) | 같은 내용을 어떻게 원하는 위치·모양으로 놓나? 스타일이 왜 안 먹지? | **필수** | 3시간 |
| 3 | [JavaScript — 동작과 서버 통신](./03_js.md) | 클릭하면 무언가 바뀌게 하려면? 서버에서 데이터를 받아오려면? | **필수 (핵심)** | 4시간 |
| 4 | [종합 실습 — 나만의 자기소개 페이지](./04_종합실습_자기소개_페이지.md) | 배운 것을 모아 하나의 결과물로 만들 수 있나? | **필수 (과제)** | 반나절 |

- **전체 약 1.5일.** 이미 HTML/CSS를 다뤄 봤다면 01·02는 각 문서 끝의 **체크리스트**만 확인하고 03으로 넘어가도 됩니다.
- 문서마다 **목표 → 도입 질문 → 개념 → 실습 → 실무 연결 → 함정 → 체크리스트** 순서입니다.
- 04 결과물은 바로 다음 모듈 [02_Github_Pages](../02_Github_Pages/README.md)에서 배포합니다.

---

## 준비물

| 준비물 | 확인 방법 | 비고 |
|---|---|---|
| **브라우저 (Chrome 또는 Edge)** | `F12` 를 눌러 개발자 도구가 열리는지 | 이 모듈의 핵심 도구. 아래 "개발자 도구 3총사" 참고 |
| **VS Code** | 실행되는지 | [다운로드](https://code.visualstudio.com/) |
| **VS Code 확장: Live Server** | 확장(Extensions)에서 `Live Server` (제작자 Ritwick Dey) 검색 → 설치 | HTML 파일 우클릭 → **Open with Live Server**. 저장하면 브라우저가 자동 새로고침 |

> ⚠️ **HTML 파일을 더블클릭해서(`file:///...`) 여는 것과 Live Server(`http://127.0.0.1:5500/...`)로 여는 것은 다릅니다.**
> HTML·CSS만 볼 때는 차이가 없지만, 03 문서의 `fetch` 로 **같은 폴더의 JSON 파일을 읽으면 `file://` 에서는 실패합니다**
> (실측: Edge에서 `TypeError: Failed to fetch`). 처음부터 **Live Server로 여는 습관**을 들이세요.

### 개발자 도구(F12) 3총사

| 탭 | 언제 여나 | 이 모듈에서 쓰는 곳 |
|---|---|---|
| **Elements** | "이 요소에 어떤 스타일이 적용됐지?" 오른쪽 **Styles** 패널에서 취소선(~~color~~)이 그어진 규칙 = 다른 규칙에 졌다는 뜻 | 01, 02 |
| **Console** | 빨간 에러 메시지 확인, `console.log()` 출력 확인, JS 한 줄씩 실험 | 03 |
| **Network** | 페이지가 어떤 파일·API를 요청했고 **상태 코드가 몇인지**(200/404/500) | 03, 02_Github_Pages |

---

## 실습 샘플 지도

모든 샘플은 **같은 "김철수의 자기소개" 내용**을 다른 방식으로 표현합니다. 내용이 같으니 **방식의 차이**에만 집중할 수 있습니다.

| 파일 | 내용 | 주로 쓰는 문서 |
|---|---|---|
| [샘플/HTML/예시.html](./샘플/HTML/예시.html) | CSS 없는 순수 HTML. 시맨틱 태그(header/main/section/footer), 목록, 링크, 이미지, form | 01 |
| [샘플/CSS/01_float.html](./샘플/CSS/01_float.html) | 같은 페이지를 **float**로 배치 (레거시 방식 이해용) | 02 |
| [샘플/CSS/02_flexbox.html](./샘플/CSS/02_flexbox.html) | 같은 페이지를 **flexbox**로 배치 | 02 |
| [샘플/CSS/03_grid.html](./샘플/CSS/03_grid.html) | 같은 페이지를 **grid**로 배치 | 02 |
| [샘플/CSS/flexbox_예시.html](./샘플/CSS/flexbox_예시.html) / [grid_예시.html](./샘플/CSS/grid_예시.html) | 속성별로 하나씩 바꿔 보는 레퍼런스 페이지 | 02 |
| [샘플/CSS/04_bootstrap.html](./샘플/CSS/04_bootstrap.html) | Bootstrap 최소 템플릿 (CDN 연결만) | 02 |
| [샘플/CSS/05_bootstrap적용.html](./샘플/CSS/05_bootstrap적용.html) | 자기소개 페이지에 Bootstrap 적용 | 02 |
| [샘플/JS/JS예시.html](./샘플/JS/JS예시.html) | 다크모드 토글 + 방명록(등록·삭제·localStorage 저장) | 03 |
| [샘플/JS/fetch예시.html](./샘플/JS/fetch예시.html) | **외부 API 호출** (성공 / 404 / 네트워크 오류 처리) | 03 |

> 💡 같은 폴더의 `profile.png` 는 AI로 생성한 예시 이미지입니다. 실제 본인 사진으로 바꿀 때는 [02_Github_Pages 03 문서](../02_Github_Pages/03_배포후_문제해결과_주의사항.md)의 **개인정보 주의사항**을 먼저 읽으세요.

---

## 🏢 실무 연결 포인트

| 실무 상황 | 필요한 지식 |
|---|---|
| eGovFrame/JSP 프로젝트에서 "화면이 깨져요" 유지보수 요청 | 개발자 도구로 적용된 CSS 규칙 추적, 명시도 이해 (02) |
| "등록 버튼을 눌렀는데 서버에 값이 안 와요" | `form` 의 `action`/`method`, input의 **name 누락** 여부 (01) |
| "목록이 안 떠요" — 프론트 문제인지 서버 문제인지 | Network 탭 상태 코드 → 4xx/5xx면 서버 쪽, 200인데 안 뜨면 화면 쪽 (03) |
| 게시판에 `<script>` 를 입력했더니 실행됨 | XSS. 화면에 넣을 때 `textContent` 사용, 서버에서도 이스케이프 (03) |
| 웹 접근성 인증(공공기관 사이트) | `img` 의 `alt`, `label for`, 시맨틱 태그 (01) |

> 공공기관 웹사이트는 **웹 접근성**과 **보안 취약점 점검(XSS 등)** 요구가 강한 편입니다.
> 지금 배우는 `alt`, `label`, `textContent` 같은 작은 습관이 나중에 점검 지적 사항을 줄여 줍니다.

---

## 더 공부하고 싶다면

- [MDN — HTML](https://developer.mozilla.org/ko/docs/Web/HTML) · [CSS](https://developer.mozilla.org/ko/docs/Web/CSS) · [JavaScript](https://developer.mozilla.org/ko/docs/Web/JavaScript) — 웹 표준 레퍼런스. 모질라 재단이 운영하며 브라우저 제조사들도 참여 (가장 신뢰할 만한 1차 자료, 일부 한국어 번역은 영어판보다 늦을 수 있음)
- [javascript.info (모던 JavaScript 튜토리얼)](https://ko.javascript.info/) — 개인이 시작한 오픈소스 튜토리얼이지만 품질이 높아 널리 쓰임 (한국어판)
- [Flexbox Froggy](https://flexboxfroggy.com/#ko) · [Grid Garden](https://cssgridgarden.com/#ko) — 게임으로 레이아웃 연습
- [최초의 웹사이트 (CERN)](http://info.cern.ch/) — 1991년 첫 웹페이지. CSS·JS 없이 HTML만으로 된 웹의 원형 (당시 그대로라 HTTPS 미지원 → `http://` 로 접속)
- [02_Github_Pages](../02_Github_Pages/README.md) — 다음 모듈. 만든 페이지를 인터넷에 공개

---

> ✅ **검증 기록 (2026-12-02)**: Windows 11, Microsoft Edge(Chromium) / Playwright(Chromium), Node.js 22.19.0 환경에서
> 문서의 실습·코드 예제를 실제로 실행했습니다. 문서에 실린 출력값과 에러 메시지는 그 실행 결과입니다.
> 외부 API(The Cat API)의 응답 내용(사진, 크기)은 호출할 때마다 다릅니다. 브라우저 종류·버전에 따라 에러 문구가 조금 다를 수 있습니다.
