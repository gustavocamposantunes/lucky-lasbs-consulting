<template>
  <div class="main-template">
    <AppHeader />
    
    <main class="main-content">
      <slot />
    </main>
    
    <AppFooter />
  </div>
</template>

<script setup lang="ts">
import AppHeader from '@/components/organisms/Header.vue'
import AppFooter from '@/components/organisms/Footer.vue'

defineOptions({
  name: 'MainTemplate'
})
</script>

<style scoped>
.main-template {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  line-height: 1.6;
  color: #333;
}

.main-content {
  min-height: calc(100vh - 80px);
}
</style>