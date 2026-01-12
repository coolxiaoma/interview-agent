<template>
  <div class=" p-4 flex items-center justify-center">
     <Sender ref="senderRef" v-model="senderValue" clearable placeholder="请输入你的想法" class="w-4xl"/>
  </div>
</template>

<script setup lang="ts">
import { Sender } from "vue-element-plus-x";
import { ref } from "vue";

const senderValue = ref<string>("");
const senderLoading = ref<boolean>(false);
const senderRef = ref();
</script>