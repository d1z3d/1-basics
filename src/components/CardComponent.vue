<template>
  <div class="card-container">
    <div class="card-main">
      <div class="card-number">
        <span class="number">01</span>
      </div>
      <div :class="isCardOver ? 'card-success' : 'card-failed'" v-if="isCardOver != undefined">
        <span v-if="isCardOver">
          <svg
            width="36"
            height="36"
            viewBox="0 0 36 36"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
          >
            <path
              fill-rule="evenodd"
              clip-rule="evenodd"
              d="M19.8129 24.1071L19.416 24.8105H17.8652L17.3982 24.1902C17.3705 24.1477 14.6252 20.0455 11.0769 17.8006L9.90462 17.0622L11.3852 14.7212L12.5538 15.4597C15.1108 17.0751 17.2338 19.4345 18.4855 21.0092C20.4517 18.0462 25.056 11.8745 32.1175 6.86954C28.8185 2.69354 23.7212 0 18 0C8.07508 0 0 8.07508 0 18C0 27.9249 8.07508 36 18 36C27.9249 36 36 27.9249 36 18C36 14.7932 35.1471 11.7877 33.672 9.17723C24.7495 15.5391 19.8665 24.0129 19.8129 24.1071Z"
              fill="#09BB00"
            />
          </svg>
        </span>
        <span class="card-status-failed" v-else>
          <svg
            width="48"
            height="48"
            viewBox="0 0 48 48"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
          >
            <path
              fill-rule="evenodd"
              clip-rule="evenodd"
              d="M30.922 28.778L28.8 30.9L23.998 26.102L19.198 30.894L17.078 28.772L21.876 23.982L17.078 19.186L19.2 17.064L24 21.862L28.802 17.068L30.922 19.192L26.122 23.982L30.922 28.778ZM24 4.5C13.248 4.5 4.5 13.248 4.5 24C4.5 34.752 13.248 43.5 24 43.5C34.752 43.5 43.5 34.752 43.5 24C43.5 13.248 34.752 4.5 24 4.5Z"
              fill="#D00303"
            />
          </svg>
        </span>
      </div>
      <span v-if="!isFlipped">unadmited</span>
      <span v-else>Не допущенный</span>
      <button v-if="!isFlipped && isCardOver == undefined" class="button-flip">
        <span class="flip" @click="flip">ПЕРЕВЕРНУТЬ</span>
      </button>
      <div v-else-if="isFlipped && isCardOver == undefined" class="button-handlers">
        <div class="handlers">
          <button class="button-failed" @click="isSuccess(false)">
            <svg
              width="24"
              height="24"
              viewBox="0 0 24 24"
              fill="none"
              xmlns="http://www.w3.org/2000/svg"
            >
              <path
                fill-rule="evenodd"
                clip-rule="evenodd"
                d="M15.461 14.389L14.4 15.45L11.999 13.051L9.599 15.447L8.539 14.386L10.938 11.991L8.539 9.593L9.6 8.532L12 10.931L14.401 8.534L15.461 9.596L13.061 11.991L15.461 14.389ZM12 2.25C6.624 2.25 2.25 6.624 2.25 12C2.25 17.376 6.624 21.75 12 21.75C17.376 21.75 21.75 17.376 21.75 12C21.75 6.624 17.376 2.25 12 2.25Z"
                fill="#D00303"
              />
            </svg>
          </button>
          <button class="button-success" @click="isSuccess(true)">
            <svg
              width="24"
              height="24"
              viewBox="0 0 24 24"
              fill="none"
              xmlns="http://www.w3.org/2000/svg"
            >
              <path
                fill-rule="evenodd"
                clip-rule="evenodd"
                d="M12.4693 15.308L12.2543 15.689H11.4143L11.1613 15.353C11.1463 15.33 9.6593 13.108 7.7373 11.892L7.1023 11.492L7.9043 10.224L8.5373 10.624C9.92231 11.499 11.0723 12.777 11.7503 13.63C12.8153 12.025 15.3093 8.682 19.1343 5.971C17.3473 3.709 14.5863 2.25 11.4873 2.25C6.1113 2.25 1.7373 6.624 1.7373 12C1.7373 17.376 6.1113 21.75 11.4873 21.75C16.8633 21.75 21.2373 17.376 21.2373 12C21.2373 10.263 20.7753 8.635 19.9763 7.221C15.1433 10.667 12.4983 15.257 12.4693 15.308Z"
                fill="#09BB00"
              />
            </svg>
          </button>
        </div>
      </div>
      <button v-else class="button-flip disabled">
        <span>ЗАВЕРШЕНО</span>
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

let isFlipped = ref(false)
let isCardOver = ref(undefined)

function flip() {
  isFlipped.value = !isFlipped.value
}
function isSuccess(result) {
  isCardOver.value = result
}
</script>

<style scoped>
.card-container {
  display: flex;
  box-sizing: border-box;
  flex-shrink: 0;
  justify-content: center;
  align-items: center;
  border-radius: 16px;
  flex: 0 0 250px;
  width: 250px;
  height: 376px;

  box-shadow: 0 0 16px 0 rgba(0, 0, 0, 0.1);
  background: #fff;
}

.card-main {
  position: relative;
  box-sizing: border-box;
  flex-shrink: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  border: 1px solid #cce8ff;
  border-radius: 12px;
  width: 212px;
  height: 320px;
  background: #fff;
}

.card-number {
  position: absolute;
  left: 16px;
  top: -10px;
  z-index: 1;
  width: 16px;
  height: 16px;
  background: #fff;
}

.number {
  font-family: var(--font-family);
  font-weight: 400;
  font-size: 14px;
  text-align: center;
  color: #000;
}

.button-flip {
  position: absolute;
  bottom: -9px;
  padding: 0px 4px;
  width: 106px;
  height: 18px;
  background: #fff;
  cursor: pointer;
  border: none;
}

.flip {
  font-family: var(--font-family);
  font-weight: 700;
  font-size: 12px;
  line-height: 150%;
  letter-spacing: 0.12em;
  color: #222;
}

.button-handlers {
  position: absolute;
  bottom: -6px;
  padding: 0px 4px;
  width: 106px;
  height: 18px;
  background: #fff;
}
.handlers {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.button-failed {
  border: none;
  background-color: #fff;
  cursor: pointer;
}
.button-success {
  border: none;
  background-color: #fff;
  cursor: pointer;
}
.disabled {
  cursor: auto;
}

.card-success {
  position: absolute;
  justify-content: center;
  align-items: center;
  left: 90px;
  top: -18px;
  z-index: 1;
  background: #fff;
  width: 37px;
  height: 37px;
}

.card-failed {
  position: absolute;
  left: 84px;
  top: -24px;
  z-index: 1;
  background: #fff;
  width: 48px;
  height: 48px;
}
</style>
