<script setup>
import { ref } from 'vue'
import ButtonComponent from './components/ButtonComponent.vue'
import HeaderComponent from './components/HeaderComponent.vue'
import CardComponent from './components/CardComponent.vue'
import data from './data'

const isGameStarted = ref(false)

function startGame() {
  isGameStarted.value = true
}
const words = data
words.forEach((word) => console.log(word.id))
</script>

<template>
  <div class="container">
    <HeaderComponent :health="300" />

    <main class="content">
      <ButtonComponent v-if="!isGameStarted" class="start-button" @click="startGame">
        Начать игру
      </ButtonComponent>

      <div v-else class="game-started">
        <CardComponent />
        <CardComponent />
      </div>
    </main>
  </div>
</template>

<style scoped>
.container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* пространство под header */
.content {
  flex: 1;
  display: flex;
  align-items: center; /* вертикальный центр */
  justify-content: center; /* горизонтальный центр */
}

/* кнопка */
.start-button {
  margin: auto;
}

.game-started {
  display: grid;
  grid-template-columns: repeat(4, 250px);
  justify-content: center;
  gap: 64px 107px; /* row gap, column gap */
  width: 100%;
  max-width: 1440px;
  padding: 64px 0;
}
</style>
