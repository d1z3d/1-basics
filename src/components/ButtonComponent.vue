<template>
  <button class="button">
    <span class="text">
      <slot></slot>
    </span>
  </button>
</template>
<script></script>
<style scoped>
@import '/src/style.css';

.button {
  border-radius: 100px;
  border: none;
  padding: 16px 10px;
  width: 335px;
  height: 68px;
  background-color: var(--button-color);
}
.text {
  font-family: var(--font-family);
  font-weight: 400;
  font-size: 24px;
  line-height: 150%;
  text-align: center;
  color: #fff;
}
.button:hover {
  cursor: pointer;
  background: #006fcb;
}
</style>
