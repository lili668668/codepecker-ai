<script setup lang="ts">
import { nextTick, onMounted, ref, useTemplateRef } from 'vue'

const emit = defineEmits<{
  submit: [text: string]
}>()

const text = ref('')
const textareaRef = useTemplateRef<HTMLTextAreaElement>('textarea')

function resize() {
  const el = textareaRef.value
  if (!el) return
  el.style.height = 'auto'
  el.style.height = `${el.scrollHeight}px`
}

function submit() {
  const trimmed = text.value.trim()
  if (!trimmed) return
  emit('submit', trimmed)
  text.value = ''
  nextTick(resize)
}

function handleKeydown(event: KeyboardEvent) {
  if (event.key !== 'Enter' || event.shiftKey) return
  if (event.isComposing || event.keyCode === 229) return
  event.preventDefault()
  submit()
}

onMounted(() => {
  textareaRef.value?.focus()
})
</script>

<template>
  <div class="chat-input">
    <textarea
      ref="textarea"
      v-model="text"
      rows="1"
      placeholder="How can I help you today?"
      aria-label="How can I help you today?"
      @input="resize"
      @keydown="handleKeydown"
    />
  </div>
</template>

<style scoped>
.chat-input {
  overflow: hidden;
  background: #1a1a1a;
  border: 1px solid #333;
  border-radius: 16px;
}

.chat-input:focus-within {
  border-color: #555;
}

textarea {
  display: block;
  width: 100%;
  max-height: calc(1.5em * 8 + 24px);
  padding: 12px 16px;
  border: 0;
  outline: none;
  background: transparent;
  color: #fff;
  font: inherit;
  font-size: 16px;
  line-height: 1.5;
  resize: none;
  overflow-y: auto;
}

textarea::placeholder {
  color: #888;
}
</style>
