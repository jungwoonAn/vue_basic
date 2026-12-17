<script setup>
import { ref, onMounted, computed } from 'vue'

const students = ref([])
const keyword = ref("")

const filteredList = computed(() => {
  return students.value.filter(student =>
    Object.values(student).some(value =>
      String(value).toLowerCase().includes(keyword.value.toLowerCase())
    )
  )
})

onMounted(() => {
  fetch("/class_301.json")
    .then(res => res.json())
    .then(data => {
      students.value = data
    })
    .catch(error => {
      console.error("JSON 불러오기 실패:", error)
    })
})
</script>

<template>
  <div>
    <h2 style="color:blue; text-align:left">학생 목록</h2>

    <input type="text" v-model="keyword" placeholder="Search...">

    <table border="1" v-if="filteredList.length > 0" style="color:black;">
      <thead>
        <tr>
          <th>번호</th>
          <th>이름</th>
          <th>성별</th>
          <th>나이</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="student in filteredList" :key="student.id">
          <td>{{ student.id }}</td>
          <td>{{ student.name }}</td>
          <td>{{ student.gender }}</td>
          <td>{{ student.age }}</td>
        </tr>
      </tbody>
    </table>
    
    <p v-else>데이터가 없습니다.</p>
  </div>
</template>
