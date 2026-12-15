<template>
  <a href="#" class="product-link">
    <div class="product-card">
      <img :src="item.main_img" :alt="item.name" />
      <h4>{{ item.name }}</h4>
      <p>{{ item.description }}</p>
      <h5>{{ item.price }}원</h5>
    </div>
  </a>
</template>

<script setup>
defineProps({
  item: Object,
});
</script>

<style scoped>
.product-link {
  text-decoration: none;
  color: #000;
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
  margin: 0;
}

.product-card p {
  font-size: 14px;
  color: #666;
}

.product-card h5 {
  font-size: 17px;
  margin: 0;
}
</style>
