<template>
  <section id="about" class="about">
    <div class="container">
      <div class="section-header">
        <h2 class="section-header__title">Sobre a Lucky Labs</h2>
        <p class="section-header__subtitle">
          Somos uma consultoria especializada em desenvolvimento de software com foco em inovação
        </p>
      </div>

      <div class="about__grid">
        <AboutCard
          v-for="card in aboutCards"
          :key="card.title"
          :icon="card.icon"
          :title="card.title"
          :description="card.description"
        />
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import AboutCard from '@/components/molecules/AboutCard.vue'

defineOptions({
  name: 'AboutSection'
})

const aboutCards = [
  {
    icon: '🎯',
    title: 'Missão',
    description: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.'
  },
  {
    icon: '👁️',
    title: 'Visão',
    description: 'Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.'
  },
  {
    icon: '💎',
    title: 'Valores',
    description: 'Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium.'
  }
]
</script>

<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.about {
  padding: 100px 0;
  background: #f8f9fa;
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

.about__grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

@media (max-width: 480px) {
  .about {
    padding: 60px 0;
  }

  .section-header__title {
    font-size: 2rem;
  }
}
</style>