<script setup lang="ts">
import { ref } from 'vue'

const text = ref('Default value')

function toUpperText() {
  text.value = text.value.toUpperCase()
}

function toLowerText() {
  text.value = text.value.toLowerCase()
}

function reverseText() {
  text.value = text.value.split('').reverse().join('')
}

function textByPrompt() {
  const input = prompt()
  if (input !== null) {
    text.value = input
  }
}
</script>

<template>
  <div class="card">
    <h2>Текст</h2>
    <p class="text-display">{{ text }}</p>
    <div class="buttons">
      <button @click="toUpperText">Больше</button>
      <button @click="toLowerText">Меньше</button>
      <button @click="textByPrompt">Значение</button>
      <button @click="reverseText">Перевернуть</button>
    </div>
  </div>
</template>

<style scoped>
.card { border: 1px solid #ddd; padding: 20px; margin-bottom: 20px; border-radius: 8px; }
.buttons button { margin-right: 5px; }
.text-display { color: #ff0000; font-weight: bold; }
</style>