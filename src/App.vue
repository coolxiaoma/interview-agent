<script setup lang="ts">
import Header from "./components/Header.vue";
// import Chat from "./views/chat/index.vue";
import Chatv from "./views/chatv/index.vue";
</script>

<template>
  <div class="w-screen h-screen flex flex-col bg-[#f9fafb]">
    <Header />
    <main class="flex-1 overflow-hidden">
      <Chatv />
    </main>
  </div>
</template>

<style scoped></style>
