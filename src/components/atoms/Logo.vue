<template>
  <div class="logo" :class="{ 'logo--footer': variant === 'footer' }">
    <div class="logo__icon">🍀</div>
    <span class="logo__text">{{ text }}</span>
  </div>
</template>

<script setup lang="ts">
defineOptions({
  name: 'AppLogo'
})

interface Props {
  text?: string
  variant?: 'header' | 'footer'
}

withDefaults(defineProps<Props>(), {
  text: 'Lucky Labs',
  variant: 'header'
})
</script>

<style scoped>
.logo {
  display: flex;
  align-items: center;
  gap: 12px;
  color: #2c5530;
}

.logo__icon {
  font-size: 2rem;
  background: linear-gradient(135deg, #4CAF50, #2E7D32);
  border-radius: 50%;
  width: 50px;
  height: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.logo__text {
  font-size: 1.5rem;
  font-weight: 700;
  color: #2c5530;
}

.logo--footer .logo__icon {
  width: auto;
  height: auto;
  background: none;
  font-size: 1.5rem;
}

.logo--footer .logo__text {
  color: white;
  font-size: 1rem;
}
</style>