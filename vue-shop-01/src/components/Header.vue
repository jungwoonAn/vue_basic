<template>
  <header class="header">
    <div class="logo">집반찬</div>

    <nav class="menu">
      <a href="#">홈</a>
      <a href="#">반찬</a>
      <a href="#">인기상품</a>
      <a href="#">마이페이지</a>
    </nav>
  </header>
</template>

<script setup></script>

<style scoped>
.header {
  padding: 20px 40px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #ddd;
}

.logo {
  font-size: 24px;
  font-weight: bold;
}

.menu {
  display: flex;
  gap: 20px;
}

.menu a {
  text-decoration: none;
  color: #333;
  font-size: 16px;
}
</style>
