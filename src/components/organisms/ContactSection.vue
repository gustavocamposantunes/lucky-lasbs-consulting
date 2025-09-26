<template>
  <section id="contact" class="contact">
    <div class="container">
      <div class="section-header">
        <h2 class="section-header__title">Entre em Contato</h2>
        <p class="section-header__subtitle">
          Vamos conversar sobre como podemos ajudar seu negócio a crescer
        </p>
      </div>

      <div class="contact__content">
        <div class="contact__info">
          <div v-for="contact in contactInfo" :key="contact.title" class="contact__item">
            <div class="contact__icon">{{ contact.icon }}</div>
            <div>
              <h3>{{ contact.title }}</h3>
              <p>{{ contact.value }}</p>
            </div>
          </div>
        </div>

        <ContactForm @submit="handleFormSubmit" />
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import ContactForm from '@/components/molecules/ContactForm.vue'

defineOptions({
  name: 'ContactSection'
})

const contactInfo = [
  {
    icon: '📧',
    title: 'Email',
    value: 'contato@luckylabs.com.br'
  },
  {
    icon: '📞',
    title: 'Telefone',
    value: '(11) 9999-9999'
  },
  {
    icon: '📍',
    title: 'Endereço',
    value: 'São Paulo, SP - Brasil'
  }
]

const handleFormSubmit = (data: { name: string; email: string; message: string }) => {
  console.log('Form submitted:', data)
  // Handle form submission logic here
}
</script>

<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.contact {
  padding: 100px 0;
  background: #2c5530;
  color: white;
}

.section-header {
  text-align: center;
  margin-bottom: 4rem;
}

.section-header__title {
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 1rem;
  color: white;
}

.section-header__subtitle {
  font-size: 1.125rem;
  color: rgba(255, 255, 255, 0.8);
  max-width: 600px;
  margin: 0 auto;
}

.contact__content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
}

.contact__info {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.contact__item {
  display: flex;
  gap: 1rem;
  align-items: flex-start;
}

.contact__icon {
  font-size: 1.5rem;
  background: rgba(255, 255, 255, 0.1);
  padding: 1rem;
  border-radius: 12px;
  flex-shrink: 0;
}

.contact__item h3 {
  margin-bottom: 0.5rem;
  color: #4CAF50;
}

@media (max-width: 768px) {
  .contact__content {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
}

@media (max-width: 480px) {
  .contact {
    padding: 60px 0;
  }

  .section-header__title {
    font-size: 2rem;
  }
}
</style>