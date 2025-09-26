<template>
  <component
    :is="tag"
    :href="href"
    :type="type"
    class="btn"
    :class="[
      variant && `btn--${variant}`,
      size && `btn--${size}`,
      fullWidth && 'btn--full-width'
    ]"
    @click="handleClick"
  >
    <slot />
  </component>
</template>

<script setup lang="ts">
defineOptions({
  name: 'BaseButton'
})
import { computed } from 'vue'

interface Props {
  variant?: 'primary' | 'secondary'
  size?: 'small' | 'medium' | 'large'
  fullWidth?: boolean
  href?: string
  type?: 'button' | 'submit' | 'reset'
}

const props = withDefaults(defineProps<Props>(), {
  variant: 'primary',
  size: 'medium',
  fullWidth: false,
  type: 'button'
})

const emit = defineEmits<{
  click: [event: Event]
}>()

const tag = computed(() => props.href ? 'a' : 'button')

const handleClick = (event: Event) => {
  emit('click', event)
}
</script>

<style scoped>
.btn {
  display: inline-block;
  padding: 12px 24px;
  border-radius: 8px;
  text-decoration: none;
  font-weight: 600;
  transition: all 0.3s ease;
  border: none;
  cursor: pointer;
  font-size: 1rem;
}

.btn--primary {
  background: linear-gradient(135deg, #4CAF50, #2E7D32);
  color: white;
}

.btn--primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 20px rgba(76, 175, 80, 0.3);
}

.btn--secondary {
  background: transparent;
  color: #4CAF50;
  border: 2px solid #4CAF50;
}

.btn--secondary:hover {
  background: #4CAF50;
  color: white;
}

.btn--full-width {
  width: 100%;
}

.btn--small {
  padding: 8px 16px;
  font-size: 0.875rem;
}

.btn--large {
  padding: 16px 32px;
  font-size: 1.125rem;
}
</style>