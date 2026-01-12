<template>
  <main class="w-full h-full flex flex-col">
    <ChatBox />
    <ChatInput />
  </main>
</template>
<script setup lang="ts">
import ChatInput from "./ChatInput.vue";
import ChatBox from "./ChatBox/index.vue";
</script>
<style scoped></style>
