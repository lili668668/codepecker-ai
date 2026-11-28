<script setup lang="ts">
import { onBeforeUnmount, ref } from 'vue'
import ChatInput from '@/components/ChatInput.vue'
import MascotGreeting, { type MascotStatus } from '@/components/MascotGreeting.vue'

const THINKING_DURATION_MS = 5000

const status = ref<MascotStatus>('greeting')
let timer: ReturnType<typeof setTimeout> | undefined

function clearTimer() {
  clearTimeout(timer)
  timer = undefined
}

function handleSubmit() {
  clearTimer()
  status.value = 'thinking'
  timer = setTimeout(() => {
    status.value = 'apology'
    timer = undefined
  }, THINKING_DURATION_MS)
}

onBeforeUnmount(clearTimer)
</script>

<template>
  <main class="page">
    <MascotGreeting :status="status" />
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
