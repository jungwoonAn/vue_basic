# Vue Step3 : Vite 로 Vue 개발

HTML 파일 하나에 CDN 으로 Vue 를 불러 쓰던 방식에서 한 걸음 나아가, **Vite 로 진짜 Vue 프로젝트를 만들고** `.vue` 파일로 화면을 만드는 단계다. 마지막에는 화면을 Header / Slider / Main / Footer **컴포넌트** 로 나누어 집반찬 사이트를 완성한다.

공식 문서: [Vue.js Introduction](https://vuejs.org/guide/introduction.html), [Vite 시작하기](https://vite.dev/guide/)

## 이 교안의 구성

| 교시 | 배우는 것 | 만드는 것 |
| --- | --- | --- |
| 이론 | Vite 란?, CDN 과 Vite 의 차이, `.vue` 파일, 두 가지 작성 방식 | (개념 정리) |
| 1교시 | Vite 프로젝트 만들기 | CMD 에서 `npm create vite@latest` 로 `vue-shop` 만들기 |
| 2교시 | VS Code 와 개발 서버 | `npm run dev` 로 `localhost:5173` 열기 |
| 3교시 | 프로젝트 폴더 구조 | `src` 폴더와 `App.vue` 가 시작이라는 것 |
| 4교시 | `App.vue` 고쳐 보기 | 예제 1~5 : 화면, `{{ }}`, `v-model`, `v-for`, `@click` |
| 5교시 | 이미지 바꾸기 | 예제 6 : `:src` 와 `public` 폴더 |
| 6교시 | JSON 데이터 가져오기 | 예제 7 : 학생 목록 (`ref`, `computed`, `onMounted`) |
| 7교시 | 집반찬 상품 카드 | 예제 8 : CDN 코드를 Vite 코드로 옮기기 |
| 8교시 | 컴포넌트 나누기 | 예제 9 : Header, Slider, Main, Footer |
| 9교시 | 집반찬 컴포넌트 | `ProductCard` 와 `props` |
| 10교시 | 옵션 정리 | `createApp` 옵션 참고, 핵심 5개 |
| 정리 | 한눈에 보기 | 요약표와 복습 문제 |
| 정답 | 연습문제 정답 | 1~10교시와 정리의 정답 (맨 뒤에 모아 둔다) |

- 이 교안만 따로 읽을 수 있도록 만들었다. 앞 단계(CDN)를 거치지 않았어도 읽을 수 있게 필요한 개념은 그때그때 다시 설명한다.
- 예제는 **수업 자료의 순서** 를 따른다. (예제 1~9, 이어서 집반찬 컴포넌트 예제)
- 예제 코드는 **전부 이 교안 안에 들어 있다.** 파일을 만들어 코드를 붙여 넣으면 된다.
- 교시마다 연습문제가 있고 정답은 맨 뒤 **정답** 장에 모았다.

## 대상

- HTML, CSS, JavaScript 기초를 아는 입문자
- CDN 방식으로 Vue 를 한 번 써 본 학습자 (`v-for`, `v-model`, `@click` 을 본 적이 있으면 좋다. 모르더라도 4교시에서 하나씩 다시 나온다.)
- React 를 먼저 접해 본 학습자 (곳곳에 React 와 비교하는 표가 있다. React 를 몰라도 따라 할 수 있다)

## 준비물

- **Windows PC** : 이 교안은 Windows 의 CMD 와 VS Code 를 기준으로 쓴다. macOS 는 Terminal 에서 같은 명령을 쓰면 된다.
- **Node.js** (LTS 버전) : Vite 를 돌리는 데 필요하다. 아래 "Node.js 확인하기" 를 본다.
- **VS Code** (Visual Studio Code) 와 **Chrome** 브라우저
- **인터넷 연결** : 프로젝트를 만들 때 라이브러리를 내려받고, 7교시부터 반찬 데이터를 인터넷에서 받아 온다.
- **실습 파일 `vue-shop.zip`** : 압축을 풀면 사진이 든 `img` 폴더와 `class_301.json` 이 있다. 5교시부터 `public` 폴더에 넣어 쓴다.
- (참고용) `vue-shop_집반찬.zip` : 9교시 집반찬 완성본이다. 코드는 교안에 모두 있으므로 받지 않아도 된다.

### Node.js 확인하기

CMD 에서 버전을 확인한다.

```
node -v
npm -v
```

숫자가 나오면 설치되어 있는 것이다. 이 교안을 만들 때 쓴 Vite 8 은 **Node.js 20.19 이상 또는 22.12 이상** 이 필요하다. 숫자가 이보다 낮거나, `'node'은(는) 내부 또는 외부 명령...` 이라고 나오면 nodejs.org 에서 LTS 버전을 설치한다. (npm 은 Node.js 를 설치할 때 함께 설치된다.)

## 이 교안에서 쓰는 이름

| 이름 | 값 |
| --- | --- |
| 작업 폴더 | `C:\vue` |
| 프로젝트 이름 / 폴더 | `vue-shop` → `C:\vue\vue-shop` |
| 개발 서버 주소 | `http://localhost:5173/` |
| 가장 많이 고치는 파일 | `C:\vue\vue-shop\src\App.vue` |

## 교안의 설명과 다르게 보일 수 있는 부분

Vite 로 만든 프로젝트의 기본 파일과 시작 화면은 `create-vite` 의 버전에 따라 조금씩 다르다. 이 교안은 `create-vite` 9.x (Vite 8, Vue 3.5)로 실제 프로젝트를 만들어 모든 예제를 실행해 보고 쓴 것이다. 기본 시작 화면의 모양, `public` 폴더 안의 아이콘 파일 이름, `package.json` 의 버전 숫자가 조금 달라도 이 교안을 따라 하는 데는 문제가 없다.
