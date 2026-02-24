<script setup lang="ts">
import Count from './components/Count.vue'
import TextBlock from './components/Text.vue'
import Users from './components/Users.vue'
</script>

<template>
  <main>
    <h1>kt2</h1>
    <hr />
    
    <Count />
    <TextBlock />
    <Users />
    
  </main>
</template>

<style scoped>
main {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
  background-color: #000000;
  text-color: #ffffff;
}
h1 {
  text-align: center;
  color: #ffffff;
}
hr {
  margin: 20px 0;
  border: none;
  border-top: 1px solid #ccc;
}
</style>