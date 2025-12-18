<script setup>
const dateT = new Intl.DateTimeFormat('ru-RU').format(new Date())
</script>

<template>
  <h1>hello</h1>
  <p>{{ dateT }}</p>
</template>

<style scoped></style>
