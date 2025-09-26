<template>
  <section id="services" class="services">
    <div class="container">
      <div class="section-header">
        <h2 class="section-header__title">Nossos Serviços</h2>
        <p class="section-header__subtitle">
          Oferecemos soluções completas para todas as suas necessidades tecnológicas
        </p>
      </div>

      <div class="services__grid">
        <ServiceCard
          v-for="service in services"
          :key="service.title"
          :icon="service.icon"
          :title="service.title"
          :description="service.description"
        />
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import ServiceCard from '@/components/molecules/ServiceCard.vue'

defineOptions({
  name: 'ServicesSection'
})

const services = [
  {
    icon: '💻',
    title: 'Desenvolvimento Web',
    description: 'Criamos aplicações web modernas e responsivas'
  },
  {
    icon: '📱',
    title: 'Apps Mobile',
    description: 'Desenvolvimento de aplicativos para iOS e Android'
  },
  {
    icon: '☁️',
    title: 'Cloud Solutions',
    description: 'Migração e otimização de infraestrutura na nuvem'
  },
  {
    icon: '🔧',
    title: 'Consultoria Tech',
    description: 'Orientação estratégica em tecnologia'
  }
]
</script>

<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.services {
  padding: 100px 0;
}

.section-header {
  text-align: center;
  margin-bottom: 4rem;
}

.section-header__title {
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 1rem;
  color: #2c5530;
}

.section-header__subtitle {
  font-size: 1.125rem;
  color: #666;
  max-width: 600px;
  margin: 0 auto;
}

.services__grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

@media (max-width: 480px) {
  .services {
    padding: 60px 0;
  }

  .section-header__title {
    font-size: 2rem;
  }
}
</style>