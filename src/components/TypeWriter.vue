<template>
  <div class="typewriter" :style="fontsConStyle">
    <span v-for="(char, index) in displayedText" :key="index">{{ char }}</span>
    <span v-if="blinkCursor" :class="{ 'cursor-blink': isTypingComplete }" class="cursor">|</span>
  </div>
</template>
<script setup>
import { ref, onMounted, onBeforeUnmount } from "vue";
const props = defineProps({
  text: String,
  speed: { type: Number, default: 50 },
  blinkCursor: { type: Boolean, default: true },
  fontsConStyle: {
    type: Object,
    default: () => ({
      fontSize: "4rem",
    }),
  },
});
const displayedText = ref("");
const isTypingComplete = ref(false);
let intervalId = null;
onMounted(() => {
  let i = 0;
  intervalId = setInterval(() => {
    if (i <= props.text.length) {
      displayedText.value = props.text.substring(0, i);
      i++;
    } else {
      clearInterval(intervalId);
      isTypingComplete.value = true;
    }
  }, props.speed);
});
onBeforeUnmount(() => {
  if (intervalId) clearInterval(intervalId);
});
</script>

<style scoped>
.cursor {
  display: inline-block;
  width: 2px;
  height: 1em;
}

.cursor-blink {
  animation: blink 1s infinite;
}

@keyframes blink {
  0%,
  100% {
    opacity: 1;
  }
  50% {
    opacity: 0;
  }
}
</style>
