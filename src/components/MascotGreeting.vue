<script setup lang="ts">
import mascotUrl from '@/assets/codepecker.png'
</script>

<template>
  <div class="mascot">
    <img :src="mascotUrl" alt="" width="560" height="493" />
    <p>小七 AI 很高興為您服務</p>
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
  white-space: nowrap;
}

@media (height < 480px) {
  .mascot {
    display: none;
  }
}
</style>
