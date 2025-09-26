<template>
  <div class="service-card">
    <div class="service-card__icon">{{ icon }}</div>
    <h3 class="service-card__title">{{ title }}</h3>
    <p class="service-card__text">{{ description }}</p>
  </div>
</template>

<script setup lang="ts">
defineOptions({
  name: 'ServiceCard'
})

interface Props {
  icon: string
  title: string
  description: string
}

defineProps<Props>()
</script>

<style scoped>
.service-card {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  text-align: center;
  border: 1px solid #e9ecef;
  transition: all 0.3s ease;
}

.service-card:hover {
  border-color: #4CAF50;
  box-shadow: 0 10px 30px rgba(76, 175, 80, 0.1);
}

.service-card__icon {
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

.service-card__title {
  font-size: 1.25rem;
  font-weight: 700;
  margin-bottom: 1rem;
  color: #2c5530;
}

.service-card__text {
  color: #666;
}
</style>