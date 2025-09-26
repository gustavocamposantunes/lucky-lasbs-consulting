<template>
  <section id="home" class="hero">
    <div class="container">
      <div class="hero__content">
        <h1 class="hero__title">Inovação em Desenvolvimento de Software</h1>
        <p class="hero__subtitle">
          Transformamos ideias em soluções digitais poderosas que impulsionam o sucesso do seu negócio
        </p>
        <div class="hero__buttons">
          <BaseButton variant="primary" href="#contact">Fale Conosco</BaseButton>
          <BaseButton variant="secondary" href="#projects">Ver Projetos</BaseButton>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import BaseButton from '@/components/atoms/Button.vue'

defineOptions({
  name: 'HeroSection'
})
</script>

<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.hero {
  background: linear-gradient(135deg, #2c5530, #4CAF50);
  color: white;
  padding: 160px 0 100px;
  text-align: center;
}

.hero__title {
  font-size: 3.5rem;
  font-weight: 700;
  margin-bottom: 1.5rem;
  line-height: 1.2;
}

.hero__subtitle {
  font-size: 1.25rem;
  margin-bottom: 3rem;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
  opacity: 0.9;
}

.hero__buttons {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}

@media (max-width: 768px) {
  .hero__title {
    font-size: 2.5rem;
  }

  .hero__buttons {
    flex-direction: column;
    align-items: center;
  }
}

@media (max-width: 480px) {
  .hero {
    padding: 120px 0 80px;
  }

  .hero__title {
    font-size: 2rem;
  }
}
</style>