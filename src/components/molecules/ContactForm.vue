<template>
  <form class="contact-form" @submit.prevent="handleSubmit">
    <div class="form-group">
      <BaseInput v-model="form.name" placeholder="Seu nome" />
    </div>
    <div class="form-group">
      <BaseInput v-model="form.email" type="email" placeholder="Seu email" />
    </div>
    <div class="form-group">
      <BaseInput v-model="form.message" :multiline="true" placeholder="Sua mensagem" />
    </div>
    <BaseButton variant="primary" full-width type="submit">
      Enviar Mensagem
    </BaseButton>
  </form>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import BaseInput from '@/components/atoms/Input.vue'
import BaseButton from '@/components/atoms/Button.vue'

defineOptions({
  name: 'ContactForm'
})

const emit = defineEmits<{
  submit: [data: { name: string; email: string; message: string }]
}>()

const form = ref({
  name: '',
  email: '',
  message: ''
})

const handleSubmit = () => {
  emit('submit', { ...form.value })
}
</script>

<style scoped>
.contact-form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.form-group {
  display: flex;
  flex-direction: column;
}
</style>