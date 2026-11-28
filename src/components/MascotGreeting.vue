<script lang="ts">
export type MascotStatus = 'greeting' | 'thinking' | 'apology'
</script>

<script setup lang="ts">
import mascotUrl from '@/assets/codepecker.png'

defineProps<{
  status: MascotStatus
}>()

const messages: Record<MascotStatus, string> = {
  greeting: '小七 AI 很高興為您服務',
  thinking: '......（思考中）',
  apology: '很抱歉，我只是一個大語言模型，\n無法回答您的問題',
}
</script>

<template>
  <div class="mascot">
    <img :src="mascotUrl" alt="" width="560" height="493" />
    <p :class="{ apology: status === 'apology' }" aria-live="polite">{{ messages[status] }}</p>
  </div>
</template>

<style scoped>
.mascot {
  position: relative;
  width: min(280px, 70vw);
  margin: 0 auto;
  container-type: inline-size;
}

img {
  display: block;
  width: 100%;
  height: auto;
}

p {
  position: absolute;
  inset: 2.7% 6.5% 75.2% 10%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0;
  color: #fff;
  font-size: 6.5cqw;
  font-weight: 700;
  line-height: 1;
  text-align: center;
  white-space: nowrap;
}

p.apology {
  font-size: 5cqw;
  line-height: 1.2;
  white-space: pre;
}

@media (height < 480px) {
  .mascot {
    display: none;
  }
}
</style>
