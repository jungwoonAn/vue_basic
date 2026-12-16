<template>
  <div>
    <h2>이미지 변경</h2>

    <!-- v-bind -->
    <img :src="imgUrl" width="200" />

    <br /><br />

    <!-- 이벤트 -->
    <button @click="changeImg">이미지 변경</button>
  </div>
</template>

<script setup>
import { ref } from "vue";

// 상태 (data 역할)
const imgUrl = ref("/img/dog.jpg");

// 메서드
const changeImg = () => {
  imgUrl.value = "/img/cat.jpg";
};
</script>