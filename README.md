# Vue 학습 교안 (Step1 ~ Step3) 한눈에 보기

Vue 3 를 **CDN 맛보기 → 기초 문법 → Vite 프로젝트** 순서로 배우는 3단계 교안의 요약이다. 각 단계는 따로 읽을 수 있고, 교시마다 연습문제가 있으며 정답은 PDF 맨 뒤에 모아 두었다.

공식 문서 : [Vue.js Introduction](https://vuejs.org/guide/introduction.html), [Vite 시작하기](https://vite.dev/guide/)

## 전체 구성

| 단계 | 제목 | 방식 | 핵심 목표 | 교안 파일 |
| --- | --- | --- | --- | --- |
| Step1 | Vue 맛보기 | HTML 한 파일 + CDN | Vue 가 무엇인지 느껴 보기 | `Vue_Step1_학습교안.pdf` |
| Step2 | Vue 기초 문법 | HTML 한 파일 + CDN | 기초 문법 8개 익히기, 미니 쇼핑몰 | `Vue_Step2_학습교안.pdf` |
| Step3 | Vite 로 Vue 개발 | Vite 프로젝트 (`vue-shop`) | `.vue` 파일, 컴포넌트, `<script setup>` | `Vue_Step3_학습교안.pdf` |

```
Step1 (맛보기)  →  Step2 (문법)  →  Step3 (프로젝트)
 CDN, HTML 한 파일      CDN, 문법 8개       Vite, .vue, 컴포넌트
```

## Step1 : Vue 맛보기

Vue 가 어떤 모양인지 작은 결과물로 먼저 본다.

| 교시 | 내용 |
| --- | --- |
| 이론 | Vue 란?, CDN 으로 시작하기 |
| 1교시 | 301호 학생 목록 : JSON 을 읽어 테이블로 그리고 검색 기능 붙이기 |
| 2교시 | 집반찬 사이트 : JSON 을 읽어 상품 카드 목록 그리기 |
| 3교시 | Vue 코드 구조 : `createApp` · `data` · `mounted` 흐름 |
| 4교시 | React 와 Vue 비교 : `useState` / `useEffect` / `map` ↔ Vue |

핵심 : **데이터만 바꾸면 화면이 자동으로 바뀐다.** (DOM 을 직접 만지지 않는다.)

```html
<script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
<script>
  Vue.createApp({
    data() { return { msg: "hello" } }
  }).mount("#app")
</script>
```

## Step2 : Vue 기초 문법

설치 없이 HTML 파일과 CDN 만 쓴다. 문법 8개를 작은 예제로 익히고 마지막에 종합한다.

| 교시 | 문법 | 한 줄 설명 |
| --- | --- | --- |
| 1교시 | `createApp` / `mount` | Vue 앱을 만들어 `#app` 에 붙인다 |
| 2교시 | `data` | 화면에서 쓰는 값을 저장 |
| 3교시 | `v-for` | 배열만큼 반복해서 출력 |
| 4교시 | `v-model` | 입력창과 값을 양방향 연결 |
| 5교시 | `v-on` (`@click`) | 이벤트 연결 |
| 6교시 | `v-bind` (`:src`) | 속성에 값 연결 |
| 7교시 | `mounted` | 시작할 때 `fetch` 로 데이터 가져오기 |
| 8교시 | `computed` | 자동 계산 (검색 필터) |
| 9교시 | 종합 | 검색·정렬·장바구니가 있는 미니 쇼핑몰 |

준비물 : 실습 파일 `docs/img.zip` (`img` 폴더는 HTML 과 같은 폴더에 둔다). `fetch` 를 쓰므로 VS Code Live Server 나 `python -m http.server 8000` 으로 여는 것을 권장한다.

## Step3 : Vite 로 Vue 개발

진짜 Vue 프로젝트를 만들고 `.vue` 파일과 컴포넌트로 개발한다. 프로젝트 폴더는 `vue-shop` 이다.

| 교시 | 내용 |
| --- | --- |
| 이론 | CDN 과 Vite 의 차이, `.vue` 파일, Options API 와 Composition API |
| 1교시 | `npm create vite@latest` 로 `vue-shop` 만들기 |
| 2교시 | VS Code 로 열고 `npm run dev` 로 서버 실행 (`localhost:5173`) |
| 3교시 | 폴더 구조 : `index.html → main.js → App.vue → components` |
| 4교시 | 예제 1~5 : 화면, `{{ }}`, `v-model`, `v-for`, `@click` |
| 5교시 | 예제 6 : 이미지 바꾸기 (`:src`, `public` 폴더) |
| 6교시 | 예제 7 : 학생 JSON 가져오기 (`ref`, `computed`, `onMounted`) |
| 7교시 | 예제 8 : 집반찬 상품카드 (CDN 코드 → Vite 코드) |
| 8교시 | 예제 9 : Header / Slider / Main / Footer 컴포넌트 |
| 9교시 | 집반찬 컴포넌트와 `props` (`ProductCard`) |
| 10교시 | `createApp` 옵션 정리, 핵심 5개 |

준비물 : Windows(CMD), Node.js (20.19 이상 또는 22.12 이상), VS Code, Chrome, 인터넷 연결, 실습 파일 `img` 폴더, `class_301.json`.

## CDN 방식 → Vite 방식 대응표

| 하고 싶은 일 | Step1~2 (CDN, Options API) | Step3 (Vite, `<script setup>`) |
| --- | --- | --- |
| 앱 시작 | `Vue.createApp({ ... }).mount("#app")` | `createApp(App).mount('#app')` (`main.js`) |
| 값 저장 | `data() { return { msg: "" } }` | `const msg = ref("")` |
| 함수 | `methods: { go() { } }` | `function go() { }` |
| 자동 계산 | `computed: { list() { } }` | `const list = computed(() => { })` |
| 값 변화 감지 | `watch: { msg() { } }` | `watch(msg, () => { })` |
| 시작 시 실행 | `mounted() { }` | `onMounted(() => { })` |
| 값 사용 | `this.msg` | script : `msg.value` / template : `msg` |
| 부모 → 자식 데이터 | `props: [...]` | `defineProps({ ... })` |
| 화면 쪼개기 | 한 HTML 에 모두 작성 | `.vue` 파일(`template` / `script` / `style`)과 컴포넌트 |

## 자주 쓰는 문법 모음

| 문법 | 의미 | 예 |
| --- | --- | --- |
| `{{ }}` | 값 출력 | `{{ msg }}` |
| `v-for` | 반복 (`:key` 함께 쓴다) | `v-for="item in items" :key="item.id"` |
| `v-model` | 입력 양방향 연결 | `v-model="keyword"` |
| `@click` | 클릭 이벤트 | `@click="clickBtn"` |
| `:속성` | 속성에 값 연결 (`v-bind`) | `:src="imgUrl"` |
| `v-if` / `v-else` | 조건부 출력 | `v-if="list.length > 0"` |

## Vite 프로젝트 명령 모음

| 명령 | 하는 일 |
| --- | --- |
| `cd C:\vue` → `npm create vite@latest` | 프로젝트 만들기 (Project name `vue-shop`, Vue, JavaScript) |
| `npm install` | 라이브러리 설치 (`node_modules` 가 없을 때) |
| `npm run dev` | 개발 서버 실행 (끄기 : `Ctrl + C`) |
| `npm run build` | 배포용 파일 만들기 (`dist`) |
| `npm run preview` | 빌드 결과 미리보기 |

## 학습 순서 제안

1. **Step1** 을 따라 하며 "데이터가 바뀌면 화면이 바뀐다" 를 경험한다.
2. **Step2** 에서 문법 8개를 하나씩 직접 쳐 본다.
3. **Step3** 에서 같은 내용을 Vite 프로젝트와 컴포넌트로 다시 만든다. 대응표를 옆에 두고 보면 쉽다.
4. 교시마다 연습문제를 풀고, PDF 맨 뒤 정답 장에서 확인한다.
