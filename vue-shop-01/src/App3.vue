<script setup>
import { ref } from 'vue'

const keyword = ref("")
</script>

<template>
  <input v-model="keyword" placeholder="검색어 입력">
  <p>입력값: {{ keyword }}</p>
</template>