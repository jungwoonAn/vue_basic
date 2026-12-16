# Vue Step2 : Vue 기초 문법

Vue 의 **기초 문법 8개** 를 하나씩 작은 예제로 익히는 단계다. 설치 없이 HTML 파일 하나와 CDN 만 쓴다. 마지막에는 8개를 모두 쓰는 미니 쇼핑몰을 만든다.

공식 문서: [Vue.js Introduction](https://vuejs.org/guide/introduction.html)

## 이 교안의 구성

| 교시 | 배우는 것 | 예제 |
| --- | --- | --- |
| 이론 | Vue 란?, 기초 문법 8개, React 와 비교 | 종합 예제 (한눈에 보기) |
| 1교시 | `createApp` / `mount` | 가장 작은 Vue 앱 |
| 2교시 | `data` | 데이터 출력, 입력창과 버튼으로 값 바꾸기 |
| 3교시 | `v-for` | 배열 목록, `fetch` 로 가져온 목록 |
| 4교시 | `v-model` | 입력 연결, 숫자 계산, `computed` 로 계산 분리, 계산기 |
| 5교시 | `v-on` (`@click`) | 클릭 횟수, 클릭할 때 값 넘기기 |
| 6교시 | `v-bind` (`:src`) | 버튼으로 이미지 바꾸기 |
| 7교시 | `mounted` (`fetch`) | 시작할 때 데이터 가져오기 |
| 8교시 | `computed` | 검색 필터 |
| 9교시 | 종합 | 검색·정렬·장바구니가 있는 미니 쇼핑몰 |
| 정리 | 한눈에 보기 | 요약표와 복습 문제 |
| 정답 | 연습문제 정답 | 1~9교시와 정리의 정답 (맨 뒤에 모아 둔다) |

- 이 교안만 따로 쓸 수 있도록 만들었다. 앞 단계를 보지 않았어도 읽을 수 있다.
- 예제는 **원본 수업 자료의 순서** 를 따른다. 각 교시 안에서 `예제 1`, `예제 2` … 순서대로 나온다. (아직 배우지 않은 문법이 먼저 나오는 곳에는 미리 알려 준다.)
- 예제 코드는 **전부 이 교안 안에 들어 있다.** 코드를 복사해 `.html` 파일로 저장하면 실행된다.
- 교시마다 연습문제가 있고 정답은 맨 뒤 **정답** 장에 모았다.

## 대상

- HTML, CSS, JavaScript 기초를 아는 입문자
- React 를 먼저 접해 본 학습자 (곳곳에 React 와 비교하는 표가 있다. React 를 몰라도 따라 할 수 있다)

## 준비물

- 코드 편집기 (VS Code 권장), 웹 브라우저 (Chrome 권장), 인터넷 연결 (Vue 와 반찬 데이터를 인터넷에서 받아 온다)
- 실습 파일 `html.zip` 을 받아 압축을 푼다. **`img` 폴더가 필요하다.**
    - 6교시 : `img/dog.jpg`, `img/cat.jpg`
    - 이론·9교시 : `img/banchan1.jpg` ~ `img/banchan8.jpg`
    - `img` 폴더는 **예제 HTML 파일과 같은 폴더** 에 둔다. (코드의 `img/...` 는 HTML 파일 기준 경로다.)
- 웹 서버로 열어 보기를 권장한다. HTML 을 더블클릭하면 `file://` 로 열리는데, 브라우저 설정에 따라 `fetch` 가 막힐 수 있다.
    - **VS Code Live Server** : 확장 프로그램을 설치하고 HTML 파일에서 *Open with Live Server*
    - **Python** : HTML 이 있는 폴더에서 `python -m http.server 8000` 실행 후 `http://localhost:8000/파일이름.html`

`img` 폴더에 들어 있는 사진은 다음과 같다. (`slider.jpg` 는 이 단계의 예제에서는 쓰지 않는다.)

<img src="docs/img/img_folder.png" width="600" alt="img 폴더의 사진" style="max-height:none">

*▲ `img` 폴더의 사진 11장*

