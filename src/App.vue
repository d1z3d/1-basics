<script setup>
import Button from './components/Button.vue'
import Header from './components/Header.vue'
</script>

<template>
  <Header />
  <div class="content">
    <Button>Начать игру</Button>
  </div>
</template>

<style scoped>
.content {
  margin: auto;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 1440px;
  height: 100vh;
}
</style>
