# Vue Step1 : 프로젝트 맛보기

Vue 3 를 **설치 없이 HTML 파일 하나로** 맛보는 첫 번째 단계다. CDN 으로 Vue 를 불러오고, JSON 데이터를 `fetch` 로 가져와 화면에 그려 본다.

공식 문서: [Vue.js Introduction](https://vuejs.org/guide/introduction.html)

## 이 단계에서 하는 일

| 교시 | 주제 | 만드는 것 |
| --- | --- | --- |
| 이론 | Vue 란 무엇인가, CDN 으로 시작하기 | (개념 정리) |
| 1교시 | 301호 학생 목록 | JSON 을 읽어 테이블로 그리고, 검색 기능 붙이기 |
| 2교시 | 집반찬 사이트 | JSON 을 읽어 상품 카드 목록 그리기 |
| 3교시 | Vue 코드 구조 한눈에 보기 | `createApp` · `data` · `mounted` 의 흐름 정리 |
| 4교시 | React 와 Vue 비교 | `useState` / `useEffect` / `map` 이 Vue 의 무엇에 해당하는지 |
| 정답 | 연습문제 정답 | 1~4교시 연습문제의 정답 (PDF 에서는 맨 뒤에 모아 둔다) |

## 대상

- HTML, CSS, JavaScript 기초를 아는 입문자
- React 를 먼저 접해 본 학습자 (4교시에서 비교한다. React 를 몰라도 1~3교시는 따라 할 수 있다)

## 준비물

- 코드 편집기 (VS Code 권장)
- 웹 브라우저 (Chrome 권장)
- 인터넷 연결 (Vue 를 CDN 에서 내려받는다)
- **웹 서버로 HTML 을 여는 방법** 하나 (아래 참고)

### 웹 서버로 실행하기

이 단계의 예제는 `fetch` 로 같은 폴더의 `.json` 파일을 읽는다. 그런데 HTML 을 탐색기에서 더블클릭해 `file://` 로 열면 브라우저가 `fetch` 를 막는다. 반드시 웹 서버를 거쳐서 열어야 한다.

- **VS Code Live Server** : 확장 프로그램을 설치하고 `index.html` 에서 *Open with Live Server*
- **Python** : 예제 폴더에서 `python -m http.server 8000` 실행 후 `http://localhost:8000` 접속

## 예제 코드 폴더 : `vue_edu`

```
vue_edu/
└── step1/
    ├── class_301/
    │   ├── index.html
    │   └── class_301.json
    └── banchan/
        ├── index.html
        ├── banchan.json
        └── img/            ← banchan1.jpg ~ banchan8.jpg (실습 압축 파일 Step1_Vue_CDN_html.zip 에 들어 있다)
```

> 집반찬 예제의 상품 사진(`img/banchan1.jpg` ~ `banchan8.jpg`)은 실습 압축 파일(Step1_Vue_CDN_html.zip)에 들어 있는 것을 `banchan/img/` 폴더에 넣어서 쓴다. 사진이 없어도 코드는 동작하지만 이미지 자리가 깨져 보인다.
