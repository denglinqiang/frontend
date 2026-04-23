<template>
  <div>
    <h1>Hello from Vue 3!</h1>
    <button @click="callApi">调用后端API</button>
    <p v-if="message">{{ message }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'

const message = ref('')

const callApi = async () => {
  try {
    const res = await axios.get('/api/hello')
    message.value = res.data
  } catch (e) {
    message.value = '请求失败: ' + e.message
  }
}
</script>
