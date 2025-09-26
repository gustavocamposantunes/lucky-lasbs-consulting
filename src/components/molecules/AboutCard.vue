<template>
  <div class="about-card">
    <div class="about-card__icon">{{ icon }}</div>
    <h3 class="about-card__title">{{ title }}</h3>
    <p class="about-card__text">{{ description }}</p>
  </div>
</template>

<script setup lang="ts">
defineOptions({
  name: 'AboutCard'
})

interface Props {
  icon: string
  title: string
  description: string
}

defineProps<Props>()
</script>

<style scoped>
.about-card {
  background: white;
  padding: 2.5rem;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease;
}

.about-card:hover {
  transform: translateY(-5px);
}

.about-card__icon {
  font-size: 3rem;
  margin-bottom: 1.5rem;
}

.about-card__title {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 1rem;
  color: #2c5530;
}

.about-card__text {
  color: #666;
  line-height: 1.6;
}
</style>