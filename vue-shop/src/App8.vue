<template>
  <main class="container">
    <div class="banchan section-grid">
      <h3>부담없는 알뜰 반찬</h3>
      <p>착한 가격으로 챙기는 든든 한 끼</p>

      <!-- 반복 -->
      <a href="#" v-for="item in banchanList" :key="item.id">
        <div class="product-card">
          <img :src="item.main_img" :alt="item.name" />
          <h4>{{ item.name }}</h4>
          <p>{{ item.description }}</p>
          <h5>{{ item.price }}원</h5>
        </div>
      </a>
    </div>
  </main>
</template>

<script setup>
import { ref, onMounted } from "vue";

// 상태
const banchanList = ref([]);

// mounted
onMounted(() => {
  fetch("https://dino-21.github.io/Vue_0408/banchan.json")
    .then((res) => res.json())
    .then((data) => {
      banchanList.value = data;
    })
    .catch((err) => {
      console.error("데이터 불러오기 실패:", err);
    });
});
</script>

<style>
*,
*::before,
*::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

ul,
ol,
li {
  list-style: none;
}

body {
  font-family: "맑은 고딕";
  color: #000;
}

a {
  text-decoration: none;
  color: #000;
}

.container {
  max-width: 1200px;
  width: 100%;
  margin: 0 auto;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
}

main {
  min-height: 600px;
}

.section-grid {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 15px;
  margin: 10px 0;
}

.banchan {
  width: 100%;
  min-height: 1000px;
}

div > h3 {
  width: 100%;
  font-size: 27px;
  text-align: center;
}

div > p {
  width: 100%;
  font-size: 17px;
  text-align: center;
  color: #666;
  margin-bottom: 25px;
}

.product-card {
  width: 250px;
  height: 395px;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.product-card img {
  width: 100%;
  margin-bottom: 15px;
}

.product-card h4 {
  font-size: 17px;
}

.product-card p {
  font-size: 14px;
  color: #666;
}

.product-card h5 {
  font-size: 17px;
}
</style>