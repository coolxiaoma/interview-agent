<template>
  <ClientOnly>
      <Typewriter :content="content" :typing="true" class="text-[#000] text-center" style="font-size: 42px" />
    </ClientOnly>
</template>

<script setup lang="ts">
import { onMounted, onUnmounted } from "vue";
import { Typewriter } from "vue-element-plus-x";
import { ref } from "vue";

const content = ref<string>("请输入你的想法");
const contentList = ref<string[]>([
  "请输入你的想法",
  "需要检查当前开发服务器的状态",
  "当前开发服务器状态正常",
]);

const currentIndex = ref<number>(0);
let timer: number | null = null;

onMounted(() => {
  // 3秒后开始循环播放，每隔2秒切换一次
  timer = window.setInterval(() => {
    currentIndex.value = (currentIndex.value + 1) % contentList.value.length;
    content.value = contentList.value[currentIndex.value] || "";
  }, 2000);
});

onUnmounted(() => {
  // 组件卸载时清除定时器，避免内存泄漏
  if (timer) {
    clearInterval(timer);
  }
});
</script>