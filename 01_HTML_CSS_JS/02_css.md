# 02. CSS — 모양과 배치

> 🎯 목표: 같은 HTML을 **float → flexbox → grid** 로 배치해 보며 차이를 체감하고,
> "**내가 쓴 스타일이 왜 안 먹지?**" 를 개발자 도구와 **명시도(Specificity)** 로 스스로 해결할 수 있게 된다.

---

## 도입 — 이런 질문에 답할 수 있나요?

- `color: blue` 를 분명히 썼는데 글자가 계속 빨간색이다. **누가 이긴 걸까?**
- `width: 300px` 로 줬는데 실제로 재 보면 344px이다. **왜?**
- 메뉴를 가로로 나란히 놓고 싶다. float, flex, grid 중 **무엇을** 써야 하나?
- PC에선 예쁜데 휴대폰에서 보면 다 깨진다. **어떻게 화면 크기마다 다르게** 하지?

> 📂 이 문서의 실습 파일: [샘플/CSS/](./샘플/CSS/) — 01_float → 02_flexbox → 03_grid → 05_bootstrap적용 순서로 열어 보세요.
> 네 파일 모두 **내용은 똑같고 배치 방식만** 다릅니다.

---

## 1. CSS란?

CSS(Cascading Style Sheets)는 HTML로 작성된 문서의 **모양(디자인)** 을 꾸미는 언어입니다.

- HTML: 문서의 "구조"와 "내용"을 담당 (뼈대)
- CSS: 문서의 "디자인"을 담당 (색상, 크기, 배치, 폰트 등)
- JavaScript: 문서의 "동작"을 담당 (클릭하면 ~한다 등)

```html
<!-- HTML -->
<p class="title">안녕하세요</p>
```

```css
/* CSS */
.title {
  color: blue;
  font-size: 24px;
}
```

---

## 2. CSS를 적용하는 3가지 방법

| 방법 | 설명 | 예시 |
|---|---|---|
| 인라인(Inline) | HTML 태그에 직접 style 속성 작성 | `<p style="color:red;">텍스트</p>` |
| 내부(Internal) | `<head>` 안에 `<style>` 태그 사용 | `<style>p{color:red;}</style>` |
| 외부(External) | 별도의 .css 파일을 만들어 `link` 태그로 연결 | `<link rel="stylesheet" href="style.css">` |

> 실무에서는 **외부 CSS 파일**을 사용하는 것이 기본입니다. 유지보수와 재사용이 쉽기 때문입니다.

---

## 3. 선택자(Selector) — CSS를 어디에 적용할지 정하기

| 선택자 | 문법 | 설명 |
|---|---|---|
| 전체 선택자 | `*` | 모든 요소 선택 |
| 태그 선택자 | `p`, `div` | 해당 태그 전체 선택 |
| 클래스 선택자 | `.클래스명` | class 속성으로 선택 (가장 많이 사용) |
| id 선택자 | `#아이디명` | id 속성으로 선택 (페이지에서 고유해야 함) |
| 자식 선택자 | `부모 > 자식` | 직계 자식만 선택 |
| 후손 선택자 | `부모 자식` | 모든 하위 요소 선택 |
| 가상 클래스 | `:hover`, `:focus` | 특정 상태일 때 적용 |

```css
.box {}          /* class="box" 요소 */
#header {}       /* id="header" 요소 */
.nav > li {}     /* nav의 직계 자식 li */
a:hover {}       /* 마우스를 올렸을 때 */
```

---

## 3-1. 명시도(Specificity) — 규칙끼리 싸우면 누가 이기나 ⭐

같은 요소에 여러 규칙이 걸리면 브라우저는 다음 순서로 승자를 정합니다.

1. **`!important`** 가 붙은 규칙 (최후의 수단 — 아래 함정 참고)
2. **명시도 점수**가 높은 규칙
3. 점수가 같으면 **나중에 쓴 규칙** (이게 Cascading, "위에서 아래로 흐른다"의 뜻)

명시도는 **(인라인, id, class, 태그)** 4자리 점수로 비교합니다. **왼쪽 자리가 하나라도 크면 이깁니다.**

| 선택자 | 점수 (인라인, id, class·가상클래스·속성, 태그) |
|---|---|
| `p` | (0, 0, 0, 1) |
| `.box p` | (0, 0, 1, 1) |
| `.c1.c2` | (0, 0, 2, 0) |
| `#t` | (0, 1, 0, 0) |
| `style="..."` (인라인) | (1, 0, 0, 0) |

### 실측 — 네 개의 `<p>` 는 각각 무슨 색이 될까?

```html
<style>
  #t      { color: red;   }   /* (0,1,0,0) */
  .box p  { color: blue;  }   /* (0,0,1,1) */
  p       { color: green; }   /* (0,0,0,1) */
  .c1.c2  { color: black; }   /* (0,0,2,0) */
</style>
<div class="box">
  <p id="t" class="c1 c2">A</p>
  <p class="c1 c2">B</p>
  <p>C</p>
  <p style="color: gray">D</p>
</div>
```

| 요소 | 걸리는 규칙 | 결과 (Chromium에서 `getComputedStyle` 로 실측) | 이유 |
|---|---|---|---|
| A | 4개 전부 | **red** | id가 있는 `#t` 가 압도 |
| B | `.box p`, `p`, `.c1.c2` | **black** | class 2개(0,0,2,0) > class 1개 + 태그 1개(0,0,1,1) |
| C | `.box p`, `p` | **blue** | (0,0,1,1) > (0,0,0,1) |
| D | `.box p`, `p`, 인라인 | **gray** | 인라인 스타일이 가장 강함 |

> 💡 **개발자 도구로 확인하기**: Elements 탭에서 요소를 선택하면 오른쪽 **Styles** 패널에 걸린 규칙이 **이기는 순서대로** 나오고,
> 진 속성에는 ~~취소선~~이 그어집니다. "스타일이 안 먹어요"의 90%는 이 화면 하나로 해결됩니다.

> ⚠️ 실무 권장: **스타일에는 class만 쓰고, id 선택자는 피하세요.** id는 점수가 너무 높아서, 나중에 class로 덮어쓰려면 `!important` 를 쓸 수밖에 없게 됩니다.

---

## 4. 박스 모델(Box Model) — 모든 요소는 "상자"다

CSS에서 모든 요소는 다음 4개 영역으로 구성된 박스로 취급됩니다.

```
┌─────────────────────────────┐
│           margin            │  (요소 바깥 여백)
│  ┌───────────────────────┐  │
│  │        border         │  │  (테두리)
│  │  ┌─────────────────┐  │  │
│  │  │     padding      │  │  │  (테두리 안쪽 여백)
│  │  │  ┌────────────┐  │  │  │
│  │  │  │  content   │  │  │  │  (실제 내용)
│  │  │  └────────────┘  │  │  │
│  │  └─────────────────┘  │  │
│  └───────────────────────┘  │
└─────────────────────────────┘
```

```css
.box {
  width: 300px;
  padding: 20px;
  border: 2px solid black;
  margin: 10px;
}
```

### box-sizing (실무 필수 설정)

기본값은 `content-box`이지만, padding과 border가 width에 포함되지 않아 계산이 복잡해집니다.
실무에서는 거의 항상 아래처럼 설정합니다.

```css
* {
  box-sizing: border-box;
}
```

---

## 5. display 속성 — 요소를 어떻게 배치할지 결정

| 값 | 특징 |
|---|---|
| `block` | 한 줄 전체를 차지함 (div, p, h1 등 기본값) |
| `inline` | 내용 크기만큼만 차지, 줄바꿈 없음 (span, a 등 기본값) |
| `inline-block` | inline처럼 옆으로 배치되지만 width/height 지정 가능 |
| `none` | 화면에서 완전히 사라짐 (공간도 없음) |
| `flex` | 자식 요소들을 가로/세로로 유연하게 배치 |
| `grid` | 자식 요소들을 격자(표) 형태로 배치 |

---

## 6. position 속성 — 요소의 위치를 직접 조정

| 값 | 설명 |
|---|---|
| `static` | 기본값. 원래 흐름대로 배치 |
| `relative` | 원래 위치를 기준으로 이동 (다른 요소에 영향 없음) |
| `absolute` | 가장 가까운 relative 부모를 기준으로 위치 지정 |
| `fixed` | 화면(viewport)을 기준으로 고정 (스크롤해도 안 움직임) |
| `sticky` | 스크롤 중 특정 위치에 도달하면 고정됨 |

```css
.parent {
  position: relative;
}
.child {
  position: absolute;
  top: 0;
  right: 0;
}
```

---

## 7. 레이아웃을 만드는 3가지 방식 (다음 실습 주제)

옛날에는 `float`로 레이아웃을 짰지만, 지금은 `flexbox`와 `grid`가 표준입니다.
같은 디자인을 세 가지 방식으로 모두 만들어보면 차이를 확실히 이해할 수 있습니다.

### 7-1. Float 방식 (과거 방식, 이제는 잘 안 씀)

원래 이미지 옆에 글을 흘리기 위한 속성인데, 과거에는 이를 응용해 레이아웃을 짰습니다.

```css
.box {
  float: left;
  width: 33.33%;
}
.container::after {
  content: "";
  display: block;
  clear: both; /* float 풀리는 현상 방지 */
}
```

- 단점: 부모 높이가 자동으로 안 잡히는 문제(`clear` 필요), 순서 제어가 직관적이지 않음

### 7-2. Flexbox 방식 (1차원 배치에 강함)

가로 또는 세로, "한 방향" 정렬에 최적화되어 있습니다.

```css
.container {
  display: flex;
  justify-content: space-between; /* 가로 정렬 */
  align-items: center;            /* 세로 정렬 */
  gap: 16px;                      /* 요소 간 간격 */
}
.box {
  flex: 1; /* 남는 공간 1:1로 나눠 가짐 */
}
```

| 속성 | 역할 |
|---|---|
| `display: flex` | flexbox 활성화 |
| `flex-direction` | row(기본, 가로) / column(세로) |
| `justify-content` | 주축 방향 정렬 (가로일 때 좌우) |
| `align-items` | 교차축 방향 정렬 (가로일 때 위아래) |
| `flex-wrap` | 줄바꿈 허용 여부 |
| `gap` | 자식 요소 간 간격 |

### 7-3. Grid 방식 (2차원 배치에 강함)

가로와 세로를 동시에, "표"처럼 배치할 때 가장 강력합니다.

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* 3칸 균등 분할 */
  gap: 16px;
}
.box {
  /* 필요 시 특정 칸 지정 가능 */
  grid-column: span 2;
}
```

| 속성 | 역할 |
|---|---|
| `display: grid` | grid 활성화 |
| `grid-template-columns` | 열(세로줄) 개수와 너비 정의 |
| `grid-template-rows` | 행(가로줄) 개수와 높이 정의 |
| `gap` | 칸 사이 간격 |
| `grid-column` / `grid-row` | 특정 요소가 몇 칸을 차지할지 |

### 7-4. 비교 정리

| 항목 | Float | Flexbox | Grid |
|---|---|---|---|
| 등장 시기 | 과거 표준 방식 | 1차원 레이아웃 표준 | 2차원 레이아웃 표준 |
| 적합한 상황 | 거의 사용 안 함 | 네비바, 카드 한 줄 나열 등 | 전체 페이지 구조, 표 형태 레이아웃 |
| 코드 복잡도 | clear, overflow 처리 필요해 복잡 | 비교적 간단 | 처음엔 어렵지만 구조적임 |
| 실무 권장도 | 비권장(레거시 코드 이해용) | 적극 권장 | 적극 권장 |

> 다음 실습에서 **같은 디자인**을 세 가지 방식으로 각각 만들어보면서 "언제 무엇을 써야 하는지" 감을 잡아봅시다.

---

## 8. 자주 헷갈리는 단위

| 단위 | 설명 |
|---|---|
| `px` | 고정 픽셀 (절대 단위) |
| `%` | 부모 요소 기준 비율 |
| `em` | 부모 요소의 font-size 기준 |
| `rem` | 최상위(html) 요소의 font-size 기준 (실무에서 가장 선호) |
| `vw` / `vh` | 브라우저 화면(viewport) 너비/높이 기준 |

> 💡 4장의 질문 "`width: 300px` 인데 왜 344px?" 의 답: `content-box` 에서는 300(content) + 20×2(padding) + 2×2(border) = **344px**. `border-box` 면 **300px** 그대로입니다.

---

## 9. 반응형 — 화면 크기마다 다르게 (미디어 쿼리)

휴대폰·태블릿·PC에서 모두 보기 좋게 만드는 것을 **반응형 웹**이라고 합니다. 핵심 도구는 `@media` 입니다.
[샘플/JS/JS예시.html](./샘플/JS/JS예시.html) 에 실제로 들어 있는 코드입니다.

```css
.skill-list {
  display: grid;
  grid-template-columns: repeat(4, 1fr);   /* 기본: 4칸 */
}

/* 화면 너비가 600px 이하일 때만 적용 */
@media (max-width: 600px) {
  .skill-list {
    grid-template-columns: repeat(2, 1fr); /* 좁으면 2칸 */
  }
}
```

### 실습 — 휴대폰 화면으로 보기
1. JS예시.html을 열고 `F12` → 개발자 도구 왼쪽 위의 **기기 모양 아이콘**(Toggle device toolbar, `Ctrl+Shift+M`) 클릭
2. 위쪽 너비를 600 → 601 → 599로 바꿔 보며 기술 스택이 4칸 ↔ 2칸으로 바뀌는 순간을 확인
3. 01 문서의 `<meta name="viewport">` 를 지우고 다시 보면, 휴대폰 크기에서 화면이 통째로 축소되는 것도 확인해 보세요

> 💡 **모바일 우선(Mobile First)**: 실무에서는 좁은 화면 스타일을 기본으로 쓰고 `@media (min-width: 768px)` 로 넓은 화면을 추가하는 방식도 많이 씁니다. 방향만 반대일 뿐 원리는 같습니다.

---

## 10. Bootstrap — 남이 만든 CSS 가져다 쓰기

[Bootstrap](https://getbootstrap.com/)은 **미리 만들어진 class 모음**입니다. CSS를 직접 쓰지 않고 class 이름만 붙여서 화면을 만듭니다.
공공·SI 프로젝트의 관리자 화면이나, 이 교육의 [스프링부트 자기소개서 앱](../Spring/SpringBoot/03_실습_자기소개서_만들기.md)·[React 앱](../Spring/Front-Back/README.md)도 Bootstrap을 씁니다.

```html
<!-- head 안에 CDN으로 연결 (샘플/CSS/04_bootstrap.html) -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet">

<!-- body에서는 class만 붙이면 됨 (샘플/CSS/05_bootstrap적용.html) -->
<header class="bg-body-tertiary text-center py-5">   <!-- 배경색, 가운데 정렬, 위아래 padding -->
  <div class="container">                           <!-- 가운데 정렬된 고정폭 상자 -->
    ...
```

| class 예 | 뜻 |
|---|---|
| `container` | 화면 가운데에 적당한 폭으로 놓는 상자 |
| `row` + `col-md-6` | 12칸 그리드 중 6칸 (md = 768px 이상에서만 나란히, 그 아래는 세로로 쌓임) |
| `py-5`, `mt-3`, `ms-auto` | padding y축 5단계 / margin top 3단계 / margin start auto(오른쪽으로 밀기) |
| `btn btn-primary` | 파란 기본 버튼 |
| `text-center`, `fw-bold` | 가운데 정렬, 굵은 글씨 |

| 비교 | 직접 작성한 CSS | Bootstrap |
|---|---|---|
| 속도 | 느림 | **빠름** |
| 디자인 자유도 | **높음** | 낮음 ("어디서 본 듯한" 화면) |
| 원리 이해 | **필수** | Bootstrap도 결국 flex/grid/미디어쿼리. 원리를 모르면 커스터마이즈에서 막힘 |
| 외부 의존 | 없음 | CDN이 막힌 **폐쇄망**(공공기관 내부망 등)에서는 안 뜸 → 파일을 내려받아 프로젝트에 포함해야 함 |

> ⚠️ CDN `<link>` 에 붙은 `integrity="sha384-..."` 는 **파일이 바뀌지 않았는지 검증하는 값**입니다. 버전을 바꿀 때 integrity를 그대로 두면 브라우저가 파일을 거부합니다. 공식 사이트의 코드를 통째로 복사하세요.

---

## 11. 실습 — 개발자 도구로 스타일 추적하기

[샘플/CSS/02_flexbox.html](./샘플/CSS/02_flexbox.html) 을 열고 아래를 차례로 해 보세요.

1. **Elements** 에서 아무 섹션이나 선택 → 오른쪽 **Styles** 에서 `padding` 값을 클릭해 숫자를 바꿔 보기 (방향키 ↑↓로 1씩)
2. Styles 아래(또는 **Computed** 탭)의 **박스 모델 그림**에서 margin/border/padding/content 실제 크기 확인
3. `display: flex` 옆의 **작은 flex 아이콘**을 클릭 → flexbox 편집기에서 `justify-content` 를 바꿔 보기
4. 03_grid.html에서는 Elements 트리의 `grid` 배지를 클릭 → 화면에 **격자 선**이 겹쳐 보임
5. 아무 규칙이나 체크박스를 꺼서, 그 규칙이 없으면 어떻게 되는지 확인

> 💡 개발자 도구에서 바꾼 값은 새로고침하면 사라집니다. 마음에 드는 값을 찾았으면 **VS Code의 실제 파일에 옮겨 적으세요.**

---

## 12. 실무 연결

| 상황 | 적용 |
|---|---|
| 유지보수 중 "이 버튼만 색이 이상해요" | Styles 패널에서 이긴 규칙의 **파일명:줄번호**를 클릭 → 어느 CSS 파일 몇 번째 줄인지 바로 찾기 |
| 남이 짠 CSS를 덮어써야 할 때 | 같은 선택자를 **나중에 로드되는 파일**에 쓰거나, class를 하나 더 붙여 명시도를 살짝 올리기. `!important` 는 최후의 수단 |
| 레거시 JSP 화면의 float 레이아웃 | 새로 짜지 말고 `clear`/`overflow` 원리만 이해하고 수정 (7-1) |
| 내부망 배포 후 화면이 맨 HTML처럼 보임 | CDN 차단. Network 탭에서 css 파일이 **실패(빨간색)** 인지 확인 |

---

## 13. 함정

| 증상 | 원인 | 해결 |
|---|---|---|
| width를 줬는데 더 넓게 나옴 | `box-sizing: content-box` (기본값) | `* { box-sizing: border-box; }` |
| 스타일이 아예 안 먹음 | 선택자 철자 오류, `.`/`#` 혼동, CSS 파일 경로 오류 | Styles 패널에 규칙이 **보이기는 하는지** 먼저 확인. 안 보이면 연결 문제(Network 탭에서 css 404?) |
| 규칙은 보이는데 취소선 | 다른 규칙에 명시도로 짐 | 3-1장. 이긴 규칙을 찾아 class로 조정 |
| float 뒤에 부모 높이가 0 | float 요소는 부모가 높이를 계산하지 않음 | 부모에 clearfix(`::after` + `clear: both`) — 새 코드라면 flex로 |
| flex 컨테이너에서 `text-align: center` 로는 상자가 안 가운데로 감 | text-align은 **글자** 정렬 | `justify-content` / `align-items` |
| `!important` 가 여기저기 | 명시도 싸움을 힘으로 해결 | 한 번 쓰면 다음 사람은 `!important` 를 또 써야 함. 쓰기 전에 3-1장부터 |
| CSS를 고쳤는데 화면이 그대로 | 브라우저 캐시 | `Ctrl+Shift+R` (강력 새로고침) 또는 개발자 도구 Network의 **Disable cache** 체크 |

---

## 체크리스트

- [ ] CSS 적용 3가지 방법과, 실무에서 외부 파일을 쓰는 이유를 안다
- [ ] 명시도 점수로 "어떤 규칙이 이기는지" 예측하고, 개발자 도구에서 취소선으로 확인해 봤다
- [ ] `content-box` 와 `border-box` 에서 실제 너비가 어떻게 계산되는지 안다
- [ ] 같은 페이지의 float / flexbox / grid 버전을 열어 비교해 봤고, 언제 무엇을 쓸지 말할 수 있다
- [ ] `@media` 로 화면 너비에 따라 배치를 바꿔 봤다 (기기 모드 `Ctrl+Shift+M`)
- [ ] Bootstrap의 장단점과 **폐쇄망에서 CDN이 안 되는 문제**를 안다

➡️ 다음: [03. JavaScript — 동작과 서버 통신](./03_js.md)

---

## 참고 자료

- [MDN — CSS](https://developer.mozilla.org/ko/docs/Web/CSS) — 공식 수준 레퍼런스 (1차 자료)
- [MDN — 명시도(Specificity)](https://developer.mozilla.org/ko/docs/Web/CSS/Specificity)
- [Bootstrap 공식 문서](https://getbootstrap.com/) — 제작팀 공식 문서 (영어)
- [Flexbox Froggy](https://flexboxfroggy.com/#ko) · [Grid Garden](https://cssgridgarden.com/#ko) — 게임으로 레이아웃 연습
- [TIL 정리 — 02_CSS기본](https://github.com/Vailish/TIL/blob/master/01_Language/02_HTML%26CSS/02_CSS%EA%B8%B0%EB%B3%B8.md) · [TIL 정리 — 03_flexbox](https://github.com/Vailish/TIL/blob/master/01_Language/02_HTML%26CSS/03_flexbox.md) — 강사 개인 정리 노트

