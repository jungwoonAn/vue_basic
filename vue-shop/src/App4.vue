<script setup>
const items = ["사과", "바나나", "딸기"]
</script>

<template>
  <ul>
    <li v-for="item in items" :key="item">{{ item }}</li>
  </ul>
</template>