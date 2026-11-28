<script setup lang="ts">
import ChatInput from '@/components/ChatInput.vue'
import MascotGreeting from '@/components/MascotGreeting.vue'

function handleSubmit(text: string) {
  console.log(text)
}
</script>

<template>
  <main class="page">
    <MascotGreeting />
    <ChatInput class="composer" @submit="handleSubmit" />
  </main>
</template>

<style scoped>
.page {
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  gap: 12px;
  min-height: 100dvh;
  padding: 0 16px calc(24px + env(safe-area-inset-bottom));
}

.composer {
  width: 100%;
  max-width: 768px;
  margin: 0 auto;
}
</style>
