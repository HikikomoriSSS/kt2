<script setup lang="ts">
import { ref } from 'vue'

interface User {
  id: number;
  name: string;
}

const data: User[] = [
  { id: 1, name: 'Игорёк)' },
  { id: 2, name: 'Ванёк)' },
  { id: 3, name: 'Санёк)' },
  { id: 4, name: 'Витёк)' },
]

const users = ref<User[]>([...data])

function deleteLastUser() {
  users.value = users.value.slice(0, -1)
}

function deleteFirstUser() {
  users.value = users.value.slice(1)
}

function toUpperCaseUsers() {
  users.value = users.value.map(user => ({
    ...user,
    name: user.name.toUpperCase(),
  }))
}

function addNewUser() {
  const inputName = prompt('Введите имя пользователя')
  if (!inputName) return 

  const ids = users.value.map(el => el.id)
  const newId = ids.length > 0 ? Math.max(...ids) + 1 : 1
  
  const newUser: User = {
    id: newId,
    name: inputName,
  }
  users.value = [...users.value, newUser]
}

function sortByName() {
  const copy = [...users.value]
  copy.sort((a, b) => (a.name > b.name ? 1 : -1))
  users.value = copy
}
</script>

<template>
  <div class="card">
    <h2>Пользователи</h2>
    <div class="buttons">
      <button @click="deleteLastUser">Удалить последнего</button>
      <button @click="deleteFirstUser">Удалить первого</button>
      <button @click="toUpperCaseUsers">Заглавная</button>
      <button @click="addNewUser">Добваить</button>
      <button @click="sortByName">Сортировать по имени </button>
    </div>
    <ul>
      <li v-for="el in users" :key="el.id">{{ el.name }} (ID: {{ el.id }})</li>
    </ul>
  </div>
</template>

<style scoped>
.card { border: 1px solid #ddd; padding: 20px; margin-bottom: 20px; border-radius: 8px; }
.buttons button { margin-right: 5px; margin-bottom: 5px; }
</style>