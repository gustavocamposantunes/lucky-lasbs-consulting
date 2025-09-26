<template>
  <component
    :is="tag"
    :type="type"
    :placeholder="placeholder"
    :value="modelValue"
    class="form-input"
    :class="{ 'form-textarea': tag === 'textarea' }"
    @input="handleInput"
  />
</template>

<script setup lang="ts">
import { computed } from 'vue'

defineOptions({
  name: 'BaseInput'
})

interface Props {
  modelValue: string
  type?: string
  placeholder?: string
  multiline?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  type: 'text',
  placeholder: '',
  multiline: false
})

const emit = defineEmits<{
  'update:modelValue': [value: string]
}>()

const tag = computed(() => props.multiline ? 'textarea' : 'input')

const handleInput = (event: Event) => {
  const target = event.target as HTMLInputElement | HTMLTextAreaElement
  emit('update:modelValue', target.value)
}
</script>

<style scoped>
.form-input {
  padding: 1rem;
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.1);
  color: white;
  font-size: 1rem;
}

.form-input::placeholder {
  color: rgba(255, 255, 255, 0.6);
}

.form-textarea {
  min-height: 120px;
  resize: vertical;
}
</style>