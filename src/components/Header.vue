<script setup>
const gameName = 'Запомни слово'
</script>

<template>
  <div class="container">
    <header class="header">
      <span>{{ gameName.toUpperCase() }}</span>
      <div class="health-container">
        <span>100</span>

        <svg
          width="24"
          height="24"
          viewBox="0 0 24 24"
          fill="none"
          xmlns="http://www.w3.org/2000/svg"
        >
          <path
            d="M15.4709 4.0535C14.1978 4.22856 12.9226 4.8312 12 5.80891C11.0774 4.8312 9.8022 4.22856 8.52915 4.0535C6.91335 3.83131 5.1499 4.28425 4.05884 5.73088C2.64706 7.60276 2.64705 10.254 4.05884 12.1258L8.75286 18.3496C10.4125 20.5501 13.5875 20.5501 15.2471 18.3496L19.9412 12.1258C21.3529 10.254 21.3529 7.60276 19.9412 5.73088C18.8501 4.28425 17.0867 3.83131 15.4709 4.0535Z"
            fill="#008BFE"
          />
        </svg>
      </div>
    </header>
  </div>
</template>

<style scoped>
@import '/src/style.css';

.header {
  display: flex;
  margin: auto;
  align-items: center;
  justify-content: space-between;
  width: 1440px;
  height: 121px;
}

.health-container {
  display: flex;
  gap: 10px;
  align-items: center;
  justify-content: center;
  padding: 12px 24px;
  border-radius: 36px;
  width: 110px;
  height: 48px;
  box-shadow: 0 0 4px 0 rgba(0, 0, 0, 0.15);
  background-color: var(--helth-color-background);
}
</style>
