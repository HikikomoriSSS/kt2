<script setup lang="ts">
import { ref } from 'vue'

const count = ref(0)

function increment() {
  count.value++
}

function decrement() {
  if (count.value >= 1) {
    count.value--
  }
}

function reset() {
  count.value = 0
}

function promptedValue() {
  const input = prompt()
  if (input !== null) {
    const answer = +input
    if (!isNaN(answer)) {
      count.value = answer
    }
  }
}
</script>

<template>
  <div class="card">
    <h2>Счётчик</h2>
    <p class="count-display">Значение: {{ count }}</p>
    <div class="buttons">
      <button @click="increment">Прибавление</button>
      <button @click="decrement">Удалить</button>
      <button @click="reset">Восстановить</button>
      <button @click="promptedValue">Введите Значение</button>
    </div>
    <p>{{ count > 5 ? 'Значение больше 5' : 'Значение меньше или равен 5' }}</p>
  </div>
</template>

<style scoped>
.card { border: 1px solid #ddd; padding: 20px; margin-bottom: 20px; border-radius: 8px; }
.buttons button { margin-right: 5px; }
.count-display { font-size: 1.2em; font-weight: bold; }
</style>