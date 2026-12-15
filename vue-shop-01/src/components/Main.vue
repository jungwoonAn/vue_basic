<template>
  <main class="container">
    <section class="banchan section-grid">
      <h3>부담없는 알뜰 반찬</h3>
      <p>착한 가격으로 챙기는 든든 한 끼</p>

      <ProductCard v-for="item in banchanList" :key="item.id" :item="item" />
    </section>
  </main>
</template>

<script setup>
import { ref, onMounted } from "vue";
import ProductCard from "./ProductCard.vue";

const banchanList = ref([]);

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

<style scoped>
.container {
  max-width: 1200px;
  width: 100%;
  margin: 0 auto;
}

.section-grid {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 15px;
  margin: 30px 0;
}

.banchan {
  width: 100%;
  min-height: 1000px;
}

section > h3 {
  width: 100%;
  font-size: 27px;
  text-align: center;
}

section > p {
  width: 100%;
  font-size: 17px;
  text-align: center;
  color: #666;
  margin-bottom: 25px;
}
</style>
